# Etsy Pricing Assistant

This n8n prototype reviews Etsy listing prices using sales data in Google Sheets. It applies pricing limits, asks an AI model to review the suggested prices, and sends them to Telegram for a person to approve or reject. The workflow records decisions in a spreadsheet.

The templates use a synthetic Etsy-style spreadsheet and ship inactive. Approval decisions are written to the spreadsheet. Live listings are outside the scope of this prototype.

---

## Contents

- [workflows/WF-01-Daily-Pricing.json](./workflows/WF-01-Daily-Pricing.json) — Daily scheduled pricing analyzer (23 nodes): idempotency check, 7d/28d KPI aggregation, deterministic pricing + safety clamps, adversarial OpenAI review (`gpt-4o-mini`), `DecisionLog` append, and Telegram summary prompt.
- [workflows/WF-02-Telegram-Approvals.json](./workflows/WF-02-Telegram-Approvals.json) — Interactive Telegram approval listener (43 nodes): callback-only command parsing, chat whitelist check, token expiration & status validation, `Start Review` / `Approve` / `Reject` / `Skip` / `Skip All` state transitions in Google Sheets, and AI commentary delivery.
- [docs/Etsy_Pricing_Copilot_Architecture.md](./docs/Etsy_Pricing_Copilot_Architecture.md) — Original system architecture specification (MVP design baseline).
- [docs/Etsy_Pricing_Copilot_Implementation_Plan.md](./docs/Etsy_Pricing_Copilot_Implementation_Plan.md) — Original phased build and validation plan.

> **Note on code vs. baseline docs:** The exported workflows include manually implemented enhancements beyond the v1.0 architecture doc—specifically `Shop_Receipts` timestamp joining, 28-day baseline & 7d-vs-prior-7d trend signals, an adversarial LLM review node (`gpt-4o-mini` JSON-schema output), daily `run_id` idempotency, and interactive Telegram inline buttons (`start`, `skipall`, `approve`, `reject`, `skip`).

---

## Safe Setup (Placeholders Only)

Before importing these workflows into your own n8n instance, prepare a Google Sheet and replace all `__REPLACE_WITH_*__` placeholders:

1. **Google Sheets (`Etsy_Synthetic_API_Data`):**
   - Create or import a spreadsheet containing four tabs: `Listings`, `Transactions`, `Shop_Receipts`, and `DecisionLog`.
   - Copy the spreadsheet ID from its URL (`https://docs.google.com/spreadsheets/d/<ID>/edit`) and replace `__REPLACE_WITH_GOOGLE_SHEET_ID__` in both workflow JSON files.
   - Replace each tab GID placeholder:
     - `__REPLACE_WITH_SHEET_GID_LISTINGS__`
     - `__REPLACE_WITH_SHEET_GID_TRANSACTIONS__`
     - `__REPLACE_WITH_SHEET_GID_SHOP_RECEIPTS__`
     - `__REPLACE_WITH_SHEET_GID_DECISIONLOG__`
2. **n8n Credentials:**
   - Configure **Google Sheets OAuth2**, **Telegram Bot API** (via `@BotFather`), and **OpenAI API** credentials in n8n.
   - Replace `__REPLACE_WITH_GOOGLE_SHEETS_CREDENTIAL_ID__`, `__REPLACE_WITH_TELEGRAM_CREDENTIAL_ID__`, and `__REPLACE_WITH_OPENAI_CREDENTIAL_ID__` (or re-bind the credentials in the n8n UI after import).
3. **Telegram Authorization & Target Chat:**
   - In `WF-01-Daily-Pricing.json`, replace `__REPLACE_WITH_TELEGRAM_CHAT_ID__` on the two summary Telegram nodes with your target numeric chat ID.
   - In `WF-02-Telegram-Approvals.json`, replace `"__REPLACE_WITH_AUTHORIZED_TELEGRAM_CHAT_ID__"` in the `If Authorized` node with your numeric Telegram `chat_id` (as a number, matching `Number($json.telegram.chat_id)`).
4. **Activation:**
   - Both workflows ship with `"active": false`. Test `WF-01` manually and verify `WF-02` callback handling before enabling the daily schedule.

---

The release was checked for valid JSON, workflow connections, and setup placeholders. Live workflows were outside the release checks.
