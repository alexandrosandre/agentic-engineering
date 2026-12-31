# create-pr

**What.** Merges the default branch, then opens a draft PR with a scoped title, a structured description and the linked issues — or, on a branch that already has an open PR, regenerates its title and description in place.

**Why.** The PR description seeds the squash commit and is read cold by two readers who need different things: a teammate who does not read code decides whether the team wants the change and its risks, and the code reviewers judge whether it is correct. It is written for both, in that order, so the teammate never digs through the reviewers' material:

- **The opening is in plain words**, in four GitHub alert boxes: what changes and how it works, why, the decisions only a person can make (each with its options and a recommendation), and the side effects. Checklists follow for what to do before and after merging, and for what was checked and what was not; a person can tick them on the page.
- **Everything a code reviewer needs sits in one collapsed block**: the implementation, the design choices and what they rejected, each check with its command and result, the Risk section when a risk review produced one, and what is out of scope.
- Migration, infrastructure and deploy-order sections are regenerated from the current diff on every run, so a changed diff never leaves stale deploy steps behind; earlier decisions, a person's own prose and the boxes they ticked are carried over.
- Agents never address the description to anyone or suggest reviewers. Involving people is the author's call.
- Generated text goes through files, never inline shell strings, where backticks and apostrophes break or execute.

Re-running it on an open PR is how a PR whose scope grew gets its description refreshed before merge.

**How it fits.** Step 3 of `/ship-it` and `/ship-it-lite`, used by `/lgtm`, `/yolo` and `/prototype`. See the [skills catalog](../README.md#the-delivery-pipeline).

**Wire up.** `gh` authenticated, or [`tools/github-rest/`](../../tools/github-rest/) where a cloud sandbox refuses `gh pr`. Define your title scopes and the regex that checks them (one scope per top-level area of your repository).
