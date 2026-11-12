# phish-triage — review notes (adversarial self-review, 2026-11-12)

Written before the build, by the builder acting as reviewer. Each
item had to be answered in the build, not waved away.

## 1. The lane is not empty — is the skill still worth building?

Yes, on the sharpened difference only. LLM-prompt skills, an
API-dependent scanner, SOC incident-command playbooks and an
inbox-wide triage skill all exist. None of them is a deterministic
offline script that gives one small-business owner a plain-English
verdict on one saved email with evidence and a next step, tested,
free, no API key. The README names every neighbour above and states
the difference in those exact terms. If that difference reads as
thin to the user, the honest answer is to not build it — the
research notes keep that option open.

## 2. A SAFE verdict can be dangerous

A phish sent from a genuinely compromised real account, with clean
headers and a link to a real-but-hacked site, will score SAFE. The
skill must never print "this email is safe" as a fact. The verdict
labels are "SAFE — no phishing signals found in the checks run"
with the unchecked list printed next to it, and the action guide
says: a SAFE verdict means "nothing found", not "proven clean".
The report template carries that wording every time.

## 3. A PHISHING verdict can be wrong too

Legitimate mail is often messy: a newsletter sent through a bulk
sender (Return-Path mismatch), a support desk using a shared
inbox (Reply-To mismatch), a marketing link that redirects through
a tracking domain (link-text mismatch). Each of those alone scores
low on purpose — mismatches are medium signals, and the PHISHING
threshold needs a strong signal or several medium ones. The
suspicious-invoice fixture exists to prove a messy-but-not-proven
mail lands on SUSPICIOUS, not PHISHING.

## 4. Lookalike detection will false-positive on real domains

Real companies own lookalike-looking domains: support subdomains,
regional domains, rebrands, acquired names. The brand list is
user-maintained, and a domain the owner adds to an allowlist in
config is never flagged as a lookalike. Unknown brands are not
lookalike-checked at all. The code documents the naive
last-two-labels split and the co.uk approximation.

## 5. Never fetch is a limit, not just a virtue

Refusing to fetch links means no redirect-chain check, no
reputation check, no blocklist check. That is the price of offline
safety and it is stated as a limit, not hidden. A user who wants
reputation checks should use a reputation service; this skill
does not pretend to be one.

## 6. The script must not become a way to open the phish

The CLI reads the file, prints the verdict, stops. It never opens
attachments, never follows links, never renders HTML. The test
suite asserts the script source contains no network imports
(urllib, socket, requests, http.client). If a future edit adds
one, that test fails on purpose.

## 7. BEC without links or attachments

The most expensive shape in the research — a plain-text "update
our bank details" mail from a spoofed vendor — has no link and no
attachment. The payment-redirection check exists for exactly this
shape and scores medium, so it needs one more signal to reach
SUSPICIOUS and two more to reach PHISHING. A bare payment-change
mail from an unknown sender with a Reply-To mismatch reaches
SUSPICIOUS. That is the right level of caution: it flags the mail
for a phone check without calling a vendor's real payment change
a proven phish.

## 8. Fixtures are invented; say so

All three sample emails are fabricated. No real phishing mail is
reproduced, no real company is accused of anything, and the
samples say so in their headers. The false-positive rate on a
real inbox is unmeasured and MEASUREMENTS.md says so in plain
words.

## 9. Thresholds must be demonstrated, not asserted

Every threshold is exercised by a fixture: credential-harvest
scores PHISHING, lookalike invoice scores SUSPICIOUS, genuine
order confirmation scores SAFE. If a fix round moves a weight,
the fixtures must still land on their expected verdicts or the
change is wrong.

## 10. Scope guard

The skill triages one saved email. It does not scan an inbox, does
not connect to Gmail/Outlook, does not block senders, does not
report to anyone, and does not train anyone. Anything beyond that
is a different skill.

## Checklist applied in the build

- [x] README names GitHub and Agensi neighbours with stars/prices
- [x] README states the difference, never an empty lane
- [x] SAFE wording says "no signals found", never "proven safe"
- [x] No network code in the script, asserted by a test
- [x] Fixtures land on PHISHING / SUSPICIOUS / SAFE as labelled
- [x] Auth-missing reported as "could not check"
- [x] Brand allowlist supported in config
- [x] False-positive rate stated as unmeasured
