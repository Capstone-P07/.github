<p align="center">
  <img src="assets/logo.png" width="120" alt="Riido 가이드 챗봇 로고"/>
</p>

<h1 align="center">P07 · Riido 가이드 챗봇</h1>

<p align="center">
  <strong>문서에 근거해서만 답하는 Riido 서비스 안내 RAG 챗봇</strong>
  <br/>
  Riido 이용가이드를 한국어 형태소 단위로 색인하고, 근거 문서 링크와 함께 답변을 실시간으로 보여줍니다.
  <br/>
  <sub>2026-1 산학협력 캡스톤디자인Ⅱ · 삼육대학교 SW중심대학사업단 × ㈜스위그 뤼이도(Riido)</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/>
  <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" alt="Redis"/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white" alt="AWS EC2"/>
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel"/>
</p>

<p align="center">
  <a href="#서비스-소개">서비스 소개</a> ·
  <a href="#화면">화면</a> ·
  <a href="#시스템-아키텍처">시스템 아키텍처</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#team">Team</a> ·
  <a href="#트러블슈팅">트러블슈팅</a> ·
  <a href="#repositories">Repositories</a>
</p>

---

## 서비스 소개

Riido를 쓰다 막히면 사용자는 가이드 문서를 직접 뒤져야 합니다. 이 챗봇은 **등록된 Riido 이용가이드에서 찾은 근거로만** 답하고, 어느 문서를 참고했는지 **링크로 함께** 보여줍니다.
문서에 없는 질문은 지어내지 않고 "문서에서 찾을 수 없다"고 답한 뒤, 관리자가 볼 수 있게 **미해결 질문으로 모읍니다.**

| 기능 | 설명 |
| :--- | :--- |
| **근거 기반 답변** | 검색된 문서 청크만 근거로 답하고, 참고 문서 제목·섹션·원문 링크를 함께 표시 |
| **실시간 스트리밍** | SSE로 답변을 토큰 단위로 바로 보여줌 |
| **한국어 검색** | mecab-ko 형태소 분석 FTS. "팀원을 초대하려면"과 "팀원 초대"가 같은 문서를 찾음 |
| **질문 정규화** | 구어체 질문을 검색용 키워드로 변환 ("멤버를 초대하려면 어떻게 해야 하나요?" → "멤버 초대 방법") |
| **응답 분류** | 답변을 `성공` · `범위 밖` · `문서 없음`으로 분류. 문서 없음은 미해결 질문으로 자동 수집 |
| **대화 기록 · 피드백** | 로그인하면 대화가 저장되고, 답변마다 👍 / 👎 피드백 |
| **어드민 문서 관리** | Markdown 업로드, 웹에서 편집, 재색인, 카테고리·원문 URL 관리 |
| **어드민 통계** | 질문 수, 응답 성공률, 만족도, 일별 추이, 자주 묻는 질문, 미해결 질문 처리 |

## 화면

<table>
  <tr>
    <th align="center">챗봇 홈</th>
    <th align="center">대화 시작</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/chat-home.png" width="230" alt="챗봇 홈 화면"/></td>
    <td align="center"><img src="assets/screenshots/chat-room.png" width="230" alt="대화방 첫 화면과 추천 질문"/></td>
  </tr>
</table>

<table>
  <tr>
    <th align="center">어드민 · 문서 관리</th>
    <th align="center">어드민 · 문서 상세 / Markdown 편집</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/admin-documents.png" width="420" alt="어드민 문서 관리 목록"/></td>
    <td align="center"><img src="assets/screenshots/admin-document-detail.png" width="420" alt="어드민 문서 상세와 Markdown 미리보기"/></td>
  </tr>
</table>

## 시스템 아키텍처

<p align="center">
  <a href="https://github.com/Capstone-P07/.github/blob/main/profile/assets/diagrams/p07-system-stack.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/p07-system-stack-dark.png"/>
      <img src="assets/diagrams/p07-system-stack.png" width="100%" alt="시스템 구성도: Vercel의 챗봇 위젯·어드민 콘솔이 AWS EC2의 NestJS API(Chat·Search·Auth·Docs·Admin·Logs)를 호출하고, NestJS는 Docker의 PostgreSQL(mecab-ko FTS)·Redis와 OpenAI gpt-4o-mini를 사용. GitHub Actions가 EC2에 배포하고 CloudWatch가 모니터링"/>
    </picture>
  </a>
</p>

