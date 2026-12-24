# TabiMate — AI와 대화하며 만드는 일본 여행 일정

> 여행 조건과 취향을 대화로 알려 주면, 서버가 실제로 다닐 수 있는 일정을 계산하고 AI가 설명을 붙여 주는 일본 여행 일정 서비스의 백엔드입니다.

**포트폴리오 PDF:** [TabiMate 포트폴리오 보기](https://drive.google.com/file/d/1ICQvd5RABT2MeNAZZIbuUAfALq5QmhuA/view?usp=sharing) (백엔드·프론트 전체, 16장)

<!-- 시연 화면: docs/images/ 에 캡처를 넣고 여기에 2~3장 -->

- 기간: 2026.9.15 ～ 12.5 (학기 프로젝트), 이후 개인적으로 계속 개선 중
- 범위: 일본 19개 도시 (도쿄·오사카·교토·고베·나라·요코하마·가마쿠라·하코네·가와구치코·나고야·가나자와·다카야마·히로시마·후쿠오카·벳푸·유후인·삿포로·오타루·나하)
- 프론트엔드(React)는 별도 저장소

## 주요 기능

| 기능 | 내용 |
|---|---|
| 취향 대화 | AI가 음식·분위기·이동 제약을 묻고 조건으로 정리 |
| 일정 자동 생성 | 지역 배정 → 관광지 후보 → 방문 순서 → 점심·저녁·카페 → 시각까지 서버가 계산 |
| 채팅으로 고치기 | "3일차 점심 스시로 바꿔줘", "그날은 실내 위주로 다시 짜줘" 같은 말을 명령으로 바꿔 서버가 검증 후 적용 |
| 버전과 되돌리기 | 고칠 때마다 새 버전으로 저장, 언제든 이전 버전으로 |
| 여러 숙소·당일치기 | 숙소 옮기는 날의 이동, 오사카 숙박 중 교토·나라 하루 다녀오기 |
| 공항 이동·교통비 | 공항 ↔ 숙소 경로, 도시별 공식 운임으로 교통비 계산 |
| 예산 요약 | 식비·교통비 합계, 그날 환율로 원화 표시 |
| 부가 기능 | 날씨, 비 오는 날 대안, 장소 상세(Google), 숙소 주변 편의 시설, 여행 포스터 |

## 설계 원칙

![일정이 만들어지는 순서](docs/images/itinerary_flow.png)

- **계산은 서버, AI는 말과 글만.** 장소와 시간은 서버가 정하고, AI는 사용자의 말을 명령으로 바꾸거나 하루 설명을 씁니다. AI가 낸 결과는 서버가 다시 검사합니다.
- **일정이 실제로 가능해야 한다.** 영업시간·정기휴일·이동 시간·예산을 지키지 못하는 곳은 넣지 않고, 못 넣은 이유는 경고로 남깁니다.
- **고친 기록은 지우지 않는다.** 모든 수정은 새 버전이라, 채팅 수정이 잘못돼도 되돌릴 수 있습니다.
- **AI·외부 API 호출은 트랜잭션 밖에서.** 수십 초 걸리는 호출 동안 DB 연결을 붙잡지 않습니다.

## 시스템 구성

![시스템 구성](docs/images/architecture.png)

| 구분 | 사용 기술 |
|---|---|
| 백엔드 | Java 21, Spring Boot 4.1, Spring Security, Spring Data JPA, Hibernate Spatial |
| DB | PostgreSQL 16 + PostGIS (Docker), Flyway 마이그레이션 V1–V20 |
| 인증 | JWT 접근 토큰(1시간) + 갱신 토큰 쿠키(7일, 해시 저장·회전·재사용 감지) |
| AI | OpenAI Responses API (Structured Output) |
| 외부 API | Google Maps Platform, Open-Meteo, 한국수출입은행 환율 |
| 프론트 | React 19, Vite (빌드 결과를 JAR 안에 포함해 함께 배포) |
| 배포 | Cloudflare Tunnel + Access |

## 데이터베이스

![데이터베이스 구조](docs/images/erd.png)

- **회원:** 사용자와 갱신 토큰
- **여행 조건·대화:** 여행 하나에 숙소(여러 곳), 취향 정리, 대화 기록, 포스터가 붙습니다.
- **일정:** `itineraries`(버전) → `itinerary_days`(하루, 지역 하나) → `itinerary_stops`(관광지·식당·카페, 시각과 이동 정보). 수정할 때마다 버전 행이 새로 생깁니다.
- **장소·교통:** 관광지·식당·체인점·편의 시설·대중교통 노선·환율. 위치는 PostGIS geometry로 저장하고 반경 검색을 합니다.
- 구조는 Flyway(`src/main/resources/db/migration`)만 바꾸고, Hibernate는 확인(`ddl-auto: validate`)만 합니다.

## 데이터

| 데이터 | 출처 | 비고 |
|---|---|---|
| 관광지 (약 4,000곳) | OpenStreetMap, 위키데이터 | 사진은 Wikimedia Commons |
| 식당 (약 17,500곳) | 타베로그 기반 데이터셋 | 개인 학습 목적, 저장소에 포함하지 않음 |
| 체인점 (약 3,900곳) | OpenStreetMap 브랜드 정보 | |
| 편의 시설 | OpenStreetMap | 편의점·ATM·코인로커·관광 안내소 등 |
| 좌표 보정 | 국토지리원(GSI) 주소 검색 | |
| 철도·버스 | 국토교통성 국토수치정보, OpenStreetMap | 도시별 공식 운임은 직접 조사 |
| 장소 상세 | Google Places | 약관에 따라 장소 ID 말고는 저장하지 않고 볼 때마다 조회 |

- 데이터 파일(`data/processed`)과 `.env`는 저장소에 포함하지 않습니다.

## 실행 방법 (Windows cmd)

준비물: JDK 21, Docker Desktop

```
copy .env.example .env
```

`.env`에 값을 채웁니다: `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `OPENAI_API_KEY`, `GOOGLE_MAPS_API_KEY`, `KOREAEXIM_API_KEY`

```
docker compose up -d
gradlew bootRun
```

- DB 포트는 이 PC에서만 열립니다(`127.0.0.1:5432`). 첫 실행 때 Flyway가 테이블을 만듭니다.
- 장소 데이터는 데이터 파일이 있을 때 가져오기 프로필로 넣습니다: `gradlew bootRun --args="--spring.profiles.active=import"`

테스트:

```
gradlew test
```

## 패키지 구조

| 패키지 | 하는 일 |
|---|---|
| `user` | 회원가입·로그인·토큰 |
| `trip` | 여행 조건, 권역·도시, 숙소 |
| `chat` | 취향 대화, 채팅 수정 |
| `itinerary` | 일정 계산·저장·수정 (핵심) |
| `attraction` · `restaurant` · `facility` | 장소 데이터와 검색 |
| `ai` | OpenAI 호출 공통 |
| `exchange` · `weather` · `poster` | 환율, 날씨, 포스터 |
| `admin` · `usage` | 관리자 화면, AI·API 사용량 기록 |
| `dataimport` | 데이터 가져오기 (프로필로만 실행) |
| `global` | 보안, 예외 처리, Google API, 공통 유틸 |

자세한 설명은 [docs/패키지_구조.md](docs/패키지_구조.md)에 있습니다.

## 숫자로 본 결과

| 항목 | 결과 |
|---|---|
| REST API | 74개 |
| 테스트 | 약 1,200개 |
| 일정 생성 시간 | 약 10초 |
| 여행 1건 AI·API 비용 | 약 450원 |
| 채팅 수정 해석 정확도 | 179문장 중 173개 (96.6%) |
| 한국인 리뷰 분석 | 정밀도 0.94, 재현율 0.98 |
| 보안 통합 테스트 | 9개 (테스트 전용 DB) |
| 배포 전 점검 | 36개 항목 통과 |
| 프론트 빌드 크기 | 546.9MB → 59.4MB |

일정 품질은 19개 도시의 일정 114개를 자동으로 만들어 동선(식당까지 돌아가는 거리, 순서 낭비, 영업시간)을 검사하는 방식으로 다듬었습니다.

## 알려진 한계와 다음 작업

- 작은 도시(유후인·오타루·가와구치코·다카야마)에서 4일 이상 묵으면 관광지가 모자라는 날이 있음 → 관광지 데이터 보강 중
- 관광지 근처에 식당이 적은 지역은 점심을 먹으러 멀리 가는 경우가 있음
- 일부 관광지에 저장된 Google 평점 정리
- Docker Compose로 앱과 DB 함께 띄우기, 모니터링

## 개발 기록

개발 과정은 블로그에 정리했습니다: [TabiMate 개발기](https://jhuhub.tistory.com/category/%EA%B0%9C%EB%B0%9C%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/TabiMate%20%EA%B0%9C%EB%B0%9C%EA%B8%B0)
