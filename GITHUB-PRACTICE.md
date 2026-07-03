# GitHub Practice — Personal Task Manager

A hands-on project that simulates how a real software team uses GitHub.

Build a simple task manager using **HTML, CSS, and JavaScript** while practicing every major GitHub feature.

---

## Final Features

- Add a task
- Mark task as completed
- Delete a task
- Filter (All / Active / Completed)
- Save tasks in Local Storage

This is small enough to finish but covers almost every GitHub feature.

---

# Phase 1 — Planning

## 1.1 Create the Repository

1. Go to [github.com](https://github.com)
2. Click **New repository**
3. Name it `task-manager`
4. Add a README
5. Keep it **public**

---

## 1.2 Set Up a GitHub Project

1. Go to the **Projects** tab
2. Click **New project**
3. Choose **Board** view
4. Create these columns (Status):

| Column |
|--------|
| Backlog |
| Ready |
| In Progress |
| In Review |
| Done |

---

## 1.3 Create Issues

Go to the **Issues** tab and create these:

| # | Title |
|---|-------|
| 1 | Create HTML page |
| 2 | Style with CSS |
| 3 | Add task functionality |
| 4 | Delete task |
| 5 | Complete task |
| 6 | Local Storage |
| 7 | Filter tasks |
| 8 | Improve UI |
| 9 | Fix bugs |

For each issue, assign:
- **Priority** label (high, medium, low)
- **Iteration** (Sprint 1)
- **Status** on the board

> You'll learn: Projects, Issues, Iterations, Planning

---

# Phase 2 — Codespaces

Instead of coding locally, use GitHub Codespaces.

## Steps

1. Open your repository
2. Click **Code**
3. Click **Codespaces**
4. Click **Create codespace**

You now have a full VS Code editor in your browser with a terminal.

> You'll learn: VS Code in browser, Terminal, Git, Extensions

---

# Phase 3 — Branches

**Never work directly on `main`.**

A branch is a copy of your code where you can make changes without affecting the main version. Each issue gets its own branch.

## Branch Naming Convention

Use this format:

```
<type>/<short-description>
```

| Type | When to Use |
|------|-------------|
| `feature/` | Adding new functionality |
| `fix/` | Fixing a bug |
| `improve/` | Improving existing code |

## Branches for This Project

```
main
├── feature/html
├── feature/css
├── feature/add-task
├── feature/delete-task
├── feature/complete-task
├── feature/storage
├── feature/filter
├── feature/improve-ui
└── fix/bugs
```

---

## Step-by-Step: Creating a Branch

### Step 1: Make sure you are on main

```bash
git checkout main
```

This switches you to the main branch. Always start from here.

### Step 2: Pull the latest changes

```bash
git pull origin main
```

This downloads any updates from GitHub so your main branch is up to date.

### Step 3: Create a new branch

```bash
git branch feature/html
```

This creates a new branch called `feature/html` but does not switch to it yet.

### Step 4: Switch to the new branch

```bash
git checkout feature/html
```

You are now working on the `feature/html` branch. Any changes you make here will not affect `main`.

### Shortcut: Create and Switch in One Command

Instead of Step 3 and Step 4, you can do both at once:

```bash
git checkout -b feature/html
```

This creates the branch and switches to it immediately.

---

## Step-by-Step: Working on a Branch

### Step 5: Make your changes

Write your code, create files, edit files — whatever the issue requires.

### Step 6: Check what changed

```bash
git status
```

This shows you which files were modified, created, or deleted.

### Step 7: Stage your changes

```bash
git add .
```

The `.` means "add everything." You can also add specific files:

```bash
git add index.html
```

### Step 8: Commit your changes

```bash
git commit -m "Create HTML layout for task manager"
```

Write a clear message describing what you did.

### Step 9: Push the branch to GitHub

```bash
git push origin feature/html
```

This uploads your branch and changes to GitHub. The first time you push a new branch, use `git push -u origin feature/html` to set up tracking.

---

## Step-by-Step: Switching Between Branches

You can switch back to main at any time:

```bash
git checkout main
```

To see all your branches:

```bash
git branch
```

The branch with `*` is the one you are currently on.

To go back to your feature branch:

```bash
git checkout feature/html
```

---

## Step-by-Step: Deleting a Branch After Merge

After your branch is merged into main, delete it:

**Delete locally:**

```bash
git branch -d feature/html
```

**Delete on GitHub:**

```bash
git push origin --delete feature/html
```

This keeps your repository clean.

---

## Common Branch Mistakes

| Mistake | How to Fix |
|---------|------------|
| Working on main by accident | Create a branch, move your changes: `git stash`, `git checkout -b feature/x`, `git stash pop` |
| Forgot which branch you are on | Run `git branch` to see current branch |
| Pushed to wrong branch | `git checkout correct-branch`, `git merge wrong-branch`, then delete wrong branch |
| Merge conflict | Open the conflicting file, fix the markers (`<<<<<<`), commit the fix |

---

# Phase 4 — Development

Work on one issue at a time.

## Example: Issue #1 — Create HTML Page

**Step 1:** Create and switch to the branch

```bash
git checkout -b feature/html
```

**Step 2:** Write the HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Task Manager</title>
</head>
<body>
  <h1>Task Manager</h1>
  <input type="text" id="taskInput" placeholder="Add a task...">
  <button id="addBtn">Add</button>
  <ul id="taskList"></ul>
</body>
</html>
```

**Step 3:** Commit and push

```bash
git add .
git commit -m "Create basic HTML layout"
git push origin feature/html
```

Repeat this process for each issue.

---

# Phase 5 — Pull Requests

After pushing your branch, open a Pull Request.

## Steps

1. Go to your repository on GitHub
2. Click **Compare & pull request**
3. Set the base as `main`
4. Set the compare as your feature branch

## PR Title

```
Add initial HTML structure
```

## PR Description

```markdown
## What

Create initial page layout for the task manager.

## Changes

- Added index.html
- Basic structure with input, button, and task list

## Testing

Open index.html and verify the page loads correctly.
```

## Review and Merge

1. Review your own changes
2. Click **Merge pull request**
3. Click **Confirm merge**
4. Delete the branch
5. Close the related issue

Repeat for every issue.

---

# Phase 6 — GitHub Project Board

Move each issue through the board:

```
Backlog → Ready → In Progress → In Review → Done
```

## Auto-Close Issues

In your PR description, include:

```
Closes #1
```

When merged:
- The PR closes automatically
- The issue closes automatically
- The project board updates

---

# Phase 7 — Milestones

1. Go to **Milestones**
2. Click **New milestone**
3. Name it `MVP v1.0`
4. Assign all issues to this milestone

This groups related issues and tracks overall progress.

---

# Phase 8 — Releases

Once all issues are done:

1. Go to **Releases**
2. Click **Create a new release**
3. Create tag `v1.0`
4. Title: `v1.0 — MVP`
5. Write release notes describing what was built

---

# Phase 9 — GitHub Pages

Deploy the website for free.

## Steps

1. Go to **Settings**
2. Click **Pages**
3. Under **Source**, select `main` branch
4. Click **Save**

Your task manager is now live at:

```
https://<username>.github.io/task-manager/
```

> You'll learn: Static hosting, Deployments

---

# Phase 10 — Automation (GitHub Actions)

Create workflows to automate repetitive tasks.

## Example: Auto-Add Issues to Project

Create `.github/workflows/auto-add.yml`:

```yaml
name: Auto Add Issues to Project

on:
  issues:
    types: [opened]

jobs:
  add-to-project:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/add-to-project@v0.5.0
        with:
          project-url: https://github.com/users/<username>/projects/<number>
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Example: Auto-Close Issue on PR Merge

This is built in. Just include `Closes #1` in your PR description.

## Example: Status Checks

Enable branch protection rules on `main`:
- Require pull request reviews
- Require status checks to pass
- Require branches to be up to date

> You'll learn: Actions, Workflows, Automation

---

## Skills Summary

| Skill | Status |
|-------|--------|
| Repository | ✅ |
| Issues | ✅ |
| Projects | ✅ |
| Iterations | ✅ |
| Milestones | ✅ |
| Branches | ✅ |
| Commits | ✅ |
| Codespaces | ✅ |
| Pull Requests | ✅ |
| Reviews | ✅ |
| Merge | ✅ |
| GitHub Pages | ✅ |
| Actions | ✅ |
| Workflows | ✅ |

---

# Challenge Mode

Pretend you work at a company. Act as a developer on a real team.

A **Tech Lead** will give you realistic tasks like:

- "Product manager requested dark mode."
- "QA found a bug."
- "Another developer requested changes on your PR."
- "CI failed."
- "There's a merge conflict."
- "Deploy version 1.1."

You'll have to use **Projects**, **Issues**, **Codespaces**, **Git branches**, **Pull Requests**, **code reviews**, **GitHub Actions**, and **releases** — just like a real development team.

This is one of the fastest ways to become comfortable with GitHub because you practice the complete workflow rather than isolated features.
