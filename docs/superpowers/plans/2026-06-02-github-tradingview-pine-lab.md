# GitHub TradingView Pine Lab Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish a public GitHub repository named `tradingview-pine-lab` with a professional Pine Script v5 scaffold for TradingView workflows.

**Architecture:** Use the current local directory as a temporary staging repo, generate focused documentation and Pine files, commit the scaffold, create a public GitHub repo using GitHub CLI, push the commit history, verify the remote, then remove the temporary local directory.

**Tech Stack:** Git, GitHub CLI, Markdown, Pine Script v5.

---

### Task 1: Scaffold Documentation And Pine Files

**Files:**
- Create: `.gitignore`
- Create: `README.md`
- Create: `CHANGELOG.md`
- Create: `docs/workflow.md`
- Create: `docs/backtesting-checklist.md`
- Create: `docs/pine-style-guide.md`
- Create: `scripts/indicators/example-indicator.pine`
- Create: `scripts/strategies/example-strategy.pine`
- Create: `scripts/libraries/README.md`
- Create: `templates/indicator-template.pine`
- Create: `templates/strategy-template.pine`
- Create: `journals/trade-ideas.md`
- Create: `journals/test-results.md`

- [ ] **Step 1: Create repository scaffold files**

Create the files listed above with Pine Script v5 examples, repeatable TradingView workflow documentation, and journals for strategy research.

- [ ] **Step 2: Verify scaffold file tree**

Run: `Get-ChildItem -Recurse -File | Select-Object -ExpandProperty FullName`
Expected: output includes README, docs, scripts, templates, journals, and superpowers docs.

- [ ] **Step 3: Verify Pine v5 headers**

Run: `Select-String -Path scripts\**\*.pine,templates\*.pine -Pattern '^//@version=5'`
Expected: each Pine file reports a matching `//@version=5` line.

### Task 2: Commit And Publish To GitHub

**Files:**
- Modify: local Git index and remote configuration.

- [ ] **Step 1: Commit scaffold**

Run: `git add .`
Run: `git commit -m "Scaffold TradingView Pine lab"`
Expected: commit succeeds with all scaffold files included.

- [ ] **Step 2: Create public GitHub repository**

Run: `& 'C:\Program Files\GitHub CLI\gh.exe' repo create tradingview-pine-lab --public --source . --remote origin --push`
Expected: GitHub CLI creates the public repo and pushes the current branch.

- [ ] **Step 3: Verify remote repository**

Run: `& 'C:\Program Files\GitHub CLI\gh.exe' repo view tradingview-pine-lab --web=false`
Expected: command exits 0 and prints repository metadata.

### Task 3: Remove Temporary Local Copy

**Files:**
- Delete: `C:\Users\alfre\tradingview-pine-lab`

- [ ] **Step 1: Verify remote file presence**

Run: `& 'C:\Program Files\GitHub CLI\gh.exe' repo view tradingview-pine-lab --json url,visibility,nameWithOwner`
Expected: JSON includes `tradingview-pine-lab` and `PUBLIC`.

- [ ] **Step 2: Remove local directory**

Run: `Remove-Item -LiteralPath 'C:\Users\alfre\tradingview-pine-lab' -Recurse -Force`
Expected: local directory no longer exists.

- [ ] **Step 3: Verify local directory removal**

Run: `Test-Path 'C:\Users\alfre\tradingview-pine-lab'`
Expected: `False`.
