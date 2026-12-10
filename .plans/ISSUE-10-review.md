# Plan review: ISSUE-10

Verdict: ready

Ticket used: GitHub issue jploskonka/rezerwo-ai-toolkit#10 (there is no local ticket file).

## Findings
- [minor] The language of the generated message is not specified. The prompts and `pr-description` are Polish, but `AGENTS.md` asks for English commit messages. Fix: state the language in `SKILL.md`.
- [minor] Step 1 is out of date: `skill/kuba-commit-message` already exists, and the earlier version of this plan is already merged into `main`. Fix: switch to the branch and bring it up to date with `main`.
- [minor] Step 8 does not say which repository gets the PR. `origin` is `codenroll-it/rezerwo-ai-toolkit`, while the issue and `CONTRIBUTING.md` point to `jploskonka/rezerwo-ai-toolkit`. The eval also needs `ANTHROPIC_API_KEY` in the target repository. Fix: name the target. Commit, push and PR are the user's actions in the delivery flow.

## What is good
- All sections are present and the steps are in a sensible order.
- The `mini-app` fixture, the `impl-t201` and `impl-t202` patches, the T-201 and T-202 tickets, `percentOf`, `assertWeeklyLimit` and `Booking` exist.
- The skill now reads the matching ticket for the reason only, so both rubrics can be met and what changed still comes from the code.
- The `impl-t201` and `impl-t202` rubrics each check that the message follows the code where the plan in the diff says otherwise.
- The scope matches the issue: two new files, no Bash, an allowed specification host and two eval cases.
- The `run-eval` label discrepancy is correct: `skill-check.yml` runs on PR open and push.
