# Contributing to LEGION

How our team uses this repo. For what the project is, see [README.md](README.md).

## One-time setup

1. Accept the collaborator invite and turn on 2FA on your GitHub account.
2. Install Git and set your identity:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   ```
3. Clone the repo **outside** OneDrive or Downloads (for example `C:\dev\LEGION`):
   ```bash
   git clone https://github.com/Aurelius1824/LEGION.git
   ```
4. Install the toolchain listed in the README (CCS, SimpleLink SDK, SmartRF Studio, KiCad) at the **versions the README specifies**.

## The daily workflow

Never work directly on `main`. Every change goes on a branch and merges through a pull request (PR).

```bash
git checkout main
git pull                          # get the latest
git checkout -b fw/ina226-driver  # new branch, named <area>/<description>

# ...do your work...

git add <files>                   # prefer naming files over `git add .`
git status                        # check what you are about to commit
git commit -m "fw: add INA226 driver with calibration restore"
git push -u origin fw/ina226-driver
```

Then open a PR on GitHub. Reviewers are requested automatically from `CODEOWNERS`.

While your branch is open, keep it current:
```bash
git fetch
git merge origin/main             # resolve any conflicts, then commit
```

## Branch names

| Prefix | Use |
|--------|-----|
| `fw/` | firmware (app, CHIRP, tasks, drivers) |
| `rf/` | RF link and driver |
| `hw/` | schematics, PCB, BOM |
| `gui/` | operator GUI and tools |
| `docs/` | documentation |
| `fix/` | bug fixes |

## Commit messages

Short, imperative, prefixed with the area:
`rf: add packet framing for DATA frames`, `hw: move HDC2080 away from regulator`, `docs: update SD2 test plan`.

## Pull requests

- Keep them small and focused: one feature or fix per PR.
- Fill in the PR template, especially **how it was tested**.
- Link the issue (`Closes #12`).
- At least one approval is needed. Address review comments by pushing more commits to the same branch.
- Merges are **squash merges**; the branch is deleted automatically afterward.

## Issues and the project board

- Use the **Task** template for planned work and **Bug report** for problems.
- Set the **label** (area) and **milestone** (SD1/SD2) on every issue.
- Assign yourself when you start. Move the card to *In Progress*, then *In Review* when the PR is open.

## What never goes in Git

- **Secrets.** The operator password lives in `firmware/legionnaire/common/secrets.h`, which is git-ignored. Commit only `secrets.h.example`.
- **Build output**: `Debug/`, `Release/`, `*.out`, `*.o`, `*.bin`, `*.hex`.
- **SysConfig-generated files** (`ti_*_config.*`).
- **KiCad backups and caches** (`*-backups/`, `fp-info-cache`).
- Large PDFs and datasheets. Link them from `docs/references/` instead.

If you accidentally commit a secret, tell the team right away. Deleting it in a later commit does not remove it from history.

## Working with CCS projects

- Import the project from `firmware/legionnaire/` into your own workspace; do not commit your workspace.
- Use the SDK version the README lists. Different versions generate different code.
- Set the node's `CHIRP_ID` and `MAX_PEERS` locally; do not commit one person's node ID as the default.

## Working with KiCad files

KiCad files merge poorly, so **only one person edits a given schematic sheet or the PCB at a time**. Post in the team chat before you start, commit and push when you are done, and pull before beginning again. Tag PCB releases (`pcb-rev-A`) and store the fabrication package in `hardware/fabrication/`.

## Common problems

| Problem | Fix |
|---------|-----|
| Push rejected | Run `git pull` (or `git fetch` and `git merge origin/main`), resolve conflicts, push again |
| Committed to `main` by mistake | Do not push. Ask for help; it is easy to fix locally |
| Merge conflict | Open the marked files, keep the correct lines, remove `<<<<<<<` markers, `git add` and commit |
| Unsure what to work on | Check the project board or ask the team lead |

## Who owns what

See `CODEOWNERS`. Christian is the executive owner and is requested on all reviews.
