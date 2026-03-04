# git-rev-run

Run a script across git revisions, capture outputs.

```
git-rev-run script.py HEAD~5..HEAD
```

## What it does

Given a script and a set of git refs, `git-rev-run` extracts the script at each revision, runs it, and emits JSONL to stdout: one JSON object per revision with `{sha, short_sha, subject, stdout, stderr, exit_code}`.

That's it. No diffing, no analysis, no formatting opinions. It's a runner, not an analyzer.

## Requirements

- bash 4.4+ (`brew install bash` on macOS)
- jq
- git

Executor defaults to `uv run` for `.py` files. Override with `GIT_REV_RUN_EXECUTOR`.

## Architecture

Three steps, each independent and composable:

1. **Ref selector** — Given a file path, produce a list of git refs where that file changed. Input: path + optional filter (range, tag pattern). Output: ordered list of `(sha, short_sha, subject)`.

2. **Extractor** — Given a ref + path, extract the file at that revision to a temp directory. Preserves the original filename (important for `uv run` extension detection).

3. **Runner** — Given a script path + executor + env/args, run it and capture stdout, stderr, exit code separately.

## Composing with Unix tools

Comparison, normalization, and presentation are separate concerns — use the tools that already exist.

```bash
# Run across refs, diff consecutive stdout
git-rev-run script.py HEAD~3..HEAD \
  | jq -sr '[.[].stdout] | . as $a | range(1; length) | {"left": $a[.-1], "right": $a[.]}'

# Check if all versions produce identical stdout
git-rev-run script.py v1.0..v2.0 \
  | jq -s '[.[].stdout] | unique | length == 1'

# Find versions where the script failed
git-rev-run script.py --all \
  | jq 'select(.exit_code != 0) | {ref: .short_sha, subject, exit_code}'
```

## Real-world example

This tool was born from a need to verify a Grafana log-analysis script across its commit history — "did all versions of this report produce the same results?"

```bash
cd /path/to/ops-tools

# Run every version of the report script against live Loki data
GRAFANA_TOKEN=$(pass show work/dodo/grafana/claude-read-only-token) \
  git-rev-run grafana/failed_pdf_report.py

# Compare user counts across versions
GRAFANA_TOKEN=$(pass show work/dodo/grafana/claude-read-only-token) \
  git-rev-run grafana/failed_pdf_report.py \
  | jq '{ref: .short_sha, users: (.stdout | fromjson | length)}'

# Extract just emails, check if all versions agree
GRAFANA_TOKEN=$(pass show work/dodo/grafana/claude-read-only-token) \
  git-rev-run grafana/failed_pdf_report.py \
  | jq -r '.stdout | fromjson | [.[].email] | sort | unique'

# Restrict to a specific commit range
GRAFANA_TOKEN=$(pass show work/dodo/grafana/claude-read-only-token) \
  git-rev-run grafana/failed_pdf_report.py 944a7b0..HEAD
```
