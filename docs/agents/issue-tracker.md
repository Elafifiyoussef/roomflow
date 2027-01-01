# GitHub Issues

Track issues and specs in GitHub Issues for `Elafifiyoussef/roomflow`. Pass `--repo Elafifiyoussef/roomflow` to `gh issue` commands.

- Publish an issue or spec with `gh issue create --title "<title>" --body-file <path>`.
- Fetch a ticket with `gh issue view <number> --json number,title,body,labels,comments`.
- List tickets with `gh issue list --state open`. Add `--label` when filtering by label.
- Link implementation tickets with `gh issue edit <parent> --add-sub-issue <child>`.
- Record dependencies with `gh issue edit <child> --add-blocked-by <blocker>`. A ticket is unblocked when all its blockers are closed.
- If native links are unavailable, record `Part of #<parent>` or `Blocked by: #<blocker>` in the ticket body.
- Add comments with `gh issue comment <number> --body-file <path>`. Use `gh issue edit` to update labels and `gh issue close <number>` to close a ticket.

**PRs as a request surface: no.**
