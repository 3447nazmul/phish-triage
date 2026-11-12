# phish-triage — research notes (2026-11-12, verified live)

## What the skill does

Triage one suspicious email at a time and give a plain-English verdict
for a small-business owner: SAFE / SUSPICIOUS / PHISHING. It reads a
saved .eml, .txt or .md copy of the email, runs deterministic checks
with Python stdlib only, and reports the evidence behind the verdict
plus what it could not check. It never fetches a link, never opens an
attachment, never sends anything.

## Demand (verified 2026-11-12)

Source: FBI Internet Crime Complaint Center (IC3), 2024 Internet Crime
Report, via multiple secondary reports quoting it directly.

- Phishing/spoofing: 193,407 complaints in 2024, the most-reported
  crime type that year.
- Business email compromise (BEC): 21,442 complaints, $2.77 billion
  in reported losses in 2024.
- Total US internet-crime losses 2024: $16.6 billion, 859,532
  complaints, up 33% year over year.
- Phishing/spoofing losses alone: $70 million in 2024, up from
  $18.7 million in 2023.

These are reported complaints only, not a census of incidents. The
skill's README states that plainly and never turns the numbers into a
promise. The audience is the owner who gets the suspicious email
themselves, not a SOC team: the verdict must be readable in seconds,
with a next step attached.

## Lane check (verified live 2026-11-12, everywhere not just two places)

The lane is NOT empty. These neighbours exist and are named in the
README. The skill is built on the difference, not on an emptiness
claim.

GitHub (API search, 2026-11-12):
- `MuhammadMurtuzaHussain/phishing-triage-skill`, 0 stars, updated
  2026-10-15. A SKILL.md that teaches an LLM agent to triage reported
  phishing emails like a SOC analyst, with sample emails and a test
  harness that scores its verdicts. LLM-judged, SOC-framed.
- `f25h-233/claude-code-sample-triage`, 0 stars. Static analysis of
  malware/phishing sample files, not email triage for an owner.
- `praharshkumar23/Soc-analyst-roadmap-2026-`, 3 stars. A learning
  roadmap, not a tool.
- Search total for "phishing triage skill": 14 repos, most of them
  roadmaps, write-ups or SOC tooling.

Agensi (direct site search, 2026-11-12):
- "Phishing & BEC Incident Commander", $9 standalone / inside the
  $50 Cyber Defense Pack. Eight-phase incident-command playbook for
  SOC analysts, email admins, finance teams and MSPs. Campaign
  scoped, containment focused.
- "Inbox Triage: Prioritise Email & Draft Replies", FREE. An
  inbox-wide Gmail/Outlook triage skill; phishing flagging is one
  sub-feature of prioritising 87 threads, not a single-email verdict.
- The 2026-11-11 dossier also named a standalone "Phishing Triage"
  (Paid, SOC teams, header analysis) and "Phishing URL Heuristics"
  (Paid); a fresh site search on 2026-11-12 surfaced the pack,
  the commander and Inbox Triage instead. The neighbour set is
  crowded either way; the exact listing mix moves.

Other stores and directories (web search, 2026-11-12):
- `mlab-sh/mlab-claude` plugins include a phishing-triage skill that
  calls the mlab.sh API for sender reputation, SPF/DKIM/DMARC,
  URL analysis and phone checks. API-dependent, quota-consuming.
- `DotWasi/pm-claude-skills` (1,098-skill library) includes a
  "phishing triage" skill in its digital self-defense bundle.
  Markdown prompt skill, LLM-judged.
- HumanRisk "Open Phishing Triage Playbook": a vendor-agnostic DIY
  guide for building your own reporting and triage system, not a
  Claude skill with scripts and tests.
- "Email OSINT & Header Analysis" (mcpmarket, 53 stars): passive
  OSINT for analysts and investigators, MX/Gravatar/breach
  lookups. Analyst tool, not an owner verdict.
- bestprompts.sh lists a "Phishing Triage Agent System Prompt":
  a prompt, not a skill with a tested script.

## The difference that is real

1. Deterministic, not LLM-judged. A Python stdlib script scores
   fixed checks and prints its evidence. Same email, same verdict.
2. Offline by design. No API key, no paid service, no reputation
   lookup, no link fetched. The script contains no network code at
   all, and a test asserts that.
3. Owner-facing, not SOC-facing. Verdict plus one next step in
   plain English: delete it, verify through a known channel, or
   report it. No containment playbook, no MITRE mapping.
4. Single-email triage. Not inbox management, not incident command,
   not a prompt that asks the model to decide.
5. Tested. Fixture emails with expected verdicts, unit tests for
   every check, exit codes, JSON output.

## What the checks look for

Header and authentication: SPF/DKIM/DMARC results in
Authentication-Results, Return-Path vs From mismatch, Reply-To vs
From mismatch, missing authentication headers (reported as
"could not check", never as a pass).

Sender identity: display name claiming a known brand while the
sender domain is not that brand's domain; lookalike domains
(edit distance, brand name inside a longer domain, brand name as a
subdomain of an unrelated domain); free-mail sender claiming to be
a brand; punycode (xn--) domains.

Links: visible link text domain differs from the href domain;
IP-literal hosts; credentials embedded in a URL; known URL
shorteners; suspicious TLDs (.zip, .mov, .tk and similar) as a
weak signal only.

Attachments: dangerous extensions (.exe, .scr, .js, .vbs, .iso,
.img, archives hiding executables) listed, never opened.

Language: credential-harvest phrases ("verify your account",
"password expired", "unusual sign-in") with a link present;
payment-redirection phrases ("update bank details", "new payment
instructions", "wire transfer") for the BEC shape; urgency
pressure ("account will be closed", "act within 24 hours") as a
weak signal only, never enough on its own; generic greeting
("Dear customer") as a weak signal only.

## Honest limits (stated in the README and SKILL.md)

- A verdict is a heuristic score, not proof. A clean-looking
  phish with a real compromised account can score SAFE, and a
  clumsy legitimate mail can score SUSPICIOUS.
- No live reputation check exists: the skill never fetches a URL
  or queries a blocklist, so a known-bad domain that shows no
  other signal will not be caught on reputation alone.
- Lookalike detection only works for brands the owner lists in
  config/known-brands.json. An unknown brand cannot be
  lookalike-checked; only the generic signals apply.
- The registrable-domain split is naive (last two labels), so
  multi-part public suffixes such as co.uk are handled
  approximately. Documented in the code.
- False-positive and false-negative rates on a real inbox have
  NOT been measured. The test fixtures are invented samples; the
  MEASUREMENTS.md says so.
- The skill reads a saved copy of the email. It does not connect
  to Gmail or Outlook and does not scan an inbox.

## Sources

- FBI IC3, 2024 Internet Crime Report (via citadelsecops.com,
  blog.defend-id.com, soemailsecurity.com, yellowcoop.com,
  ethicsandentrepreneurship.org — all quoting the IC3 figures
  directly; figures cross-checked across five pages).
- GitHub API: /repos/MuhammadMurtuzaHussain/phishing-triage-skill
  and /search/repositories?q=phishing+triage+skill (2026-11-12).
- Agensi site search: site:agensi.io phishing triage skill
  (2026-11-12); pages read: cyber-defense-pack, phishing-bec-
  incident-commander, inbox-triage-prioritise-email-draft-replies.
- Web search: "phishing triage" skill npm PyPI skills.sh
  (2026-11-12); mlab-claude SKILL.md, pm-claude-skills README,
  HumanRisk playbook, mcpmarket Email OSINT page.
