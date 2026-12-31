![OPTIMA ORDER — 키오스크 주문부터 재고 관리와 발주까지](docs/readme/cover.svg)

<h1 align="center">OPTIMA ORDER · 무인 카페 운영 시스템</h1>

<p align="center">
  키오스크에서 음료 한 잔이 팔릴 때마다 원두부터 컵홀더까지 사용량을 기록합니다.<br>
  점주는 대시보드에서 다음 배송일까지 필요한 재료와 수량을 확인할 수 있습니다.
</p>

<p align="center">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-172033?logo=react">
  <img alt="Expo 54" src="https://img.shields.io/badge/Expo_54-18181B?logo=expo&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React_19-172033?logo=react">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-34783E?logo=nodedotjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
</p>

<p align="center">
  <a href="#서비스-흐름">서비스 흐름</a> ·
  <a href="#핵심-구현">핵심 구현</a> ·
  <a href="#시스템-구조">시스템 구조</a> ·
  <a href="#로컬-실행">로컬 실행</a> ·
  <a href="#기여자">기여자</a>
</p>

## 서비스 흐름

**라떼를 열 잔 더 만들 수 있는데, 왜 벌써 우유를 발주할까요?**

우유가 2,200mL 남은 무인 카페에서 손님이 따뜻한 카페라떼 한 잔을 주문했습니다. 우유 200mL를 쓰고 나니 점주가 정한 **발주 기준인 2,000mL**가 남았습니다. 키오스크에서는 라떼를 계속 판매하고, 점주는 다음 재고 점검 때 우유 발주안을 받습니다. 배송을 기다리는 동안에도 우유가 필요하기 때문입니다.

| 단계 | 손님과 점주가 하는 일 | 매장에서 달라지는 것 |
| :--- | :--- | :--- |
| **01 주문** | 손님이 키오스크에서 메뉴와 옵션을 고르고 휴대폰으로 QR 코드를 스캔합니다. | 결제 준비 단계에서 주문 금액과 메뉴별 원가를 기록합니다. |
| **02 판매** | 손님이 결제를 마치면 키오스크에서 완료 화면을 확인합니다. | 원두 20g, 우유 200mL, 컵·뚜껑·홀더 각 1개를 차감합니다. |
| **03 발주** | 점주가 발주 관리에서 우유의 공급업체와 수량을 확인하고 발주를 확정합니다. | 발주일과 예상 배송일이 기록됩니다. |
| **04 입고** | 점주가 배송받은 우유를 검수하고 폐기할 수량을 입력합니다. | 사용 가능한 수량만 재고에 더하고 입고 이력을 남깁니다. |

[키오스크 메뉴](kiosk-app/app/product/index.tsx) · [장바구니](kiosk-app/app/cart.tsx) · [발주 관리](kiosk-admin/src/pages/PurchaseOrderList.tsx) · [재고 변동 내역](kiosk-admin/src/pages/InventoryLogList.tsx)

## 핵심 구현

### 한 잔을 더 만들 수 있는지 판단하는 기준

여러 메뉴가 같은 재료를 씁니다. 카페라떼와 아메리카노는 원두를 함께 쓰지만, 우유를 다 썼을 때는 카페라떼만 품절되어야 합니다.

서버는 메뉴를 조회할 때 레시피에 등록된 재료별로 몇 잔을 만들 수 있는지 계산합니다. 재고와 한 잔 분량의 단위를 맞춰 나눈 뒤 소수점 아래를 버립니다. 그중 **가장 작은 값**이 판매 가능 수량인 `availableStock`입니다. 원두와 우유가 충분해도 전용 컵이 3개라면 세 잔만 만들 수 있습니다. 이 값이 0이면 키오스크에 `SOLD OUT`을 표시하고 메뉴 선택을 막습니다.

점주가 재고 관리에서 수량을 수정하면 서버가 해당 매장의 키오스크에 Socket.IO로 `inventory_update`를 보냅니다. 키오스크는 메뉴를 다시 조회해 품절 표시를 갱신합니다.

[레시피 설정](kiosk-admin/src/pages/ProductForm.tsx) · [단위 변환](kiosk-backend/src/services/unitConversionService.ts) · [판매 가능 수량 계산](kiosk-backend/src/services/inventoryService.ts) · [재고 변경 알림](kiosk-backend/src/inventory.ts)