- **한 앱, 두 배포** — 챗봇 위젯과 어드민 콘솔은 같은 Next.js 코드에서 `NEXT_PUBLIC_DEPLOY_TARGET`으로 나눠 배포합니다. 어드민 배포는 Basic Auth로 한 번 더 막습니다.
- **API 권한** — 챗봇·검색·문서 조회는 공개, 문서 등록·수정·삭제·재색인과 `/admin/*`는 **관리자 JWT**(`ADMIN_EMAILS`에 등록된 계정)만 호출할 수 있습니다.
- **FTS는 DB 책임** — `doc_chunks.fts_vector`는 PostgreSQL 트리거가 채웁니다. 백엔드는 `content`와 `heading`만 씁니다.
- **배포** — 백엔드는 PR마다 GitHub Actions가 빌드를 확인하고, `main`에 머지되면 EC2에 자동 배포(PM2 재시작)합니다.

### 질문 → 답변 흐름

<p align="center">
  <a href="https://github.com/Capstone-P07/.github/blob/main/profile/assets/diagrams/p07-rag-flow.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/p07-rag-flow-dark.png"/>
      <img src="assets/diagrams/p07-rag-flow.png" width="100%" alt="질문 → 답변 10단계: 질문 입력, 질문 정규화, Redis 캐시 확인, 한국어 FTS 검색, 근거 보강, 상대 임계값 필터, 이전 대화, gpt-4o-mini 답변 생성, SSE 전송, 대화 기록과 미해결 질문 수집"/>
    </picture>
  </a>
</p>

- **정규화 → 검색** — gpt-4o-mini가 질문을 검색 키워드로 바꾸고(실패하면 원문 사용), 상위 5개 청크와 그 **부모 heading · 앞뒤 청크**를 함께 가져옵니다.
- **노이즈 제거** — 1위 점수의 30%에 못 미치는 청크는 근거에서 뺍니다.
- **응답 분류** — 모델이 답변 첫 줄에 `[SUCCESS]` · `[OUT_OF_SCOPE]` · `[NO_DOCUMENT]` 태그를 붙이고, 서버가 태그를 지운 뒤 유형을 `chat_logs.response_type`에 저장합니다. 통계는 이 값으로 계산합니다.

### 문서 색인 파이프라인

<p align="center">
  <a href="https://github.com/Capstone-P07/.github/blob/main/profile/assets/diagrams/p07-indexing-flow.png">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/p07-indexing-flow-dark.png"/>
      <img src="assets/diagrams/p07-indexing-flow.png" width="100%" alt="문서 색인 9단계: 가이드 문서, 어드민 업로드, POST /docs, Markdown 파싱, 섹션 분리, 청킹, 트랜잭션 저장, mecab-ko FTS 트리거, GIN 인덱스. 재색인·삭제·수정 경로 포함"/>
    </picture>
  </a>
</p>

- **HTML 우선 파싱** — GitBook 확장 문법(`hint`, `tabs`, `stepper`, `<details>`, raw `<table>`)을 먼저 일반 Markdown으로 바꾼 뒤, HTML로 변환해 섹션 단위로 나눕니다.
- **청킹** — 섹션 경계를 지키며 800자 단위, 80자 겹침으로 자릅니다.
- **한 트랜잭션** — 업로드 → 파싱 → 청킹 → INSERT가 한 번에 처리되고, INSERT 순간 DB 트리거가 mecab-ko로 `fts_vector`를 채웁니다.

<sub>다이어그램은 <a href="https://github.com/caru-ini/stack-diagram">stack-diagram</a>으로 그렸습니다. HTML 원본은 <a href="assets/diagrams">assets/diagrams</a>에 있습니다.</sub>

## Tech Stack

