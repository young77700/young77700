## 안녕하세요, 백엔드 개발자 박호영입니다

기획 문서부터 API · DB 설계, 구현, 테스트, 배포까지 **서비스 하나를 끝까지 만드는 것**을 좋아합니다.<br>
"왜 이렇게 만들었는지"를 설명할 수 있는 코드를 쓰려고 합니다.

<a href="mailto:hopremium5123@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/호영-박-3b1424373"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white"/></a>

<br>

## Projects

### 🗺️ MOIT · 위치 기반 타임캡슐 &nbsp;<sub>2026.11 · SMTHON 해커톤 · 5인 팀</sub>

장소에 추억을 묻으면, 친구가 가까워질수록 **400m → 200m → 100m 단계로 드러나는** 서비스. 그 자리에 가야만 열 수 있습니다.

<table>
  <tr>
    <th>400m · 안개</th>
    <th>100m · 열기</th>
    <th>잠금 질문</th>
    <th>추억 묻기</th>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/MOIT-SMTHON/.github/main/profile/images/01-fog.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/MOIT-SMTHON/.github/main/profile/images/02-openable.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/MOIT-SMTHON/.github/main/profile/images/03-lock.jpg" width="170"/></td>
    <td align="center"><img src="https://raw.githubusercontent.com/MOIT-SMTHON/.github/main/profile/images/04-bury.jpg" width="170"/></td>
  </tr>
  <tr>
    <td><sub>근처 어딘가에 있다는 것만.<br>중심이 어긋난 안개 원</sub></td>
    <td><sub>100m 안에 들어오면<br>캡슐이 빛나고 [열기]</sub></td>
    <td><sub>친구만 아는 답.<br>5번 틀리면 30분 대기</sub></td>
    <td><sub>사진 · 영상 · 음성 · 글<br>공개 범위와 잠금 설정</sub></td>
  </tr>
</table>

- **역할** 백엔드 전담 · 웹 프론트 기능 구현 · 안드로이드 앱 전담 (디자인은 팀원)
- **규모** 2일 · API 34개 · 테이블 11개 · 웹 화면 13개 · 지오펜스 알림 앱
- **핵심** 서버 기준 거리 단계 판정 · 위치 역추적을 막는 고정 안개 중심 · 인덱스를 타는 반경 검색 · 서명 URL 업로드 검증 · OS 지오펜스 알림
- **기술** Java 21 · Spring Boot 4.2 · PostgreSQL · Flyway · Cloudflare R2 · React · TypeScript · Expo

**[프로젝트 자세히 보기 →](projects/moit.md)** &nbsp;·&nbsp; [Server](https://github.com/MOIT-SMTHON/server) · [Web](https://github.com/MOIT-SMTHON/web) · [App](https://github.com/MOIT-SMTHON/app) · [Organization](https://github.com/MOIT-SMTHON)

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

### 🌱 MOZI · 노년층을 위한 AI 대화형 복지 추천 서비스 &nbsp;<sub>2026.03 – 06 · 졸업 프로젝트 · 5인 팀</sub>

나이 · 지역 · 상황만 말하면 맞는 복지를 찾아 주는 서비스. 여러 기관에 흩어진 복지 정보를 **검색이 아니라 대화로** 찾게 했습니다.

<table>
  <tr>
    <th>서비스 화면</th>
    <th>AWS 아키텍처</th>
  </tr>
  <tr>
    <td align="center"><img src="projects/images/mozi/01-home.png" width="360"/></td>
    <td align="center"><img src="projects/images/mozi/02-architecture.png" width="360"/></td>
  </tr>
  <tr>
    <td><sub>챗봇 상담 · 복지 분류 · 복지 찾기 · 북마크 · 내 정보</sub></td>
    <td><sub>Amplify → ALB(HTTPS) → EC2 → 프라이빗 서브넷 RDS<br>RAG 챗봇 서버는 팀원 담당</sub></td>
  </tr>
</table>

- **역할** 백엔드 전담 · AWS 인프라 전담 · PM + 웹 프론트 구현 (RAG 챗봇은 팀원)
- **규모** API 16개 · 테이블 12개 · 테스트 162개 · 복지 데이터 4개 출처 통합
- **핵심** 출처별 스키마를 JPA 상속으로 통합 · 동적 검색 · Refresh Token Rotation · 챗봇 연동 계약과 장애 분류 · RDS 프라이빗 격리 · ALB + ACM HTTPS
- **기술** Java 21 · Spring Boot 3.5 · Spring Security · JPA · MySQL · JUnit 5 · AWS (VPC, EC2, ALB, ACM, RDS, Amplify) · React

**[프로젝트 자세히 보기 →](projects/mozi.md)** &nbsp;·&nbsp; [Server](https://github.com/zareebadasoko-code/moji-backend) · [Web](https://github.com/zareebadasoko-code/moji-frontend) · [팀 저장소](https://github.com/zareebadasoko/MOZI)

<br>

## Tech

| | |
| --- | --- |
| **Backend** | Java · Spring Boot · Spring Security · JPA · MySQL · PostgreSQL · Flyway |
| **Test** | JUnit 5 · MockMvc · Testcontainers |
| **Infra** | Docker · GitHub Actions · AWS · Cloudflare (Workers · R2 · Workers AI) · Railway |
| **Frontend** | React · TypeScript · TanStack Query · React Native (Expo) |