### QR 결제와 한 잔의 원가

키오스크는 결제 페이지 주소를 QR 코드로 보여주고 **3초마다 주문 상태를 조회**합니다. 서버는 결제 성공 리다이렉트를 처리할 때 재료별 차감량을 주문 번호와 함께 기록합니다. 키오스크는 `COMPLETED`를 확인하면 장바구니를 비웁니다.

[샘플 데이터](kiosk-backend/prisma/seed.ts)의 **카페라떼 (HOT)** 한 잔은 2,500원입니다. 공급가를 한 팩의 용량이나 개수로 나누고 레시피 사용량을 곱하면 한 잔에 들어간 재료비를 구할 수 있습니다.

| 재료 | 공급가 | 한 잔 사용량 | 원가 |
| :--- | ---: | ---: | ---: |
| 다크 로스트 원두 | 1,000g에 20,000원 | 20g | 400원 |
| 우유 | 1,000mL에 2,500원 | 200mL | 500원 |
| 12oz 컵 | 100개에 5,000원 | 1개 | 50원 |
| 뚜껑 | 100개에 3,000원 | 1개 | 30원 |
| 컵홀더 | 500개에 4,000원 | 1개 | 8원 |
| **합계** | | | **988원** |

판매가에서 재료비를 빼면 **1,512원**이 남습니다. 대시보드의 이익 집계에는 임대료나 인건비가 포함되지 않습니다.

[QR 결제 화면](kiosk-app/app/payment.tsx) · [원가 계산과 결제 처리](kiosk-backend/src/payments.ts) · [매출과 이익 집계](kiosk-backend/src/analytics.ts)

### 발주 시점과 수량을 정하는 두 가지 방법

| 구분 | 기준 재고에 따른 자동 발주 | 대시보드의 발주 추천 |
| :--- | :--- | :--- |
| 확인 시점 | 서버가 6시간마다 자동 발주 대상 품목을 점검합니다. | 점주가 대시보드에서 추천 목록을 조회합니다. |
| 수량 결정 | 현재 재고가 발주 기준 이하이면 미리 설정한 수량을 사용합니다. | 최근 28일의 주문과 레시피로 일별 사용량을 구하고, 부족분을 포장 단위로 올림합니다. |
| 발주안 생성 | 같은 매장과 품목에 확인 대기 중인 발주가 있으면 중복 생성을 건너뜁니다. | 점주가 추천 사유와 공급업체를 확인하고 팩 수를 조정한 뒤 한 번에 여러 품목을 선택할 수 있습니다. |

추천 수량을 계산할 때는 배송이 빠른 공급업체를 우선하고, 배송 기간이 같으면 공급가를 비교합니다. 배송을 기다리는 동안 쓸 양에 안전 재고를 더한 뒤 현재 재고를 뺍니다.

앞의 예시에서 배송일까지 필요한 우유가 안전 재고를 포함해 4,400mL라면, 남아 있는 2,000mL를 빼고 **2,400mL가 부족**합니다. 공급업체가 1,000mL 단위로 납품하므로 대시보드에는 **3팩**이 표시됩니다.

<details>
<summary><strong>요일, 날씨, 사용량 변동을 반영하는 방법</strong></summary>

- **예상 사용량**은 일평균 사용량에 요일별 가중치를 곱해 배송일까지 합산합니다. 날씨 예보가 있으면 기온과 비·눈 여부도 반영합니다. 예를 들어 기온이 28°C 이상이면 `ICE 컵`의 예상 사용량에 1.3을 곱합니다.
- **안전 재고**는 일별 사용량의 표준편차에 배송 일수의 제곱근과 품목 등급별 계수를 곱합니다. 사용 금액의 누적 비중에 따라 A·B·C 등급을 나눕니다.
- **추천 팩 수**는 예상 사용량과 안전 재고의 합이 현재 재고보다 클 때만 계산합니다.

</details>

두 경로에서 만든 발주안은 모두 점주가 확정해야 배송 단계로 넘어갑니다. 서버는 12시간마다 예상 배송일이 지난 건을 확인해 점주에게 도착 여부를 묻습니다.

