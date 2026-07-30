# 한화손해보험 다이렉트 상품 허브 디자인 명세

> **문서 목적**  
> 제공된 AIA 모바일 보험료 확인 화면을 Product Designer 관점에서 분석하고, 이를 바탕으로 **정보 입력이나 보험료 계산 없이** 한화손해보험 다이렉트 상품을 탐색할 수 있는 모바일 우선 상품 허브를 정의한다.
>
> **핵심 콘셉트**  
> **“보험나이 오르기 전, 지금 필요한 보장을 한눈에.”**  
> 고객의 시간 민감성을 환기하되 불안을 과도하게 자극하지 않고, 상품 탐색 → 비교 → 상세 확인 또는 상담으로 자연스럽게 연결한다.
>
> **설계 기준**
> - Primary frame: `Mobile / 390 × 844`
> - Responsive frames: `Tablet / 768`, `Desktop / 1440`
> - Base grid: `4px`
> - 접근성 목표: WCAG 2.2 AA
> - 문서 표기: `Component / Variant / Property` 순서로 Figma 컴포넌트 이름을 작성
> - 금융 보안 기준: 개인정보 무수집, third-party default deny, 보안 검토 전 운영 배포 금지
> - 실행 문서: [`Design-LeddyAI.md`](./Design-LeddyAI.md), [`Design-ClaudeCode.md`](./Design-ClaudeCode.md)

## 참고한 공개 디자인 시스템

단순히 레퍼런스 화면의 외형을 재구성하지 않고, 아래 공개 GitHub 저장소의 **구조와 운영 원칙**을 벤치마킹했다. 색상, 로고, 컴포넌트 외형을 복제하지 않으며 각 저장소의 최신 라이선스와 사용 조건은 실제 구현 시 다시 확인한다.

