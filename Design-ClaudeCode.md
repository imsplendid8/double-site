# 한화손해보험 다이렉트 상품 허브 — Claude Code 구현 명세

> **Role:** Frontend implementation and verification  
> **Source of truth:** [`Design.md`](./Design.md)  
> **Design input:** [`Design-LeddyAI.md`](./Design-LeddyAI.md)의 승인된 Handoff Manifest  
> **Scope:** 정적 상품 허브 구현, 접근성, 보안 통제, 테스트와 배포 증거

## 1. 구현 원칙

1. 허브는 개인정보를 입력·수집·저장·전송하지 않는다.
2. JavaScript가 실패해도 승인된 전체 상품 목록과 상세 링크는 사용할 수 있어야 한다.
3. 디자인 manifest의 component, token, content version을 임의 변경하지 않는다.
4. 미승인 연동은 mock adapter로 격리하고 production build에서 차단한다.
5. 보안 통제는 UI 문구가 아니라 code, configuration, test evidence로 증명한다.

## 2. 권장 구조

```text
src/
├─ app/                 # route와 page composition
├─ components/          # presentational components
├─ content/             # schema-validated public catalog adapter
├─ design-tokens/       # generated tokens; manual edit 금지
├─ security/            # route allowlist, URL policy, telemetry policy
├─ styles/              # global/reset only
└─ test/                # a11y/security/content contract fixtures
public/
└─ assets/              # 승인·해시가 확인된 self-hosted assets
```

framework는 기존 저장소 표준을 따른다. 새 framework, state library, analytics SDK를 임의로 추가하지 않는다.

## 3. 데이터 계약

```ts
type PublicProduct = Readonly<{
  id: string;
  category: 'auto' | 'driver' | 'health' | 'travel' | 'life' | 'pet';
  title: string;
  summary: string;
  benefits: readonly [string, string, ...string[]];
  contentSourceId: string;
  version: string;
  reviewedAt: string;
  validThrough: string;
  routeId: ApprovedRouteId;
}>;
```

- runtime schema validation을 통과하지 못한 상품은 렌더링하지 않고 익명 오류 code만 기록한다.
- `routeId`를 allowlist의 상대 경로로 변환하며 CMS에서 완성 URL을 받지 않는다.
- HTML 문자열, executable markup, inline event handler를 content field로 허용하지 않는다.
- 만료된 `validThrough` 상품은 CTA를 비활성화하고 승인 콘텐츠 부재 상태를 표시한다.

## 4. Client state와 storage

| State | Storage | Lifetime | 금지 사항 |
|---|---|---|---|
| selected category | memory/session | browser session | URL에 고객 segment 기록 금지 |
| compared product IDs | session | browser session | 공개 product ID 외 값 금지 |
| accordion state | memory | page view | telemetry 전송 불필요 |

`localStorage`, IndexedDB, cookie를 기본 사용하지 않는다. 사업 요구로 영속화가 필요하면 privacy impact review와 보안 승인을 받은 별도 change로 처리한다.

## 5. Frontend 보안 통제

### Content rendering

- framework의 기본 text escaping을 유지하고 unsafe HTML API를 금지한다.
- asset은 self-host하고 filename hash 또는 build integrity 검증을 사용한다.
- SVG는 승인된 source만 build-time sanitize 후 component로 포함한다.
- 사용자 입력값을 style, class, URL, HTML에 연결하는 code path를 만들지 않는다.

### Navigation

- 상세·상담 CTA는 compile-time 또는 signed configuration의 route allowlist를 사용한다.
- `javascript:`, `data:`, protocol-relative URL과 알 수 없는 external origin을 거부한다.
- 새 창이 필요하면 목적지를 안내하고 `noopener,noreferrer`를 적용한다.
- 전화번호는 승인 configuration에서만 읽으며 화면 text와 `tel:` 값의 일치를 test한다.

### Browser/HTTP policy

배포 인프라와 협의할 최소 baseline:

```text
Content-Security-Policy:
  default-src 'self'; object-src 'none'; base-uri 'self';
  frame-ancestors 'none'; form-action 'self';
Referrer-Policy: strict-origin-when-cross-origin
X-Content-Type-Options: nosniff
Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()
Strict-Transport-Security: max-age=<security-approved-value>; includeSubDomains
```

CSP에 `unsafe-inline` 또는 wildcard origin을 편의상 추가하지 않는다. framework가 nonce/hash를 요구하면 인프라·보안팀과 승인된 방식을 사용한다. Header 값은 예시이며 운영 인증·상담 연동과 사내 표준을 반영해 보안팀이 확정한다.

### Third-party and supply chain