```mermaid
flowchart LR
    A["기준 재고 도달"] --> C["확인 대기"]
    B["추천 수량 선택"] --> C
    C -->|점주 확정| D["주문 완료"]
    D -->|배송 지연| D
    D -->|검수 후 입고| E["배송 완료"]
```

[정기 점검](kiosk-backend/src/index.ts) · [자동 발주](kiosk-backend/src/services/autoOrderService.ts) · [추천 수량 계산](kiosk-backend/src/services/recommendation.service.ts) · [발주 추천 화면](kiosk-admin/src/components/RecommendationCard.tsx) · [확정과 입고 처리](kiosk-backend/src/purchase-orders.ts)

## 시스템 구조

```mermaid
flowchart TB
    K["손님 · Expo 키오스크"] -->|메뉴 조회 · 주문 상태 확인| API["Express API"]
    A["점주 · React 관리 화면"] -->|상품 · 재고 · 발주 · 매출| API
    API -->|재고 수정 이벤트| S["Socket.IO"]
    S -->|매장별 알림| K
    API --> P["Prisma"]
    C["node-cron · 재고와 배송 점검"] --> P
    P --> DB[("PostgreSQL")]
```

| 영역 | 기술과 역할 |
| :--- | :--- |
| [키오스크](kiosk-app/app) | React Native, Expo 54, Expo Router, AsyncStorage, QR Code |
| [관리자 웹](kiosk-admin/src) | React 19, TypeScript, Vite, Ant Design, Ant Design Charts |
| [서버](kiosk-backend/src/app.ts) | Node.js, Express, TypeScript, Socket.IO, node-cron |
| [데이터](kiosk-backend/prisma/schema.prisma) | PostgreSQL, Prisma ORM |
| 외부 연동 | Firebase Authentication, 토스페이먼츠, Cloudinary, OpenWeather, OpenAI |

<details>
<summary><strong>주문과 발주가 재고로 연결되는 데이터 모델</strong></summary>

손님의 주문은 `Order`, 점주의 발주는 `PurchaseOrder`에 저장합니다. 레시피와 공급업체 정보가 같은 `Inventory`를 참조하므로 한 재료를 기준으로 판매와 입고 이력을 함께 볼 수 있습니다.

```mermaid
erDiagram
    Order ||--|{ OrderItem : contains
    OrderItem }o--|| Product : selects
    Product ||--o{ ProductInventoryUsage : uses
    ProductInventoryUsage }o--|| Inventory : consumes
    Inventory ||--o{ InventoryLog : records
    Inventory ||--o{ SupplierInventory : supplied_as
    Supplier ||--o{ SupplierInventory : offers
    Supplier |o--o{ PurchaseOrder : supplies
    PurchaseOrder ||--|{ PurchaseOrderItem : contains
    PurchaseOrderItem }o--o| Inventory : replenishes
```

</details>

<details>
<summary><strong>점주가 확인할 수 있는 리포트와 추가 기능</strong></summary>

- [대시보드](kiosk-admin/src/pages/Dashboard.tsx)에서 오늘 매출, 총원가와 이익, 판매량 상위·하위 5개 메뉴를 확인합니다.
- [상세 리포트](kiosk-admin/src/pages/Reports.tsx)에서 기간을 정해 주문 수, 평균 주문 금액, 일별 매출과 시간대별 판매 패턴을 비교합니다.
- [월간 분석](kiosk-admin/src/components/SalesAnalysisModal.tsx)은 최근 30일간 가장 많이 팔린 메뉴와 가장 적게 팔린 메뉴를 바탕으로 [OpenAI에 판매 전략을 요청](kiosk-backend/src/services/openaiService.ts)합니다.
- [위생 점검](kiosk-admin/src/components/HygieneCheckCard.tsx)에서 최근 주문에 따른 청소 권고를 확인하고 청소 완료 시각을 기록합니다.

</details>

## 로컬 실행

Node.js 22.12 이상과 npm, 빈 PostgreSQL 개발용 데이터베이스를 준비합니다. 세 앱은 [npm workspaces](package.json)로 관리합니다.

```bash
git clone https://github.com/sunwoo427/kiosk-pro.git
cd kiosk-pro
npm ci --legacy-peer-deps
```

