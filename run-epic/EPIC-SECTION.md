# Template: "Running this epic"

The section of an epic's spec that `/run-epic` reads at every start. Every item is required; write "none" where an item does not apply.

```markdown
## Running this epic

- **Epic issue:** #<number>
- **Epic branch:** `<branch>`. Ticket branches fork from it and merge back into it.
- **Return point:** tag `<tag>`, the default branch as it was before the epic.

### Tickets

| Ticket | Title | Blocked by |
|---|---|---|
| #<n> | <title> | <#n, or none> |

### Epic gate

Run before every pull request, at the tip that will be pushed.

| Check | Command | Applies from |
|---|---|---|
| <name> | `<command, runnable from the repo or worktree root>` | <first ticket, or the ticket that creates it> |

### Protected paths

Files no checkpoint may change:

- `<path or glob>` (from <ticket> on)

### Merge points

The epic branch is merged into the default branch after: #<n>, #<n>.

### Reserved decisions

Always the developer's, whatever else is written:

- <decision>

### Open items

Questions the work will raise, to be decided by the developer when each comes up:

- <item>
```
