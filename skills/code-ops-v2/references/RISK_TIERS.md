# Command Risk Tiers â€” Reference

## ðŸŸ¢ Read-only (run freely)

Filesystem inspection:
- `read`, `cat`, `type`, `Get-Content` (without `-Set`)
- `ls`, `dir`, `Get-ChildItem`, `Test-Path`
- `Select-String`, `grep`, `findstr`
- `Measure-Object`, `Get-FileHash`

Git inspection:
- `git status`, `git log`, `git diff` (without `--stat --reset`), `git show`, `git branch`, `git remote -v`, `git config --get`

Project inspection:
- `npm ls`, `npm view`, `npm outdated`
- `npx tsc --noEmit`, `eslint --dry-run`, `jest --listTests`

Network (read-only):
- `Invoke-WebRequest -Method Head`, `curl -I`, `nslookup`, `ping`

---

## ðŸŸ¡ Safe write (run, but log)

Workspace edits:
- `edit`, `write` into `C:\Users\<user>\.openclaw\workspace\**`
- `New-Item`, `mkdir` inside workspace
- `Copy-Item` within workspace
- `Rename-Item` within workspace

Build/deps:
- `npm install`, `npm ci`, `yarn install`, `pip install` (when scoped to a project venv)
- `npx expo prebuild` (non-destructive mode)

Git local:
- `git add`, `git commit`, `git stash`, `git checkout <branch>` (existing branch)
- `git branch <new-branch>`
- `git merge --no-ff` (fast-forward safe)

Tests:
- `npm test`, `jest`, `pytest`, `cargo test`

---

## ðŸ”´ Destructive (pause, confirm, never auto-run)

Deletes:
- `Remove-Item -Recurse -Force`, `rm -rf`
- `rmdir /S`, `Clear-RecycleBin`
- `npm uninstall` when it might break the build

Git rewrites:
- `git push --force` / `git push -f`
- `git reset --hard`
- `git clean -fd`
- `git rebase -i` onto a shared branch
- `git branch -D <branch>`

Outside workspace:
- Any write in `C:\Users\<user>\.openclaw\` (runtime state)
- Any write in `C:\Windows\`, `C:\Program Files\`, `C:\Users\*\AppData\`
- System package managers: `choco install`, `winget install`
- Service control: `Stop-Service`, `sc stop`, `taskkill /F /PID`

Credentials / secrets:
- Reading `.env`, `auth-profiles.json`, `credentials/` WITHOUT masking output
- Any command that would print a token/key to chat
- Pushing a repo that contains unmasked secrets

Network writes:
- Posting to social APIs (X, Reddit), sending emails, publishing releases
- `gh release create`, `npm publish`, `expo submit`
- Deploying to Vercel/Netlify production (preview is ðŸŸ¡)

---

## The golden rule

If a command would cause data loss, cost real money, change public-facing state, or rewrite shared history â€” it's ðŸ”´. Show the command, explain what it does, wait for "go."