<details>
<summary><strong>1. 서버와 두 클라이언트의 환경 변수 설정</strong></summary>

| 파일 | 설정할 값 |
| :--- | :--- |
| `kiosk-backend/.env` | `DATABASE_URL`, `JWT_SECRET`, `OPENAI_API_KEY`, `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` |
| `kiosk-admin/.env.local` | `VITE_API_URL=http://localhost:3000/api`와 [Firebase 설정](kiosk-admin/src/firebase.ts)의 `VITE_FIREBASE_*` 값 |
| `kiosk-app/.env` | `EXPO_PUBLIC_API_URL=http://10.0.2.2:3000`과 [Expo 설정](kiosk-app/app.config.ts)의 `EXPO_PUBLIC_FIREBASE_*` 값 |

- **서버 시작** 시 [OpenAI](kiosk-backend/src/services/openaiService.ts)와 [Cloudinary](kiosk-backend/src/services/cloudinaryService.ts) 모듈도 설정값을 검사합니다.
- **점주 로그인**에는 Firebase에서 이메일·비밀번호 인증을 켜고 서버에 같은 프로젝트의 `FIREBASE_SERVICE_ACCOUNT_BASE64`를 설정합니다. 로컬에서는 `kiosk-backend/firebase-service-account.json`으로도 읽습니다.
- **QR 결제 테스트**에는 서버의 `TOSS_CLIENT_KEY`와 `TOSS_SECRET_KEY`에 테스트 키를 사용합니다. `BACKEND_URL`은 QR을 읽는 휴대폰에서 접근 가능한 서버 주소로 지정합니다. 관리자 카드 등록에는 `VITE_TOSS_CLIENT_KEY`를 사용합니다.
- **기기 연결** 예시는 Android 에뮬레이터 기준입니다. 실기기에서는 `10.0.2.2` 대신 같은 네트워크에 있는 개발 PC의 IP를 사용합니다.
- **날씨 예보**는 `OPENWEATHER_API_KEY`, **웹 푸시**는 `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_MAILTO`를 서버에 설정합니다.

서버 비밀 키와 서비스 계정 파일은 저장소에 올리지 않습니다.

</details>

<details>
<summary><strong>2. 개발용 DB 초기화와 앱 실행</strong></summary>

`DATABASE_URL`이 빈 로컬 개발 DB를 가리키는지 확인한 뒤 저장소 루트에서 실행합니다.

```bash
npm run generate --workspace=kiosk-backend
npm exec --workspace=kiosk-backend -- prisma db push
```

> [샘플 데이터 생성 스크립트](kiosk-backend/prisma/seed.ts)는 기존 사용자, 주문, 재고 등을 삭제한 후 예제 데이터를 만듭니다. 보관할 데이터가 있는 DB에서는 실행하지 마세요.

터미널 세 개를 열고 각각 저장소 루트에서 한 줄씩 실행합니다.

```bash
npm run dev --workspace=kiosk-backend
npm run dev --workspace=kiosk-admin
npm run start --workspace=kiosk-app
```

관리자 웹에서 회원가입과 이메일 인증을 마치고 로그인합니다. [내 정보](kiosk-admin/src/pages/MyInfo.tsx)에서 **고유 가게 ID**를 확인한 뒤 [키오스크 설정](kiosk-app/app/setup.tsx)에 입력하면 두 화면이 같은 매장을 사용합니다.

</details>

[판매 가능 수량 테스트](kiosk-backend/src/__tests__/inventoryService.test.ts) · [자동 발주 테스트](kiosk-backend/src/__tests__/autoOrderService.test.ts) · [백엔드 테스트 목록](kiosk-backend/src/__tests__)

## 기여자

| [![philip107-jo](https://github.com/philip107-jo.png?size=80)](https://github.com/philip107-jo) | [![sunwoo427](https://github.com/sunwoo427.png?size=80)](https://github.com/sunwoo427) | [![ssh09140](https://github.com/ssh09140.png?size=80)](https://github.com/ssh09140) |
| :---: | :---: | :---: |
| [philip107-jo](https://github.com/philip107-jo) | [황선우 · sunwoo427](https://github.com/sunwoo427) | [ssh09140](https://github.com/ssh09140) |
