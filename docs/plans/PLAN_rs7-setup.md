# PLAN_rs7-setup — rs7-claude-setup

## Title
rs7 setup — turn the copied claude_setup into the new rs7-claude-setup project

## Plan
- [x] 3) Git and GitHub — set up now; nothing committed or pushed until step 9
  - Claude checks gh is signed in as richardstuart007, and whether the repo already exists (if it does, skip gh repo create and only check origin points at it):
    gh auth status
    gh repo view richardstuart007/rs7-claude-setup
  - Then Claude runs:
    git init -b main
    gh repo create richardstuart007/rs7-claude-setup --private --source . --remote origin
    git remote -v
  - No commit before step 9. If git add is run early (before step 5), step 9's git add -A brings the staged files up to date.
- [x] 4) Databases & .env — skipped: this project has no database (only env variable is NEXT_PUBLIC_APPENV_ISDEV)
- [x] 5) Update the shared references
  - Read-only audit first: table of every reference to nextjs-shared, C:\claude\github, old project names, old repos (richardstuart007/<old name>), *.vercel.app addresses, and anything database-related in the .env files. Columns: file, line, current text, proposed new text; "decide" where unclear.
  - Agreed changes added to this plan as sub-steps, then #code:
    - nextjs-shared -> rs7-shared: imports, package.json dependency ("rs7-shared": "github:richardstuart007/rs7-shared"), next.config transpilePackages, Tailwind @source / content paths, comments
    - package.json "name" -> rs7-claude-setup
    - C:\claude\github paths -> C:\claude\rs7 (or removed); "GitHub" meaning the remote host stays
    - comments naming old projects updated
  - Each "decide" item (old project history, old URLs, references to old plans or docs, unused environment variables) agreed before it is changed
  - No .env.localprod and no .claude/CLAUDE.md in this project, so the CLAUDE.md parts don't apply
  - Audit result — all rows agreed by the user:
    - [x] 5.1 package.json:2 — "name": "claude_setup" -> "rs7-claude-setup"
    - [x] 5.2 package.json:12 — "nextjs-shared": "github:richardstuart007/nextjs-shared" -> "rs7-shared": "github:richardstuart007/rs7-shared"
    - [x] 5.3 next.config.mjs:3 — transpilePackages ['nextjs-shared'] -> ['rs7-shared']
    - [x] 5.4 src/app/globals.css:2 — @source node_modules/nextjs-shared/src -> node_modules/rs7-shared/src
    - [x] 5.5 src/app/page.tsx:10 — import from 'nextjs-shared/OwnerPage' -> 'rs7-shared/OwnerPage'
    - [x] 5.6 src/app/page.tsx:157 — SharedTab comment: nextjs-shared -> rs7-shared
    - [x] 5.7 src/content/conventions/architecture/overview/content.ts:18 — node_modules/nextjs-shared/CONSUMING_PROJECTS.md -> node_modules/rs7-shared/CONSUMING_PROJECTS.md (decided: rename)
    - [x] 5.8 src/content/skills/audit/content.ts:18 — "Nextjs-shared-only." -> "Rs7-shared-only." (decided: rename)
    - [x] 5.9 src/content/skills/overview/content.ts:45 — 'nextjs-shared onboarding / version-pinning' -> 'rs7-shared onboarding / version-pinning' (decided: rename)
    - [x] 5.10 src/app/layout.tsx:15-16 — title "Dashboard" -> "Claude Setup"; description "App launchpad" -> "Claude workspace setup reference" (decided: change)
    - [x] 5.11 package.json devDependencies — "@types/pg" kept as is (decided: keep; step 7 tsc/build confirms)
  - No C:\claude\github paths, *.vercel.app addresses, other old project names or database-related .env entries found
- [x] 6) Project .gitignore
  - Replace .gitignore with project-specific patterns only, plus .env* as a backstop:
    # Project-specific ignores only — common patterns in ~/.claude/shared/gitignore_global
    # .env* repeated here as a backstop: the global file is on Google Drive and is silently skipped if Drive isn't available
    .env*
  - Remove every line the global file already covers (.vercel, node_modules, .next, AGENTS.md, ...) and any .env variant; add any genuinely project-specific pattern below the backstop line
  - If AGENTS.md is already tracked, untrack it:
    git rm --cached AGENTS.md
- [x] 7) #reinstall
  - Copy .env.locallocal over .env before #reinstall — not needed: .env is already byte-identical to .env.locallocal (checked with cmp)
  - Claude runs the reinstall skill: deletes node_modules / .next / package-lock.json, npm install (fetches rs7-shared from the private GitHub repo), tsc, build
  - The skill's "force a fresh git-ref resolution" step is run for rs7-shared (not nextjs-shared), then confirm the installed commit matches the latest rs7-shared commit on GitHub
- [x] 7a) Security fix — npm audit high severity in launch-editor <=2.14.1 (GHSA-698v-4r3x-3vcv, GHSA-r825-w8mm-5pxw, GHSA-587h-7wmj-h5pm)
  - [x] package.json devDependencies: "launch-editor": "2.14.1" -> "2.14.2" (patch release; not via npm audit fix --force)
  - [x] User runs:
    npm install --legacy-peer-deps
    npm audit
  - [x] Confirm npm audit reports 0 vulnerabilities
