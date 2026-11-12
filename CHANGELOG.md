# Changelog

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
