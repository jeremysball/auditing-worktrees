# auditing-worktrees

Suppose you merge `feature` into `main` and leave the worktree where it is.
A few days later you open that directory and add a file.

Git still lists `feature` as merged. Is there a copy of that file
anywhere else?

| Same branch, same commits | Audit result |
| --- | --- |
| Clean and idle for three days | `safe-to-clean` |
| Added `new-note.txt` and left it untracked for three days | `needs-triage` |
| Touched that same file just now | Omitted as active |

The second run reported `merged, but 1 uncommitted file(s) would be lost`.
The file was only in the worktree. Neither branch had a copy.

The example uses a disposable repository with timestamps set to simulate
three days of inactivity. By default, the audit leaves out
work it considers active within the last two hours.

## Run the report

On Linux, use Bash 4 or newer, Git, GNU coreutils and
[`fd`](https://github.com/sharkdp/fd).

```bash
git clone https://github.com/jeremysball/auditing-worktrees.git
cd auditing-worktrees
./bin/audit-worktrees.sh /path/to/workspace
```

Point it at a directory containing repositories or at a single repository.
It looks one level down. Add `--no-content` to skip the comparison of
unmerged changes against the base branch.

The report uses local Git data. It doesn't fetch, remove worktrees or
delete branches. Check the files in a worktree before you decide to
remove it.

[How the audit classifies branches and handles cleanup](SKILL.md)
