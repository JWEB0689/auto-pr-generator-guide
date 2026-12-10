# Build an Automated GitHub Pull Request Generator

A step-by-step guide and drop-in template for building a **zero-dependency GitHub Actions Auto-PR generator** that opens **draft Pull Requests** automatically from:

- **GitHub Issues** — when an issue is opened with or labeled `auto-pr`.
- **Failed Workflow Runs** — when a watched CI workflow fails.
- **Manual Runs** — triggered on demand from the **Actions** tab with an issue number or failed run ID.

Works out of the box with **Gemini** (`GEMINI_API_KEY`) or any OpenAI-compatible API endpoint (OpenAI, OpenRouter, Ollama, etc.).

## How It Works

1. **Trigger (`.github/workflows/auto-pr.yml`)**: Listens for `issues` (labeled `auto-pr`), `workflow_run` (`conclusion == 'failure'`), or `workflow_dispatch`. Skips its own runs and `auto-pr/*` branches so it can never loop.
2. **Context Collection (`scripts/auto_pr.py`)**: Uses the built-in GitHub CLI (`gh`) to fetch the issue title/body/comments or the failed job logs (`gh run view <id> --log-failed`, trimmed to the last 12,000 characters).
3. **Relevant File Matching**: Scans `git ls-files` for exact relative paths and unique filenames mentioned in the issue or stack trace (up to 8 files, capped at 4,000 chars each).
4. **Structured Patch Generation**: Sends the problem report, file tree, and matched file snippets to an OpenAI-compatible `/chat/completions` endpoint requesting strict JSON (`{"summary": "...", "changes": [{"path": "...", "content": "..."}]}`).
5. **Safety Checks & Draft PR**: Validates every output path against directory traversal, `.git/`, and `.github/workflows/` (unless `AUTO_PR_TOKEN` is set) before touching disk, commits to `auto-pr/issue-<n>` or `auto-pr/run-<id>`, pushes, and opens (or updates) a **draft PR**.

## Quick Start (Add to Any Repository)

Click **Use this template** above, or copy two files into your repo:

- `.github/workflows/auto-pr.yml`
- `scripts/auto_pr.py`

### 1. Enable Actions PR Creation
In your repository, go to **Settings → Actions → General → Workflow permissions** and enable:
- **Read and write permissions**
- **Allow GitHub Actions to create and approve pull requests**

### 2. Add Your Model API Key
Go to **Settings → Secrets and variables → Actions → Secrets** and add:
- `GEMINI_API_KEY` — your Gemini API key (uses Google's [OpenAI-compatible endpoint](https://aistudio.google.com/docs/openai) and `gemini-2.5-flash` by default).

To use another provider (OpenAI, OpenRouter, etc.), add **Repository Variables** under **Actions → Variables**:

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `GEMINI_BASE_URL` | `https://generativelanguage.googleapis.com/v1beta/openai` | Any OpenAI-compatible `/v1` base URL |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Model name |
| `AUTO_PR_DRAFT` | `true` | Set to `false` to open ready-for-review PRs |

### 3. Set Watched Workflow Names
GitHub Actions `workflow_run` does **not** support wildcards. Edit `.github/workflows/auto-pr.yml` and replace `["CI"]` with the exact `name:` values from the workflows you want to auto-fix:

```yaml
  workflow_run:
    workflows: ["CI", "Build and Test"]
    types: [completed]
```

### 4. (Optional) Allow Fixing `.github/workflows/*` Files
GitHub's default `GITHUB_TOKEN` is blocked from pushing edits to workflow YAML files. Without an extra token, `scripts/auto_pr.py` automatically skips `.github/workflows/*` edits so regular code fixes still succeed.

To let Auto PR repair broken workflow files too:
1. Create a **Fine-grained Personal Access Token** (**GitHub Settings → Developer settings → Personal access tokens → Fine-grained tokens**) scoped only to the repositories you want automated, with:
   - **Contents:** Read and write
   - **Pull requests:** Read and write
   - **Workflows:** Read and write
   - **Issues:** Read-only
   - **Actions:** Read-only
2. Save it as repository secret `AUTO_PR_TOKEN`:
   ```bash
   gh secret set AUTO_PR_TOKEN --repo OWNER/REPO
   ```

## Testing

### Unit Tests (Local)
```bash
python3 -m unittest discover -s scripts -v
```

### Dry Run (No Push, No PR)
Requires `gh auth login` and `GEMINI_API_KEY` in your shell:
```bash
ISSUE_NUMBER=12 python3 scripts/auto_pr.py --dry-run
```

### Live Test in GitHub Actions
- **From an issue:** Add the `auto-pr` label to any issue.
- **Manually:** Go to **Actions → Auto PR → Run workflow** and enter either an `issue_number` or a `workflow_run_id` (use the full numeric ID from the Actions run URL, e.g. `46281501970`, not the short run number).


## Anti-Repeat Safeguards

- **Failure-signature deduplication:** Workflow failures normalize volatile timestamps, hashes, and run IDs into a stable `auto-pr/fix-<hash>` branch. If an open or previously closed (unmerged) PR already exists for that signature, Auto PR skips instead of opening duplicates.
- **Issue circuit-breaker:** Once Auto PR opens a PR for an issue, it adds `auto-pr-attempted` (or `needs-human` if verification fails after retry) and skips repeat triggers unless manually dispatched.
- **Rejected-PR memory:** Recent closed-unmerged `auto-pr/*` PR summaries are fed back into the prompt so the model avoids repeating approaches you already rejected.
- **Root-cause + regression-test prompt & pre-push verification:** Prompts for a root-cause fix with a regression test, validates `.py`/`.json` syntax plus optional `AUTO_PR_TEST_CMD` repo variable, and runs one self-correction pass before aborting if verification fails.

## Safety & Design Notes

- **Draft PRs by default** so a human always reviews before merge.
- **Zero third-party Python dependencies** — runs on standard library Python 3.12 + `gh` CLI (pre-installed on `ubuntu-latest`).
- **Atomic path validation** — if the model outputs any unsafe path (`../`, absolute path, `.git/*`, or `.github/workflows/*` without `AUTO_PR_TOKEN`), nothing is written.
- **Large-file caveat** — `auto_pr.py` writes full file contents returned by the model; for very large files, upgrade `apply_changes` to apply unified diffs.

## License

MIT — see [LICENSE](LICENSE).
