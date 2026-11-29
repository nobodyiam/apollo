# PR Steward

PR Steward runs on the default branch of this fork. It receives `source_repository` and `source_run_id` through `workflow_dispatch`, then fetches the original review or CI run and the current upstream PR. It can answer in the review thread, commit a correction to the original fork branch, rerun an infrastructure failure once, or ask the author for a decision or final review.

## Pilot policy

Change `policy.json` here to select the upstream repository, base branch, five-PR limit, maximum diff size, CI workflows and required checks. The pilot label records enrollment, including closed PRs. The allowed file paths are in `events.py`. The instructions for deciding whether to skip, answer, fix or hand off are in `prompt.md`. These changes take effect on this fork's default branch. The receiving repository and the PR author are derived from the running fork and its owner.

Create upstream feature branches from the upstream base. For this checkout, run `git fetch apollo` and `git switch --no-track -c my-feature apollo/master`, then push the feature branch to `origin`. This keeps the fork's own controller commits out of the upstream feature PR.

## Setup

1. Enable Actions in the fork and merge this controller into its default branch. Create a `pr-steward-publisher` environment in the fork and restrict deployments to that branch.
2. Give a dedicated GitHub App access to the upstream Apollo repository. For reading it uses **Contents**, **Checks**, **Commit statuses**, and **Issues** (read). It uses **Pull requests** (write) to reply and label PRs, and **Actions** (write) to rerun failed upstream CI. Store the app ID as the fork variable `PR_STEWARD_APP_ID` and its private key as the fork environment secret `PR_STEWARD_APP_PRIVATE_KEY`. The workflow issues separate short-lived read and publication tokens. The actor on public replies is the App's bot.
3. Add a write-enabled deploy key to this fork and store the private key as `PR_STEWARD_FORK_SSH_KEY` in the fork environment. The publisher checks the expected parent commit before pushing to the enrolled feature branch. The default fork Actions token is used for redispatching an interrupted assessment.
4. Store `OPENAI_API_KEY` as a fork Actions secret. The Codex job receives the review evidence in an artifact and returns a proposed action. Publication happens in a separate job with the upstream and fork credentials.
5. Set the fork variable `PR_STEWARD_ENABLED` to `true`. Register the fork and `pr-steward.yml` with the upstream PR event forwarder. Its dispatch token only needs **Actions: write** on this fork. Turn the fork variable off to pause the pilot.

To replay a missed event, run **PR Steward** on the fork's default branch and provide the upstream repository and the original **PR event signal** or CI run ID. An edit or a newer commit causes a fresh assessment before publication.

Run `python3 -m unittest discover -s scripts/pr-steward -v` for the routing, review, publication and concurrent push tests.
