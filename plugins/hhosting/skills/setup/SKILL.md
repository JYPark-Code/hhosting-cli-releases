---
name: setup
description: '하나로호스팅 명령줄 도구 hhost 를 설치·업데이트하고 로그인 상태를 점검합니다. 「hhost 설치해 줘」「하나로호스팅 셋업해 줘」「hhost 업데이트」「하나로호스팅 로그인」 같은 요청이나, 다른 하나로호스팅 스킬이 hhost 가 없다고 넘겨줬을 때 씁니다.'
---

> **사용자가 쓴 언어로 답하십시오.** 사용자가 한국어로 말했으면 도구 결과·오류가 영어여도 끝까지 한국어로 답합니다.

hhost 가 있어야 하나로호스팅 배포·서버 도구가 동작합니다. 이 플러그인은 hhost 의 MCP 서버(`hhost mcp`)를 함께 연결합니다.

## 순서

1. `hhost version` 으로 설치와 버전을 확인합니다. **0.6.8 이상**이어야 합니다(앱에 맞는 사양 추천과 지금의 승인 안내 문구가 이 판에 맞춰져 있습니다).
   - 없으면 설치 명령을 안내하고, 사용자가 원하면 실행합니다(관리자 권한 없이 사용자 폴더에 설치됩니다):
     - Windows(PowerShell): `irm https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.ps1 | iex`
     - Linux: `curl -fsSL https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.sh | sh`
     - macOS 는 시험판입니다: `curl -fsSL https://raw.githubusercontent.com/JYPark-Code/hhosting-cli-releases/main/install.sh | HHOSTING_MACOS_PREVIEW=1 sh`
   - 버전이 낮으면 `hhost update` 를 실행합니다.
   - 설치 직후에는 새 터미널(또는 에이전트 재시작)부터 `hhost` 가 잡힙니다. MCP 도구도 재시작 뒤에 보입니다.
2. 로그인은 사람이 브라우저에서 승인해야 합니다. 「터미널에서 `hhost` 를 실행하면 브라우저 로그인 창이 열립니다」라고 안내합니다.
   에이전트가 `hhost login` 을 실행하면 승인 주소만 출력됩니다 — 그 주소를 사용자에게 전하고, 승인 뒤 `hhost whoami` 로 확인합니다.
3. hhosting 도구 목록에 `preflight` 가 있으면 불러서 로그인·권한·SSH 키 상태를 짧게 알립니다.

## 규칙

- 설치 스크립트는 체크섬을 확인한 뒤에만 설치합니다. 다른 경로에서 실행 파일을 받으라고 안내하지 않습니다.
- 비밀값(API 키)을 대화창에 붙여 달라고 하지 않습니다. `hhost configure` 로 키를 직접 넣는 방법은 CI 용이라 사용자가 원할 때만 알립니다.
