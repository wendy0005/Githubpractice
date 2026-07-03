# Challenge Mode — Real Team Simulation

Pretend you work at a company. Act as a developer on a real team.

A **Tech Lead** gives you realistic tasks. You use the full GitHub workflow to complete them — just like a real development team.

---

## How It Works

1. Read the task from the Tech Lead
2. Create an issue
3. Create a branch
4. Write the code
5. Open a pull request
6. Handle feedback
7. Merge and deploy

Every task follows this loop.

---

## Task 1: Product Manager Requested Dark Mode

### Tech Lead Says

> "The product manager wants a dark mode toggle. Users should be able to switch between light and dark themes."

### Step 1: Create an Issue

1. Go to **Issues**
2. Click **New issue**
3. Title: `Add dark mode toggle`
4. Description:

```markdown
## Request

Product manager wants a dark mode feature.

## Requirements

- Add a toggle button to switch themes
- Save user preference in Local Storage
- Default to light theme
```

5. Add label: `feature`
6. Add to project: Status = **Ready**
7. Click **Submit new issue**

### Step 2: Create a Branch

```bash
git checkout main
git pull origin main
git checkout -b feature/dark-mode
```

### Step 3: Write the Code

Create `dark-mode.js`:

```javascript
const toggle = document.getElementById('darkModeToggle');
const body = document.body;

// Load saved preference
if (localStorage.getItem('theme') === 'dark') {
  body.classList.add('dark');
}

toggle.addEventListener('click', () => {
  body.classList.toggle('dark');
  const theme = body.classList.contains('dark') ? 'dark' : 'light';
  localStorage.setItem('theme', theme);
});
```

### Step 4: Commit and Push

```bash
git add .
git commit -m "Add dark mode toggle with Local Storage"
git push origin feature/dark-mode
```

### Step 5: Open a Pull Request

1. Go to your repository on GitHub
2. Click **Compare & pull request**
3. Title: `Add dark mode toggle`
4. Description:

```markdown
## What

Add dark mode toggle feature requested by product manager.

## Changes

- Added dark-mode.js
- Toggle button switches between light and dark themes
- Preference saved in Local Storage

## Closes

Closes #<issue-number>
```

5. Click **Create pull request**

### Step 6: Review and Merge

1. Review your own code
2. Check that it works
3. Click **Merge pull request**
4. Click **Confirm merge**
5. Delete the branch
6. Move issue to **Done** on project board

---

## Task 2: QA Found a Bug

### Tech Lead Says

> "QA reported that the delete button does not work when there are no tasks. It shows an error."

### Step 1: Create an Issue

1. Go to **Issues**
2. Click **New issue**
3. Title: `Fix delete button error when task list is empty`
4. Description:

```markdown
## Bug Report

Delete button throws an error when there are no tasks.

## Steps to Reproduce

1. Open the app
2. Do not add any tasks
3. Click the delete button
4. Error appears in console

## Expected Behavior

Nothing happens or button is disabled.
```

5. Add label: `bug`
6. Add to project: Status = **Ready**
7. Click **Submit new issue**

### Step 2: Create a Branch

```bash
git checkout main
git pull origin main
git checkout -b fix/delete-button-error
```

### Step 3: Fix the Code

Open the JavaScript file and add a check:

```javascript
function deleteTask(index) {
  if (tasks.length === 0) return;
  tasks.splice(index, 1);
  saveTasks();
  renderTasks();
}
```

### Step 4: Commit and Push

```bash
git add .
git commit -m "Fix delete button error when task list is empty"
git push origin fix/delete-button-error
```

### Step 5: Open a Pull Request

1. Click **Compare & pull request**
2. Title: `Fix delete button error`
3. Description:

```markdown
## What

Fix error when delete button is clicked with no tasks.

## Fix

Added check to return early if task list is empty.

## Testing

1. Open the app
2. Do not add any tasks
3. Click delete button
4. No error appears

## Closes

Closes #<issue-number>
```

4. Click **Create pull request**

### Step 6: Review and Merge

1. Review the fix
2. Merge the pull request
3. Delete the branch
4. Move issue to **Done**

---

## Task 3: Another Developer Requests Changes on Your PR

### Tech Lead Says

> "Sarah reviewed your PR. She left two comments. Fix them before merging."

### Step 1: Read the Review Comments

1. Go to your **Pull Request**
2. Click the **Files changed** tab
3. Read each comment

### Step 2: Understand the Feedback

Example comments:

```
Comment 1: "Use const instead of var here."
Comment 2: "Add a comment explaining what this function does."
```

### Step 3: Make the Changes

Go back to your branch:

```bash
git checkout feature/dark-mode
```

Fix the issues:

