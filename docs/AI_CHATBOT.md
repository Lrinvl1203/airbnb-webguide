# AI Chatbot

## Files

```text
api/chat.js
data/guide-knowledge.json
guide-v4.html
guide-v5.html
```

## Architecture

```text
Browser guide-v4/v5
        ↓ POST /api/chat
Vercel Serverless Function api/chat.js
        ↓
OpenAI Responses API
        ↓
Guide-first answer + optional web_search_preview fallback
```

## Environment Variables

Required:

```text
OPENAI_API_KEY=*** Project API Key>
```

Optional:

```text
OPENAI_MODEL=gpt-4.1-mini
```

If `OPENAI_MODEL` is not set, `api/chat.js` uses `gpt-4.1-mini`.

## Why serverless API

OpenAI API keys must not be embedded in browser HTML/JS.  
The browser only calls `/api/chat`; the serverless function reads the API key from Vercel environment variables.

## Model / Tool Choice

Default:

```text
gpt-4.1-mini
```

Tool:

```text
web_search_preview
```

Reason:

- Guest guide Q&A does not need the most expensive model by default.
- It needs reliable instruction following and search fallback.
- The OpenAI Responses API supports tool usage cleanly.

## Answer Policy

The system prompt inside `api/chat.js` enforces:

1. Answer in the user's language, default Korean.
2. Use `data/guide-knowledge.json` as the primary source of truth.
3. If the answer is clearly present in guide data, answer directly.
4. If the answer is not clearly present, search may be used.
5. When using non-guide/search information, include:

```text
가이드에 명확히 없는 내용이라 추가 확인 또는 호스트 확인이 필요합니다.
```

6. Never guess:
   - Door lock passwords
   - Private entrance codes
   - Undisclosed host phone numbers
   - Reservation-only details
   - Safety/security-sensitive information

7. For urgent issues, tell the guest to contact host/emergency contact immediately.

## Missing API Key Behavior

If `OPENAI_API_KEY` is not configured, `/api/chat` returns HTTP 503 with a user-facing setup message instead of failing silently.

Expected message:

```text
AI 챗봇 서버 환경변수 OPENAI_API_KEY가 아직 설정되지 않았습니다. Vercel 프로젝트 환경변수에 OpenAI API 키를 추가한 뒤 다시 배포하면 작동합니다.
```

## Local Testing

Direct function test with Node:

```bash
node - <<'NODE'
const handler = require('./api/chat.js');
const req = {method:'POST', body:{message:'Wi-Fi 비밀번호 알려줘'}};
const res = {
  statusCode:200, headers:{},
  setHeader(k,v){this.headers[k]=v},
  status(c){this.statusCode=c; return this},
  json(obj){console.log('status', this.statusCode); console.log(JSON.stringify(obj, null, 2)); return this},
  end(){console.log('end', this.statusCode)}
};
handler(req,res).catch(e=>{console.error(e); process.exit(1)});
NODE
```

Without API key this should return 503 with the setup message.

## Production Testing

1. Open `guide-v5.html` on the deployed Vercel URL.
2. Click AI floating button.
3. Click a suggestion chip, e.g. `Wi‑Fi 비밀번호 알려줘`.
4. Confirm either:
   - real OpenAI answer, if key is configured
   - clear missing-key setup message, if key is not configured
