# Codex 호출 절차

Claude가 클라우드 세션(Claude Code on the web)에서 Codex CLI를 불러 구현을 맡기고, 결과 diff를 검증하는 방법. 구현 흐름(누가 언제 무엇을 하는가)은 두 레포 `AGENTS.md` "구현 흐름과 확인 시점", 작업 지시 틀은 [templates/codex-task.md](templates/codex-task.md).

- 확인 날짜: 2026-12-21, `codex-cli 0.179.0`, ChatGPT Plus 계정 로그인
- 아래 "확인함"은 이 날짜에 실제로 돌려 본 것, "가정"은 아직 돌려 보지 않은 것이다.

## 1. 준비 (세션마다)

클라우드 컨테이너는 새로 뜰 때마다 설치 · 로그인이 사라질 수 있다.

1. 네트워크: 환경 허용 호스트에 `api.openai.com` · `chatgpt.com` · `auth.openai.com`이 있어야 한다 (기본 환경에 추가됨). `ab.chatgpt.com` · `*.oaiusercontent.com` 차단 경고가 나오지만 응답에는 지장 없다 (확인함).
2. 설치: `codex --version`이 없으면 `npm i -g @openai/codex`. 기본 환경 설정 스크립트에 들어 있다.
3. 로그인: `codex login status`가 `Logged in using ChatGPT`가 아니면
   - `codex login --device-auth`를 백그라운드로 실행하고 출력된 코드를 사용자에게 전한다.
   - 사용자가 https://auth.openai.com/codex/device 에서 ChatGPT 계정으로 로그인하고 코드를 입력한다 (15분 안, 아이폰 브라우저도 됨).
   - API 키는 쓰지 않는다 (S0-02 대신 계정 로그인).
4. Gradle 캐시 데우기: Codex 샌드박스 안에서는 의존성을 내려받지 못한다고 보고(3장), **Codex를 부르기 전에 Claude가 샌드박스 밖에서 `./gradlew test`를 한 번 돌린다.** `build.gradle`에 의존성을 더하는 작업이면 지시를 넘기기 전에 Claude가 의존성만 먼저 받아 둔다.

## 2. 호출

```bash
codex exec \
  --sandbox workspace-write \
  -c 'sandbox_workspace_write.writable_roots=["/root/.gradle"]' \
  -c 'sandbox_workspace_write.network_access=true' \
  -C <레포 경로> \
  - < <작업 지시 파일> \
  > <로그 파일> 2>&1
```

- 작업 지시는 [templates/codex-task.md](templates/codex-task.md)를 채운 마크다운 파일로 만들어 표준 입력(`-`)으로 넘긴다. 지시 파일은 레포 밖(예: `/tmp/codex/`)에 둔다. 작업 트리에 두면 diff에 섞인다.
- 숨김 테스트는 레포 밖에 두고 지시에 넣지 않는다.
- 실행 전에 작업 트리가 깨끗한지(`git status --short`), 올바른 브랜치인지 확인한다. 단계 브랜치는 `feature/<단계>-<이름>` (`AGENTS.md`).
- 오래 걸리는 작업은 Bash 시간 제한(최대 10분)을 넘을 수 있다. 넘을 것 같으면 백그라운드로 돌리고 로그 파일을 본다.
- 읽기만 하는 질문(설계 검토 등)은 `--sandbox read-only`.

### 옵션이 필요한 이유 (확인함)

| 옵션 | 없으면 |
|---|---|
| `--sandbox workspace-write` | 파일을 못 고친다 (`read-only`) |
| `writable_roots=["/root/.gradle"]` | Gradle 래퍼가 잠금 파일을 못 만들어 시작 실패 (`Read-only file system`) |
| `network_access=true` | Gradle이 로컬 소켓을 못 열어 시작 실패 (`Could not determine a usable wildcard IP`) |

- `network_access=true`여도 바깥 접속은 컨테이너 허용 호스트로 제한된다. 의존성 내려받기는 1장 4처럼 Claude가 미리 한다.
- `--dangerously-bypass-approvals-and-sandbox` · `--sandbox danger-full-access`는 쓰지 않는다. 샌드박스가 커밋 금지를 강제하는 장치다.

## 3. Codex가 할 수 있는 것 · 없는 것 (확인함)

| 동작 | 결과 |
|---|---|
| `-C` 레포 안 파일 수정 · 생성 | 됨 |
| `git commit` · `git add` | **막힘** (`.git` 읽기 전용, 승인 요청도 실패). 커밋 · 푸시 금지가 지시뿐 아니라 샌드박스로도 지켜진다 |
| 바깥 접속 (`curl` 등) | `network_access` 없으면 막힘 |
| `./gradlew test --offline` (POS, 캐시 데운 뒤) | 됨 |
| 승인 요청이 필요한 명령 | `exec`는 비대화식이라 승인 요청이 실패하고 Codex가 다른 방법을 찾거나 실패를 보고한다 |

- 가정 · 미확인: PAYMENT-SIMULATOR의 Testcontainers(Docker) 테스트가 샌드박스 안에서 도는지. 안 돌면 Codex에게는 컴파일 · 단위 테스트까지만 완료 기준으로 주고, 전체 테스트는 3단계 검증에서 Claude가 돌린다.

## 4. 결과 받기 · 검증

Codex가 끝나면 (Claude가 샌드박스 밖에서)

1. 로그 끝의 "결과 보고"(작업 지시 9절)를 읽는다.
2. `git status --short` · `git diff` · 새 파일(`git status --porcelain | grep '^??'`)로 바뀐 것을 본다. "바꿔도 되는 파일" 밖의 변경이 있으면 지적한다.
3. `AGENTS.md` 구현 흐름 3단계대로 검증한다: 명세 대조, `./gradlew build`, 숨김 테스트, ArchUnit, 리뷰.
4. 사용자에게 보고한다 (바뀐 파일, 통과 · 실패, 지적, 판정). eval은 [templates/eval.md](templates/eval.md).

## 5. 재호출

- 같은 작업 지시에 "8. 지난 결과 지적" 표를 채워 다시 넘긴다 (2장과 같은 명령).
- 작업 트리는 되돌리지 않고 그 위에서 고치게 한다. 처음부터 다시 시키려면 `git stash` 또는 `git checkout -- . && git clean -fd`로 비운 뒤 부른다 (지우기 전에 diff를 로그로 남긴다).
- 재호출 횟수는 eval 보고서에 남긴다.

## 6. 실패할 때

| 증상 | 할 일 |
|---|---|
| `Not logged in` · 401 | 1장 3 로그인 다시 |
| `Read-only file system` (`~/.gradle` · 다른 캐시) | 그 경로를 `writable_roots`에 더한다 |
| `No cached version ... available for offline mode` | 샌드박스 밖에서 `./gradlew test`(또는 해당 의존성) 한 번 돌린 뒤 재호출 |
| `codex` 명령 없음 | `npm i -g @openai/codex` |
| 사용량 한도 (Plus 계정) | 미정. 한도에 걸리면 사용자에게 알리고 기다린다 |
| 결과가 지시 범위를 벗어남 | 범위 밖 변경을 지적으로 적어 재호출 (5장) |
