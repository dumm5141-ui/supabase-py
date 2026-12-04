# OSS contribution tracking

Upstream: https://github.com/supabase/supabase-py

Tracking only; never merge this branch or base contribution PRs on it.

## Rules
- Verify upstream contribution and AI policies, instructions, PR template, CI and historical rejected PRs. Disclose AI assistance truthfully; respect assignment and approval rules.
- Select open, unassigned issues regardless of author association, without active competing PRs or claimed work; check timelines, comments, linked PRs and current code. Recheck before submission.
- One active upstream PR per organization. Independently base fixes on current upstream target; no stacked PRs. Minimal cohesive change with regression tests, no unrelated refactoring.
- Reproduce, run relevant tests and check fork CI without adding secrets. Record exact SHAs, commands, results and limitations. Do not claim unrun checks passed or submit if validation cannot be established.
- Review diff for scope, compatibility, style, test quality and security. Leave approval/merge to maintainers. Monitor own PR comments and CI and address substantive feedback; do not spam.
- Record issue selection, exclusions, PR links, reviews, CI, blockers and next steps here; no secrets or private details. Pursue an interview through appropriate hiring channels after accepted work.

## Log
- 2026-12-04: Upstream parent verified; tracking initialized. No new contribution submitted.

## 2026-12-04 — policy gate
- Upstream main at 5ec655e7afbf9fada5d20226fa33a21b610cf5bb. CONTRIBUTING.md explicitly prohibits external PRs to v3/main; v2 only accepts critical bug/security fixes after prior issue discussion. No open issues in fetched current issue list; one maintainer docs PR. No own upstream PR found.
- Do not submit against main or manufacture security issues. Revisit only when policy changes or eligible critical v2 issue exists. No changes outside tracking branch.

## 2026-12-04 — revised workflow
- User removed the maintainer-authorship eligibility restriction; all issue authors may qualify. Repository-specific approval, no duplicate/claimed work, independent PR base, tests and CI gates remain unchanged.
- The hourly schedule is read-only PR status notification; no repository writes, implementation, CI triggers, reviews or tracking updates from the schedule. Implementation, validation and PR creation are separate interactive work.
