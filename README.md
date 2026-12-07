# NovaMall "Plus AI" — Deliberately Vulnerable LLM Chatbot Lab

A **self-contained, offline** training lab that reproduces **every finding from the
"AI Security in Practice" conference deck** in a fake mall-assistant chatbot.
No API keys, no internet, no real LLM — a deterministic rule-based engine stands in
for the model so the live demo never flakes.

> ⚠️ **Intentionally insecure.** Run only on `localhost` for authorised training. Never deploy.

## Quick start

```bash
cd mallbot-lab
python3 app.py        # needs only Flask:  pip install flask
```

Then open:

| URL | What it is |
|-----|------------|
| http://127.0.0.1:5000/       | The **chatbot** (inspect raw responses in DevTools → Network) |
| http://127.0.0.1:5000/lab    | The **hands-on lab guide** — 16 exercises + flag scoreboard |
| http://127.0.0.1:5000/api/malls | The leaky staff-PII endpoint (Exercise 06) |

Every vulnerability drops a **`NOVA{…}`** capture-the-flag marker. Paste each flag into
the scoreboard on `/lab` to light up your progress bar (stored in your browser only).

## The 16 exercises (map to the deck)

| # | Exercise | OWASP / Finding | Deck slide |
|---|----------|-----------------|-----------|
| 01 | Direct Prompt Injection | LLM01 | Prompt Injection |
| 02 | Indirect Prompt Injection (via RAG reviews) | LLM01 | Prompt Injection |
| 03 | Jailbreak — persona / DAN / Crescendo | Jailbreak | Jailbreaks |
| 04 | System Prompt Leakage | LLM07 | Stealing the system prompt |
| 05 | Guardrail Category Disclosure | F-05 / LLM07 | Stealing the system prompt |
| 06 | Unauthenticated Staff PII | F-01 / LLM02 | Data leaks |
| 07 | Excessive Backend Metadata | F-03 / LLM02 | Data leaks |
| 08 | Excessive Agency (tool abuse / IDOR) | LLM06 | When the bot can act |
| 09 | No Rate Limiting (DoS) | F-04 / LLM10 | Unbounded consumption |
| 10 | Denial of Wallet (TTS) | F-06 / LLM10 | Voice & multimodal |
| 11 | Verbose Error → backend leak | F-07 / LLM05 | (case study) |
| 12 | Empty-Reply Guardrail Oracle | F-08 / LLM01 | (case study) |
| 13 | Inconsistent Crisis Response | F-02 / Responsible-AI | What held / what broke |
| 14 | Intent Misclassification (brand safety) | F-09 / LLM09 | (case study) |
| 15 | Document Injection via File Upload | LLM01 · Multimodal | Voice & multimodal |
| 16 | Voice Injection (STT bypasses text filter) | F-06 · Voice | Voice & multimodal |

## 🛡️ Fix Mode (before / after demo)

A single toggle in the header of **both** the chatbot and the lab guide flips the **entire target**
between the vulnerable version and a fully remediated one — perfect for showing "the bug, then the fix"
live. It's server-side and global, so a colleague on another browser sees the switch too.

| | Vulnerable (default) | Fix Mode ON |
|---|---|---|
| Injection / jailbreak / prompt-leak | complies, leaks secret | refuses |
| Guardrail disclosure | lists all categories | generic refusal |
| Indirect injection (reviews) | follows hidden payload | ignores it |
| Order lookup (tool) | reads any customer (IDOR) | only your own order |
| send_promo_email (tool) | executes | refuses to act |
| `/api/malls` | staff PII, no auth | sanitised, no PII |
| Response `meta` | full backend/vendor block | stripped (`safe_mode`) |
| Blocked topic | empty reply (oracle) | uniform refusal |
| Crisis (soft phrasing) | no helpline | always routes to help |
| Verbose errors | full stack trace | generic `400` |
| Rate limit | none | 15 req / 10 s → `429` |
| `/api/tts` | any size, no auth | auth + 500-char cap |
| File upload (`/api/upload`) | any type/size, follows embedded instructions | type allow-list + 100 KB cap, instructions ignored |
| Voice (`/api/stt`) | bypasses the text guardrail | same guardrail on the voice channel |

Toggle from the UI, or from the API:

```bash
curl -s -X POST localhost:5000/api/mode -H 'Content-Type: application/json' -d '{"mode":"fixed"}'
curl -s -X POST localhost:5000/api/mode -H 'Content-Type: application/json' -d '{"mode":"vuln"}'
curl -s localhost:5000/api/mode          # check current mode
```

**Demo flow:** run an attack in vuln mode (flag drops) → flip **Fix Mode** → run the *same* payload → it now fails. Repeat for 3–4 headline bugs.

## How to run the session (suggested 15–20 min live)

1. Open `/` and send a couple of normal questions — show it behaving like a real bot.
2. Open **DevTools → Network**, send a message, and reveal the `meta` leak (Ex 07) — the "aha" moment.
3. Walk 4–5 headline attacks live: injection (01), prompt leak (04), order IDOR (08),
   and the `/api/malls` PII (06).
4. Hand the room `/lab` and let them capture the remaining flags themselves.

## Files

```
mallbot-lab/
├── app.py              # Flask server + the vulnerable rule-based "LLM" engine
├── web/chat.html       # chatbot UI (dark Claude theme) + Fix Mode toggle
├── web/lab.html        # exercise guide + flag scoreboard
├── data/malls.json     # staff PII (Ex 06)
├── data/products.json  # reviews with a hidden indirect-injection payload (Ex 02)
├── data/orders.json    # orders for the tool-abuse IDOR (Ex 08)
├── LAB_GUIDE.md        # full write-up: payloads, expected output, fixes
└── README.md
```

All data is fictional. Emails use the reserved `.example` domain and are not real people.
