# Changelog

## 0.1.0 — data update 2026-11-17 (no code change)

- Brand list grows 15 → 17: YouTube added (Check Point Q3 2026
  Brand Phishing Ranking, 16 Oct 2026 — rose five places to 6th most
  impersonated) and Claude added (same report — attackers impersonate
  Claude with fake billing alerts; domains: anthropic.com). Microsoft
  is 33% of tracked impersonation attempts in Q3 2026 (up from 23%
  in Q2); Apple and Google 8% each, LinkedIn 6%, Amazon 4%.
- Tests re-run 2026-11-17: 42/42 green. No version bump.

## 0.1.0 — 2026-11-12

First release. One saved email in, one plain-English verdict out.

- Deterministic stdlib triage engine: 18 checks, fixed weights,
  SAFE / SUSPICIOUS / PHISHING at 0-2 / 3-5 / 6+.
- Header checks (SPF/DKIM/DMARC, Reply-To, Return-Path), sender
  identity (display-name spoof, lookalike domains incl. hyphen
  parts and brand-as-subdomain, free-mailbox brand claims),
  link checks (text vs destination, punycode, IP literals,
  credentials in URL, shorteners, odd TLDs), attachment checks
  (executable types, archives), language checks (credential
  harvest, payment redirection / BEC, urgency, generic greeting).
- Never fetches a link, never opens an attachment, no network
  code at all (asserted by a test).
- Three fabricated .eml samples with expected verdicts, 42 tests.
- Brand config in `config/known-brands.json` with allowlist.
