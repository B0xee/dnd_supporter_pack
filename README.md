# dnd_supporter_pack
A collection of tools to support a live session of Dungeons and Dragons

Intended tech stack:
- Backend: Python + FastAPI
- Persistence: PostGreSQL
- Interface: React + Vite

Current scope:
- Interactive character sheet




Branching strategy (GitHub flow)

We use GitHub flow: short-lived feature branches, merged into main through pull requests.

```text
main  ──●────────●────────●────────●──  (tag v26.T3 at handover)
         \      /  \      /
          feature/...    feature/...
```
          
Main is the only long-lived branch and the single source of truth.


Start from the latest main:
```
git switch main
git pull
git switch -c feature/<short-description>   # see Branch naming below
```
Commit your work, keeping changes inside your folder where you can. Push the branch and open a pull request into main:
```
git push -u origin feature/<short-description>
gh pr create --base main
```
A stream lead reviews and approves it. GitHub won't let you approve your own pull request.

Once it's approved, merge it and delete the branch. If main has moved on while you were working, run git pull origin main on your branch first and fix any conflicts.

Branch naming
Name every branch `<type>/<team>-<short-description>`, all lower case, with hyphens instead of spaces.
Part 	Use
type 	feature for new work, fix for bug fixes, docs for documentation only
short-description 	Two to four words saying what the branch does