- [x] 8) Test locally — user runs locallocal only; pages styled correctly and load without errors
- [x] 9) #commit
  - First check no secrets will be committed: every .env file listed as ignored, none in the status list (if one appears, stop and fix it):
    git check-ignore .env .env.locallocal
    git status --short
  - Then #commit: type-check and build, patch version bump, first commit (everything, git add -A), push to GitHub, then this plan moved to docs/archive and that move committed and pushed too
  - Check the commit is on GitHub:
    git log --oneline -3
    git status -sb

## Changes
### Git / GitHub (step 3)
- gh auth status: signed in as richardstuart007 (scopes include repo)
- gh repo view: richardstuart007/rs7-claude-setup did not exist, so it was created
- git init -b main; gh repo create richardstuart007/rs7-claude-setup --private --source . --remote origin
- origin = https://github.com/richardstuart007/rs7-claude-setup.git (fetch and push); nothing staged, committed or pushed

### Databases & .env (step 4)
- Skipped: no database; both .env files hold only NEXT_PUBLIC_APPENV_ISDEV

### package.json (step 5)
- "name": "claude_setup" -> "rs7-claude-setup"
- Dependency "nextjs-shared": "github:richardstuart007/nextjs-shared" replaced by "rs7-shared": "github:richardstuart007/rs7-shared" (placed in alphabetical order, last in dependencies)
- "@types/pg" kept as is (agreed)

### next.config.mjs (step 5)
- transpilePackages ['nextjs-shared'] -> ['rs7-shared']

### src/app/globals.css (step 5)
- Tailwind @source path -> ../../node_modules/rs7-shared/src

### src/app/page.tsx (step 5)
- OwnerPage import -> 'rs7-shared/OwnerPage'
- SharedTab header comment: nextjs-shared -> rs7-shared

### src/app/layout.tsx (step 5)
- metadata title "Dashboard" -> "Claude Setup"; description "App launchpad" -> "Claude workspace setup reference" (leftover text from the old dashboard project)

### src/content/conventions/architecture/overview/content.ts (step 5)
- CONSUMING_PROJECTS.md path -> node_modules/rs7-shared/CONSUMING_PROJECTS.md

### src/content/skills/audit/content.ts (step 5)
- Scope text "Nextjs-shared-only." -> "Rs7-shared-only."

### src/content/skills/overview/content.ts (step 5)
- 'nextjs-shared onboarding / version-pinning' -> 'rs7-shared onboarding / version-pinning'

- Check after edits: no "nextjs-shared" or "claude_setup" left outside docs/

### .gitignore (step 6)
- Replaced with the agreed header (pointing at ~/.claude/shared/gitignore_global) plus the .env* backstop
- Removed "!.env.example" — an .env variant line (no .env.example exists; the backstop covers all .env files)
- Kept "scratch.html" below the backstop as the one project-specific pattern
- AGENTS.md not present and nothing tracked yet, so no git rm --cached needed
- Verified: git check-ignore shows .env and .env.locallocal ignored by .gitignore:3; neither appears in git status

### #reinstall (step 7)
- .env copy skipped: .env already identical to .env.locallocal
- Leaked-environment check passed (NODE_ENV and __NEXT_PROCESSED_ENV empty)
- node_modules / package-lock.json / .next did not exist yet (fresh copy), so nothing to delete
- npm install --legacy-peer-deps: 76 packages added; npm audit reports 1 high severity vulnerability (not addressed)
- Fresh git-ref resolution run for rs7-shared (not nextjs-shared): rs7-shared@2.1.99, commit 592f70e2eb5d4d9a170e40ff645d3118eb7d1d48
- Matches the latest rs7-shared commit on GitHub main (592f70e2, 2026-12-08, "Archive completed plan files")
- npx tsc --noEmit: passed
- npm run build: passed (/ and /_not-found static, /api/dev/open-editor dynamic)
- package-lock.json created by the install

### package.json (step 7a)
- devDependencies "launch-editor": "2.14.1" -> "2.14.2" — fixes 3 high-severity advisories (Windows % escaping, editor CLI flag misinterpretation, Windows existsSync bypass). Used only by the dev-only route src/app/api/dev/open-editor/route.ts
- Verified: node_modules/launch-editor and package-lock.json at 2.14.2; npm audit: found 0 vulnerabilities

### Local test (step 8)
- User ran locallocal and confirmed all fine: pages styled correctly, tabs load, no errors

### #commit (step 9)
- Secrets check: git check-ignore lists .env and .env.locallocal; neither in git status; .vscode/settings.json checked (editor settings only)
- No manual SQL in this task
- npx tsc --noEmit and npm run build passed
- package.json version 1.0.5 -> 1.0.6 (patch)
- First commit of everything (git add -A), pushed to origin main

## Testing
- [ ] Open https://github.com/richardstuart007/rs7-claude-setup and confirm the files are there, with no .env files
- [ ] Run locallocal and confirm the page loads styled, all tabs and sub-tabs open, and the browser tab reads "Claude Setup"
- [ ] Click a section's source-file link and confirm the file opens in VS Code (launch-editor 2.14.2)
