# 하나로호스팅 CLI (hhost) — 배포

하나로호스팅 서버(H.컴퓨트)를 명령줄과 AI 에이전트에서 다루는 `hhost` 의 설치 파일과 에이전트 플러그인을 배포하는 곳입니다.
소스 코드는 이 레포에 없습니다. 이 레포에는 설치 스크립트, [Releases](../../releases) 의 실행 파일, Claude Code·Codex 플러그인만 있습니다.

## 설치

Windows (PowerShell):

```powershell
irm https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.ps1 | iex
```

Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.sh | sh
```

설치 스크립트는 최신 릴리스의 실행 파일과 `SHA256SUMS` 를 받아 **체크섬이 맞을 때만** 설치합니다.
관리자 권한을 쓰지 않습니다(Windows `%LOCALAPPDATA%\hhosting\bin`, Linux `~/.local/bin`).
특정 버전은 `HHOSTING_CLI_VERSION=0.6.8` 처럼 고정할 수 있습니다.

macOS (시험판 — 실제 맥에서 아직 시험하지 않았고 Apple 서명·공증이 없습니다. 동의 표시를 붙여야 설치됩니다):

```sh
curl -fsSL https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.sh | HHOSTING_MACOS_PREVIEW=1 sh
```

브라우저로 실행 파일을 직접 받으면 맥이 실행을 막습니다 — 설치 스크립트로 설치하세요.

## 설치 후

```sh
hhost           # 처음이면 브라우저 로그인 창이 열립니다. 승인하면 API 키가 이 PC 에 저장됩니다
hhost help
hhost update    # 새 판으로 올리기
```

서버 해지·스냅샷 삭제/되돌리기는 CLI 가 요청만 하고, 계정 주인이 브라우저에서 승인해야 실행됩니다.

## AI 에이전트 플러그인 (Claude Code · Codex, hhost 0.6.8 이상)

플러그인을 설치하면 배포·서버 관리 스킬과 `hhost mcp` 가 한 번에 연결됩니다. 먼저 `hhost` 를 설치하고 로그인해 두세요.

Claude Code:

```
/plugin marketplace add JYPark-Code/hhosting-cli-releases
/plugin install hhosting@hhosting
```

Codex:

```sh
codex plugin marketplace add JYPark-Code/hhosting-cli-releases
codex plugin add hhosting@hhosting
```

### 들어 있는 것

| 스킬 | 이렇게 말하면 | 하는 일 |
|---|---|---|
| `deploy` | 「하나로호스팅에 배포해 줘」 · 「hhost 로 올려 줘」 · (연결된 폴더에서) 「배포해 줘」 | 점검 → 앱에 맞는 서버 추천 → 새 서버 개통 또는 기존 서버 연결 → 배포 → 앱 주소가 열리는지 확인 → 결과 표 |
| `servers` | 「내 서버 목록 보여 줘」 · 「서버 재시작해 줘」 · 「스냅샷 만들어 줘」 · 「방화벽에 8080 열어 줘」 · 「배포 로그 보여 줘」 | 서버 조회·전원·스냅샷·방화벽·SSH 키·배포 기록·앱 환경변수 |
| `setup` | 「hhost 설치해 줘」 · 「hhost 업데이트」 · 「하나로호스팅 로그인」 | 설치·버전·로그인 점검 |

- **앱에 맞는 서버를 hhost 가 고릅니다.** 서비스 구성(앱 런타임·DB·검색엔진·캐시), 프로젝트에 적힌 메모리·CPU, 서버에서 빌드하는 몫을 계산해
  판매 중인 인스턴스 타입 가운데 맞는 가장 작은 것을 추천하고, 고른 이유를 함께 보여 줍니다. 에이전트가 사양을 임의로 고르지 않습니다.
- **배포 요청이 곧 승인입니다.** 사양을 먼저 보여 주고, 요청한 배포에 필요한 서버만 만듭니다. 요금은 서버가 만들어진 때부터 나갑니다.
- 해지·스냅샷 삭제·되돌리기는 브라우저 승인을 거칩니다. 비밀값은 대화창에 붙여 넣지 않고 `.env` 에서 이름으로 골라 등록합니다.
- 다른 배포 서비스를 말했거나 프로젝트에 자체 배포 절차가 있으면 이 플러그인은 끼어들지 않습니다.

### 플러그인 없이 MCP 만 연결

```sh
claude mcp add hhosting -- hhost mcp
codex mcp add hhosting -- hhost mcp
```

플러그인을 쓰면 이 등록은 필요 없습니다. 둘 다 하면 같은 서버가 두 번 붙으니 하나만 쓰세요.

자세한 안내: 하나로호스팅 문서의 「MCP」 탭.
