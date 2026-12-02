# 👻 GDGhost

**GDGoC SMU 부원 전용 커뮤니티** · 2026.10.09 – 11.19 · 5인 팀 · **GDGoC SMU 7기 1차 프로젝트 2위**<br>
[Server](https://github.com/Perfourmance/gdghost-server) · [Web](https://github.com/Perfourmance/gdghost-web) · [Organization](https://github.com/Perfourmance)

<p>
  <img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/01-guest-home.jpg" width="160"/>
  <img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/03-question.jpg" width="160"/>
  <img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/04-find-senior.jpg" width="160"/>
  <img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/05-schedules.jpg" width="160"/>
</p>

## 개요

동아리 정보는 디스코드에 흩어지고, 질문을 올려도 답할 사람이 정해져 있지 않아 묻히곤 했습니다. GDGhost는 **답이 달리는 커뮤니티**를 목표로 만든 웹 앱(PWA)입니다.

- 질문 · 답변, 공유, 일정 · 모집 · 이벤트, 피드, 공지, 운영 · 어드민 도구
- 답이 없는 질문은 1시간 뒤 운영진에게, 3시간 뒤 **AI가 고른 맞는 선배 1–3명**에게 알림
- 초대 코드로만 가입하는 반폐쇄형. 비회원에게는 제목만 보임

## 내 역할

| 영역 | 한 일 |
| --- | --- |
| 기획 문서 | 서비스 정의서 · 기능명세 · IA · 흐름도 · ERD · API 설계서(엔드포인트별 요청 · 응답 · 에러)를 쓰고 구현 기준으로 삼음 |
| 백엔드 (전담) | API 129개 · 테이블 38개 · 배치 · 알림 · AI 매칭 엔진 · 통합 테스트 1,021개 |
| 프론트 | 백엔드 API 연동 · 디자인 시안을 화면 전체에 적용 |
| 협업 · 배포 | 이슈 → 브랜치 → PR → CI → squash merge. AI팀과 매칭 설정값 · 평가 방식 합의, 시연 배포 |

## 아키텍처

```mermaid
flowchart LR
  U["React PWA"] --> W["Cloudflare Workers<br>화면 + /api 전달"]
  W --> S["Spring Boot"]
  S --> DB[("MySQL")]
  S -. "커밋 뒤 이벤트" .-> N["디스코드 웹훅 · 웹 푸시 · Gmail"]
  S -. "임베딩" .-> AI["Workers AI bge-m3"]
  S --> R2[("R2 사진")]
```

## 기술적 의사결정

### 1. JWT 대신 HttpOnly 쿠키 + 서버 저장 토큰
운영진이 부원을 정지하면 **그 즉시** 모든 기기에서 로그아웃돼야 했습니다. JWT는 만료 전까지 막기 어렵기 때문에, 토큰의 해시만 DB에 저장하고 쿠키는 HttpOnly · SameSite=Lax로 두었습니다. 정지 · 탈퇴 · 비밀번호 재설정 때 행을 지우면 바로 끊기고, XSS로 토큰을 꺼낼 수도 없습니다. 쓰기 요청은 CSRF 토큰으로 막았습니다.

### 2. 알림 같은 부작용은 커밋 뒤 이벤트로
질문 하나를 쓰면 디스코드 · 웹 푸시 · 임베딩 계산이 함께 일어납니다. 이걸 요청 안에서 하면 외부 서비스가 느리거나 죽을 때 글쓰기가 실패합니다. 그래서 `@TransactionalEventListener(AFTER_COMMIT)` + `@Async`로 분리해 **외부 장애가 요청을 실패시키지 않게** 했습니다. 반대로 앱 내 알림은 서버가 재시작될 때 사라지면 안 되기 때문에 같은 트랜잭션에 저장했습니다.

### 3. 중복 제출과 남용 막기
휴대폰에서는 버튼을 두 번 누르거나 네트워크가 끊겨 재시도하는 일이 흔합니다. 만드는 POST에는 `Idempotency-Key`를 필수로 받아 10분 동안 같은 키에는 처음 응답을 돌려주고, API마다 요청 제한(429 + `Retry-After`)을 두었습니다.

### 4. AI는 판정이 아니라 연결에만
질문과 선배 프로필을 `bge-m3`로 임베딩해 코사인 유사도를 구하고, 경험 · 분야 · 학과 · 답변 이력 규칙 점수와 섞어 후보를 고릅니다. 가중치는 설정 파일로 빼서 AI팀이 코드 수정 없이 조정했습니다. 알림 피로를 막으려고 **22–08시 발송 금지 · 1인 하루 3건 · 질문당 최대 5명** 상한을 두었고, AI 호출이 실패하면 규칙 점수만으로 진행합니다.

## 트러블슈팅

### CI에서만 가끔 깨지는 테스트 · [#109](https://github.com/Perfourmance/gdghost-server/pull/109)
- **문제** 비밀번호 재설정 테스트가 로컬에선 통과하는데 CI에서만 가끔 `NoSuchElementException`으로 실패
- **원인** 메일은 커밋 뒤 다른 스레드에서 보내는데, 테스트가 응답 직후 바로 보낸 메일 목록을 읽음. 로컬은 발송이 먼저 끝나 통과하고, 느린 CI에선 목록이 비어 있었음
- **해결** 가짜 메일 발송기에 `awaitSent(count)`를 만들어 메일이 쌓일 때까지 최대 5초 기다리게 하고, 메일을 확인하는 테스트를 모두 이 방식으로 통일
- **배운 점** 비동기로 바꾼 코드는 테스트도 "언제 끝나는지"를 기다려야 한다는 것. 결정 2의 비용을 직접 겪음

### 익명 질문인데 답변자가 좁혀짐 · [#166](https://github.com/Perfourmance/gdghost-server/pull/166)
- **문제** 질문 상세의 '전달 현황'에 누구에게 알림을 보냈는지 보여서, 익명 질문에 달린 익명 답변의 작성자를 추측할 수 있었음
- **해결** 익명 질문에서는 받은 선배 **본인 줄만** 이름과 사유를 보여 주고, 나머지는 `to: null` · `reasons: []`로 가림. 글쓴이에게도 똑같이 가림
- **검증** 통합 테스트에 익명 케이스 2개를 추가하고, 기존 케이스에도 이름이 가려지는지 확인을 더함

### 메일 한도를 한 사람이 다 써 버릴 수 있음 · [#101](https://github.com/Perfourmance/gdghost-server/pull/101)
- **문제** 가입 인증번호는 메일 주소별로 60초 · 하루 5회 제한이 있었지만, 주소만 바꾸면 계속 보낼 수 있었음
- **영향** 한 사람이 서버의 하루 메일 한도를 소진하면 다른 사람의 가입 · 계정 찾기 메일까지 막힘
- **해결** 가입 토큰당 5통, IP당 시간당 20회 제한을 추가. 거절된 요청은 횟수에 넣지 않음
- **검증** 통합 테스트 3개 (토큰당 5통 / 거절은 안 셈 / 토큰을 바꿔도 같은 IP는 20회)

## 결과와 아쉬운 점

- 기획한 기능(1–11단계)을 모두 구현했고, Railway + Cloudflare Workers로 시연 배포한 뒤 내렸습니다.
- **아쉬운 점** 상시 운영 서버와 자동 배포(CD)까지는 하지 못했고, 실제 부원 데이터로 AI 라우팅의 답변률을 검증하지 못했습니다. 다시 운영할 때 할 일은 [저장소 이슈](https://github.com/Perfourmance/gdghost-server/milestones)로 남겨 두었습니다.
