# Supabase RLS & AI-App Security Browser Checker

Zero-upload, single-file, 100% browser-local static security checker for **Supabase**, **PostgreSQL**, **Drizzle**, **Next.js**, **Lovable**, **Cursor**, **Bolt**, and **v0** applications.

Run it instantly in your browser (zero bytes uploaded, offline-capable after page load):

**Live Tool:** https://pastlight.dev/rls-check.html

---

## Why This Exists

AI-generated full-stack prototypes routinely ship with predictable, high-severity production traps: `public.*` Postgres tables without Row-Level Security, wildcard `USING (true)` policies, table-locking non-concurrent indexes, `SECURITY DEFINER` views that bypass RLS, `service_role` keys exposed through `NEXT_PUBLIC_*` / `VITE_*`, and Stripe webhooks missing raw-body HMAC verification.

`index.html` runs **12 deterministic static rules** in ~1 ms directly inside browser memory with zero runtime dependencies, zero telemetry, automatic secret masking (`***REDACTED***`), and a dynamically generated, copy-pasteable hardening SQL and config patch.

---

## 12 Deterministic Rules

| Rule ID | Pillar | Severity | Pattern Detected | Auto-Generated Hardening Patch |
|---|---|---|---|---|
| `SB-RLS-MISSING` | Database & RLS | Critical | `CREATE TABLE public.*` or Drizzle `pgTable(...)` without `ENABLE ROW LEVEL SECURITY` | `ALTER TABLE ... ENABLE/FORCE ROW LEVEL SECURITY;` + owner policy |
| `SB-RLS-PERMISSIVE` | Database & RLS | Critical | `CREATE POLICY` using `USING (true)` or `WITH CHECK (true)` | Table-scoped `DROP POLICY IF EXISTS` replacement |
| `SB-ANON-GRANT` | Database & RLS | Critical | `GRANT ALL/INSERT/UPDATE/DELETE/TRUNCATE ... TO anon` or `PUBLIC` | `REVOKE ALL ON ... FROM anon;` |
| `SB-LOCK-INDEX` | Database & RLS | High | `CREATE [UNIQUE] INDEX` missing `CONCURRENTLY` (blocks production writes) | `SET lock_timeout = '2s'; CREATE INDEX CONCURRENTLY ...;` |
| `PG-VIEW-RLS-BYPASS` | Database & RLS | High | `CREATE VIEW` missing `security_invoker = on` (bypasses caller RLS) | `ALTER VIEW ... SET (security_invoker = on);` |
| `PG-DEFAULT-PRIV-ROLE` | Database & RLS | Medium | `ALTER DEFAULT PRIVILEGES` missing `FOR ROLE` / `FOR USER` | Explicit `FOR ROLE postgres` default privilege template |
| `ENV-PUBLIC-SECRET` | Client Secrets | Critical | Client-exposed `NEXT_PUBLIC_*` / `VITE_*` secrets (`service_role`, `sk_live_`, `sk-proj-`, `AIza`, `SUPABASE_SERVICE_ROLE_KEY`) | Masked key-removal & rotation checklist (zero raw echoes) |
| `CFG-PROD-SOURCEMAPS` | Client Secrets | High | `productionBrowserSourceMaps: true` or Vite `sourcemap: true` | `productionBrowserSourceMaps: false` config patch |
| `CFG-PII-TELEMETRY` | Client Secrets | Medium | `sendDefaultPii: true` in error telemetry config | `sendDefaultPii: false` config patch |
| `WH-MISSING-SIG` | API & Billing | Critical | Stripe/billing webhook parsing JSON without `req.text()` + `constructEvent()` | Raw-body `constructEvent()` signature verification template |
| `PAY-MISSING-IDEMPOTENCY` | API & Billing | High | Payment charge/checkout/subscription creation missing `idempotencyKey` | `idempotencyKey` guard snippet |
| `API-MISSING-AUTH` | API & Billing | High | Mutating `POST/PUT/PATCH/DELETE` handler missing `auth.getUser()` (or misusing server `auth.getSession()`) | Verified `supabase.auth.getUser()` 401 guard |

---

## Run Locally (100% Offline)

No build step, no Node modules, no backend required:

```bash
git clone https://github.com/PastLiiight/supabase-rls-browser-checker.git
cd supabase-rls-browser-checker
python3 -m http.server 8080
```

Open `http://localhost:8080` (or open `index.html` directly in any modern browser). Use the built-in **Load Vulnerable AI-App Sample** and **Load Hardened Production Sample** buttons to verify all 12 rules immediately.

---

## Permanent Offline IDE & CI Enforcement (Zero-Port Stdio MCP)

Want these checks running automatically before every commit and pull request without sending code to cloud scanners?

| Tool | Scope | Offline JetBrains Plugin (Zero-Port Stdio MCP) | Free MIT GitHub Action |
|---|---|---|---|
| **SchemaBrace (#37458)** | Zero-downtime Postgres/Supabase migration locks, `CONCURRENTLY`, `lock_timeout`, Expand-Contract SQL rewrites | https://plugins.jetbrains.com/plugin/37458-schemabrace--zero-downtime-migration-lock-gate--mcp | https://github.com/PastLiiight/schemabrace-migration-gate-action |
| **DiffVise (#37455)** | AI patch audit, secret leaks, RLS regressions & supply-chain slopsquatting gate | https://plugins.jetbrains.com/plugin/37455-diffvise--ai-patch-audit-supply-chain-gate--mcp | https://github.com/PastLiiight/diffvise-ai-patch-gate-action |
| **FaultChoke (#37470)** | Payment idempotency keys, retry-storm amplification, timeout & concurrency gate | https://plugins.jetbrains.com/plugin/37470-faultchoke--idempotency-retry-storm--concurrency-gate--mcp | https://github.com/PastLiiight/faultchoke-reliability-gate-action |

---

## Need a 72-Hour Production Hardening PR?

Launching a Lovable, Cursor, Bolt, or Next.js + Supabase + Stripe app and need full staging RLS JWT isolation tests (anon vs User A vs User B), raw-body webhook replay verification, and a clean reviewable PR in 72 hours?

- **72-Hour AI-App Production Hardening & Enterprise Self-Hosted MCP:** https://pastlight.dev/ai-rescue.html — fixed-scope `$490` security/MCP audit, `$1,800–$3,500` self-hosted **Streamable HTTP + OAuth + Audit Log Docker MCP** container delivery, and air-gapped team offline licensing (zero production data access; full catalog at https://pastlight.dev/).
- **Companion Free Zero-Upload Tools:**
  - AI Search & AI Shopping Citation Checker: https://pastlight.dev/ai-check.html
  - ADA Title II & PDF/UA Accessibility Checker: https://pastlight.dev/pdf-check.html

---

## Disclaimer & License

Static pattern pre-check only — does not replace live staging penetration testing, runtime JWT role verification, or manual security review, and does not constitute legal advice or a zero-breach warranty.

Released under the [MIT License](LICENSE).