| 영역 | 기술 | 적용 |
| :--- | :--- | :--- |
| **Frontend** | <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/> <img src="https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white" alt="Axios"/> <img src="https://img.shields.io/badge/Recharts-22B5BF?style=flat-square" alt="Recharts"/> | 챗봇 위젯 · 어드민 콘솔, 배포 대상별 분리, 통계 차트 |
| **Backend** | <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS"/> <img src="https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white" alt="TypeORM"/> <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/> <img src="https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black" alt="Swagger"/> | REST API, SSE 스트리밍, 인증 · 관리자 권한, API 문서(`/api-docs`) |
| **AI · LLM** | <img src="https://img.shields.io/badge/OpenAI_gpt--4o--mini-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI gpt-4o-mini"/> | 질문 정규화, 근거 기반 답변 생성, 응답 유형 분류 |
| **검색** | <img src="https://img.shields.io/badge/PostgreSQL_FTS-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL FTS"/> <img src="https://img.shields.io/badge/mecab--ko-555555?style=flat-square" alt="mecab-ko"/> <img src="https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white" alt="Redis"/> | 한국어 형태소 색인(GIN), `ts_rank` 랭킹, 검색 결과 10분 캐시 |
| **문서 처리** | <img src="https://img.shields.io/badge/marked-555555?style=flat-square&logo=markdown&logoColor=white" alt="marked"/> <img src="https://img.shields.io/badge/cheerio-E88C1F?style=flat-square" alt="cheerio"/> | GitBook Markdown → HTML → 섹션 → 청크 |
| **Infra · Data** | <img src="https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 16"/> <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose"/> <img src="https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white" alt="AWS EC2"/> <img src="https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white" alt="PM2"/> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions"/> | 로컬 DB · 캐시 구성, 스키마(`init.sql`), 백엔드 PR 빌드 확인 · `main` 자동 배포 |
| **Quality** | <img src="https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white" alt="Jest"/> <img src="https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white" alt="ESLint"/> <img src="https://img.shields.io/badge/Prettier-F7B93E?style=flat-square&logo=prettier&logoColor=black" alt="Prettier"/> | 파서 · 청커 · 검색 · 권한 단위 테스트, 린트 |

## Team

네 명이 기능 단위로 나눠 맡고, 각자 맡은 기능을 백엔드 API부터 화면까지 직접 연결했습니다.

