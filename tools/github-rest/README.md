# github-rest

`rest.py`: the pull-request operations the delivery skills need ([`create-pr`](../../skills/create-pr/), [`autoreview`](../../skills/autoreview/), [`ship-it`](../../skills/ship-it/), `lgtm`, `yolo`), over GitHub's REST API, printing the same JSON shapes `gh pr view --json`, `gh pr checks` and `gh run list --json` print. Its sibling `utils.py` makes the GitHub calls and turns GitHub's rendered HTML back into text; install the two files together.

```
python3 tools/github-rest/rest.py pr-for-branch [branch]
python3 tools/github-rest/rest.py pr-view [number]
python3 tools/github-rest/rest.py pr-create --title-file T --body-file B [--base master]
python3 tools/github-rest/rest.py pr-edit N [--title-file T] --body-file B
python3 tools/github-rest/rest.py pr-ready|checks|runs [number]
python3 tools/github-rest/rest.py threads|comments|reviews [number] [--visible]
python3 tools/github-rest/rest.py wait-checks [number] [--head SHA]
python3 tools/github-rest/rest.py resolve-thread N ROOT_COMMENT_ID
python3 tools/github-rest/rest.py request-reviewers N login...
python3 tools/github-rest/rest.py pr-merge N HEAD_SHA
```

## Why

The same skills run in two places: a developer's laptop, where `gh` talks to GitHub directly, and Claude Code cloud sessions, which reach GitHub through Anthropic's git proxy. That proxy refuses GraphQL, so `gh pr ...` and `gh api graphql` fail there while plain REST works; it adds REST routes for the three operations GitHub only offers in GraphQL (review-thread state, resolving a thread, marking ready for review). Rather than teach every skill two code paths, this script picks the route and normalizes the output, so a skill reads `state: MERGED`, `mergeable: UNKNOWN` or a thread's `isResolved` the same way wherever it runs.

## Details worth keeping

- **Linked issues.** `linked_issue_numbers` is the one parser of the PR description convention (one `Fixes #N` or `Part of #N` line per issue). A line counts only when it declares the link, after an optional list marker, bold or colon; the same words inside a sentence, a quote or a parenthesis ("this does not fix #N") do not. The [issues-in-progress](../../ci-agents/issues-in-progress/) workflow reuses it.
- **Merges are pinned.** `pr-merge` sends the head SHA the caller checked, so GitHub refuses the merge if anything was pushed after the review. Only a merging skill runs it, on the developer's explicit go: `yolo` does, and `lgtm` pins its `gh pr merge` the same way.
- **The wait is one command with caps.** An agent told to wait for CI writes a shell loop, and those loops break on quoting or never end. `wait-checks` polls every 30 seconds, gives CI 60 minutes and then the review bot 6 more, rides out two failed polls in a row, and exits with a code per outcome: finished, head moved, CI too slow, review still pending, CI never registered, or a conflict with the base that keeps CI from starting. Its last line names the checks that failed, because agents read the tail.
- **Finished takes proof that CI started.** GitHub registers a head's runs a few seconds after a push, so an empty list of checks is not a green one. The wait reports a head as finished only after two quiet polls in a row that include the run of a workflow every PR triggers.
- **Only what tests the change holds the wait.** Runs started by a review or a comment are left out with their jobs' checks, and a preview deployment gets its own role: the wait does not end on it, while the image builds beside it stay CI.
- **`--visible` gives review text as a person sees it.** An HTML comment or an invisible character in a comment is a place to hide instructions from the reviewer and not from the agent. With the flag, bodies come from GitHub's own rendering, back in Markdown's shape (a quoted or struck "LGTM" never reads as a plain one), and what was left out is counted on stderr, unquoted.
- **Pages are requested by number.** `gh api --paginate` follows links to `repositories/{id}/...` URLs, which the proxy refuses.
- **Thread IDs are never cached.** Resolving a thread looks up its GraphQL node at resolve time, since node IDs change as threads move.
- **The proxy's thread shape was probed, not documented.** The root comment is the listed comment that replies to nothing, because the order of `comment_ids` was never observed with replies; the tests cover a reply listed before its root.

## Wiring it up

`is_cloud_session` reads `CLAUDE_CODE_REMOTE`, which Claude Code sets in its cloud sessions, and `PROXY_ROUTE` is `ccr`, the path segment its proxy serves the extra routes under. If your cloud sessions reach GitHub directly, you only need the normalization, and every call can take the local path.

For `wait-checks`, set the constants marked `TODO` at the top of `rest.py`: your review bots' check and run names (as published, those of [bob-review-agent](https://github.com/alexandrosandre/bob-review-agent)), the preview workflow and its deploy job, and `CI_WITNESS_WORKFLOW`, a workflow that runs on every pull request with no path filter. For `--visible`, list in `WORKFLOW_TAGS` (`utils.py`) the hidden tags your own workflows open their comments with, so they are not reported as hidden text.

## Tests

`tests/` covers, on synthetic payloads, the normalization (merged state and mergeability, the linked-issue rule, check and run states, proxy and GraphQL threads giving identical output, root-comment detection, remote URL parsing), pagination, every outcome of the wait and its caps, failed and hung reads, and the visible text: hidden comments and characters counted, structure kept, and only a workflow's own tag exempt.
