# 이희백 · 풀스택 개발자

[포트폴리오](https://heebaek200.github.io/developer-portfolio/) · [경력 상세](https://heebaek200.github.io/developer-portfolio/#/career) · [기술 블로그](https://heebaek.tistory.com/)

**두 번 이상 반복하는 일에 유난히 공을 들입니다.** 세 번째부터는 누구도 같은 수고를 하지 않게 하려고요.

일본에서 6년 6개월간 PHP로 운송·창고 SaaS와 제조업 업무 시스템을 개발했습니다. 화면마다 달랐던 입력 규칙을 한곳에 모아 화면과 서버가 함께 읽도록 설계했습니다. FuelPHP에서 시작한 이 설계는 Laravel 기반 차세대 제품에도 이어졌습니다. [배송 메모의 글자 수 제한 바꿔 보기](https://heebaek200.github.io/developer-portfolio/#/experiences/metadata-core)

귀국 후 약 6년간 유튜브 채널 운영과 영상 편집을 병행했습니다. 편집비를 정산할 때와 영상별 제작비를 계산할 때 같은 작업 내역을 거듭 찾았습니다. 개발로 돌아와 영상 제작팀 협업 서비스 [**YMS**](https://github.com/heebaek200/yms-project)를 기획하고 Java·Spring Boot·React로 구현했습니다. 검수를 마친 작업 한 건으로 편집자 정산액과 영상별 제작비를 함께 계산합니다.

## 코드와 검증 기록

**정산 초안을 만든 뒤 편집비가 바뀌면 어떻게 될까요?**  
YMS는 확정 직전에 작업 내역을 다시 대조합니다. 금액이 달라졌다면 확정을 멈추고 재계산을 요청합니다. [정산 확정 코드](https://github.com/heebaek200/yms-project/blob/f4567aa655fb9d0fe5309c67d14a069ccbd7818c/yms-backend/src/main/java/com/yms/settlement/service/SettlementWriteService.java#L133-L153) · [금액 변경 통합 테스트](https://github.com/heebaek200/yms-project/blob/f4567aa655fb9d0fe5309c67d14a069ccbd7818c/yms-backend/src/test/java/com/yms/settlement/controller/SettlementApiTest.java#L86-L101)

**배포에 실패하면 점주는 다시 로그인해야 할까요?**  
재고·발주 서비스 [StockFlow](https://github.com/heebaek200/stockflow)의 5인 팀을 이끌며 [백엔드 순차 배포를 설계했습니다](https://github.com/heebaek200/stockflow/blob/main/docs/contributions/heebaek200.md). AWS 시연 환경에서 서버 한 대의 [배포 실패와 복구를 재현하는 동안](https://github.com/heebaek200/stockflow/blob/7942e66b1def4b7395fa15058bacceac40ad4081/docs/troubleshooting/README.md#case-alb-recovery) HTTPS 요청 844건이 모두 성공했고 재로그인은 없었습니다.

**새 작업 보드를 만들다 실패하면 기존 보드는 남을까요?**  
팀의 GitHub 설정을 자동화하는 PowerShell 도구 [GitHub Project Bootstrapper](https://github.com/heebaek200/github-project-bootstrapper)를 설계했습니다. 기존 보기는 [새 보드와 작업 목록, 일정을 모두 확인한 뒤](https://github.com/heebaek200/github-project-bootstrapper/blob/da748cf24a8363d89bd78d6cae20cbeb73e33cf3/TeamProjectStarter.ps1#L1130-L1165)에만 삭제합니다.
