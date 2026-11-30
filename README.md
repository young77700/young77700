## 안녕하세요, 백엔드 개발자 박호영입니다

기획 문서부터 API · DB 설계, 구현, 테스트, 배포까지 **서비스 하나를 끝까지 만드는 것**을 좋아합니다.<br>
"왜 이렇게 만들었는지"를 설명할 수 있는 코드를 쓰려고 합니다.

<a href="mailto:hopremium5123@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/호영-박-3b1424373"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>

<br>

## Projects

### 👻 GDGhost · 동아리 부원 커뮤니티 &nbsp;<sub>2026.10 – 11 · 5인 팀</sub>

선배에게 묻고 답이 쌓이는 GDGoC SMU 커뮤니티. 답이 없는 질문은 **AI가 맞는 선배를 골라 알림**을 보냅니다.

<table>
  <tr>
    <th>질문 · 답변</th>
    <th>선배 찾기</th>
    <th>일정 · 이벤트</th>
    <th>공유</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/03-question.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/04-find-senior.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/05-schedules.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Perfourmance/.github/main/profile/images/06-shares.jpg" width="170"/></td>
  </tr>
  <tr>
    <td><sub>익명 질문 · 답변 트리 · 채택.<br>답이 없으면 AI가 맞는 선배에게 전달</sub></td>
    <td><sub>분류 · 분야 · 질문을 적으면<br>맞는 선배 1–3명 추천</sub></td>
    <td><sub>밤하늘 달력 · 마감 임박 알림<br>사진 인증 이벤트</sub></td>
    <td><sub>다시 찾을 정보를<br>책갈피처럼 저장 · 덧붙이기</sub></td>
  </tr>
</table>

- **역할** 백엔드 전담 (설계 · 구현 · 테스트 · 배포) + 프론트 구현 (API 연동 · 리디자인 적용)
- **규모** 6주 · API 129개 · 통합 테스트 1,021개 · PR 132개
- **핵심** 임베딩 기반 미답변 라우팅 · 쿠키 + 서버 토큰 인증 · 커밋 뒤 이벤트로 알림 분리 · 멱등 키
- **기술** Java 21 · Spring Boot 4.1 · MySQL · Flyway · Testcontainers · React · TypeScript · Cloudflare

**[프로젝트 자세히 보기 →](projects/gdghost.md)** &nbsp;·&nbsp; [Server](https://github.com/Perfourmance/gdghost-server) · [Web](https://github.com/Perfourmance/gdghost-web) · [Organization](https://github.com/Perfourmance)

### 🌱 MOZI · 노년층을 위한 AI 대화형 복지 추천 서비스 &nbsp;<sub>5인 팀</sub>

복잡한 복지 정보를 대화로 쉽게 찾도록 돕는 RAG 기반 서비스.

- **역할** 백엔드 · 클라우드 인프라 · PM
- **핵심** VPC Public/Private 서브넷 분리 · 다중 AZ 구성 · Amplify(프론트) · EC2(백엔드) · RDS(DB) 배포
- **기술** Java · Spring Boot · Spring Security · JPA · MySQL · AWS (VPC, EC2, RDS, ALB, Amplify)

[GitHub](https://github.com/zareebadasoko/MOZI)

<br>

## Tech

| | |
| --- | --- |
| **Backend** | Java · Spring Boot · Spring Security · JPA · MySQL · Flyway |
| **Test** | JUnit 5 · MockMvc · Testcontainers |
| **Infra** | Docker · GitHub Actions · AWS · Cloudflare (Workers · R2 · Workers AI) · Railway |
| **Frontend** | React · TypeScript · TanStack Query |
