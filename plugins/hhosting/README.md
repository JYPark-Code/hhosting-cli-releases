# 하나로호스팅 플러그인 (Claude Code · Codex)

Claude Code·Codex 에 하나로호스팅 배포·서버 관리 스킬과 hhost MCP 서버를 한 번에 연결합니다.
명령줄 도구 [hhost](https://github.com/JYPark-Code/hhosting-cli-releases) 0.6.7 이상이 설치·로그인돼 있어야 합니다(터미널에서 `hhost` 실행).

## 설치

Claude Code:

```
/plugin marketplace add JYPark-Code/hhosting-cli-releases
/plugin install hhosting@hhosting
```

Codex:

```
codex plugin marketplace add JYPark-Code/hhosting-cli-releases
codex plugin add hhosting@hhosting
```

설치하면 `hhost mcp` 가 함께 연결됩니다. 예전에 `claude mcp add hhosting -- hhost mcp` 로 직접 등록했다면 그 등록은 지워 주세요(같은 서버가 두 번 붙습니다).

## 스킬

| 스킬 | 이렇게 말하면 |
|---|---|
| `deploy` | 「하나로호스팅에 배포해 줘」 · 「hhost 로 올려 줘」 · (하나로호스팅에 연결된 폴더에서) 「배포해 줘」 |
| `servers` | 「내 서버 목록 보여 줘」 · 「서버 재시작해 줘」 · 「스냅샷 만들어 줘」 · 「방화벽에 8080 열어 줘」 |
| `setup` | 「hhost 설치해 줘」 · 「하나로호스팅 셋업해 줘」 · 「hhost 업데이트」 |

- 다른 서비스(Vercel 등)를 말했거나 프로젝트에 자체 배포 방법이 있으면 `deploy` 스킬은 끼어들지 않습니다.
- 새 서버는 앱 구성(서비스·DB·검색엔진·빌드)을 계산해 맞는 인스턴스 타입을 hhost 가 고르고, 고른 이유를 함께 보여 줍니다. 에이전트가 사양을 임의로 고르지 않습니다.
- 배포 요청이 곧 승인입니다 — 요청한 배포에 필요한 서버만, 사양을 먼저 보여 준 뒤 만듭니다. 해지·스냅샷 삭제는 브라우저에서 한 번 더 승인합니다.
- 자세한 안내: 하나로호스팅 문서의 「AI 에이전트 연결(MCP)」.