| 공개 저장소 | 참고할 내용 | 이 문서에 반영한 항목 | 그대로 사용하지 않는 것 |
|---|---|---|---|
| [USWDS](https://github.com/uswds/uswds) | 접근성 중심 컴포넌트, design token 계층, 명확한 상태 정의 | semantic token, 최소 터치 영역, 상태·접근성 checklist | 미국 정부 visual identity와 컴포넌트 외형 |
| [GOV.UK Frontend](https://github.com/alphagov/govuk-frontend) | progressive enhancement, 단순한 콘텐츠 위계, 명시적인 링크·focus 처리 | 입력 없는 핵심 탐색, heading 순서, keyboard/focus 원칙 | GOV.UK typography와 강한 black/yellow branding |
| [Carbon Design System](https://github.com/carbon-design-system/carbon) | 체계적인 component anatomy/variant, grid, layer와 token 운영 | Figma component property, grid, surface/elevation 체계 | 기업용 dashboard 밀도와 IBM visual identity |
| [Material Web](https://github.com/material-components/material-web) | component state 모델과 theme token 연결 | default/hover/pressed/focus/disabled 상태, role 기반 color | Material 고유 shape와 interaction을 그대로 복제 |
| [Design Tokens Community Group](https://github.com/design-tokens/community-group) | 도구 간 교환 가능한 token 명명과 alias 개념 | primitive → semantic → component 3단계 token | 특정 도구에 종속된 비표준 필드 |

### 벤치마크 적용 원칙

1. **외형보다 원칙을 가져온다.** 타사의 브랜드 컬러와 시각 스타일이 아니라 접근성, 상태, 구조, 운영 방식을 반영한다.
2. **출처와 적용 지점을 연결한다.** 아래 각 명세에는 `Reference`를 기록해 왜 해당 규칙을 선택했는지 추적 가능하게 한다.
3. **보험 도메인에 맞게 검증한다.** 공공·B2B 디자인 시스템의 패턴을 금융소비자보호, 상품 고지, 모바일 탐색 맥락에 맞춰 조정한다.
4. **Figma와 코드가 같은 언어를 쓴다.** token과 component property 명칭을 가능한 한 1:1로 전달한다.

## 금융사 보안·개인정보 설계 기준

이 문서는 법률 자문이나 보안 인증 결과가 아니다. 실제 배포 전 한화손해보험의 정보보호 정책, 전자금융거래 관련 내부 통제, 개인정보보호·준법·법무·보안성 심의를 우선 적용한다. 기준이 충돌하면 더 엄격한 기준을 선택한다.

### Security & Privacy by Design

| 영역 | 필수 설계 기준 | 디자인 산출물의 증거 |
|---|---|---|
| 개인정보 최소화 | 허브에서 이름, 생년월일, 성별, 전화번호, CI/DI, 위치, 보험계약 정보를 수집하지 않음 | 모든 frame에 입력 field가 없고 data inventory가 `None` |
| 목적 제한 | 상품 탐색·비교 외 사용자 profiling 및 자동 개인화 금지 | 추천 문구에 집단 통계 기준 표시, 개인 맞춤 표현 금지 |
| 저장 제한 | 최근 본 상품과 비교 목록은 기본 session memory; 영속 저장은 별도 동의·심의 전 금지 | state table에 storage와 TTL 표시 |
| 외부 전송 제한 | analytics, 광고 pixel, chat widget, font CDN을 기본 차단 | third-party inventory가 비어 있거나 승인번호 포함 |
| 안전한 전환 | 상담·가입은 승인된 한화 도메인으로만 이동하고 목적지를 사전 안내 | 외부/전화 연결 confirmation과 allowlist |
| 콘텐츠 무결성 | 상품명, 보장 설명, 기준일, 심의필을 CMS 승인본으로만 표시 | content source ID, version, reviewer, valid-through |
| 오류 시 안전 | API·filter 실패 시 개인정보 재입력을 유도하지 않고 전체 상품 목록 제공 | offline/error/empty state frame |
| 로그 최소화 | 화면 설계 단계부터 URL, event name, error text에 개인정보가 들어가지 않음 | analytics event dictionary와 prohibited fields |

### 허용 데이터와 금지 데이터

```yaml
allowed_client_state:
  selectedCategory: {type: enum, storage: session, ttl: browser-session}
  comparedProductIds: {type: string[], maxItems: 3, storage: session, ttl: browser-session}
  accordionState: {type: boolean, storage: memory, ttl: page-view}
prohibited:
  - name
  - birthDate
  - gender
  - phoneNumber
  - residentRegistrationNumber
  - ci_or_di
  - contract_or_claim_data
  - freeText
  - preciseLocation
  - advertisingIdentifier
```

상품 ID는 공개 catalog identifier만 허용하며 계약번호나 고객번호를 재사용하지 않는다. query string, fragment, localStorage, analytics payload에 금지 데이터를 넣지 않는다.

### 위협 기반 UX 요구사항

| 위협 | 예방·완화 UX | 실패 상태 |
|---|---|---|
| 피싱/유사 도메인 | 헤더와 상담 sheet에 공식 채널 식별 정보 제공, 승인 도메인 allowlist | 검증되지 않은 URL navigation 차단 |
| 클릭재킹 | frame embedding을 허용하지 않는 것을 전제로 overlay를 설계 | embedding 탐지 시 안전 안내 |
| 오픈 리다이렉트 | CTA 목적지를 CMS 자유 입력값이 아닌 route ID로 관리 | 알 수 없는 route는 이동하지 않음 |
| XSS성 콘텐츠 | CMS는 plain text와 승인된 structured field만 사용 | invalid markup은 렌더링하지 않고 report |
| 민감정보 입력 유도 | 허브에 input/chat/free-text component를 두지 않음 | 사용자가 URL 등에 정보를 입력해도 수집하지 않음 |
| 상품정보 변조·만료 | 기준일·심의번호·version을 표시하고 만료 콘텐츠 자동 비노출 | 최신 승인본이 없으면 상품 CTA 비활성화 |
| 상담번호 바꿔치기 | 전화번호를 승인된 config와 checksum 대상에 포함 | 불일치 시 전화 CTA 숨김 |

### 구현 보안 인수조건

- HTTPS only, HSTS 적용 여부를 운영 인프라에서 검증한다.
- CSP는 `default-src 'self'`, `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`을 기준으로 시작하고 예외는 보안 승인을 받는다.
- `Referrer-Policy`, `Permissions-Policy`, `X-Content-Type-Options` 등 보안 header를 배포 환경에서 자동 검사한다.
- client bundle에 API secret, private key, 내부 endpoint, 관리자 token을 포함하지 않는다.
- dependency lockfile, SBOM, 취약점·secret scan, code review와 protected branch를 사용한다.
- 상품 JSON/CMS 응답은 schema validation 후 렌더링하고 HTML 문자열 삽입을 금지한다.
- 운영 telemetry는 익명·집계 event만 허용하며 URL 전체값과 DOM text를 수집하지 않는다.
- 보안 header와 CSP 세부값은 인증·상담 등 실제 연동 구조를 확인한 후 보안팀이 확정한다.

### 보안 Reference

- [금융보안원](https://www.fsec.or.kr/) — 금융권 보안 자료 확인 창구
- [국가법령정보센터 전자금융감독규정](https://www.law.go.kr/행정규칙/전자금융감독규정) — 적용 규정 원문 확인
- [개인정보보호위원회](https://www.pipc.go.kr/) — 개인정보 보호 정책과 안내
- [KISA 보호나라](https://www.boho.or.kr/) — 보안 취약점 및 보호 안내
- [OWASP ASVS](https://github.com/OWASP/ASVS) — 웹 애플리케이션 보안 검증 항목
- [OWASP Cheat Sheet Series](https://github.com/OWASP/CheatSheetSeries) — CSP, XSS, logging 등 구현 참고

Reference는 설계 baseline이며, “준수” 또는 “인증 완료”를 의미하지 않는다. 적용 법령의 최신 원문과 사내 규정은 담당 조직이 별도로 확인한다.

## Leddy AI와 Claude Code 작업 분리

| 구분 | Leddy AI 담당 | Claude Code 담당 |
|---|---|---|
| 책임 | 화면 구성, visual hierarchy, component variants, prototype | 구현 구조, token binding, 접근성 semantics, security controls, test |
| 입력 | 승인된 카피, 공개 상품 catalog, 본 문서의 token | Leddy handoff package와 승인된 schema/API contract |
| 금지 | 실제 고객 데이터, 운영 credential, 추적 script, 임의 상품 문구 생성 | 디자인 승인 없는 UI 변경, secret hard-code, unsafe HTML, 미승인 dependency |
| 출력 | frame, component set, prototype, redaction-safe preview, handoff manifest | source code, tests, SBOM, scan report, security header evidence |
| 승인 gate | Design + Brand + Compliance review | Code review + Accessibility QA + Security review + Compliance sign-off |

- Leddy AI 전용 지시와 산출물 형식은 [`Design-LeddyAI.md`](./Design-LeddyAI.md)를 사용한다.
- Claude Code 전용 구현·검증 지시는 [`Design-ClaudeCode.md`](./Design-ClaudeCode.md)를 사용한다.
- 두 문서가 충돌하면 본 문서의 개인정보 무수집과 보안 기준을 우선하고, 결정 기록을 남긴다.

---

## 1. UX 분석

### 1.1 레퍼런스 화면의 사용자 흐름

레퍼런스는 한 화면에서 다음 순서를 사용한다.

1. 브랜드 헤더와 전문가 상담 진입
2. 대형 캠페인 배너
3. 상품군 바로가기 탭
4. 개인정보 입력 및 보험료 확인 CTA
5. 상품별 예상 보험료 카드
6. 상품 고지사항 아코디언
7. 전화 상담 CTA와 약관/회사 정보

보험료 확인이라는 단일 전환 목표가 명확하고, 배너 → 입력 → 결과의 방향성도 이해하기 쉽다. 반면 상품을 먼저 탐색하려는 고객에게는 개인정보 입력이 너무 이른 단계에서 요구된다. 예상 보험료 카드가 입력 폼 아래에 있어 실제 상품의 차이와 가치를 비교하기도 어렵다.

### 1.2 잘된 점

- **목표의 명확성:** 메인 배너, 섹션 제목, CTA가 모두 보험료 확인이라는 동일한 행동을 지지한다.
- **큰 터치 영역:** 상품 탭과 상품 카드는 엄지손가락으로 누르기 쉬운 크기다.
- **상품군 시각 구분:** 아이콘과 배경색으로 암·치아·실속형 건강·종합건강을 빠르게 구분한다.
- **상담 접근성:** 상단과 하단에 상담 접점을 반복 노출해 이탈 직전에도 도움을 받을 수 있다.
- **점진적 정보 공개:** 고지사항을 아코디언으로 처리해 긴 법적 문구가 상품 탐색을 방해하지 않는다.

### 1.3 개선 기회

- **입력 우선 구조:** 상품 이해 전에 이름, 생년월일, 성별, 휴대폰번호를 요구해 초기 이탈 가능성이 높다.
- **정보 위계 충돌:** 캐릭터 중심 배너의 비중이 커 실제 상품 선택 근거가 첫 화면 아래로 밀린다.
- **상품 카드의 낮은 정보 밀도:** 가격 외 보장 핵심, 추천 대상, 차별점이 없어 상품 간 비교가 어렵다.
- **탐색 상태 부족:** 상품 탭의 선택 상태, 전체 상품 보기, 최근 본 상품 등의 탐색 피드백이 약하다.
- **반복 CTA의 의미 중복:** `상담신청`, `보험료 확인`, 상품별 보험료 버튼의 역할이 유사해 다음 행동을 망설일 수 있다.
- **가독성:** 일부 보조 텍스트와 푸터는 작은 크기와 낮은 대비로 접근성이 떨어진다.

### 1.4 제안 UX 원칙

| 원칙 | 적용 방식 | 기대 효과 |
|---|---|---|
| 입력 없는 탐색 | 허브 내 개인정보 입력 폼 제거 | 진입 장벽 감소 |
| 상품 가치 우선 | 모든 카드에 `추천 대상 / 핵심 보장 / 특징` 제공 | 선택 확신 강화 |
| 시간 민감성의 절제 | 보험나이 메시지와 날짜 기반 안내를 정보형으로 표현 | 긴급성은 전달하고 불안 유도는 최소화 |
| 한 화면 한 목적 | 허브의 Primary CTA는 `상품 자세히 보기`로 통일 | 행동 예측 가능성 향상 |
| 비교 가능한 구조 | 동일한 카드 템플릿과 최대 3개 비교 기능 제공 | 인지 부하 감소 |
| 도움의 상시성 | 헤더 상담 버튼 + 하단 sticky 상담 바 | 탐색을 방해하지 않는 지원 |

> **Reference 적용:** GOV.UK Frontend의 단순한 정보 위계와 progressive enhancement 원칙을 따라, JavaScript나 개인화가 없어도 전체 상품 탐색과 상세 이동이 가능해야 한다. USWDS의 접근성 중심 접근을 따라 상담·비교 기능이 없어도 핵심 상품 정보는 숨겨지지 않게 한다.

### 1.5 핵심 사용자와 Job To Be Done

#### Persona A — 빠르게 둘러보는 신규 고객
> “개인정보를 입력하기 전에 어떤 보험이 있고 나에게 왜 필요한지 알고 싶다.”

#### Persona B — 보험나이가 곧 오르는 고객
> “나이가 오르면 무엇이 달라지는지 확인하고, 지금 검토할 상품을 놓치고 싶지 않다.”

#### Persona C — 특정 보장을 찾는 고객
> “암·운전자·치아처럼 원하는 카테고리 안에서 상품 특징을 비교하고 싶다.”

### 1.6 목표 사용자 여정

```text
유입
  → 보험나이 캠페인 메시지 인지
  → 관심 카테고리 선택
  → 추천/전체 상품 카드 탐색
  → 상품 상세 또는 최대 3개 비교
  → 필요 시 상담 연결
```

### 1.7 성공 지표

- Primary: 상품 카드 → 상세 페이지 클릭률
- Secondary: 카테고리 탐색률, 비교 담기율, 상담 클릭률, 상품 영역 도달률
- Guardrail: 첫 화면 이탈률, 잘못된 클릭률, 상담 CTA 즉시 이탈률
- 정성 지표: “입력 없이 상품 차이를 이해할 수 있다”에 대한 사용성 평가

---

## 2. UI 분석

### 2.1 레퍼런스 UI 특징

- **브랜드 컬러 집중:** 진한 핑크/레드가 헤더, 제목, CTA, 아이콘에 반복된다.
- **캠페인 우선 레이아웃:** 라운드 처리된 큰 비주얼 배너가 상단의 대부분을 차지한다.
- **카드 기반 목록:** 파스텔 톤 배경의 세로형 상품 카드로 상품군을 분리한다.
- **소프트 UI:** 큰 radius, 은은한 그림자, 3D 아이콘이 친근한 인상을 만든다.
- **모바일 단일 열:** 콘텐츠를 하나의 수직 흐름으로 배치해 스크롤 행동이 단순하다.

### 2.2 한화손해보험 다이렉트로의 변환 방향

레퍼런스의 친근한 카드 구조와 반복 상담 진입은 유지하되, 캐릭터 및 가격 중심 표현은 **신뢰·명료·비교** 중심으로 바꾼다.

| 레퍼런스 | 한화손해보험 다이렉트 제안 |
|---|---|
| 캐릭터 중심 대형 배너 | 타이포그래피 중심 보험나이 배너 + 절제된 일러스트 |
| 즉시 개인정보 입력 | 카테고리 탐색과 상품 추천 |
| 예상 보험료 중심 카드 | 핵심 보장·추천 대상·태그 중심 카드 |
| 상품별 서로 다른 파스텔 | 화이트 카드 + 카테고리별 아이콘 컬러 |
| 핑크 단색 CTA | Hanwha Orange primary + Navy text hierarchy |
| 단순 상품 탭 | 가로 스크롤 category chip + 선택 상태 |

### 2.3 첫 화면(Above the fold) 구성

`390 × 844` 기준으로 다음 요소가 첫 화면에 들어와야 한다.

1. `Header / Mobile` — `64px`
2. `Hero / InsuranceAge` — 약 `260px`
3. `CategoryNav / Horizontal` — 약 `52px`
4. `SectionHeader / Recommended` 및 첫 상품 카드 상단 일부

사용자는 첫 스크롤 전에 브랜드, 보험나이 메시지, 탐색 방법, 실제 상품의 존재를 모두 인지한다.

### 2.4 Hero 콘텐츠

**Eyebrow**  
`보험나이, 미리 확인하세요`

**Headline**  
`보험나이 오르기 전,`  
`내게 필요한 보장을 찾아보세요`

**Body**  
`보험나이는 일반 나이와 계산 방식이 달라요. 지금 관심 있는 보장부터 가볍게 둘러보세요.`

**Primary CTA**  
`상품 한눈에 보기` → 추천 상품 섹션으로 anchor scroll

**Secondary CTA**  
`보험나이 알아보기` → 설명 bottom sheet 또는 안내 페이지; 개인정보 입력 없이 계산 기준만 안내

**Disclosure**  
`보험나이 및 보험료 적용 기준은 상품과 가입 시점에 따라 달라질 수 있습니다.`

### 2.5 상태 및 인터랙션

- 모든 interactive element의 최소 터치 영역은 `44 × 44px`이다.
- Category chip 선택 시 색상뿐 아니라 check icon과 `aria-selected=true`를 함께 적용한다.
- 상품 카드 전체를 클릭 영역으로 만들되, 내부 `비교 담기`는 독립 control로 제공한다.
- 카드 hover는 desktop에서만 `translateY(-2px)` + shadow 상승을 사용한다.
- focus-visible은 `2px` Orange outline + `2px` offset으로 표시한다.
- sticky bar는 footer 진입 시 화면을 가리지 않도록 해제하거나 footer 위에 고정한다.
- 모션은 `prefers-reduced-motion`에서 제거한다.

---

## 3. 정보구조

### 3.1 페이지 사이트맵

```text
상품 허브
├─ Global Header
│  ├─ 한화손해보험 다이렉트 로고
│  ├─ 전체 상품
│  ├─ 보상/고객지원
│  ├─ 로그인
│  └─ 전체 메뉴
├─ Insurance Age Hero
│  ├─ 보험나이 핵심 메시지
│  ├─ 상품 한눈에 보기
│  └─ 보험나이 안내
├─ Category Navigation
│  ├─ 전체
│  ├─ 자동차
│  ├─ 운전자
│  ├─ 건강
│  ├─ 여행/레저
│  ├─ 생활
│  └─ 펫
├─ Recommended Products
│  ├─ 추천 근거
│  └─ Product Card × N
├─ All Products
│  ├─ 카테고리 필터
│  ├─ 정렬
│  └─ Product Card Grid
├─ Guide Banner
│  ├─ 보험 가입 전 체크리스트
│  └─ 자주 묻는 질문
├─ Notice Accordion
├─ Consultation Sticky Bar
└─ Footer
   ├─ 소비자보호/공시
   ├─ 이용약관/개인정보처리방침
   ├─ 회사 정보
   └─ SNS/앱 다운로드
```

### 3.2 콘텐츠 우선순위

| 순위 | 정보 | 이유 |
|---:|---|---|
| 1 | 보험나이 메시지와 전체 상품 진입 | 캠페인 목적과 고객 행동 연결 |
| 2 | 상품 카테고리 | 빠른 self-segmentation 지원 |
| 3 | 추천 상품 | 선택 피로 감소 |
| 4 | 전체 상품 | 능동 탐색 및 비교 지원 |
| 5 | 가입 전 가이드 | 의사결정 보조 |
| 6 | 고지·약관·회사 정보 | 신뢰와 규제 요건 충족 |

### 3.3 상품 카드 콘텐츠 스키마

```yaml
productCard:
  category: "운전자"
  badge: "인기"
  title: "한화 다이렉트 운전자보험"
  summary: "운전 중 사고부터 일상 속 위험까지"
  benefits:
    - "핵심 보장 1"
    - "핵심 보장 2"
  audience: "매일 운전하는 분께 추천"
  tags: ["다이렉트", "인터넷가입"]
  primaryAction: "자세히 보기"
  compareAction: "비교 담기"
  legalNote: "보장 내용은 상품 상세에서 확인"
```

가격을 허브 카드의 필수 필드로 사용하지 않는다. 실제 보험료는 조건에 따라 달라지므로, 가격을 노출해야 할 경우 `예시 조건`과 `산출 기준일`을 동일 화면에 함께 표시한다.

### 3.4 반응형 정보 구조

- **Mobile `< 768px`:** single column, category horizontal scroll, 카드 1열, sticky 상담 bar
- **Tablet `768–1199px`:** 카드 2열, category wrap, header utility 축약
- **Desktop `≥ 1200px`:** 최대 너비 `1200px`, 카드 3열, global navigation 전체 노출

---

## 4. Component 목록

### 4.1 Foundations

| Figma name | Variants / Properties | 설명 |
|---|---|---|
| `Foundation/Color` | Primitive, Semantic | 원시 색상과 역할 기반 토큰 |
| `Foundation/Typography` | Display, Heading, Body, Label, Caption | 반응형 text style |
| `Foundation/Grid` | Mobile, Tablet, Desktop | frame별 layout grid |
| `Foundation/Effect` | Shadow/01–03, Focus | elevation 및 focus |
| `Foundation/Icon` | 16, 20, 24, 32 | 2px stroke, currentColor |

### 4.2 Navigation

| Figma name | Variants / Properties | 주요 규격 |
|---|---|---|
| `Navigation/Header` | Device=`Mobile/Desktop`, Scroll=`Top/Scrolled` | H `64/72`, sticky |
| `Navigation/GNBItem` | State=`Default/Hover/Active/Focus` | H `44` |
| `Navigation/MenuButton` | State=`Default/Pressed/Focus` | `44 × 44` |
| `Navigation/CategoryChip` | Selected=`True/False`, Icon=`On/Off` | H `40`, radius `999` |
| `Navigation/Breadcrumb` | Device=`Mobile/Desktop` | 상세 진입 시 사용 |

### 4.3 Hero & Banner

| Figma name | Variants / Properties | 주요 규격 |
|---|---|---|
| `Hero/InsuranceAge` | Device=`Mobile/Desktop`, Visual=`Graphic/None` | radius `24`, padding `24/48` |
| `Banner/Guide` | Tone=`Orange/Blue/Neutral`, Icon=`On/Off` | min H `120` |
| `Banner/Notice` | Severity=`Info/Caution` | icon + body + link |

### 4.4 Product

| Figma name | Variants / Properties | 주요 규격 |
|---|---|---|
| `Product/Card` | Layout=`Vertical/Horizontal`, State=`Default/Hover/Focus`, Compare=`Off/On` | padding `24`, radius `20` |
| `Product/CategoryIcon` | Category=`Auto/Driver/Health/Travel/Life/Pet` | `48 × 48` |
| `Product/BenefitItem` | Icon=`Check/Dot` | gap `8` |
| `Product/CompareControl` | Selected=`True/False`, Disabled=`True/False` | min H `44` |
| `Product/ComparisonTray` | State=`Collapsed/Expanded`, Count=`0–3` | desktop bottom fixed |
| `Product/EmptyState` | Filtered=`True/False` | 필터 결과 없음 |

### 4.5 Actions & Form-free controls

| Figma name | Variants / Properties | 주요 규격 |
|---|---|---|
| `Button/Primary` | Size=`L/M/S`, State=`Default/Hover/Pressed/Disabled/Focus`, Icon=`None/Leading/Trailing` | H `52/44/36` |
| `Button/Secondary` | 위와 동일 | Orange outline |
| `Button/Tertiary` | 위와 동일 | text + icon |
| `Button/Icon` | Size=`L/M`, State | `44/40` square |
| `Filter/SortButton` | Expanded=`True/False` | bottom sheet trigger |
| `Feedback/Toast` | Tone=`Success/Info/Error` | 비교 담기 피드백 |

### 4.6 Disclosure & Support

| Figma name | Variants / Properties | 주요 규격 |
|---|---|---|
| `Disclosure/Accordion` | Expanded=`True/False`, State=`Default/Focus` | min H `56` |
| `Support/ConsultationBar` | Device=`Mobile/Desktop` | mobile bottom sticky |
| `Overlay/BottomSheet` | Height=`Hug/Full`, Handle=`On/Off` | 보험나이 안내/필터 |
| `Footer/Global` | Device=`Mobile/Desktop` | 법적 정보와 links |

### 4.7 Auto Layout 규칙

- 모든 component는 Auto Layout을 사용한다.
- container width는 기본 `Fill container`, text height는 `Hug contents`로 설정한다.
- 카드 내부는 vertical Auto Layout, gap `16`; benefit list는 gap `8`을 사용한다.
- 긴 상품명은 최대 2줄까지 허용하고 카드 높이는 내용에 따라 늘어난다.
- 텍스트를 고정 높이 frame에 넣지 않는다.
- icon과 label 조합은 horizontal Auto Layout, center alignment를 사용한다.

### 4.8 Component anatomy와 성숙도

Carbon과 USWDS처럼 컴포넌트를 단순 화면 조각이 아니라 **해부 구조, 상태, 사용 기준, 접근성, 성숙도**가 포함된 제품 자산으로 관리한다.

#### Product Card anatomy

```text
Product/Card
├─ CategoryIcon        # 선택 사항, 장식이면 alt 없음
├─ Badge               # 선택 사항, 인기/신규 등의 검증 가능한 값
├─ Title               # 필수, 상품 공식 명칭
├─ Summary             # 필수, 최대 2줄
├─ BenefitList         # 필수, 2–3개
├─ Audience            # 선택 사항, 추천 대상
├─ LegalNote           # 조건부 필수
└─ ActionGroup
   ├─ PrimaryAction    # 필수, 자세히 보기
   └─ CompareControl   # 선택 사항, 최대 3개
```

| Status | 의미 | Figma library 처리 |
|---|---|---|
| `Draft` | 구조 검토 중이며 제품 화면 사용 금지 | component description에 경고 |
| `Beta` | 제한된 화면에서 사용성·접근성 검증 중 | `Beta` badge와 owner 표시 |
| `Stable` | 디자인·코드·문서가 동기화되고 검증 완료 | 기본 publish 대상 |
| `Deprecated` | 신규 사용 금지, 대체 component 제공 | library에서 취소선 prefix 사용 |

모든 Stable component description에는 `Purpose`, `When to use`, `When not to use`, `Anatomy`, `Properties`, `Accessibility`, `Content rules`, `Owner`, `Last reviewed`를 기록한다.

---

## 5. Color System

### 5.1 Primitive tokens

한화의 인지 자산인 Orange를 주요 행동에 사용하고, 보험 서비스의 신뢰감을 위해 Navy 계열을 본문과 보조 강조색으로 사용한다. 실제 배포 전 브랜드 가이드의 공식 색상값을 재확인한다.

| Token | Hex | 사용 |
|---|---:|---|
| `Orange/50` | `#FFF4EC` | hero/badge pale background |
| `Orange/100` | `#FFE5D2` | selected surface |
| `Orange/300` | `#FFAD73` | illustration accent |
| `Orange/500` | `#F37321` | primary brand/action |
| `Orange/600` | `#D95E0F` | hover; white text 대비 보강 |
| `Orange/700` | `#B84900` | pressed, text link on light |
| `Navy/50` | `#F3F6FA` | cool surface |
| `Navy/500` | `#31506F` | secondary icon |
| `Navy/700` | `#183B56` | heading |
| `Navy/900` | `#0B2239` | strong text/footer |
| `Gray/0` | `#FFFFFF` | card/background |
| `Gray/50` | `#F8F9FA` | page surface |
| `Gray/100` | `#F1F3F5` | subtle surface |
| `Gray/200` | `#E5E8EB` | border/divider |
| `Gray/400` | `#9AA1A9` | disabled only |
| `Gray/600` | `#59616A` | secondary text |
| `Gray/800` | `#252A30` | primary body |
| `Gray/900` | `#15181C` | strongest text |
| `Blue/50` | `#EFF7FF` | information surface |
| `Blue/600` | `#1677D2` | information/link |
| `Green/600` | `#16865B` | success |
| `Red/600` | `#D92D20` | error/caution |

### 5.2 Semantic tokens

```yaml
color:
  bg:
    default: "{Gray/0}"
    subtle: "{Gray/50}"
    brand-subtle: "{Orange/50}"
    inverse: "{Navy/900}"
  surface:
    default: "{Gray/0}"
    selected: "{Orange/50}"
    info: "{Blue/50}"
  text:
    primary: "{Gray/900}"
    secondary: "{Gray/600}"
    brand: "{Orange/700}"
    inverse: "{Gray/0}"
    link: "{Blue/600}"
    disabled: "{Gray/400}"
  action:
    primary-default: "{Orange/600}"
    primary-hover: "{Orange/700}"
    primary-pressed: "{Orange/700}"
    secondary-border: "{Orange/600}"
  border:
    default: "{Gray/200}"
    strong: "{Gray/400}"
    focus: "{Orange/600}"
  status:
    success: "{Green/600}"
    info: "{Blue/600}"
    error: "{Red/600}"
```

### 5.3 Token architecture

Design Tokens Community Group의 alias 개념과 Carbon/USWDS의 계층형 token 운영을 참고해 다음 3단계를 사용한다.

```yaml
primitive:
  orange.600:
    $type: color
    $value: "#D95E0F"
semantic:
  action.primary.default:
    $type: color
    $value: "{primitive.orange.600}"
component:
  button.primary.background.default:
    $type: color
    $value: "{semantic.action.primary.default}"
```

- Primitive는 component에서 직접 참조하지 않는다.
- Semantic은 역할을 표현하고 특정 화면이나 상품명을 포함하지 않는다.
- Component token은 실제 예외가 있을 때만 만들며 semantic alias를 우선한다.
- 이름은 lowercase dot notation으로 저장하고 Figma collection에서는 `/`로 표시한다.
- token 변경 PR에는 영향 component, 대비 검증 결과, migration note를 포함한다.

### 5.4 접근성 규칙

- 작은 텍스트에는 `Orange/500` 위 흰색 조합을 사용하지 않고, Primary button 배경은 `Orange/600` 이상으로 사용한다.
- 본문은 배경과 최소 `4.5:1`, 큰 텍스트와 UI 경계는 최소 `3:1` 대비를 확보한다.
- 상태를 색상만으로 표현하지 않고 icon, label, border를 함께 사용한다.
- disabled 색상은 정보를 전달하는 유일한 수단으로 사용하지 않는다.

---

## 6. Typography

### 6.1 Font family

```css
font-family: "Pretendard Variable", "Noto Sans KR", -apple-system,
  BlinkMacSystemFont, "Segoe UI", sans-serif;
```

숫자 가격이나 전화번호에는 별도 영문 폰트를 혼용하지 않고 동일 family의 tabular number 기능을 사용한다. 웹폰트 로딩 실패 시에도 시스템 sans-serif로 안정적으로 대체한다.

### 6.2 Type scale

| Figma style | Mobile | Desktop | Weight | Letter spacing | 용도 |
|---|---|---|---:|---:|---|
| `Display/01` | `36/46` | `52/64` | 700 | `-0.02em` | Hero headline |
| `Heading/01` | `28/38` | `36/48` | 700 | `-0.02em` | 주요 섹션 제목 |
| `Heading/02` | `24/34` | `28/38` | 700 | `-0.015em` | 상품 영역 제목 |
| `Heading/03` | `20/30` | `22/32` | 700 | `-0.01em` | 카드 제목 |
| `Body/01` | `18/28` | `18/28` | 400 | `-0.005em` | 강조 본문 |
| `Body/02` | `16/26` | `16/26` | 400 | `0` | 기본 본문 |
| `Body/02-Strong` | `16/26` | `16/26` | 600 | `0` | 버튼/강조 본문 |
| `Body/03` | `14/22` | `14/22` | 400 | `0` | 보조 정보 |
| `Label/01` | `14/20` | `14/20` | 600 | `0` | chip/badge |
| `Caption/01` | `12/18` | `12/18` | 400 | `0.01em` | 고지/메타 정보 |

### 6.3 타이포그래피 규칙

- 한국어 본문은 line-height를 font size의 최소 `1.5배`로 유지한다.
- 한 줄 길이는 desktop 본문 기준 `45–75자` 이내로 제한한다.
- headline은 의미 단위로 줄바꿈하며 조사만 다음 줄로 보내지 않는다.
- 법적 고지라도 mobile `12px` 미만을 사용하지 않는다.
- CTA는 동사형으로 작성한다: `자세히 보기`, `비교 담기`, `상담하기`.
- 공포를 조장하는 `지금 아니면 손해` 대신 사실 기반의 `보험나이 적용 기준을 확인하세요`를 사용한다.

---

## 7. Grid

### 7.1 Layout grid

| Breakpoint | Frame | Columns | Margin | Gutter | Max content |
|---|---:|---:|---:|---:|---:|
| Mobile S | `360` | 4 | `20` | `12` | `320` |
| Mobile M | `390` | 4 | `20` | `12` | `350` |
| Tablet | `768` | 8 | `32` | `20` | `704` |
| Desktop | `1440` | 12 | `120` | `24` | `1200` |

### 7.2 배치 규칙

- Header 내부, Hero, 각 section은 동일 content container에 정렬한다.
- Mobile 상품 카드는 4 columns 전체를 차지한다.
- Tablet 상품 카드는 각 4 columns로 2열 배치한다.
- Desktop 상품 카드는 각 4 columns로 3열 배치한다.
- Hero desktop은 copy `7 columns`, visual `5 columns`로 나눈다.
- 섹션 배경은 full bleed로 확장할 수 있으나 내부 콘텐츠는 max-width `1200px`를 지킨다.
- product card grid는 CSS/Figma gap `24px`; mobile은 `16px`를 사용한다.

### 7.3 Figma frame 구조

```text
Page/Product Hub
└─ Frame/ProductHub-Mobile-390 [Vertical Auto Layout, W 390]
   ├─ Navigation/Header-Mobile [Fill]
   ├─ Main [Vertical Auto Layout, Fill]
   │  ├─ Section/Hero [Padding 20]
   │  ├─ Section/Category [Padding 20]
   │  ├─ Section/Recommended [Padding 20]
   │  ├─ Section/AllProducts [Padding 20]
   │  ├─ Section/Guide [Padding 20]
   │  └─ Section/Notice [Padding 20]
   ├─ Footer/Global-Mobile [Fill]
   └─ Support/ConsultationBar-Mobile [Fixed position]
```

---

## 8. Spacing

### 8.1 Base spacing tokens

| Token | Value | 대표 사용처 |
|---|---:|---|
| `space/0` | `0` | reset |
| `space/1` | `4px` | icon 내부 미세 간격 |
| `space/2` | `8px` | label–icon, benefit list |
| `space/3` | `12px` | chip 간격, compact stack |
| `space/4` | `16px` | mobile card gap, card 내부 stack |
| `space/5` | `20px` | mobile page margin |
| `space/6` | `24px` | card padding, desktop grid gap |
| `space/8` | `32px` | component group 간격 |
| `space/10` | `40px` | mobile subsection 간격 |
| `space/12` | `48px` | desktop component group |
| `space/16` | `64px` | mobile section 간격 |
| `space/20` | `80px` | desktop section 간격 |
| `space/24` | `96px` | hero/footer 큰 여백 |

### 8.2 Component spacing

```yaml
header:
  mobile-padding-x: 20
  desktop-padding-x: 24
hero:
  mobile-padding: 24
  desktop-padding: 48
  content-gap: 24
product-card:
  padding: 24
  header-gap: 12
  content-gap: 16
  benefit-gap: 8
  action-gap: 8
section:
  mobile-padding-y: 64
  desktop-padding-y: 80
  title-to-content: 24
footer:
  mobile-padding: "48 20 112"
  desktop-padding: "64 0"
```

### 8.3 Radius & elevation

| Token | Value | 사용 |
|---|---:|---|
| `radius/SM` | `8px` | 작은 badge/control |
| `radius/MD` | `12px` | button, accordion |
| `radius/LG` | `20px` | product card |
| `radius/XL` | `24px` | hero/banner |
| `radius/Pill` | `999px` | category chip |
| `shadow/01` | `0 2px 8px rgba(11,34,57,.08)` | 기본 카드 |
| `shadow/02` | `0 8px 24px rgba(11,34,57,.12)` | hover/overlay |
| `shadow/03` | `0 -4px 16px rgba(11,34,57,.10)` | bottom sticky bar |

간격은 임의값을 추가하지 않고 위 토큰으로만 구성한다. 예외가 필요하면 디자인 리뷰에서 먼저 token 추가 여부를 결정한다.

---

## 9. Design.md

### 9.1 최종 화면 명세

#### A. Global Header

- Mobile: 좌측 logo, 우측 `상담` icon button과 menu button
- Desktop: 좌측 logo, 중앙 GNB, 우측 고객지원/로그인
- top 상태는 투명 또는 white, scroll 후 white background + bottom border
- 로고에는 홈 이동을 설명하는 accessible label 제공

#### B. Insurance Age Hero

- `Orange/50` 배경, `radius/XL`, 장식 그래픽은 우측 또는 하단 배치
- 문구 영역은 장식보다 항상 상위 layer에 두고 충분한 대비 확보
- Primary CTA는 `Button/Primary/L`, Secondary는 `Button/Tertiary/L`
- 보험나이 상승 시점이 개인마다 다를 수 있음을 disclosure로 명확히 안내
- 카운트다운이나 검증되지 않은 절약 금액은 사용하지 않음

#### C. Category Navigation

- 섹션 제목: `어떤 보장을 찾고 계세요?`
- 첫 chip은 `전체`, 이후 자동차·운전자·건강·여행/레저·생활·펫
- Mobile에서 좌우 `20px` 여백을 유지한 horizontal scroll; scrollbar는 숨기되 다음 chip 일부를 노출해 스크롤 affordance 제공
- 선택 시 목록을 즉시 filtering하고 section heading에 결과 수를 반영

#### D. Recommended Products

- 제목: `지금 많이 찾는 다이렉트 보험`
- 설명: `개인정보 입력 없이 상품 특징을 먼저 비교해 보세요.`
- 추천의 근거가 데이터 기반이면 `최근 30일 조회 기준`처럼 기준을 표시
- product card 3개 우선 노출, `전체 상품 보기`로 확장

#### E. All Products

- 제목과 우측 `총 N개` 표기
- mobile filter는 category chip + sort bottom sheet
- desktop filter는 상단 chip group 또는 좌측 filter rail
- 결과는 동일 Product Card를 사용해 비교 가능성을 유지
- `비교 담기`는 최대 3개, 초과 시 toast로 이유와 해결 방법 제공

#### F. Guide & Notice

- 가이드 배너: `보험 가입 전, 이것만은 확인하세요`
- FAQ는 5개 이내 우선 노출 후 전체 보기 제공
- 상품 고지사항은 상품별 반복 나열하지 않고 공통 고지와 상품 상세 link로 정리
- 아코디언 control과 panel을 programmatically 연결

#### G. Consultation Sticky Bar

- 텍스트: `상품 선택이 어렵다면?` + `상담하기`
- 전화 연결 전 전화번호와 운영 시간을 안내
- iOS safe area 포함: `padding-bottom: max(12px, env(safe-area-inset-bottom))`
- 상품 CTA보다 시각적 우선순위를 낮춰 탐색을 방해하지 않음

#### H. Footer

- 개인정보처리방침, 이용약관, 금융소비자보호, 상품공시를 우선 link로 배치
- 회사명, 대표, 주소, 사업자등록번호, 고객센터 운영시간 제공
- mobile에서는 정보 그룹별 accordion 허용
- 본문 최소 `12/18`, 주요 link는 최소 `14/20`

### 9.2 Prototype 연결

```text
Hero.PrimaryCTA
  → ScrollTo(RecommendedProducts, animation=300ms)

CategoryChip.OnClick
  → SetVariable(selectedCategory)
  → Filter(ProductCard.category)

ProductCard.PrimaryAction
  → Navigate(ProductDetail)

ProductCard.CompareAction
  → Toggle(compareSelected)
  → Show(ComparisonTray)

InsuranceAge.SecondaryCTA
  → OpenOverlay(InsuranceAgeBottomSheet)

ConsultationBar.CTA
  → OpenOverlay(ConsultationOptionsBottomSheet)
```

### 9.3 Content rules

- 상품명은 공식 명칭을 사용하고 임의 축약은 card summary에서만 사용한다.
- `보장`, `가입`, `보험료`를 확정적으로 표현하지 않고 약관과 조건에 따른다는 맥락을 제공한다.
- “무료”, “무조건”, “전액”, “최저” 등 입증이 필요한 절대 표현을 피한다.
- 상품 카드 benefit은 2–3개로 제한하고 상세 보장은 상품 상세에서 제공한다.
- 모든 날짜는 `YYYY.MM.DD`로, 전화번호는 `0000-0000` 형태로 일관되게 표기한다.

### 9.4 Accessibility checklist

- [ ] heading level이 `h1 → h2 → h3` 순서를 유지한다.
- [ ] 모든 icon-only button에 accessible name이 있다.
- [ ] tab 순서가 시각적 순서와 같다.
- [ ] keyboard만으로 chip, card CTA, accordion, bottom sheet를 사용할 수 있다.
- [ ] focus indicator가 sticky element 뒤에 가려지지 않는다.
- [ ] 장식 이미지는 빈 alt, 정보 이미지는 동등한 대체 텍스트를 제공한다.
- [ ] 200% 확대에서 콘텐츠 손실이나 가로 스크롤이 없다.
- [ ] status와 선택 상태를 색상만으로 전달하지 않는다.
- [ ] 자동 재생 carousel을 사용하지 않는다. 사용 시 일시정지 control을 제공한다.
- [ ] sticky bar가 마지막 콘텐츠와 footer를 가리지 않는다.

### 9.5 Figma handoff checklist

- [ ] 모든 색상, text, effect를 library style 또는 variable로 연결한다.
- [ ] spacing과 radius는 number variable을 사용한다.
- [ ] breakpoint별 component property와 constraint를 정의한다.
- [ ] component instance를 detach하지 않는다.
- [ ] layer 이름은 `Section/Role/State` 규칙을 따른다.
- [ ] prototype interaction과 focus/pressed/disabled state를 포함한다.
- [ ] 실제 상품명과 법적 문구 확정 전 `Draft` badge를 표시한다.
- [ ] 개발 handoff 전에 contrast, truncation, empty/error state를 검수한다.
- [ ] component description에 참고한 공개 패턴과 자체 변경점을 기록한다.
- [ ] 외부 저장소의 code 또는 asset을 가져왔다면 파일별 license/NOTICE 요구사항을 확인한다.

### 9.6 권장 제작 순서

1. Color, Typography, Spacing, Grid variables 생성
2. Button, Chip, Icon, Accordion primitives 제작
3. Header, Hero, Product Card, Consultation Bar components 제작
4. `390px` mobile 화면 조립 및 prototype 연결
5. `768px`, `1440px` responsive variants 확장
6. 실제 상품 콘텐츠 반영 후 접근성 및 법무 검수
7. 사용자 테스트로 카테고리 발견성, 카드 이해도, CTA 명확성 검증

### 9.7 공개 레퍼런스 적용 매핑

Figma 작업자가 링크만 보고 막연히 참고하지 않도록, 화면과 공개 레퍼런스 원칙을 다음과 같이 연결한다.

| 한화 화면/자산 | 적용할 공개 원칙 | 구체적인 적용 | 검증 방법 |
|---|---|---|---|
| Global Header | GOV.UK의 단순한 navigation 우선순위 | mobile에서 핵심 행동과 전체 메뉴만 유지 | 320px에서 겹침 여부, keyboard 순서 |
| Insurance Age Hero | GOV.UK의 content-first 접근 | 장식보다 headline·설명·고지를 먼저 읽히게 구성 | 이미지 제거 상태에서도 의미 전달 확인 |
| Category Chip | Material의 일관된 state 모델 | default/hover/pressed/focus/selected/disabled 완비 | 색상 제거 후에도 selected 식별 확인 |
| Product Card | Carbon의 anatomy와 variant 문서화 | 필수/선택 slot과 vertical/horizontal variant 정의 | 긴 상품명·고지 문구 stress test |
| Color/Spacing token | DTCG alias + USWDS/Carbon 계층 | primitive/semantic/component 분리 | alias 단일 변경의 영향 범위 확인 |
| Notice Accordion | USWDS의 접근성 중심 component 원칙 | button과 panel 관계, expanded 상태 명시 | screen reader와 keyboard test |
| 전체 페이지 | GOV.UK progressive enhancement | filter script 실패 시에도 전체 상품 목록 제공 | JavaScript 비활성화 상태 확인 |

#### Repository 사용 의사결정

```text
공개 패턴 발견
  → 우리 사용자 문제와 동일한가?
    → No: 사용하지 않음
    → Yes: 접근성·보험 규제 맥락 검토
      → 원칙만 참고: 출처 기록 후 자체 디자인
      → code/asset 재사용: license 및 NOTICE 확인
        → token/component에 source와 변경점 기록
          → 디자인 QA + 접근성 QA + 법무 검수
```

#### 참고 링크

- USWDS repository: <https://github.com/uswds/uswds>
- GOV.UK Frontend repository: <https://github.com/alphagov/govuk-frontend>
- Carbon Design System repository: <https://github.com/carbon-design-system/carbon>
- Material Web repository: <https://github.com/material-components/material-web>
- Design Tokens Community Group repository: <https://github.com/design-tokens/community-group>

이 링크들은 구현 코드의 직접 의존성 목록이 아니라 디자인 의사결정의 출처다. 실제 의존성을 추가할 때에는 별도의 기술 검토와 보안·라이선스 검토를 거친다.

---

### 최종 디자인 방향 한 줄 요약

> **개인정보 입력 없이, 보험나이가 오르기 전 살펴볼 한화손해보험 다이렉트 상품을 신뢰감 있게 탐색하고 비교하는 모바일 우선 상품 허브.**
