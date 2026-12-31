# Improper trust of the pull request branch name in the release-doctor workflow (Arcade)

- **Severity:** Low, hardening (vendor assessment; originally reported High 8.1)
- **Vulnerability Type:** Improper trust of a branch name in a release workflow, CWE-522
- **Platform:** Direct disclosure
- **Program:** Arcade Security Research Program
- **Bounty:** No reward, confirmed and fixed
- **Key Takeaway:** A branch name is attacker-controlled text. A release workflow that trusts it as if it were a trusted identifier turns naming into authority.

Researcher: Juwan. Reported 2026-12-29 to Arcade security under their Security Research Program. Confirmed and fixed by Arcade, rated low-severity hardening. Published with vendor permission after the fix merged.

## What happened

The release-doctor workflow trusted the pull request branch name when deciding how to treat the change. Branch names are chosen by whoever opens the pull request, so a crafted name could steer the workflow down a path meant for trusted release work.

## The honest limit

Arcade rated this low-severity hardening rather than a high-severity vulnerability, and no reward was paid. The value of the report is the boundary it names: identifiers a contributor controls must never be treated as proof of trust inside release automation.

## Timeline

- 2026-12-29: reported privately to Arcade security.
- 2026-12-30: confirmed, fix merged, publication allowed.
