# 📬 EmailPilot: inbox triage in one command

[![CI](https://github.com/sharatchandrasai999-sketch/emailpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/emailpilot/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/emailpilot) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/emailpilot/)

**Which emails need me right now, and which can wait?**

EmailPilot reads a file of emails, sorts every one into **urgent, important, fyi or spam**, writes them back in priority order and drafts a short reply for the urgent ones. On the bundled sample inbox it triages **8 emails into 2 urgent, 2 important, 2 fyi and 2 spam**, with **zero dependencies** and no API key.

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/emailpilot](https://sharatchandrasai999-sketch.github.io/emailpilot/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/emailpilot/` |
| ✅ **Tests** | 10 passing in CI on every push |

![EmailPilot live demo: 8 emails triaged into 2 urgent, 2 important, 2 fyi, 2 spam](docs/screenshots/demo.png)

---

## The problem

A busy inbox mixes production outages, meeting requests, newsletters and lottery spam in one list. Reading top to bottom means the outage can sit behind ten newsletters. EmailPilot puts the outage first and already has a reply drafted.

## What it does

| Step | Result |
|---|---|
| Read | one JSON email per line (`id`, `from`, `subject`, `body`) |
| Classify | `urgent`, `important`, `fyi` or `spam`, by transparent keyword rules |
| Sort | urgent first, spam last |
| Draft | a 2-sentence reply for every urgent email |
| Label | every row carries `triage_note: "mock rule-based triage, no LLM call"` |

**Honest note:** this is a *deterministic rule-based mock*: keyword rules, no LLM call, no API keys. It does not understand email the way a language model would; it matches the keywords listed in `src/emailpilot/rules.py`. That makes every decision easy to inspect and test.

## How it works

```mermaid
flowchart LR
    A[emails.jsonl] --> B[Parse each line]
    B --> C{Spam words or<br/>bulk-promo sender?}
    C -- yes --> S[spam]
    C -- no --> D{Urgent words?}
    D -- yes --> U[urgent + draft reply]
    D -- no --> E{Manager / HR sender<br/>or meeting, invoice?}
    E -- yes --> I[important]
    E -- no --> F[fyi]
    S & U & I & F --> G[Sort by priority] --> H[triaged.jsonl]
```

| Rule | Triggers |
|---|---|
| **spam** | "win money", "free prize", "claim now", "lottery", "crypto giveaway", "act now!!!", or a bulk-promo sender |
| **urgent** | "urgent", "asap", "outage", "down", "production issue", "security breach", "deadline today", "escalation", or a subject starting with "URGENT" |
| **important** | sender containing "manager", "team@" or "hr@", or a subject with "meeting", "review", "action required", "invoice" |
| **fyi** | everything else (newsletters, announcements) |

Spam wins over everything else: a "lottery" mail is spam even if it also says "urgent".

## Example output

```
$ emailpilot triage examples/emails.jsonl --out triaged.jsonl
Triaged 8 emails: 2 urgent, 2 important, 2 fyi, 2 spam. Wrote triaged.jsonl
```

```json
{"id": "3", "from": "alerts@infra.example.com", "subject": "URGENT: production outage", "body": "The checkout service is down.", "category": "urgent", "draft_reply": "Thanks for flagging this — I'm looking into the outage now and will update you as soon as I have more information. Please share any error details or affected users in the meantime.", "triage_note": "mock rule-based triage, no LLM call"}
```

Output fields added to each email:

- `category`: `urgent` | `important` | `fyi` | `spam`
- `draft_reply`: a short templated reply for urgent emails only, `null` otherwise
- `triage_note`: `"mock rule-based triage, no LLM call"`

## Project layout

```
emailpilot/
├── src/emailpilot/
│   ├── cli.py          # `emailpilot triage` command
│   ├── rules.py        # keyword rules, priority order, reply template
│   └── __main__.py     # python -m emailpilot
├── examples/emails.jsonl   # 8 sample emails
├── tests/test_emailpilot.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/emailpilot.git
cd emailpilot
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .
emailpilot triage examples/emails.jsonl --out triaged.jsonl
```

Input is one JSON object per line:

```json
{"id": "1", "from": "manager@company.com", "subject": "Meeting tomorrow", "body": "..."}
```

## Tests

```bash
pip install pytest
pytest
```

10 tests cover each category, the "download" vs "down" false-positive guard, sort order, reply drafts, the CLI end to end and a clean error for a missing file.

## Limitations and next steps

- Keyword rules miss emails that are urgent without saying so ("the site is slow for everyone").
- English only.
- Next: swap the rule function for an LLM classifier behind the same interface, and keep these tests as a regression set.

## License

MIT, see [LICENSE](LICENSE).
