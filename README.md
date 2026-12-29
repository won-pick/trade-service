# WON-pick Trade 서버

중고거래의 판매자 결제 요청부터 구매자 모의 결제, 구매 확정 또는 취소·환불까지 거래 상태를 관리하는 백엔드 서비스입니다. Market, Chat, Payment를 HTTP로 연결하고 서비스마다 별도의 DB를 사용합니다. **실제 PG·카카오페이 API는 사용하지 않으며, Payment의 실습용 가상 잔액을 사용합니다.**

Java 17 소스 호환 · Spring Boot 4.1.1 · Spring MVC · JDBC · MySQL · Gradle · OpenAPI

## 서비스 구조

```mermaid
flowchart LR
    U["판매자 / 구매자"] --> W["Web"]
    W --> T["Trade :8083"]
    W --> M["Market :8082"]
    W --> C["Chat :8080"]
    T -->|"상품 조회 / 예약 / 해제 / 판매 완료"| M
    T -->|"기존 채팅방 및 참여자 검증"| C
    T -->|"주문 / 결제 / 상태 조회 / 취소·환불"| P["Payment :8084"]
    T --> D[("trade_db")]
    M --> MD[("market_db")]
    C --> CD[("chat_db")]
    P --> PD[("payment_db")]
```

| 서비스 | 책임 |
| --- | --- |
| Trade | 거래 상태·역할·행위 API, 중복 요청 처리, 변경 이력 |
| Market | 상품 가격·판매자 정보, 상품 예약/해제/판매 완료 |
| Chat | 기존 채팅방과 상품·구매자·판매자 정보 (거래 알림 전송은 프론트 담당) |
| Payment | 가상 잔액 주문·결제·취소·환불 |

Trade는 다른 서비스 DB를 직접 수정하지 않는다. 상품 제목·가격은 Market 조회 결과를 거래 생성 시 스냅샷으로 저장한다.

## 거래 상태 전이

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: 거래 저장
    REQUESTED --> PAYMENT_REQUESTED: 판매자 / 예약·주문 생성 성공
    PAYMENT_REQUESTED --> PAID: 구매자 / 결제 성공
    PAID --> COMPLETED: 구매자 / 구매 확정
    REQUESTED --> CANCELED: 당사자 / 취소
    PAYMENT_REQUESTED --> CANCELED: 당사자 / 취소
    PAID --> CANCELED: 당사자 / 환불
    COMPLETED --> [*]
    CANCELED --> [*]
```

| 현재 상태 | 구매자에게 제공되는 행동 | 판매자에게 제공되는 행동 |
| --- | --- | --- |
| REQUESTED (준비/재시도 대기) | cancel | request-payment, cancel |
| PAYMENT_REQUESTED (결제 대기) | pay, cancel | cancel |
| PAID (결제 완료) | complete, cancel | cancel |
| COMPLETED (구매 확정) | 없음 | 없음 |
| CANCELED (취소 또는 환불) | 없음 | 없음 |

[TradeStatus.java](src/main/java/com/wonpick/trade/domain/TradeStatus.java)의 상태 판정 메서드를 [TradeService.java](src/main/java/com/wonpick/trade/service/TradeService.java)와 [TradeLinkAssembler.java](src/main/java/com/wonpick/trade/hateoas/TradeLinkAssembler.java)가 함께 사용한다. 프론트는 응답의 `_links`에 포함된 행동만 표시하며, 표시 여부와 별개로 서버가 당사자·역할·현재 상태를 다시 검증한다.

이미 목적 상태에 도달한 동일 행위의 재요청은 성공 응답을 반환할 수 있다(예: PAID에서 pay 재요청). 위 표의 행동 링크와 재요청 허용 여부는 구분한다.

## 거래 처리 흐름

```mermaid
sequenceDiagram
    participant S as 판매자
    participant T as Trade
    participant M as Market
    participant C as Chat
    participant D as Trade DB
    participant P as Payment
    participant B as 구매자
    S->>T: POST /trades + Idempotency-Key
    T->>M: 상품 조회
    T->>C: 기존 방 참여자 검증
    T->>D: REQUESTED + 거래번호 + 이력 + 키 저장
    T->>D: 상품 선점(claimProduct)
    T->>M: 상품 예약(tradeId)
    T->>P: 주문 생성(trade-{id}-order)
    T->>D: PAYMENT_REQUESTED + 주문번호 + 이력
    T-->>S: 201 Created
    B->>T: POST /trades/{id}/pay
    T->>P: 잔액 결제(trade-{id}-pay)
    T->>D: PAID + 이력
    T-->>B: 200 OK
    B->>T: POST /trades/{id}/complete
    T->>M: 예약 상품 SOLD 처리
    T->>D: COMPLETED + 선점 해제 + 이력
    T-->>B: 200 OK
