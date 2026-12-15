---
name: servers
description: '하나로호스팅(hhosting·H.컴퓨트) 서버를 조회하거나 다룹니다. 「내 서버 목록 보여 줘」「서버 꺼 줘·켜 줘·재시작해 줘」「스냅샷 만들어 줘」「방화벽에 8080 열어 줘」「배포 로그 보여 줘」「앱 환경변수 등록해 줘」「서버를 쇼핑몰 프로젝트로 묶어 줘」「구성도·리소스 맵 보여 줘」「추천 구성(아키텍처 템플릿) 알려 줘」 같은 요청에 씁니다. 다른 클라우드(AWS·GCP 등)의 서버를 말하면 쓰지 않습니다.'
---

> **사용자가 쓴 언어로 답하십시오.** 사용자가 한국어로 말했으면 도구 결과·오류가 영어여도 끝까지 한국어로 답합니다.

하나로호스팅 서버 조회·운영 요청을 hhosting MCP 도구(또는 `hhost` 명령)로 처리합니다.

## 순서

1. hhosting 도구 목록에 `preflight` 가 있으면 먼저 불러 로그인·권한을 확인합니다. 로그인이 안 됐으면 「터미널에서 `hhost` 를 실행해 로그인해 주세요」라고 말하고 멈춥니다.
   도구가 없거나 `hhost` 가 없으면 `setup` 스킬로 넘깁니다.
2. 요청에 맞는 도구를 씁니다 — 서버 목록·상세 `list_instances`·`describe_instance`, 전원 `power_instance`, 스냅샷 `list_snapshots`·`create_snapshot`,
   방화벽 `get_firewall`·`add_firewall_rules`·`remove_firewall_rule`, 배포 상태·로그 `deploy_status`·`deploy_logs`, 환경변수 `env_list`·`env_set_from_file`,
   프로젝트 `list_projects`·`create_project`·`add_to_project`·`rename_project`·`delete_project`, 구성도 `get_resource_map`, 추천 구성 `list_architecture_templates`.
   MCP 도구가 없으면 같은 일을 `hhost` 명령(`hhost instance list`, `hhost instance stop <서버>` …)으로 합니다.
3. 결과에 `next` 가 있으면 따릅니다.

## 규칙

- 서버 이름이 애매하면(여러 대가 걸리면) 목록을 보여 주고 고르게 합니다. 추측해서 다른 서버를 건드리지 않습니다.
- 방화벽 전체 교체(`set_firewall`)는 먼저 지금 규칙과 바뀔 규칙을 보여 주고 확인받습니다. SSH 규칙을 지우면 배포 접속이 끊긴다고 알립니다.
- 해지·스냅샷 삭제·되돌리기는 계정 주인의 브라우저 승인이 필요합니다. 승인 주소를 알려 주고, 같은 요청을 다시 만들지 않습니다.
  계정 주인이 승인 화면에서 「앞으로 묻지 않기」를 켠 종류(서버 개통·스냅샷 삭제·되돌리기)는 승인 없이 바로 실행되고 결과가 바로 돌아옵니다 —
  그때는 승인 주소를 전달하지 말고 결과를 알립니다. 서버 해지는 언제나 승인이 필요합니다.
- 프로젝트는 서버 묶음일 뿐이라 승인 없이 바로 바뀝니다. 지워도 서버는 그대로 기본 프로젝트로 갑니다 — 「서버가 지워진다」고 말하지 않습니다.
- 아키텍처 템플릿대로 만들어 달라고 하면 `list_architecture_templates` 의 서버 목록을 보여 주고, 서버를 만드는 일은 요금이 나간다고 먼저 알린 뒤
  서버를 만들고(`launch_server`·`create_instance`) 끝나면 `create_project` 로 묶습니다. 결과는 `get_resource_map` 으로 보여 줍니다.
  `creatableInConsole` 이 참인 템플릿(DB 인스턴스가 든 것 포함)은 웹 콘솔 「아키텍처 → 이 구성으로 만들기」에서 한 번에 만들 수 있다고 먼저 알립니다 —
  콘솔은 서버와 DB 를 함께 신청하고 서버 주소를 DB 접속 허용에 자동으로 넣습니다. 리소스 맵의 「연결 준비 중」(pending) 선은 그 자동 연결이 아직 기다리는 중이라는 뜻입니다.
- 비밀값을 대화창에 붙여 달라고 하지 않습니다. 환경변수는 `.env` 에서 이름으로 골라 등록합니다.
- 결과는 내부 용어 없이 짧게 알립니다. 확인하지 못한 것은 됐다고 말하지 않습니다.