| 포지션 | 팀원 | 담당 | 대표 PR | 트러블슈팅 |
| :--- | :--- | :--- | :--- | :--- |
| **채팅 · LLM · 운영 데이터** | 박유미 (팀장) [@eumee417](https://github.com/eumee417) | SSE 채팅 API · 채팅 UI, LLM 연동 · 응답 유형 기록, 대화 기록 · FAQ · 통계 실데이터 연동, dev/main 병합 · 배포 스키마, 한국어 FTS · RAG 품질, 모니터링 · CI/CD | [be#19](https://github.com/Capstone-P07/p07-backend/pull/19) [be#25](https://github.com/Capstone-P07/p07-backend/pull/25) [be#42](https://github.com/Capstone-P07/p07-backend/pull/42) [fe#4](https://github.com/Capstone-P07/p07-frontend/pull/4) | [Backend](#backend-트러블슈팅) · [Frontend](#frontend-트러블슈팅) |
| **문서 색인 · 관리자 콘솔** | 권현석 [@wp230](https://github.com/wp230) | 문서 파싱 · 청킹 · CRUD · 재색인 API, 한국어 FTS 이미지(mecab-ko), 문서 업로드 · Markdown 편집 UI, 미해결 질문 API/UI, Swagger | [be#18](https://github.com/Capstone-P07/p07-backend/pull/18) [be#34](https://github.com/Capstone-P07/p07-backend/pull/34) [be#40](https://github.com/Capstone-P07/p07-backend/pull/40) [fe#3](https://github.com/Capstone-P07/p07-frontend/pull/3) | [Backend](#backend-트러블슈팅) · [Frontend](#frontend-트러블슈팅) · [Infra](#infra-트러블슈팅) |
| **통계 API · 분석 대시보드** | 양윤서 [@yunseoo123](https://github.com/yunseoo123) | 관리자 통계 API, 통계 대시보드 UI, 다크/라이트 테마, 초기 문서 파싱 · 청킹 참여 | [be#23](https://github.com/Capstone-P07/p07-backend/pull/23) [fe#6](https://github.com/Capstone-P07/p07-frontend/pull/6) | — |
| **인증 · 피드백 · 질문 정규화** | 이세빈 [@sebinlee0731](https://github.com/sebinlee0731) | 인증 모듈 · 회원가입 검증, 채팅 기능 연동, 피드백 API/UI, 질문 정규화 | [be#28](https://github.com/Capstone-P07/p07-backend/pull/28) [be#22](https://github.com/Capstone-P07/p07-backend/pull/22) [fe#5](https://github.com/Capstone-P07/p07-frontend/pull/5) | [Backend](#backend-트러블슈팅) |

<sub>be = p07-backend, fe = p07-frontend. 담당은 발표자료의 역할 분배 기준입니다.</sub>

## 트러블슈팅

<p>
  <a href="#backend-트러블슈팅"><img src="https://img.shields.io/badge/Backend-7-E0234E?style=flat-square" alt="Backend 트러블슈팅 7건"/></a>
  <a href="#frontend-트러블슈팅"><img src="https://img.shields.io/badge/Frontend-4-000000?style=flat-square" alt="Frontend 트러블슈팅 4건"/></a>
  <a href="#infra-트러블슈팅"><img src="https://img.shields.io/badge/Infra-3-4169E1?style=flat-square" alt="Infra 트러블슈팅 3건"/></a>
</p>

### Backend 트러블슈팅

| 문제 | 원인 | 해결 | 결과 · 한계 | 근거 |
| :--- | :--- | :--- | :--- | :---: |
| **GitBook 문서 본문 손실** | 정규식 파서가 `<details>`, raw `<table>`, `{% stepper %}`, 카드형 표를 처리하지 못함. `01_소개`는 청크 0개로 업로드 실패 | 가이드 40개 전수 분석 후 **HTML 우선 4단계 파이프라인**(정규화 → marked → cheerio → 청킹)으로 재설계 | 손실되던 표 · 접힌 본문까지 색인. GitBook 새 문법이 나오면 정규화 규칙 추가 필요 | [#18](https://github.com/Capstone-P07/p07-backend/pull/18) |
| **구어체 질문 검색 실패** | FTS는 키워드 매칭이라 "멤버를 초대하려면 어떻게 해야 하나요?" 같은 문장이 잘 맞지 않음 | gpt-4o-mini로 **검색용 키워드 정규화**, 실패 시 원문 사용. 이후 FTS에 맞춘 프롬프트로 교체 | "멤버 초대 방법"으로 검색. 질문마다 LLM 호출이 1회 늘어남 | [#28](https://github.com/Capstone-P07/p07-backend/pull/28) [#39](https://github.com/Capstone-P07/p07-backend/pull/39) |
| **근거 부족한 답변** | 상위 청크가 문단 조각이라 앞뒤 맥락이 빠짐 | 채팅 검색에서만 **부모 heading · 인접 청크 보강**, 캐시 키 분리 | 답변 근거 보강. 공개 `/search` 동작은 그대로 유지 | [#40](https://github.com/Capstone-P07/p07-backend/pull/40) |
| **답변에 `[SUCCESS]` 태그 노출** | 태그 뒤 줄바꿈 개수가 달라 정확한 문자열 비교로는 못 지움 | 정규식(`\[SUCCESS\]\n{0,2}`)으로 제거, 스트리밍 중 재출력 필터 | 사용자 화면에 태그 미노출 | [#36](https://github.com/Capstone-P07/p07-backend/pull/36) |
| **미해결 질문 중복 누적** | 같은 질문이 올 때마다 새 레코드 저장 | **정규화된 질문 기준 upsert**, 기존이면 빈도 +1 | 관리 화면에서 빈도순 정렬 가능. DB unique 제약은 아직 없음 | [#36](https://github.com/Capstone-P07/p07-backend/pull/36) [#30](https://github.com/Capstone-P07/p07-backend/pull/30) |
| **통계 성공률이 실제와 다름** | 성공/실패를 미해결 질문 테이블로 추정 | 답변마다 **`response_type` 저장** 후 그 값으로 집계 | 정확한 성공률. 이전 대화는 값이 없어 통계에서 빠짐 | [#42](https://github.com/Capstone-P07/p07-backend/pull/42) |
| **관리자 API 무방비** | 프론트 화면만 숨기고 API는 누구나 호출 가능. 회원가입도 열려 있음 | `JwtAuthGuard` + **`AdminGuard`**(`ADMIN_EMAILS`, 대소문자까지 정확히 비교) | 비로그인 401, 일반 회원 403. 관리자 변경 시 환경변수 수정 · 재시작 필요 | [#45](https://github.com/Capstone-P07/p07-backend/pull/45) |

### Frontend 트러블슈팅

| 문제 | 원인 | 해결 | 결과 · 한계 | 근거 |
| :--- | :--- | :--- | :--- | :---: |
| **문서 업로드 400** | `Content-Type: multipart/form-data`를 직접 지정해 boundary가 빠짐 → multer가 폼 필드를 못 읽음 | 헤더 지정을 지우고 **axios가 FormData boundary를 자동 설정**하게 함 | 가이드 문서 업로드 정상화 | [#3](https://github.com/Capstone-P07/p07-frontend/pull/3) |
| **알 수 없는 에러 문구** | 화면에 "Request failed with status code 400"만 표시 | 응답 인터셉터에서 **백엔드 에러 메시지를 끌어올림** | "색인 가능한 텍스트를 찾지 못했습니다" 같은 안내 표시 | [#3](https://github.com/Capstone-P07/p07-frontend/pull/3) |
| **대화 기록에서 참고 문서 사라짐** | 참고 문서가 대화 로그에 저장되지 않음 | `chat_logs.references_json` 추가 후 **응답 값으로 렌더링** | 새 대화부터 표시. 이전 대화는 표시 안 됨 | [#12](https://github.com/Capstone-P07/p07-frontend/pull/12) |
| **참고 문서 중복 표시** | 같은 문서의 여러 청크가 각각 링크로 나옴 | **원문 URL 기준 그룹핑** | 문서당 링크 하나 | [#26](https://github.com/Capstone-P07/p07-frontend/pull/26) |

### Infra 트러블슈팅

| 문제 | 원인 | 해결 | 결과 · 한계 | 근거 |
| :--- | :--- | :--- | :--- | :---: |
| **한국어 검색이 안 맞음** | PostgreSQL 기본 FTS는 한국어 형태소 분석을 못 함 | **mecab-ko + textsearch_ko**를 넣은 커스텀 이미지, 트리거로 자동 색인 | "팀원을 초대하려면" = "팀원 초대". 최초 빌드 5–10분, 볼륨 재생성 필요 | [CHANGELOG](https://github.com/Capstone-P07/p07-infra/blob/main/CHANGELOG.md) |
| **GIN 인덱스가 사라짐** | TypeORM `synchronize`가 TSVECTOR · GIN · 트리거를 몰라 인덱스를 지우고 다시 만들려 함 | `doc_chunks`만 **`synchronize: false`**, 스키마는 `init.sql`에서만 변경 | FTS 성능 유지. 이 테이블 변경은 infra PR로만 | [f0056b5](https://github.com/Capstone-P07/p07-backend/commit/f0056b5ad986c4f871caf7521c2c8be584079a77) |
| **mecab-ko 사전 빌드 실패** | 2018년 배포판 사전이 Debian 12의 automake 버전과 맞지 않음 | 빌드 전에 `autoreconf -fi`로 **autotools 재생성** | 이미지 빌드 성공 | [CHANGELOG](https://github.com/Capstone-P07/p07-infra/blob/main/CHANGELOG.md) |

## Repositories

| Repository | 역할 | 주요 문서 |
| :--- | :--- | :--- |
| [**p07-frontend**](https://github.com/Capstone-P07/p07-frontend) | 챗봇 위젯 + 어드민 콘솔 (Next.js) | [README](https://github.com/Capstone-P07/p07-frontend#readme) |
| [**p07-backend**](https://github.com/Capstone-P07/p07-backend) | REST API · RAG 파이프라인 (NestJS) | [README](https://github.com/Capstone-P07/p07-backend#readme) · Swagger `/api-docs` |
| [**p07-infra**](https://github.com/Capstone-P07/p07-infra) | PostgreSQL(mecab-ko) · Redis Docker Compose, 스키마 `init.sql` | [README](https://github.com/Capstone-P07/p07-infra#readme) · [CHANGELOG](https://github.com/Capstone-P07/p07-infra/blob/main/CHANGELOG.md) |
| [**p07-study**](https://github.com/Capstone-P07/p07-study) | 기술 스택 학습 · 공유 | [README](https://github.com/Capstone-P07/p07-study#readme) |

<details>
<summary>표기 기준</summary>

- 화면은 로컬 환경에서 저장소에 포함된 Riido 가이드 문서 7개(`p07-backend/test/fixtures/riido`)를 등록해 캡처했습니다. 챗봇 답변 화면은 실제 OpenAI 호출이 필요해 넣지 않았습니다.
- 수치(청크 800자 · 겹침 80자, 검색 상위 5개, 캐시 10분, 점수 30% 기준, gpt-4o-mini)는 작성 시점 코드 기준입니다.
- 관리자 권한 검사(`ADMIN_EMAILS`)는 [p07-backend#45](https://github.com/Capstone-P07/p07-backend/pull/45) 기준입니다.
- 트러블슈팅의 근거는 각 PR · 커밋 · CHANGELOG입니다.

</details>
