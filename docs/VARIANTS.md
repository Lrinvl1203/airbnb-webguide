# Variants

## `index.html` — Button-first hub

- 게스트가 필요한 정보를 버튼으로 바로 들어가게 만든 허브형 메인입니다.
- V2/V3/V4/V5 링크를 제공합니다.
- 기존 원본 상세 가이드 링크도 보존합니다.

## `guide-v2.html` — Figma-inspired concierge

- 흑백 기반 프레임과 pastel color-block을 활용한 editorial guide입니다.
- 큰 타이포그래피와 pill 버튼을 사용합니다.
- 기획안/제안서 느낌의 시각적 구성이 강합니다.

## `guide-v3.html` — Stitch-inspired mobile concierge

- Stitch export의 `home_guest_dashboard`, `check_in_guide`, `appliance_manual`, `checkout_contact` 화면 흐름을 반영했습니다.
- 모바일 앱 같은 상단바/하단탭/카드/아코디언 구조입니다.
- 실제 QR-in-room 용도에 적합한 버전입니다.

## `guide-v4.html` — AI concierge

- V3 구조에 AI 챗봇 패널을 추가했습니다.
- `/api/chat` 서버리스 함수와 `data/guide-knowledge.json`을 사용합니다.
- OpenAI Responses API + `web_search_preview` fallback 구조입니다.
- 가이드 우선 답변, 가이드 외 정보는 추가 확인/호스트 확인 필요 문구를 붙입니다.

## `guide-v5.html` — Smart concierge

- 현재 추천 운영 버전입니다.
- V4의 AI 챗봇을 유지하면서 시간대별 스마트 카드와 추천 질문을 추가했습니다.

시간대별 모드:

| 시간 | 모드 | 주요 안내 |
|---|---|---|
| 09:00~10:59 | Checkout | 퇴실 체크리스트 / 전원 확인 |
| 11:00~15:59 | Arrival | 체크인 준비 / 주소 / 주차 |
| 16:00~20:59 | In-stay | Wi-Fi / 에어컨 / 보일러 / 세탁기 |
| 21:00~08:59 | Night | 소음 주의 / 긴급 문의 / 난방 |

## 운영 권장

일반 고객/게스트에게는 `guide-v5.html`을 기본 안내 페이지로 사용하는 것을 권장합니다.

비교나 제안이 필요한 경우:

- 심플 허브형: `index.html`
- 디자인 제안형: `guide-v2.html`
- 모바일 앱형: `guide-v3.html`
- AI 챗봇 강조: `guide-v4.html`
- 실제 운영형: `guide-v5.html`