```javascript
// Before
var toggle = document.getElementById('darkModeToggle');

// After
const toggle = document.getElementById('darkModeToggle');

// Add comment
// Toggles between light and dark themes and saves preference
toggle.addEventListener('click', () => {
  body.classList.toggle('dark');
});
```

### Step 4: Commit and Push

```bash
git add .
git commit -m "Address review feedback: use const and add comments"
git push origin feature/dark-mode
```

The pull request updates automatically.

### Step 5: Reply to the Reviewer

1. Go to the pull request
2. Click **Conversation**
3. Write a reply:

```
Fixed both comments. Thanks for the review, Sarah!
```

4. Click **Comment**

### Step 6: Merge

1. Sarah approves the changes
2. Click **Merge pull request**
3. Delete the branch

---

## Task 4: CI Failed

### Tech Lead Says

> "Your PR shows a red X. The CI check failed. Check the Actions tab."

### Step 1: Check the Failure

1. Go to your **Pull Request**
2. Look for the red X next to the commit
3. Click **Details** to see what failed

### Step 2: Read the Error

Common failures:

| Error | Cause |
|-------|-------|
| `Lint failed` | Code style issues |
| `Tests failed` | Test did not pass |
| `Build failed` | Code does not compile |

### Step 3: Fix the Issue

Example — lint error:

```bash
# Run the linter locally
npm run lint
```

Fix the issues it reports.

### Step 4: Commit and Push

```bash
git add .
git commit -m "Fix lint errors"
git push origin feature/dark-mode
```

### Step 5: Verify CI Passes

1. Go to the **Actions** tab
2. Wait for the workflow to run
3. Check for a green checkmark

### Step 6: Merge

Once CI passes, merge the pull request.

---

## Task 5: Merge Conflict

### Tech Lead Says

> "Your branch has a merge conflict with main. Another developer changed the same file. You need to resolve it."

### Step 1: Understand the Conflict

When you try to merge or GitHub shows a conflict, the file will look like this:

```html
<<<<<<< HEAD
<title>Task Manager v1</title>
=======
<title>Task Manager Pro</title>
>>>>>>> main
```

- `<<<<<<< HEAD` = your changes
- `=======` = divider
- `>>>>>>> main` = the other person's changes

### Step 2: Update Your Branch

```bash
git checkout feature/dark-mode
git fetch origin
git merge origin/main
```

### Step 3: Open the Conflicting File

Look for the conflict markers. Decide which version to keep.

### Step 4: Edit the File

Remove the conflict markers and keep the correct code:

```html
<title>Task Manager Pro</title>
```

### Step 5: Commit the Resolution

```bash
git add .
git commit -m "Resolve merge conflict: keep updated title"
git push origin feature/dark-mode
```

### Step 6: Merge the Pull Request

The conflict is resolved. Merge normally.

---

## Task 6: Deploy Version 1.1

### Tech Lead Says

> "We need to release version 1.1. It includes dark mode and bug fixes. Create a release and update GitHub Pages."

### Step 1: Create a Release

1. Go to **Releases**
2. Click **Create a new release**
3. Choose tag: `v1.1`
4. Title: `v1.1 — Dark Mode and Bug Fixes`
5. Write release notes:

```markdown
## What's New

- Dark mode toggle
- User preference saved in Local Storage

## Bug Fixes

- Fixed delete button error when task list is empty

## Changes

- Improved code structure
- Added comments for readability
```

6. Click **Publish release**

### Step 2: Deploy to GitHub Pages

1. Go to **Settings**
2. Click **Pages**
3. Make sure source is set to `main` branch
4. Click **Save**

GitHub will automatically deploy the latest version.

### Step 3: Verify Deployment

1. Wait a few minutes
2. Open your GitHub Pages URL
3. Confirm everything works

---

## Full Workflow Summary

```
Tech Lead gives task
        ↓
Create an issue
        ↓
Create a branch
        ↓
Write code
        ↓
Commit and push
        ↓
Open a pull request
        ↓
Handle review feedback (if any)
        ↓
Fix CI failures (if any)
        ↓
Resolve conflicts (if any)
        ↓
Merge the pull request
        ↓
Close the issue
        ↓
Update project board
        ↓
Release and deploy (when ready)
```

---

## Practice Checklist

- [ ] Create an issue for each task
- [ ] Create a branch for each issue
- [ ] Write code and commit
- [ ] Open a pull request
- [ ] Handle review feedback
- [ ] Fix CI failures
- [ ] Resolve merge conflicts
- [ ] Merge pull requests
- [ ] Close issues automatically
- [ ] Update project board
- [ ] Create a release
- [ ] Deploy to GitHub Pages
