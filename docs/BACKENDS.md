# navigator-till — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| real API | PayPal Invoicing v2 (`/v2/invoicing/invoices`) | client pays a sliding-scale invoice after a human YES | PayPal sandbox app (developer.paypal.com); plan unclear | sandbox mode only in code; live use not described; rights/terms unclear | planned (sandbox path written; no real sandbox call made yet) | PayPal sandbox client id + secret (env `PAYPAL_CLIENT_ID`, `PAYPAL_SECRET`); vault item unclear | `MOCK=1` (default): in-memory mock with the same payload shapes |
| real API | PayPal Orders v2 (`/v2/checkout/orders`, capture) | donor covers a neighbor's gap through checkout | PayPal sandbox app; plan unclear | as above | planned | as above | `MOCK=1` in-memory mock |
| real API | PayPal webhook verification (`/v1/notifications/verify-webhook-signature`) | verify sandbox webhook deliveries before marking paid | sandbox webhook id (env `PAYPAL_WEBHOOK_ID`) | sandbox only; a verified event is re-read from PayPal before a receipt | planned | as above, plus `PAYPAL_WEBHOOK_ID` | `MOCK=1` mock form path (refused when `MOCK=0`) |
| real API | Anthropic API (optional explainer) | turns a sentence into a structured request and a quote into a plain-language explanation | account and model (env `NT_MODEL`) unclear | optional dependency (`anthropic>=0.40`); rights/terms unclear | live (optional code path) | Anthropic API key (env `ANTHROPIC_API_KEY`); vault item unclear | deterministic offline parser and templates when no key is set |

## Where this came from

- PayPal Invoicing v2 and Orders v2 named as the two PayPal APIs: `navigator_till/paypal.py:1`, `navigator_till/paypal.py:58`, `navigator_till/paypal.py:85`; README: `README.md:11`.
- Invoicing endpoints: `navigator_till/paypal.py:147`, `navigator_till/paypal.py:157`, `navigator_till/paypal.py:166`.
- Orders endpoints: `navigator_till/paypal.py:187`, `navigator_till/paypal.py:200`.
- Sandbox base URL: `navigator_till/paypal.py:19`; sandbox-only note: `navigator_till/paypal.py:3`.
- Credentials from environment: `navigator_till/paypal.py:122`, `navigator_till/paypal.py:123`; sandbox app named in `.env.example:3`.
- MOCK default: `README.md:11`.
- Webhook verification endpoint: `navigator_till/paypal.py:244`; webhook id from environment: `navigator_till/app.py:162`.
- Anthropic key from environment: `navigator_till/agent.py:93`; SDK import and client: `navigator_till/agent.py:97`, `navigator_till/agent.py:100`; optional extra: `pyproject.toml:21`.
- Real sandbox call not yet made (status "planned"): `docs/WAVE-1-REPORT.md:49`.

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
