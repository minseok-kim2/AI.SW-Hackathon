# 밀퀘스트 (MilQuest) — 백엔드

군 복무 기간을 RPG처럼 기록하는 자기계발 앱 **밀퀘스트**의 Spring Boot API 서버입니다.
2026 국방 AI·SW 실전 해커톤(2026.06.29 ~ 06.30, 2일)에서 팀 딸깍 3인이 만들었고, **장려상**을 받았습니다.

근력·체력·지력·정신력·생존술 5가지 스탯과 레벨을 두고, 실제 군 생활과 연결한 퀘스트 454개를 매일 수행할 임무로 배정합니다.

## 기술 스택

- Java 21, Spring Boot 3.3, Spring Data JPA
- MySQL
- (앱) React Native, TypeScript / (추천) Pinecone

## 주요 설계

- **퀘스트 원본과 배정 기록 분리**
  `Quest`(퀘스트 454종 원본)와 `UserAssignedQuest`(사용자·날짜별 배정)를 다른 테이블로 나눴습니다. 같은 퀘스트라도 사람과 날짜마다 진행 상태(`ASSIGNED` / `COMPLETED`)와 완료 시각이 달라야 하기 때문입니다.
  매일 일일 3 · 주간 3 · 협동 1 · 스페셜 1개가 배정되고, `QuestCategory`(DAILY / WEEKLY / COOP / SPECIAL)로 구분합니다.
- **협동 퀘스트 PIN 인증**
  `BuddyGroup`에 4자리 PIN을 두고, 협동 퀘스트는 동료의 PIN을 입력해야 완료되도록 했습니다. 버튼만 누르면 끝나는 구조로는 같이 했는지 확인할 수 없어서 넣은 최소한의 확인 장치입니다.
- **랭킹**
  부대별·전체 랭킹을 레벨, 경험치 순으로 정렬해 돌려줍니다.

## 주요 API

| Method | Path | 설명 |
| --- | --- | --- |
| GET | `/api/quests?type=` | 오늘 배정된 퀘스트를 카테고리별로 조회 |
| POST | `/api/quests/{id}/auth/pin` | 동료 PIN 확인 후 퀘스트 완료, 경험치·스탯 보상 반환 |
| GET | `/api/rankings?unit=` | 부대별 / 전체 랭킹 |
| GET | `/api/users/me` | 내 스탯·레벨·경험치 조회 |

## 패키지 구조

```
src/main/java/com/example/minsuck
├── domain       User, Quest, UserAssignedQuest, BuddyGroup, Title, Post, Comment ...
├── repository   Spring Data JPA
├── service      Quest / User / Ranking / Community / Admin / Auth
├── controller   REST API
├── DTO
└── config
```

## 실행 방법

MySQL에 DB를 만든 뒤, 접속 정보를 환경변수로 넣고 실행합니다.

```bash
export DB_URL="jdbc:mysql://localhost:3306/milquest_db?serverTimezone=Asia/Seoul&characterEncoding=UTF-8"
export DB_USERNAME=your_user
export DB_PASSWORD=your_password
./gradlew bootRun
```

## 돌아보며

이틀 안에 발표까지 마쳐야 해서, 퀘스트 조회·완료와 랭킹처럼 핵심 동선은 DB까지 실제로 연결하고 나머지 일부 화면은 목데이터로 시연했습니다.
팀원마다 로컬 DB 접속 설정이 달라 서버를 한곳에서 띄우는 데 시간을 많이 썼고, 이 경험 이후로는 접속 정보를 코드에 적지 않고 환경변수로 분리하고 있습니다.
