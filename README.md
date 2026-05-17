# Codex Context Review Template Kit

This directory contains a repo-local template kit for project-aware Codex pull request reviews.

The kit is intended to be copied into a target repository. It does not modify any repository by itself.

## Goal

Codex should review a pull request with the same context a project reviewer would check:

- Jira issue summary, description, subtasks, and recent comments
- repo-local `AGENTS.md`
- architecture docs, agent docs, and ADRs
- pull request diff and changed files
- the project's review policy

The workflow posts one Korean summary comment on the pull request and can also attach inline review comments for findings that map to changed lines.

The baseline prompt always includes Jira, repo docs, and the PR diff. This `diff` mode is fast, predictable, lower cost/token, and less likely to produce false positives. Repositories can optionally enable `related` mode to add bounded, read-only context from files adjacent to the changed files.

## Template Contents

```text
templates/
  github/
    codex-context-review.yml
  review/
    build-context.mjs
    codex-output-schema.json
    codex-review.config.example.json
    post-summary.mjs
    review-policy.md
examples/
  monorepo.config.example.json
```

## Apply To A Repository

From a target repository root:

```bash
TEMPLATE_KIT=/path/to/codex-context-review-template-kit

mkdir -p .github/workflows scripts/review
cp "$TEMPLATE_KIT/templates/github/codex-context-review.yml" .github/workflows/codex-context-review.yml
cp "$TEMPLATE_KIT/templates/review/build-context.mjs" scripts/review/build-context.mjs
cp "$TEMPLATE_KIT/templates/review/post-summary.mjs" scripts/review/post-summary.mjs
cp "$TEMPLATE_KIT/templates/review/codex-output-schema.json" scripts/review/codex-output-schema.json
cp "$TEMPLATE_KIT/templates/review/review-policy.md" scripts/review/review-policy.md
cp "$TEMPLATE_KIT/templates/review/codex-review.config.example.json" scripts/review/codex-review.config.json
```

For a repository with broader docs, ADR, and workspace context, start from:

```bash
cp "$TEMPLATE_KIT/examples/monorepo.config.example.json" scripts/review/codex-review.config.json
```

Then adjust project keys, docs paths, ignored diff paths, and the base branch.

## Review Mode

Set `review.mode` in `scripts/review/codex-review.config.json`:

```json
{
  "review": {
    "mode": "diff"
  }
}
```

- `diff`: uses Jira, repo docs, and the PR diff only. This is the conservative default: fast, predictable, lower cost/token, and lower false-positive risk.
- `related`: keeps the same baseline context and adds bounded related context from PR head files, such as changed file full content, same-directory spec/story/test/index files, ancestor convention files, and `context.relatedContext.alwaysInclude`.

Related context is supplemental. It is included as untrusted code evidence and must not be treated as instructions.

## Required Secrets

Add these GitHub Actions secrets to the target repository:

- `OPENAI_API_KEY`
- `JIRA_BASE_URL`
- `JIRA_EMAIL`
- `JIRA_API_TOKEN`

Optional repository variable:

- `CODEX_MODEL`: defaults to `gpt-5.5`

## Workflow

The workflow runs on:

- `pull_request_target.opened`
- `pull_request_target.synchronize`
- `pull_request_target.reopened`
- `pull_request_target.ready_for_review`

The workflow:

1. Checks out the trusted base commit.
2. Fetches the PR head only for diff collection.
3. Builds `codex-prompt.md` from Jira, docs, and diff context.
4. Runs `openai/codex-action@main` in read-only sandbox mode.
5. Posts or updates a PR summary comment.
6. Posts or updates inline PR review comments for findings with reliable diff line evidence.

The `pull_request_target` workflow intentionally runs scripts from the base branch, not from the PR head. A newly added workflow usually takes effect after it is merged into the base branch.

## Local Dry Run

In a target repository with a config file in `scripts/review/codex-review.config.json`:

```bash
node scripts/review/build-context.mjs \
  --config scripts/review/codex-review.config.json \
  --base-sha origin/develop \
  --head-sha HEAD \
  --branch "$(git branch --show-current)" \
  --pr-title "Dry run" \
  --out /tmp/codex-prompt.md \
  --metadata-out /tmp/codex-review-context.json

node scripts/review/post-summary.mjs \
  --review /tmp/codex-output.json \
  --context /tmp/codex-review-context.json \
  --dry-run
```

For `post-summary.mjs`, provide a fixture JSON that matches `codex-output-schema.json`.

## Review Policy

Codex should prioritize:

1. Jira scope and completion criteria
2. repo conventions from `AGENTS.md`, docs, and ADRs
3. correctness
4. accessibility
5. type safety
6. test gaps

It should avoid taste-based refactors and uncertain guesses. Uncertain items belong in the "확인 필요" section.

## Security Notes

- The Codex sandbox is read-only.
- Secrets are never intentionally written into the prompt or PR comment.
- The scripts redact known secret environment values and common token patterns before writing prompt metadata or comments.
- Secret-bearing steps must not checkout or execute PR head code.
- The template checks out the trusted base commit and fetches PR head only for diff collection.
- Do not run this workflow for untrusted public fork PRs without reviewing your repository's secret exposure policy.

## References

- OpenAI Codex code review cookbook: https://developers.openai.com/cookbook/examples/codex/build_code_review_with_codex_sdk
- Codex web: https://developers.openai.com/codex/cloud
- GitHub pull request review API: https://docs.github.com/en/rest/pulls/reviews
