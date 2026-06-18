# Airbnb / Accommodation Web Guide

숙소 운영용 모바일 디지털 컨시어지 웹가이드 템플릿입니다.  
초기 Littly/Notion형 숙소 안내를 기반으로, 독립 웹사이트 형태의 게스트 가이드와 AI 챗봇까지 확장한 결과물입니다.

## 포함된 주요 버전

| 파일 | 설명 |
|---|---|
| `index.html` | 버튼형 메인 허브. 기존/신규 버전으로 들어가는入口 역할 |
| `guide-v2.html` | Figma-inspired editorial concierge 버전 |
| `guide-v3.html` | Stitch-inspired 모바일 앱형 디지털 컨시어지 |
| `guide-v4.html` | V3 + OpenAI 기반 AI 컨시어지 챗봇 |
| `guide-v5.html` | V4 + 시간대별 스마트 도움 카드 / 동적 추천 질문 |

## 현재 추천 운영 페이지

```text
/guide-v5.html
```

V5는 다음 기능을 포함합니다.

- 시간대별 스마트 도움 카드
- 체크인/입실/퇴실/야간 모드 자동 전환
- 상황별 CTA 버튼 자동 변경
- AI 챗봇 추천 질문 자동 변경
- OpenAI 챗봇 패널 유지
- 모바일 앱형 하단 탭 내비게이션
- 숙소 가이드 이미지/정보 섹션 유지

## 디렉터리 구조

```text
.
├─ index.html
├─ guide-v2.html
├─ guide-v3.html
├─ guide-v4.html
├─ guide-v5.html
├─ api/
│  └─ chat.js                  # Vercel Serverless OpenAI 챗봇 API
├─ data/
│  └─ guide-knowledge.json      # AI 챗봇용 숙소 가이드 지식 데이터
├─ assets/
│  ├─ notion/                   # 원본 Notion/Littly에서 내려받은 숙소 이미지
│  ├─ stitch-v3/                # Stitch 산출물 참고 스크린샷
│  └─ contact-sheet.jpg         # 이미지 매핑용 contact sheet
├─ DESIGN.md
├─ DESIGN-v3-stitch.md
├─ docs/
│  ├─ BUILD_PROCESS.md
│  ├─ VARIANTS.md
│  ├─ AI_CHATBOT.md
│  └─ ASSET_MAP.md
├─ package.json
└─ vercel.json
```

## 로컬 실행

정적 HTML + Vercel API 구조입니다.

```bash
python -m http.server 4177 --bind 127.0.0.1
```

브라우저에서:

```text
http://127.0.0.1:4177/guide-v5.html
```

단, 로컬 `python -m http.server`에서는 `/api/chat` Vercel 함수가 실제로 실행되지 않습니다. 챗봇 API까지 검증하려면 Vercel dev 또는 Vercel 배포 환경을 사용하세요.

## Vercel 배포

```bash
npx vercel --prod --yes
```

OpenAI 챗봇을 사용하려면 Vercel 환경변수가 필요합니다.

```text
OPENAI_API_KEY=<OpenAI Project API Key>
OPENAI_MODEL=gpt-4.1-mini   # 선택, 기본값 gpt-4.1-mini
```

## AI 챗봇 답변 원칙

`api/chat.js`는 OpenAI Responses API를 사용합니다.

- 우선 `data/guide-knowledge.json`에 있는 내용으로 답변
- 가이드에 없는 내용은 OpenAI `web_search_preview` 검색 도구를 활용 가능
- 단, 검색 기반/가이드 외부 정보는 반드시 “가이드에 명확히 없는 내용이라 추가 확인 또는 호스트 확인이 필요합니다”라고 안내
- 도어락 비밀번호, 예약자 전용 정보, 호스트 비공개 연락처는 추측 금지

## 고객별 재사용 방식

새 숙소로 바꿀 때는 다음 순서를 권장합니다.

1. `data/guide-knowledge.json` 내용 교체
2. `assets/notion/` 이미지 교체
3. `docs/ASSET_MAP.md` 기준으로 이미지 의미별 재매핑
4. `guide-v5.html`의 텍스트/이미지 경로 업데이트
5. 로컬 브라우저에서 이미지/탭/챗봇 UI 확인
6. Vercel 배포 후 운영 URL에서 재검증

## 관련 문서

- `docs/BUILD_PROCESS.md` — 제작 방식 / 재구축 프로세스
- `docs/VARIANTS.md` — V2~V5 버전별 설명
- `docs/AI_CHATBOT.md` — AI 챗봇 API 구조 / 환경변수 / 답변 정책
- `docs/ASSET_MAP.md` — 이미지 파일의 의미별 매핑
