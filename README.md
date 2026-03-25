# Claude Dogfood Review — GitHub Action

A GitHub Actions workflow that runs automated dogfood testing on Vercel preview deployments using the Claude API. Triggered by a `/dogfood` comment on any PR, Claude drives a real browser to test the parts of your app affected by the PR's changes, then posts a structured report with screenshots back to the PR.

**This is a template.** It's designed to be copied and adapted — the prompt, trigger, auth flow, and reporting can all be modified to fit your stack and testing needs.

## Why the Claude API and not Claude Code's interactive mode

Claude Code's interactive (conversational) mode is intended for human developers and is not licensed for automated or scripted use. This workflow instead invokes Claude Code's **headless print mode** (`claude -p`), which is explicitly designed for non-interactive, automated contexts and calls the Claude API directly using your `ANTHROPIC_API_KEY`. This is the correct and permitted way to drive Claude programmatically in CI.

## How it works

1. Comment `/dogfood` on a pull request
2. The workflow resolves the PR's head SHA and waits for the Vercel preview deployment to become ready (up to 9 minutes)
3. Claude runs via `claude -p` (headless API mode):
   - Reads `git diff origin/main` to understand what changed
   - Drives `agent-browser` (Playwright/Chromium) to authenticate and test the affected parts of the app
   - Writes a structured report and screenshots to `dogfood-output/`
4. Artifacts are uploaded (retained 14 days) and a comment is posted to the PR with the full report and inline screenshots

## Setup

### 1. Add the workflow file

Copy the `action` file to `.github/workflows/dogfood.yml` in your repository.

### 2. Configure GitHub Secrets

| Secret | Required | Description |
|--------|----------|-------------|
| `ANTHROPIC_API_KEY` | Yes | Claude API key — [console.anthropic.com](https://console.anthropic.com) |
| `PREVIEW_TEST_USER_EMAIL` | Yes | Email for the test account used during browser testing |
| `PREVIEW_TEST_USER_PASSWORD` | Yes | Password for the test account |

### 3. Required permissions

The workflow needs these repository permissions (already declared in the action file):

```yaml
permissions:
  pull-requests: write   # post the review comment
  deployments: read      # poll for Vercel preview URL
  contents: read         # checkout and diff
```

## Usage

On any open pull request, add a comment containing `/dogfood`:

```
/dogfood
```

Claude will pick up the PR diff, navigate to the Vercel preview, and test the relevant flows. When done, it posts a comment like:

> ## 🐕 Claude Dogfood Review
>
> _...structured report..._
>
> <details><summary>📸 Screenshots (N)</summary>...</details>
>
> 📁 **Download Full Artifact**
>
> ---
> 🔗 Preview URL: https://your-app-preview.vercel.app
> 🔧 View workflow run

## Dependencies

The workflow installs these tools at runtime:

- [`agent-browser`](https://www.npmjs.com/package/agent-browser) — browser automation tool
- Playwright Chromium — headless browser
- [`@anthropic-ai/claude-code`](https://www.npmjs.com/package/@anthropic-ai/claude-code) — Claude Code CLI (used in headless `-p` mode only)

## Customizing for your stack

This workflow is intentionally a starting point. Common things to adapt:

- **Prompt** — the `claude -p` prompt tells Claude what to test and how to log in. Update the credentials block, the testing focus, and any app-specific context for your product.
- **Auth** — the template uses email/password login via environment variables. If your app uses OAuth, magic links, or a different auth provider, adjust the prompt and any pre-auth setup steps accordingly.
- **Trigger** — currently fires on `/dogfood` PR comments. You can change this to run automatically on every PR, on a schedule, or on any other GitHub event.
- **Preview URL** — the Vercel polling logic assumes GitHub deployment statuses. If you use a different hosting provider (Netlify, Railway, Render, etc.), replace that step with whatever mechanism exposes your preview URL.
- **Report format** — the `/dogfood` skill writes `dogfood-output/report.md`. You can swap in a different skill or adjust the prompt to produce whatever output structure suits your workflow.

## Notes

- The Claude step has a 60-minute timeout to accommodate complex testing sessions
- Screenshots are committed to a `dogfood-screenshots/pr-{number}` branch and embedded inline in the PR comment via `raw.githubusercontent.com` URLs (capped at 20). GitHub has no token-accessible API for attaching images to comments — the browser upload flow requires a session cookie.
- Raw Claude JSON output is included in the artifact alongside the report for debugging
- If `dogfood-output/report.md` is not found, the workflow falls back to extracting the last assistant message from the raw Claude output
