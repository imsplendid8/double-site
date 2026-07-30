# 한화손해보험 다이렉트 상품 허브 — Leddy AI 작업 명세

> **Role:** Product/Visual Design workspace  
> **Source of truth:** [`Design.md`](./Design.md)  
> **Scope:** 개인정보 입력 없는 상품 탐색 화면, component set, responsive prototype  
> **Out of scope:** production code, 실제 API 연결, 고객 데이터, 운영 URL·credential

## 1. 작업 목표

`390 × 844` 모바일 화면을 우선 제작하고 `768`, `1440` responsive variant로 확장한다. 상단에는 “보험나이 오르기 전” 메시지를 배치하고, 사용자가 개인정보를 제공하지 않아도 카테고리 탐색 → 상품 비교 → 상세 확인 또는 상담으로 이동하게 한다.

Leddy AI가 생성하는 모든 텍스트·이미지는 **시안**이다. 상품명, 보장 내용, 심의번호, 고객센터 번호는 승인된 content manifest 값만 사용하며 임의 생성하지 않는다.

## 2. Leddy AI 입력 패키지

```yaml
workspace_mode: restricted-design
frames: [mobile-390, tablet-768, desktop-1440]
content_source: approved-content-manifest.json
product_source: public-product-catalog.json
token_source: Design.md
customer_data: prohibited
external_plugins: disabled-by-default
remote_assets: prohibited-unless-approved
```

입력 파일에는 공개 가능한 상품 정보만 넣는다. 실명, 전화번호, 생년월일, 계약·보상 정보, 내부 URL, API key, access token, 사내 화면 캡처를 업로드하지 않는다.

## 3. 생성할 페이지

### Page 01 — Foundations

- Color: Primitive/Semantic/Component variables
- Typography: Display/Heading/Body/Label/Caption
- Spacing, radius, elevation, responsive grid
- 보안상 `draft`, `approved`, `expired` 콘텐츠 상태 color와 label

### Page 02 — Components

- `Navigation/Header`
- `Hero/InsuranceAge`
- `Navigation/CategoryChip`
- `Product/Card`
- `Product/ComparisonTray`
- `Disclosure/Accordion`
- `Support/ConsultationBar`
- `Overlay/BottomSheet`
- `Feedback/Empty`, `Feedback/Error`, `Feedback/ExpiredContent`

각 component description에는 `Purpose`, `Properties`, `Content source`, `Accessibility`, `Security note`, `Owner`, `Last reviewed`를 기록한다.

### Page 03 — Product Hub

1. Global Header
2. Insurance Age Hero
3. Category Navigation
4. Recommended Products
5. All Products
6. Guide/Notice
7. Consultation Bar
8. Footer

### Page 04 — States

- default, hover, pressed, focus, selected, disabled
- loading skeleton, empty result, catalog unavailable
- expired approval content, unverified consultation channel
- 200% zoom, long Korean product name, system font fallback

### Page 05 — Prototype & Handoff

- category filter와 비교 담기 prototype
- 상담·상세 이동 전 destination 안내 overlay
- token/component inventory
- content manifest와 layer mapping
- accessibility annotation
- security/privacy annotation

## 4. Leddy AI 생성 프롬프트

```text
Create a mobile-first Korean insurance product hub for Hanwha General Insurance Direct.
Do not create any form, chat input, free-text input, login, insurance quote calculator,
or personal-data field. Use only the supplied approved content manifest.

The hero must communicate “보험나이 오르기 전” without fear-based countdowns or
unverified savings claims. Prioritize product discovery, category filtering, comparison,
details, and approved consultation routes.

Build components with Auto Layout and explicit properties for default, hover, pressed,
focus, selected, disabled, loading, empty, error, and expired-content states. Use the
primitive → semantic → component token architecture from Design.md. Create mobile 390,
tablet 768, and desktop 1440 frames.

Security constraints:
- No real or synthetic customer profiles.
- No customer data, credentials, internal URLs, analytics pixels, or remote fonts.
- No arbitrary external links; use route IDs from the supplied manifest.
- Mark every product copy block with contentSourceId, version, reviewer, and validThrough.
- If approved content is missing, show a safe placeholder and disable the related CTA.
- Add privacy and security annotations to handoff; never claim regulatory certification.
```

## 5. Component 보안 Annotation

| Component | Annotation |
|---|---|
| Header | `officialChannel=true`; logo와 공식 채널 식별이 축소 화면에서도 유지됨 |
| Hero | `dataClass=public`; 승인되지 않은 보험료·절감액·countdown 없음 |
| CategoryChip | `state=session`; 선택값만 저장, 개인화 추론 금지 |
| ProductCard | `contentSourceId`, `version`, `validThrough`, `routeId` 필수 |
| ComparisonTray | 공개 product ID 최대 3개, browser session 종료 시 삭제 |
| ConsultationBar | 승인된 전화/route ID만 사용, 목적지와 운영시간 사전 안내 |
| Footer | 개인정보처리방침·금융소비자보호·상품공시 link의 승인 상태 표시 |

## 6. Leddy AI가 하지 않을 일

- 고객 persona에 실제 또는 합성 개인정보를 부여하지 않는다.
- 고객 데이터를 입력하면 화면이 달라지는 prototype을 만들지 않는다.
- 승인되지 않은 보험 상품명, 보험료, 보장 범위, 심의번호를 생성하지 않는다.
- 임의의 외부 이미지·font·plugin·tracking service를 연결하지 않는다.
- 로그인, 인증, 결제, 계약 조회, 보험금 청구 화면으로 scope를 확장하지 않는다.
- “보안 인증 완료”, “규정 완전 준수”와 같은 검증되지 않은 badge를 사용하지 않는다.

## 7. Leddy AI 완료 조건

- [ ] 입력 field가 모든 frame과 hidden layer에 존재하지 않는다.
- [ ] 모든 상품 콘텐츠가 manifest source ID에 연결된다.
- [ ] component 상태와 expired/error state가 완성되어 있다.
- [ ] touch target, focus order, contrast annotation이 포함된다.
- [ ] 외부 asset과 plugin 목록이 비어 있거나 승인번호가 기록된다.
- [ ] handoff manifest에 route ID, content version, storage lifetime이 포함된다.
- [ ] preview와 presentation에 고객·내부 데이터가 없다.
- [ ] Design, Brand, Compliance 검토 상태가 기록된다.

## 8. Claude Code로 전달할 Handoff Manifest

```yaml
handoffVersion: 1
approvedFrameIds: []
componentLibraryVersion: ""
tokenVersion: ""
contentManifestVersion: ""
routes:
  - routeId: ""
    destinationClass: "internal-approved"
clientState:
  - name: selectedCategory
    storage: session
  - name: comparedProductIds
    storage: session
    maxItems: 3
thirdParties: []
designReview:
  owner: ""
  approvedAt: ""
complianceReview:
  owner: ""
  approvedAt: ""
```

빈 승인 필드는 승인을 의미하지 않는다. 필수 승인값이 없으면 Claude Code 작업은 mock과 local test까지만 진행한다.
