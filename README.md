# 🪶 Nitpick

Free, open-source AI code reviewer. It reads your pull request, looks for **real bugs and security issues**, and checks whether the change actually does what the linked issue or PR description says. No style nitpicks.

Use it as a **local CLI** before you push, or as a **GitHub Action** that reviews every PR.

## Features

- **Finds real problems**: bugs, security issues and logic errors. It skips formatting and style opinions.
- **Checks intent**: reads the PR description and linked issue, then judges whether the diff addresses them. If it doesn't, Nitpick says so.
- **Respects CI**: it only approves when every other required check has passed. If a check is failing or still running, it posts a comment instead of an approval.
- **Bring your own model**: defaults to GitHub Models (no extra key needed), or use Gemini, Groq, OpenRouter or a local Ollama.
- **Free and open source**: MIT licensed.

## Quick start (CLI)

Run it from inside a git repository:

```bash
npx nitpick-cli --base main
```

This reviews the diff between your current branch and `main`.

By default the CLI uses GitHub Models with your `GITHUB_TOKEN`. To use another provider, see [AI providers](#ai-providers).

## GitHub Action

Add `.github/workflows/nitpick.yml`:

```yaml
name: Nitpick

on:
  pull_request_target:
    types: [opened, synchronize, reopened, edited]
  workflow_run:
    workflows: ["CI"]
    types: [completed]

permissions:
  contents: read
  pull-requests: write
  checks: read

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: NitpickCode/Nitpick@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

> See `action.yml` for the full list of inputs.

### How the review is decided

| Situation | Review posted |
| --- | --- |
| Nitpick finds problems | `COMMENT` (and the check fails) |
| Diff doesn't address the linked issue or description | `COMMENT` (and the check fails) |
| Another check has failed | `COMMENT`, naming the failed checks |
| Another check is still running | `COMMENT`, saying it's waiting on CI |
| No findings, intent matches, all other checks green | `APPROVE` |

The `workflow_run` trigger re-runs Nitpick when CI finishes, so a PR that was waiting can be approved once everything is green.

### Security note

Because the workflow uses `pull_request_target`, it has access to secrets. **Never add a step that checks out or runs code from the PR branch.** Nitpick only reads the diff through the GitHub API, and it should stay that way.

## AI providers

Nitpick defaults to **GitHub Models** using `GITHUB_TOKEN`, so it works without any extra setup. To use something else, set an OpenAI-compatible base URL and key:

| Variable | Purpose |
| --- | --- |
| `AI_BASE_URL` | Base URL of an OpenAI-compatible API |
| `AI_API_KEY` | API key for that provider |

Works with Gemini, Groq, OpenRouter, or a local Ollama (for example `http://localhost:11434/v1`).

```bash
AI_BASE_URL=http://localhost:11434/v1 AI_API_KEY=ollama npx nitpick-cli --base main
```

In GitHub Actions, store the key as a repository or organisation secret and pass it through the workflow's `env`.

## Making approvals count (optional)

GitHub doesn't count approvals from a GitHub App towards **required reviews**. If you want Nitpick's approval to satisfy a branch rule, give it a normal user account:

1. Create a clearly labelled bot account (for example `nitpick-ai`) with 2FA and an email you control.
2. Add it as a collaborator (or org member) with **Write** access to your repo.
3. From that account, create a **fine-grained personal access token** scoped to your repo only, with:
   - Pull requests: **Read and write**
   - Contents: **Read-only**
4. Set an expiry date and save the token as a secret, for example `NITPICK_REVIEW_TOKEN`.
5. Pass it to the action:

   ```yaml
   with:
     review-token: ${{ secrets.NITPICK_REVIEW_TOKEN }}
   ```

The token is only used to submit the final approval. If it's missing or expired, Nitpick falls back to posting a comment and logs a warning.

**Use a tightly scoped token.** It can approve pull requests, so limit it to the repos that need it and rotate it regularly. For anything risky, keep a required human review as well.

## Using the GitHub App

Nitpick can also post reviews as a GitHub App (**Nitpick-Bot**). Create the App, install it on your repo, and add its credentials as secrets:

| Secret | Value |
| --- | --- |
| `NITPICK_APP_ID` | The App's ID |
| `NITPICK_PRIVATE_KEY` | The App's private key (`.pem` contents) |

Reviews from an App appear with a **Bot** badge, but don't count towards required approvals. See [Making approvals count](#making-approvals-count-optional).

## Development

```bash
git clone https://github.com/NitpickCode/Nitpick.git
cd Nitpick
npm ci
npm run typecheck
npm run build
```

The Action runs from the bundled output in `dist/` (built with `@vercel/ncc`). **Rebuild and commit `dist/` after changing source code**, because CI checks that it's in sync.

Built with TypeScript on Node 20.

## Contributing

Contributions are welcome. Please:

- Open an issue first for larger changes.
- Make sure `npm run typecheck` and `npm run build` pass, and that `dist/` is rebuilt and committed, before pushing.
- Sign the CLA when the CLA bot comments on your first PR.

## Licence

[MIT](LICENSE)
