# 하나로호스팅 CLI (hhost) — 배포

하나로호스팅 VPS 를 명령줄·AI 에이전트에서 다루는 `hhost` 의 설치 파일을 배포하는 곳입니다.
소스 코드는 이 레포에 없습니다. 이 레포에는 설치 스크립트와 [Releases](../../releases) 의 실행 파일만 있습니다.

> **명령 이름이 `hhost` 로 바뀌었습니다(0.6.3, 2026-12-08).** 예전 이름 `hh` 는 윈도우 기본 프로그램 `C:\Windows\hh.exe`(HTML 도움말)와 겹쳐
> 윈도우에서 실행되지 않았습니다. 0.6.2 이하를 설치했다면 아래 설치 명령을 한 번 더 실행하세요 — `hhost` 로 설치되고 옛 `hh` 는 지워집니다.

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
특정 버전은 `HHOSTING_CLI_VERSION=0.1.0` 으로 고정할 수 있습니다.

macOS (시험판 — 실제 맥에서 아직 시험하지 않았고 Apple 서명·공증이 없습니다. 동의 표시를 붙여야 설치됩니다):

```sh
curl -fsSL https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.sh | HHOSTING_MACOS_PREVIEW=1 sh
```

브라우저로 실행 파일을 직접 받으면 맥이 실행을 막습니다 — 설치 스크립트로 설치하세요.

## 설치 후

```sh
hhost login     # 브라우저에서 승인하면 API 키가 이 PC 에 저장됩니다
hhost help
```

서버 개통·해지·스냅샷 삭제/되돌리기는 CLI 가 요청만 하고, 계정 주인이 브라우저에서 승인해야 실행됩니다.

## AI 에이전트 연결 (MCP, 0.6.4)

로그인한 뒤 Claude Code·Codex 에 연결하면 「하나로호스팅에 배포해 줘」로 점검 → (필요하면 새 서버) → 배포 → 주소 확인까지 진행합니다.

```sh
claude mcp add hhosting -- hhost mcp
codex mcp add hhosting -- hhost mcp
```

자세한 안내: 하나로호스팅 CLI 문서의 「AI 에이전트 연결(MCP)」.
