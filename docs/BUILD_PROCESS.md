# Build Process

이 문서는 Littly/Notion형 숙소 안내를 독립 모바일 웹가이드로 재구축하는 제작 방식을 정리합니다.

## 1. 소스 보존

- 기존 작동 버전은 덮어쓰지 않습니다.
- 새 디자인/기능 실험은 `guide-vN.html` 형태로 추가합니다.
- `index.html`은 여러 버전으로 들어가는 허브 역할을 합니다.

## 2. 정보 구조

기본 정보 구조는 다음을 기준으로 합니다.

```text
Home / Dashboard
Check-in
Parking
Wi-Fi
Appliances / Room manual
Rules / Amenities
Checkout / Trash
Travel / Local
Contact
AI Concierge(optional)
```

## 3. 디자인 레이어

현재 프로젝트는 다음 디자인 계열을 거쳤습니다.

1. Button-first hub
2. Figma-inspired editorial guide
3. Stitch-inspired mobile concierge
4. AI concierge chatbot
5. Time-aware smart concierge

디자인은 CSS 변수/토큰 중심으로 바꾸는 것을 권장합니다.

```css
:root {
  --bg: ...;
  --card: ...;
  --ink: ...;
  --muted: ...;
  --line: ...;
  --accent: ...;
  --shadow: ...;
}
```

## 4. 이미지 매핑 원칙

이미지는 파일명 순서가 아니라 의미로 배치합니다.

예:

```text
wifiQr -> Wi-Fi 섹션
parkingBuildingFront -> Parking 섹션
boilerPanel -> Boiler accordion
airconRemoteGuide -> Air conditioner accordion
washerDryerControl -> Washer/dryer accordion
inductionGuide -> Induction accordion
```

## 5. AI 챗봇 추가 방식

V4부터 AI 챗봇을 추가했습니다.

- 프론트: `guide-v4.html`, `guide-v5.html`
- 서버리스 API: `api/chat.js`
- 지식 데이터: `data/guide-knowledge.json`
- OpenAI API 키는 Vercel 환경변수로만 관리
- 브라우저 JS에 API 키를 넣지 않음

## 6. V5 스마트 카드 방식

V5는 브라우저 현재 시간을 기준으로 홈 화면의 첫 카드를 바꿉니다.

```text
09:00 ~ 10:59  -> checkout
11:00 ~ 15:59  -> pre-checkin
16:00 ~ 20:59  -> in-stay
21:00 ~ 08:59  -> night
```

각 모드마다 다음이 바뀝니다.

- 카드 배지
- 카드 제목
- 안내 문구
- CTA 버튼
- AI 챗봇 추천 질문

## 7. 검증 절차

### 정적 파일 sanity check

```bash
python - <<'PY'
from html.parser import HTMLParser
from pathlib import Path
class P(HTMLParser):
    def __init__(self):
        super().__init__(); self.imgs=[]; self.screens=[]; self.links=[]; self.forms=0
    def handle_starttag(self, tag, attrs):
        d=dict(attrs)
        if tag=='img': self.imgs.append(d.get('src'))
        if 'data-screen' in d: self.screens.append(d['data-screen'])
        if tag=='a': self.links.append(d.get('href'))
        if tag=='form': self.forms += 1
for f in ['index.html','guide-v5.html']:
    p=P(); p.feed(Path(f).read_text(encoding='utf-8'))
    missing=[x for x in p.imgs if x and not (x.startswith('http') or Path(x).exists())]
    print(f, 'screens=', p.screens, 'imgs=', len(p.imgs), 'missing=', missing, 'forms=', p.forms)
PY
```

### 브라우저 콘솔 검증

```js
({
  title: document.title,
  badImages: [...document.images].filter(i => !i.complete || !i.naturalWidth).map(i => i.alt || i.src),
  screens: [...document.querySelectorAll('.screen')].map(s => s.dataset.screen),
  smart: {
    badge: document.getElementById('smartBadge')?.textContent,
    title: document.getElementById('smartTitle')?.textContent,
    actions: [...document.querySelectorAll('#smartActions button')].map(b => b.dataset.go),
    suggestions: [...document.querySelectorAll('.suggestion')].map(b => b.textContent)
  },
  chatPanelOpen: document.getElementById('chatPanel')?.classList.contains('open')
})
```

## 8. 배포 절차

```bash
git add .
git commit -m "feat: update accommodation web guide"
git push origin main
npx vercel --prod --yes
```

Vercel 프로젝트가 새 레포에 연결되어 있지 않다면 Vercel 대시보드에서 import 후 환경변수를 설정합니다.