```

취소는 구매 확정 전(REQUESTED, PAYMENT_REQUESTED, PAID)에 가능하다. Trade는 Payment의 실제 상태를 확인하여 미결제 주문은 취소하고 결제 완료 주문은 환불한 뒤 Market 예약을 해제한다. 모든 원격 처리가 성공한 다음 Trade를 CANCELED로 저장한다.

## 중복 요청과 데이터 불일치 대응

| 구분 | 실제 구현 |
| --- | --- |
| 거래 생성 | 선택적 `Idempotency-Key`를 `trade_idempotency_keys`에 저장. 같은 키·같은 요청은 기존 거래를 반환하고, 판매자·상품·구매자·채팅방이 다르면 409 |
| 새 키/키 없음 | 같은 상품·구매자의 열린 거래(REQUESTED, PAYMENT_REQUESTED, PAID)를 찾고 채팅방 일치 여부 검증 |
| Payment 주문 | `trade-{tradeId}-order` 헤더를 사용해 응답 유실 시 같은 주문으로 재시도 |
| Payment 결제 | 요청 본문의 `trade-{tradeId}-pay` 키로 재시도. 이미 PAID이면 Payment 호출 없이 반환 |
| 상품 중복 거래 | `active_product_id` UNIQUE 제약으로 상품 선점 충돌을 방지. REQUESTED에서도 선점 이후에는 값이 유지될 수 있음 |
| 상태 이력 | 조건부 UPDATE가 실제로 1행을 변경할 때만 변경 이력을 같은 로컬 트랜잭션에 기록 |

### 실패 후 재개

- 주문 생성 응답 유실: 거래번호와 REQUESTED 상태를 유지하고 동일 생성 요청 또는 판매자의 request-payment로 재개한다. 새 거래나 새 주문 키를 만들지 않는다.
- 결제 성공 응답 유실: Trade에 PAYMENT_REQUESTED가 남을 수 있다. pay 재시도 시 같은 결제 키를 사용하고, 취소 요청 시에는 Payment의 실제 상태를 조회하여 환불한다.
- 예약 해제 실패: Trade를 CANCELED로 바꾸지 않는다. 재시도 시 이미 취소/환불된 Payment는 다시 처리하지 않고 예약 해제를 시도한다.
- Market 판매 완료 실패: Trade에 PAID가 남아 구매 확정 재시도 가능 상태를 유지한다.

외부 HTTP는 Trade의 DB 트랜잭션 밖에서 실행한다. 현재 구조는 단일 Trade 인스턴스의 synchronized 변경 메서드, DB 제약, 조건부 UPDATE 및 서비스 간 재요청 규격에 의존한다. 분산 DB 전체의 원자적 커밋이나 자동 정합성 복구를 보장하지 않으며, 다중 인스턴스에서는 DB 기반 작업 잠금·복구 정책 등이 추가로 필요하다.

### 핵심 코드

[PaymentClient.java](src/main/java/com/wonpick/trade/client/PaymentClient.java)의 주문 생성 키:

```java
.header("Idempotency-Key", "trade-" + trade.tradeId() + "-order")
```

같은 파일에서 결제 요청 본문에도 거래번호 기반 키를 전달한다.

```java
.body(new PayRequest(trade.buyerId(), "trade-" + trade.tradeId() + "-pay"))
```

[TradeRepository.java](src/main/java/com/wonpick/trade/repository/TradeRepository.java)의 조건부 상태 변경:

```sql
UPDATE trades SET status = 'PAID'
WHERE trade_id = :id AND status = 'PAYMENT_REQUESTED'
```

[TradeService.java](src/main/java/com/wonpick/trade/service/TradeService.java)의 결제 처리 일부:

```java
requireRole(trade, memberId, TradeRole.BUYER);
if (trade.status() == TradeStatus.PAID) return trade;
if (!trade.status().canPay()) throw invalidStatus(trade);
payment.pay(trade);
tx.executeWithoutResult(status -> {
    if (trades.toPaid(id) == 1)
        trades.insertHistory(id, TradeStatus.PAYMENT_REQUESTED, TradeStatus.PAID, memberId);
});
```

## API

모든 요청에 `X-Member-Id` 헤더가 필요하다. 이 헤더는 실습 서비스의 요청자 식별 규격이며, 운영 환경의 인증·인가 체계를 의미하지 않는다.

| 메서드·주소 | 요청자 / 본문 | 결과 |
| --- | --- | --- |
| POST /trades | 판매자, {productId,buyerId,chatRoomId}, Idempotency-Key 권장 | 예약·주문 생성, PAYMENT_REQUESTED. 신규 201, 기존 200 |
| GET /trades | 당사자. role/status/productId/chatRoomId 필터 | {trades,_links} |
| GET /trades/{id} | 당사자 | 거래와 역할별 실행 링크 |
| POST /trades/{id}/request-payment | 판매자 | REQUESTED에서 중단된 결제 요청 재개 |
| POST /trades/{id}/pay | 구매자 | 모의 결제, PAID |
| POST /trades/{id}/complete | 구매자 | 구매 확정, COMPLETED, Market SOLD |
| POST /trades/{id}/cancel | 당사자, 선택 {reason} | 취소·환불, CANCELED, Market 예약 해제 |

### 허용되지 않는 요청

| 요청 예 | 예상 응답 |
| --- | --- |
| 결제 전 구매 확정 / 구매 확정 후 취소 | 409 INVALID_STATUS |
| 판매자의 pay 또는 complete | 403 ROLE_NOT_ALLOWED |
| 제3자의 거래 조회·변경 | 403 NOT_TRADE_PARTICIPANT |
| 같은 생성 키에 다른 거래 요청 | 409 INVALID_STATUS |
| 본인 상품 구매 | 422 SELF_PURCHASE |
| 채팅방 정보 불일치 / 0원 이하 결제 요청 | 400 INVALID_INPUT |
| 다른 거래가 상품을 선점 | 409 PRODUCT_NOT_AVAILABLE |
| Payment 결제·환불 거절 | 422 PAYMENT_REJECTED |
| 연동 서버 연결 실패 | 502 UPSTREAM_UNAVAILABLE |

오류 응답은 [GlobalExceptionHandler.java](src/main/java/com/wonpick/trade/exception/GlobalExceptionHandler.java)에서 ProblemDetail과 `code` 필드로 변환한다.

### HTTP 예시

아래는 가상의 상품·회원·거래번호를 사용한 요청 예시이다. 실제 상품은 판매 중이어야 하고 채팅방이 미리 생성되어 있어야 한다. [실행용 HTTP 파일](http/trade-flow.http)도 참고한다.

```http
POST /trades
X-Member-Id: 100
Idempotency-Key: example-trade-001
Content-Type: application/json

