# pr-review

A Paradev agent reviews every pull request, on open and on each push, and posts:

- **Inline comments** on the reviewed commit, rated `P0`, `P1` or `P2`, each with a prompt an agent can use to fix it.
- **One summary comment**, edited in place: a confidence score out of 5, the open findings, and what the pull request does.
- **A `Paradev Review` check** on that exact commit: success at 5/5, failure below, with the score as its title.

On a later push, a fixed finding has its thread resolved and leaves the summary. One that is still there keeps its original thread.

The agent does the reviewing. `skills/pr-review/scripts/review.mjs` does all the posting, so the format and the score are the same on every run. The score comes from the findings: 5 with none, 4 with only `P2`s or a single `P1`, one lower for each further `P1`, 0 with any `P0`.

## Set up

You need the `paradev` CLI signed in, GitHub connected in Paradev, and a cloud environment for the repository.

### 1. Add the skill to your repository

```bash
mkdir -p .claude/skills
cp -r path/to/this/repo/skills/pr-review .claude/skills/pr-review
git add .claude/skills/pr-review && git commit -m "Add the pr-review skill"
```

Merge that to your default branch. The skill then travels with the code: each run picks it up from the checkout, and you can change it in a pull request like anything else. For agents that read `.agents/skills`, copy it there as well.

### 2. Create the automation

Find the ids:

```bash
paradev automations trigger-options --group github   # the repository's id
paradev environments list                             # the environment's id
```

Put the repository id in `automation/triggers.json` in place of both `REPOSITORY_ID`s, then:

```bash
paradev automations create \
  --name "PR review" \
  --triggers-file automation/triggers.json \
  --environment <environment-id> \
  --machine-size small \
  --agent claude \
  --prompt-file automation/prompt.md
```

Check it landed with `paradev automations get <id>`: the `triggers` array should hold both.

The environment's repository must be the one the triggers watch. If it is another, the run starts on the default branch and never sees the pull request's code.

### 3. Try it

Open a pull request. The `Paradev Review` check shows as in progress once the run has started; the review follows in about two to seven minutes, depending on the size of the diff. `paradev automations logs <id>` lists the runs.

### 4. Gate on it

Make `Paradev Review` a required check in branch protection. Anything else that waited on a review score can read the check for the commit:

```bash
gh api "repos/OWNER/REPO/commits/$SHA/check-runs?check_name=Paradev%20Review" \
  --jq '.check_runs[0] | {conclusion, title: .output.title}'
# {"conclusion":"success","title":"5/5 · no findings"}
```

The summary comment carries the same thing for anything that parses comments:
`<!-- paradev_review_state:{"score":5,"sha":"…","reviews":2} -->`.

## Coming from Greptile

- **Rules**: `.greptile/config.json`, `.greptile/rules.md` and `greptile.json` are read as they are, at the commit under review. Nothing to migrate. `.paradev/review.md` is the native place for instructions, and `AGENTS.md` / `CLAUDE.md` are read too.
- **The 5/5 gate**: replace a job that polls the summary comment and matches a commit SHA with the required check above. It is already tied to the commit.
- **Stale findings**: the summary lists only what is open at the reviewed commit.
- **Running both for a while**: pass `--check-name "Paradev Review (shadow)"` in the prompt's instructions and leave the check not required, then compare.
- **Drafts and bots**: a draft is reviewed when it is marked ready; pull requests opened by bots such as Dependabot are skipped. Both still start a run, which stops at once.

## Good to know

- **Who posts**: comments come from the automation owner's GitHub account. Own the automation from a shared account if reviews should not look like one person's. The check appears under the Paradev app.
- **Two pushes close together**: each starts a run; one reviews the latest commit and the other stands down.
- **A lower bar**: tell the agent in the prompt to post with `--allow-p2`, and reviews with nothing worse than `P2`s pass the check. `--pass-score 4` is looser: it also passes a single `P1`.
- **A run that dies**: if a run stops before it can post, the check stays in progress and says so. With the check required, that pull request waits until a new push, or until any agent is asked to review it again 20 minutes or more later.
- **By hand**: ask any agent to "review this PR with the pr-review skill". It posts the same way. `--dry-run` writes the result to files instead.
- **Requirements for the script**: `gh` signed in with write access, `git`, Node 18+. The check needs a GitHub App token, which a Paradev cloud workspace has; with a personal access token the comments still post and the check is skipped.

The full method and every option are in [`skills/pr-review/SKILL.md`](skills/pr-review/SKILL.md).