- third-party script, tag manager, session replay, 광고 pixel, remote font는 default deny다.
- 승인된 dependency만 exact/lockfile version으로 설치한다.
- CI에서 dependency vulnerability scan, secret scan, SAST, SBOM 생성을 수행한다.
- install script를 실행하는 package와 새 network origin은 별도 review 대상이다.
- client bundle과 source map에서 secret·내부 endpoint·개인정보 fixture를 scan한다.

### Telemetry

허용 event 예시:

```json
{"event":"category_selected","category":"driver"}
{"event":"product_detail_opened","productId":"public-catalog-id"}
```

금지 필드: 이름, 생년월일, 전화번호, CI/DI, 계약·보상 정보, full URL, query string, DOM text, free text, device advertising ID. 운영 오류에는 correlation ID와 enum error code만 기록하고 raw payload를 남기지 않는다.

## 6. 접근성 구현

- semantic landmark와 `h1 → h2 → h3` heading 순서를 유지한다.
- category는 선택 가능한 control로 구현하고 `aria-selected` 또는 적합한 native semantics를 사용한다.
- Product Card 전체 click과 내부 button이 중첩되지 않게 한다.
- Accordion trigger와 panel을 `aria-expanded`, `aria-controls`로 연결한다.
- Bottom sheet는 focus trap, Escape close, focus return을 구현한다.
- sticky 상담 bar가 200% zoom과 mobile safe area에서 콘텐츠를 가리지 않게 한다.
- reduced motion, high contrast, keyboard-only, screen reader test를 포함한다.

## 7. 테스트 매트릭스

| Test | 최소 검증 |
|---|---|
| Unit | category filter, compare 최대 3개, expired content, route allowlist |
| Schema | malformed/unknown field, unsafe URL, expired manifest 거부 |
| Accessibility | automated scan + keyboard + screen reader manual checklist |
| Security | header/CSP, unsafe scheme, HTML injection fixture, secret scan |
| Privacy | network request와 storage에 금지 데이터·불필요 third party 없음 |
| Visual | 360/390/768/1440, 200% zoom, long copy, error/empty state |
| Resilience | JavaScript disabled, catalog timeout, partial content failure |

## 8. Claude Code 작업 순서

1. 저장소 `AGENTS.md`, 기존 architecture, package policy 확인
2. Leddy handoff의 승인·version·third-party inventory 검증
3. token generation과 public catalog schema부터 구현
4. primitive component와 security utility 구현
5. page composition 및 progressive enhancement 적용
6. unit, schema, accessibility, security, privacy test 작성
7. dependency/secret/SAST scan과 SBOM 생성
8. 변경 파일, threat assumptions, test evidence를 PR에 기록
9. Security, Accessibility, Compliance 승인을 받은 뒤에만 production release

## 9. Claude Code 금지 사항

- 개인정보 입력 form이나 범용 free-text component 추가
- 실제 고객 데이터 또는 운영 token을 fixture/screenshot에 사용
- 디자인 승인을 받지 않은 가격·보장·심의 문구 생성
- `dangerouslySetInnerHTML` 등 unsafe HTML API 사용
- security test를 통과시키기 위한 CSP 완화
- 미승인 analytics, chatbot, CDN, font, icon package 추가
- 취약점 scan failure를 근거 없이 ignore 처리
- 테스트 통과를 “금융 규정 준수 완료”로 표현

## 10. Definition of Done

- [ ] 승인된 Leddy frame/component/token version과 구현이 연결된다.
- [ ] 개인정보 input, storage, payload가 없다.
- [ ] route allowlist와 content schema test가 통과한다.
- [ ] third-party inventory가 비어 있거나 승인 근거가 있다.
- [ ] automated/manual accessibility 결과가 첨부된다.
- [ ] CSP/header test, SAST, secret scan, dependency scan이 통과한다.
- [ ] SBOM과 dependency lockfile이 생성된다.
- [ ] JavaScript disabled와 catalog failure 상태에서도 핵심 콘텐츠가 유지된다.
- [ ] Security, Accessibility, Compliance reviewer와 승인일이 기록된다.

## 11. 보안 참고자료

- 금융보안원: <https://www.fsec.or.kr/>
- 국가법령정보센터 전자금융감독규정: <https://www.law.go.kr/행정규칙/전자금융감독규정>
- 개인정보보호위원회: <https://www.pipc.go.kr/>
- OWASP ASVS: <https://github.com/OWASP/ASVS>
- OWASP Cheat Sheet Series: <https://github.com/OWASP/CheatSheetSeries>

참고자료는 구현 baseline이다. 법령·감독규정·사내 보안 기준의 최신성 및 실제 적용 범위는 담당 조직이 별도로 확인한다.