{"productId":7,"buyerId":3,"chatRoomId":7}
```

정상 첫 요청에서는 201, 동일 요청을 다시 전송하면 200과 동일한 tradeId를 반환한다. 예를 들어 반환받은 번호가 42라면:

```http
POST /trades/42/pay
X-Member-Id: 3
```

첫 결제가 성공하면 PAID; PAID에서 같은 요청을 다시 보내면 200이며 외부 결제 호출을 반복하지 않는다.

```http
POST /trades/42/complete
X-Member-Id: 3
```

200 COMPLETED 이후 `POST /trades/42/cancel`은 당사자가 요청해도 409 INVALID_STATUS다. 환불을 확인하려면 별도 거래에서 PAID 상태까지만 진행한 뒤 취소한다.

## 코드 위치와 기여 이력

| 역할 | 근거 |
| --- | --- |
| @cheiwonlee — Trade 초기 구현(상태 전이·멱등 키 저장·거래별 API·저장소), 가상 잔액 결제 연동, 결제 후 취소·환불 | [초기 구현 1578b80](https://github.com/won-pick/trade-service/commit/1578b80e79056ee2418f5399c34414115daecf7d) · [Payment 연동 4a2b259](https://github.com/won-pick/trade-service/commit/4a2b259fafaa23ad817c684d1b8896373f04a096) · [환불 57fef6e](https://github.com/won-pick/trade-service/commit/57fef6e058b5ef9d99bf3d137529090ac33a74ef) |
| 팀원 @magici4n — 분산 API 계약·재시도 보정, Service 단위 테스트 및 커버리지 보고서 | [계약 보정 adf1841](https://github.com/won-pick/trade-service/commit/adf1841d59c36b080b1f7bee012c5423e78b34c1) · [통합 병합 733cd6d](https://github.com/won-pick/trade-service/commit/733cd6d78dc7d007d10b65cf05fc06cf22fedac8) · [Service 테스트 c7d2504](https://github.com/won-pick/trade-service/commit/c7d25040bc5500ec0bf152306c6abb9cdc383758) · [측정 공유본 03f373c](https://github.com/won-pick/trade-service/commit/03f373c58b610d0987970ec417318276c6669f95) |
| 팀원 @quipu1 — Docker 설정 | [Docker 설정 4e90d0a](https://github.com/won-pick/trade-service/commit/4e90d0a8fec1f7bf05eceff48a4897ac4325effc) |

현재 동작은 팀 통합 이후의 결과이며, 최신 구현과 테스트 전체를 한 사람의 기여로 해석하지 않는다. 위 이력은 주요 커밋을 기준으로 한 기여 구분이며 전체 참여자·작업의 목록은 아니다.

## 분산 PC 실행

전체 주소·DB·CORS 설정과 서버 간 요청 형식은 [통합 규격](docs/TEAM-INTEGRATION.md)에 있다.
각 PC에서 담당 서버만 실행한다. Trade 기본 포트는 8083, Market 8082, Chat 8080, Payment 8084이다.

Trade PC의 MARKET_SERVER_URL, CHAT_SERVER_URL, PAYMENT_SERVER_URL에 각 담당 PC의 실제 주소를 설정한다. 프론트의 실제 Origin은 TRADE_CORS_ALLOWED_ORIGINS에 지정한다.
기본 DB는 담당 PC의 localhost:3306/trade_db이며 개발용 계정 기본값은 통합 규격을 참고한다. 공유·운영 환경에서는 별도 계정과 안전한 비밀번호를 설정한다.
MySQL 실행 후 서버를 시작하면 DB와 없는 테이블을 자동 생성한다. 연결 정보를 바꾸려면 TRADE_DB_URL, DB_USERNAME, DB_PASSWORD를 지정한다.

```powershell
.\gradlew.bat bootRun
```

Linux/macOS: `./gradlew bootRun`. Swagger 경로: `/swagger-ui.html`.

stub 프로필은 규격 확인용 가짜 응답이다. 실제 서버 연동 때는 활성화하지 않는다. stub에서도 Trade DB는 필요하다. 가짜 채팅방 번호는 상품 번호와 같고 판매자 100, 구매자 3이다.

## 검증

```powershell
.\gradlew.bat test
.\gradlew.bat serviceTest
```

| 검증 범위 | 코드 및 자료 |
| --- | --- |
| 상태 규칙 | [TradeStatusTest](src/test/java/com/wonpick/trade/domain/TradeStatusTest.java) |
| HTTP·DB 계약 (독립 H2 및 로컬 HTTP 계약 서버) | [TradeContractTest](src/test/java/com/wonpick/trade/TradeContractTest.java) |
| Service 단위 테스트 (팀원 작성, Spring·DB·HTTP 서버 없이 mock 사용) | [TradeServiceTest](src/test/java/com/wonpick/trade/service/TradeServiceTest.java), [테스트 가이드](docs/SERVICE-TEST-GUIDE.md) |

계약 테스트에 포함된 주요 검증:

- 동일 생성 키 → 같은 tradeId, 동일 결제 요청 → Payment 결제 호출 1회, 결제 완료 후 구매 확정 → SOLD, 완료 후 취소 → 409: `sellerRequestBuyerPaysAndCompletesWithMatchingLinks`
- 주문 성공 응답 유실 → 502 후 동일 키 재요청 → 200, 주문 1개·Trade 1행: `failedOrderResponseCanResumeWithoutDuplicateOrders`
- 결제 성공 응답 유실 → 취소 후 REFUNDED, 상품 ON_SALE, 환불이 예약 해제보다 먼저 수행됨: `cancellationAfterLostPayResponseRefundsBeforeReleasingProduct`

팀원의 [2026-10-29 커버리지 공유본](docs/coverage/service/README.md)은 c7d2504 기준 Service 단위 테스트 73개 통과, Service 패키지 라인 94/94 및 분기 60/60을 기록한다. 전체 프로젝트 커버리지가 아니며 자동 갱신되는 최신 수치도 아니다. 실제 팀 PC 연결은 통합 규격의 확인 시나리오에서 별도로 검증해야 한다.

## 참고 자료

- [서버 간 API 계약·실행 규격](docs/TEAM-INTEGRATION.md)
- [DB 스키마](src/main/resources/schema.sql)
- [HTTP 실행 시나리오](http/trade-flow.http)
- [Service 테스트 가이드](docs/SERVICE-TEST-GUIDE.md)
- [OpenAPI 설정](src/main/java/com/wonpick/trade/config/OpenApiConfig.java)
