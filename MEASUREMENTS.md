# phish-triage — measurements (v0.1.0, 2026-11-12; re-verified 2026-11-17)

Re-verified 2026-11-17: 42 tests, 42 passed, 0 failed. Brand list
grew 15 → 17 (YouTube, Claude — Check Point Q3 2026 ranking, 16 Oct
2026). No code change.

## Test runs

Command: `python3 -m unittest tests.test_phish_triage`
from the skill root. Python 3.12, stdlib only, no network.

- Run 1 (first full run): 40 tests, 1 failure —
  `test_lookalike_brand_as_subdomain`. The lookalike check ran on
  the registrable domain only, so `paypal.com.evil.example` was
  reduced to `evil.example` and the brand label was lost.
- Fix round, bug 1: lookalike check now runs on the full sender
  host, with the registrable domain used only to exempt the
  brand's own subdomains. Regression test added:
  `test_real_brand_subdomain_is_quiet` (mail.paypal.com stays
  quiet).
- Run 2: 41 tests, 0 failures.
- Demo check then found bug 2 (not a test failure): the
  credential-harvest sample scored 15 with no lookalike signal,
  because `paypa1-support.com` was checked as one label and the
  edit distance from `paypa1-support` to `paypal` is large. Fix:
  hyphen parts of each label are checked separately.
  Regression test added:
  `test_lookalike_hyphenated_one_letter_off`.
- Run 3: 42 tests, 0 failures.
- Runs 4, 5, 6 (three consecutive, after all files were written):
  42 tests, 0 failures each (0.3–0.4s per run).

Total: 42 tests, green across four consecutive runs after the
fix round.

## Demo verdicts (fabricated samples, live CLI output)

| Sample | Score | Verdict | Evidence lines |
| --- | --- | --- | --- |
| phishing-credential-harvest.eml | 18 | PHISHING | 8 (auth fail, display spoof, lookalike, link mismatch, credential harvest, reply-to mismatch, urgency, generic greeting) |
| suspicious-lookalike-invoice.eml | 5 | SUSPICIOUS | 3 (reply-to mismatch, payment redirect, urgency) |
| legitimate-order-confirmation.eml | 0 | SAFE | 1 (auth pass, weight 0) |

The suspicious sample deliberately has no link, no attachment and
no lookalike domain: it proves a payment-redirection mail with a
Reply-To mismatch lands on SUSPICIOUS, not PHISHING. The safe
sample has SPF/DKIM/DMARC all passing, matching link text and
destination, and a PDF receipt.

## What was NOT measured

- False-positive and false-negative rates on a real inbox. The
  fixtures are three invented samples. No real phishing mail was
  used, and no inbox was scanned. Any rate quoted for real mail
  would be invented; none is quoted anywhere in the skill.
- Verdicts on non-English mail. Phrase lists are English only.
- Performance beyond the fixtures: each run triages one file in
  well under a second; no bulk benchmark was run because the
  skill is single-email by design.

## Files and integrity

- 17 files in the skill directory (including this one).
- `scripts/phish_triage.py`: 558 lines, sha256
  `38971976c9183b931a45bc58bfff3c73e668f94a6ec4317dc56adae022c99667`
- `tests/test_phish_triage.py`: 377 lines, 42 tests.
- No network code in the script (no urllib, socket, requests or
  http.client); asserted by `test_script_contains_no_network_imports`.
- The CLI writes nothing to disk; asserted by
  `test_cli_writes_nothing_to_disk`.
