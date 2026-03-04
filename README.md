# git-rev-run

Run a script across git revisions, capture outputs.

```
git rev-run script.py HEAD~5..HEAD
```

## What it does

Given a script and a set of git refs, `git-rev-run` extracts the script at each revision, runs it, and emits structured output: `(ref, stdout, stderr, exit_code)` for each.

That's it. No diffing, no analysis, no formatting opinions. It's a runner, not an analyzer.

## Architecture

Three steps, each independent and composable:

1. **Ref selector** — Given a file path, produce a list of git refs where that file changed. Input: path + optional filter (range, tag pattern, `--all`). Output: ordered list of `(ref, short_msg)`.

2. **Extractor** — Given a ref + path, produce a runnable temp file. Input: ref, path. Output: path to temp file. (The `git show ref:path > tmpfile` step. Needs cleanup.)

3. **Runner** — Given a script path + env/args, execute it and capture stdout, stderr, exit code separately. Input: script path, env dict, args. Output: `{stdout, stderr, exit_code}`. (This is where `uv run` lives, but could be any executor.)

## Composing with Unix tools

Comparison, normalization, and presentation are separate concerns — use the tools that already exist.

```bash
# Run across refs, normalize with jq, diff consecutive outputs
git rev-run script.py HEAD~3..HEAD \
  | jq -r '.[] | .stdout' \
  | diff <(sed -n '1p') <(sed -n '2p')

# Check if all versions produce identical output
git rev-run script.py v1.0..v2.0 \
  | jq '[.[] | .stdout] | unique | length == 1'

# Find the first version where output changed
git rev-run script.py --all \
  | jq -r '.[] | select(.exit_code != 0) | .ref'

# Project specific fields before comparing
git rev-run report.py abc123 def456 HEAD \
  | jq '.[] | .stdout | fromjson | [.[] | {email, pids}]'
```
