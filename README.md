# 안녕하세요, 개발자 하윤주입니다 👋

> **Java · Spring Boot 기반 백엔드 개발**과 **실제 상용 웹·앱 외주 개발(3건)** 경험을 보유한 개발자입니다.  
> 이전 브랜드 마케팅·자사몰 운영 경력(2년 10개월)으로 다진 비즈니스 이해도와 장애 원인을 끝까지 추적하는 집요함으로 안정적인 서비스를 만듭니다.

- 📫 **Email**: yunju.ha24@gmail.com
- 📍 **Location**: Seoul, South Korea

---

## 🛠️ Tech Stack

| Category | Stack |
|---|---|
| **Backend** | `Java 21` `Spring Boot` `Spring Security` `Spring Data JPA` `WebSocket (STOMP)` `JUnit 5` `PHP (CodeIgniter 3)` |
| **Database** | `MySQL` `MariaDB` `PostgreSQL (Supabase)` `Redis` |
| **Frontend** | `HTML5` `CSS3` `JavaScript` `TypeScript` `React` `React Native (Expo)` `Next.js` |
| **Infra & Ops** | `AWS (EC2, RDS, S3, ECR)` `Docker` `Nginx` `GitHub Actions` `Linux` `Git` |

---

## 🚀 Featured Projects

### 1. [MediNote — AI 복약 관리 플랫폼](https://github.com/gkdbswn1998-oss/medinote_develope) *(2026.05 ~ 2026.06 · 백엔드 전담)*
- **인증·권한**: Spring Security + JWT + Redis(`RefreshToken` TTL) 기반 사용자·약사·관리자 3계층 권한 제어
- **민감 데이터 암호화**: JPA `@Convert` 기반 `AES-256-GCM`(12바이트 랜덤 IV) 양방향 암호화 + 정확 일치 조회용 `SHA-256` `emailHash` `UNIQUE` 인덱스 설계
- **실시간 1:1 상담**: WebSocket(STOMP) `ChannelInterceptor` CONNECT JWT 검증·SUBSCRIBE 참여자 인가 및 DB 우선 저장
- **성능·안정성**: 다중 `Fetch Join` N+1 쿼리 최적화, `@RestControllerAdvice` 전역 예외 통일, `JUnit 5 + Mockito` 단위 테스트 구축
- **배포·트러블슈팅**: Nginx 리버스 프록시(`/api/internal/**` 외부 차단)·Docker·AWS EC2 CI/CD 구축, 배포 환경 `Nginx 413` 업로드 장애 단계별 로그 역추적 해결

### 2. 상용 웹·앱 외주 개발 *(프리랜서 · 2026.05 ~ 2026.12)*
- **반려동물 커뮤니티·커머스 모바일 앱 고도화** *(2026.10 ~ 2026.12 · Supabase PostgreSQL, Docker, TypeScript, React Native, Next.js)*
  - Docker 로컬 Supabase 구성, DB 마이그레이션·앱 타입 동기화, 입양 문의(중복 방지·수락 전 연락처 비공개·7일 자동 만료)·중고거래·선물하기 주문/포인트 기능 구현
- **글로벌 유학 플랫폼 어드민·DB 구축 및 웹 리뉴얼** *(2026.09 ~ 2026.11 · PHP, MariaDB, Docker, HTML/CSS/JS)*
  - 4개 국가별 학교 CRUD·노출 순서 제어 어드민, 최고관리자 전용 미리보기 접근 제어·일괄 공개 전환, PC·모바일 반응형 UI 및 운영 배포·롤백 매뉴얼 구축
- **카페24 브랜드 쇼핑몰 10여 곳 API 자동화** *(2026.05 ~ 2026.08 · PHP CodeIgniter 3, MySQL, Cafe24 Admin API OAuth 2.0, Cron)*
  - 상품명·프로모션 기간 자동 반영 파이프라인 및 10분 전 OAuth 2.0 토큰 사전 갱신 Cron·몰별 토큰 DB 영구 저장 구조 구축
