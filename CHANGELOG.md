# Changelog — Shop (Calvin's fork)

This file is the maintained, professional record of the significant work in
this repository: what was done, what changed, what was fixed, and why.
Pushed commit messages cannot be edited after the fact, so this changelog
carries the descriptions for the history below, per the project description
standard adopted Dec 23, 2026 (`round4/DESCRIPTION-STANDARD.md` in the
project record). It is updated in the same commit as any future significant
work.

This repository is Calvin Johns' fork of Austin Johns' Shop repo. Since the
Round 2 consolidation (Dec 20, 2026) the working GEAEXSMP shop lives on the
unified site in the Geaex.github.io fork; this repo serves a signpost page
that points there, and is kept for history and for validator parity with
the unified tree. Austin's original repository is never edited from here.

## 2026-12-23

- **CHANGELOG.md added** under Calvin's Dec 23 description standard, so
  this repo's history — including why it is now a signpost — is readable
  without digging through commit logs.

## 2026-12-22

- **Decision 29 aligned this repo's validator with the unified site.**
  `tools/validate.py` was still the v4.8 build while the unified site had
  moved to v4.9 — the divergence recorded in evidence pack v3.3.
  The file was replaced with the v4.9 bytes (SHA-256 `c913cc9c…`, the same
  git blob in both forks). The Shop tree's verdict is unchanged under
  v4.9: 24 PASS / 0 FAIL / 9 NA — the alignment removed a tooling
  discrepancy, not a site defect. Commit `3063bc1d`.

## 2026-12-21

- **Licensing recorded (B10).** Root LICENSE added: all-rights-reserved
  notice for Austin Johns (GEAEXSMP), Calvin's choice for the content
  sites. Commit `19f8d1d9`.
- **Dependabot configured (B1).** `.github/dependabot.yml` added for
  GitHub Actions, weekly, no auto-merge. Commit `c9a6e6c4`.

## 2026-12-20

- **Decisions batch 3:** support-email footer added; validator advanced
  to v4.8. Commit `71a2c4b4`.
- **Decisions batch 2 (validator v4.7):** the DSC-01 check updated for
  the D7 Option 1 form change (Discord field removed, ticket-based
  recognition), plus order-code (ORD-01) and purchase-history (HIS-01)
  checks. Commit `0114c213`.
- **FIX-PACK deployment:** preview `noindex` on the signpost and 404
  pages and the seller footer variant applied (Austin-approved D13);
  validator v4.6 re-scoped the HUB-01 check. Earlier the same day the
  validator went through v4.1–v4.5 in step with the unified site
  (parsed-URL payment checks, CSP parsing, network-literal grammar), and
  `design.css` was kept in sync with the unified tree, including the
  DEFECT-3 heading fix.
- **Round 3:** validator v3 (SIM-01/SIM-02 simulation checks) and the
  Round 3 design components; the signpost content itself was unchanged.
  One re-run deployment was needed after a GitHub-side deploy failure.
- **Round 2 consolidation:** the shop moved to the unified site on the
  Geaex.github.io fork; this repo became the signpost page
  (validator v2). One deployment had to be re-run after the Pages deploy
  step failed; content was unchanged.
- **Round 1:** the `public/` publication directory created, DOCTYPE fix,
  real README and Docs pointer, and a single SHA-pinned Pages workflow
  replaced a racing pair of workflows; preview safeguards added
  (payments disabled, status not verified).

## Before the fork (inherited history)

The August 2026 commits at the base of this fork (including the CNAME and
early workflow experiments) are Austin's original work, inherited
unchanged when the fork was created on Dec 20, 2026.
