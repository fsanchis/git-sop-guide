# Git Guide for Junior Developers: Company Collaboration

A practical guide to mastering Git in a professional team environment.

## Table of Contents
- [Introduction](#introduction)
- [Essential Git Concepts](#essential-git-concepts)
- [Basic Workflow](#basic-workflow)
- [Branching Strategy](#branching-strategy)
- [Conventional Commits](#conventional-commits)
- [Commit Linting](#commit-linting)
- [Daily Git Operations](#daily-git-operations)
- [Real-World Scenarios](#real-world-scenarios)
- [GitHub Workflow Best Practices](#github-workflow-best-practices)
- [Release Management & Versioning](#release-management--versioning)
- [Best Practices](#best-practices)
- [Common Mistakes & How to Fix Them](#common-mistakes--how-to-fix-them)
- [Quick Reference](#quick-reference)

---

## Introduction

At a company, you'll be collaborating with multiple developers on the same codebase. This guide focuses on **direct collaboration** within a shared repository—no forks needed. You'll learn how to work efficiently with your team while avoiding common pitfalls.

### What You'll Learn
- How to work with feature branches
- Managing merge conflicts like a pro
- Keeping your code in sync with the team
- Recovering from common mistakes
- Real scenarios you'll face every day

---

## Essential Git Concepts

### The Three States
Your files can be in three states:
- **Modified**: Changed but not staged
- **Staged**: Marked to go into your next commit
- **Committed**: Safely stored in your local repository

### Key Areas
```
Working Directory → Staging Area → Local Repository → Remote Repository
     (edit)           (git add)      (git commit)      (git push)
```

### Branches
Think of branches as parallel universes for your code. You create a branch to work on a feature without affecting the main codebase.

---

## Basic Workflow

### 1. Clone the Repository (First Time Only)
```bash
git clone https://github.com/company/project.git
cd project
```

### 2. Check Your Current Status
```bash
git status
```
**Use case**: Before starting work, always check what branch you're on and if you have uncommitted changes.

### 3. Update Your Local Repository
```bash
git fetch origin
git pull origin main
```
**Use case**: Every morning before starting work, sync with the team's latest changes.

### 4. Create a Feature Branch
```bash
git checkout -b feature/add-user-authentication
```
**Naming conventions**:
- `feature/` - New features
- `bugfix/` - Bug fixes
- `hotfix/` - Urgent production fixes
- `refactor/` - Code improvements

### 5. Make Your Changes
Edit files, write code, then:
```bash
git status                    # See what changed
git add .                     # Stage all changes
# OR
git add src/auth.js          # Stage specific files
```

### 6. Commit Your Changes
```bash
git commit -m "feat: Add user authentication with JWT"
```

**Good commit messages** (following Conventional Commits):
- `feat: Add login endpoint`
- `fix: Resolve memory leak in data processor`
- `refactor: Simplify user validation logic`
- `docs: Update API documentation`
- `test: Add integration tests for auth flow`
- `chore(deps): Update dependencies to latest`

**Bad commit messages**:
- `stuff` (no type, not descriptive)
- `fixed it` (no type, unclear what was fixed)
- `updates` (no type, too vague)
- `Added new feature` (wrong case, no type)

💡 See the [Conventional Commits](#conventional-commits) section for detailed guidelines!

### 7. Push to Remote
```bash
git push origin feature/add-user-authentication
```

### 8. Create a Pull Request
Go to your Git platform (GitHub, GitLab, Bitbucket) and create a Pull Request (PR) for code review.

---

## Branching Strategy

Most companies use **Git Flow** or a simplified version:

```
main (production-ready code)
  ↑
develop (integration branch)
  ↑
feature/your-feature (your work)
```

### Typical Company Setup

```bash
# Main branches (protected)
main        # Production code, tagged with versions
develop     # Next release, integration branch

# Supporting branches (temporary)
feature/*   # New features
bugfix/*    # Non-urgent fixes
hotfix/*    # Urgent production fixes
```

---

## Conventional Commits

Most modern companies use **Conventional Commits** - a standardized format for commit messages that makes the project history readable and enables automated tooling.

### The Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Required Parts

**Type** (required): Describes the kind of change
- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code changes that neither fix bugs nor add features
- `perf`: Performance improvements
- `test`: Adding or updating tests
- `chore`: Maintenance tasks (dependencies, config, etc.)
- `ci`: CI/CD configuration changes
- `build`: Build system or external dependency changes
- `revert`: Reverting a previous commit

**Subject** (required): Short description (50 chars or less)
- Use imperative mood ("Add" not "added" or "adds")
- Capitalize first letter
- No period at the end

### Optional Parts

**Scope** (optional): The area of codebase affected
```bash
feat(auth): add JWT token validation
fix(api): resolve timeout in user endpoint
refactor(database): optimize query performance
```

**Body** (optional): Detailed explanation
- Wrap at 72 characters
- Explain *what* and *why*, not *how*

**Footer** (optional): Breaking changes and issue references
```bash
BREAKING CHANGE: API endpoint /users now requires authentication
Closes #123
Refs #456
```

### Real Examples

#### Simple Commits
```bash
# Adding a feature
git commit -m "feat: Add user login functionality"

# Fixing a bug
git commit -m "fix: Resolve null pointer in payment processing"

# Updating documentation
git commit -m "docs: Update API authentication guide"

# Refactoring code
git commit -m "refactor: Simplify validation logic"

# Performance improvement
git commit -m "perf: Optimize database queries for user search"
```

#### With Scope
```bash
git commit -m "feat(auth): Implement OAuth2 integration"
git commit -m "fix(ui): Correct button alignment on mobile"
git commit -m "test(api): Add unit tests for user controller"
git commit -m "chore(deps): Update React to v18.2.0"
```

#### With Body and Footer
```bash
git commit -m "feat(payments): Add Stripe payment integration

Integrate Stripe SDK to handle credit card payments.
Add payment webhook handler for async payment confirmations.
Implement retry logic for failed payment attempts.

Closes #234"
```

#### Breaking Changes
```bash
git commit -m "feat(api): Migrate to v2 REST API

BREAKING CHANGE: All API endpoints now require /v2/ prefix.
The v1 API will be deprecated on 2025-12-31.

Migration guide: docs/api-v2-migration.md

Closes #567"
```

### Why Conventional Commits?

1. **Automated Changelog Generation**: Tools can generate changelogs automatically
   ```
   ## v2.1.0
   ### Features
   - Add user login functionality
   - Implement OAuth2 integration
   
   ### Bug Fixes
   - Resolve null pointer in payment processing
   - Correct button alignment on mobile
   ```

2. **Semantic Versioning**: Automatically determine version bumps
   - `feat:` → Minor version bump (1.0.0 → 1.1.0)
   - `fix:` → Patch version bump (1.0.0 → 1.0.1)
   - `BREAKING CHANGE:` → Major version bump (1.0.0 → 2.0.0)

3. **Better History**: Easy to scan and understand what changed
   ```bash
   git log --oneline
   abc123 feat(auth): Add JWT validation
   def456 fix(api): Resolve timeout issue
   ghi789 docs: Update README
   ```

4. **Better Collaboration**: Everyone on the team follows the same format

### Quick Decision Tree

```
Did you add a new feature? → feat: Add...
Did you fix a bug? → fix: Resolve/Fix...
Did you change documentation? → docs: Update...
Did you improve performance? → perf: Optimize...
Did you refactor code? → refactor: Simplify/Refactor...
Did you add/update tests? → test: Add...
Did you update dependencies? → chore: Update...
Everything else? → chore:
```

### Common Patterns in Companies

```bash
# New API endpoint
feat(api): Add GET /users/:id endpoint

# Bug fix from production
fix(payment): Prevent duplicate charge on retry

# Security fix
fix(security): Sanitize user input in search

# Database migration
feat(db): Add indexes for user queries

# Configuration change
chore(config): Update production database URL

# Dependency update
chore(deps): Upgrade lodash to 4.17.21

# Code cleanup
refactor(auth): Remove unused validation functions

# UI improvement
feat(ui): Add loading spinner to dashboard

# Test addition
test(api): Add integration tests for auth flow

# CI/CD update
ci: Add automated deployment to staging
```

---

## Commit Linting

Many companies enforce commit message standards using **commit linting**. This prevents non-compliant commits from entering the codebase.

### What is Commit Linting?

Automated validation of commit messages against conventional commit rules. If your commit message doesn't follow the format, Git will reject it!

### Common Tools

#### commitlint (JavaScript/Node.js projects)

Most popular tool for JavaScript projects.

**Setup** (usually done by your team lead):
```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

**Configuration** (`.commitlintrc.js`):
```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [
      2,
      'always',
      ['feat', 'fix', 'docs', 'style', 'refactor', 'perf', 'test', 'chore', 'ci', 'build', 'revert']
    ],
    'subject-case': [2, 'never', ['upper-case']],
    'subject-max-length': [2, 'always', 50],
    'body-max-line-length': [2, 'always', 72]
  }
};
```

### What Happens When You Commit?

#### ✅ Valid Commit (Passes)
```bash
$ git commit -m "feat: Add user authentication"
✓ input: feat: add user authentication
✓ subject may not be empty [subject-empty]
✓ type must be one of [type-enum]
✓ subject must not be sentence-case [subject-case]

[feature/auth abc123] feat: add user authentication
```

#### ❌ Invalid Commit (Rejected)
```bash
$ git commit -m "added stuff"
✖ input: added stuff
✖ type may not be empty [type-empty]
✖ subject may not be empty [subject-empty]

husky - commit-msg hook exited with code 1 (error)
```

### Common Linting Errors & Fixes

#### Error: "type may not be empty"
```bash
# ❌ Bad
git commit -m "update user model"

# ✅ Good
git commit -m "feat: Update user model"
```

#### Error: "subject may not be empty"
```bash
# ❌ Bad
git commit -m "feat:"

# ✅ Good
git commit -m "feat: Add user validation"
```

#### Error: "type must be one of [allowed types]"
```bash
# ❌ Bad
git commit -m "added: new feature"

# ✅ Good
git commit -m "feat: Add new feature"
```

#### Error: "subject must not be sentence-case"
```bash
# ❌ Bad (title case)
git commit -m "feat: Add User Authentication"

# ✅ Good (capitalize only first letter)
git commit -m "feat: Add user authentication"
```

#### Error: "subject is too long"
```bash
# ❌ Bad (60+ characters)
git commit -m "feat: Add a really long and detailed description of user authentication"

# ✅ Good (use body for details)
git commit -m "feat: Add user authentication

Implement JWT-based authentication with refresh tokens.
Add login, logout, and token refresh endpoints."
```

### Working with Husky (Git Hooks)

Many projects use **Husky** to run commitlint automatically before each commit.

**What it does**: Intercepts your `git commit` and validates the message

```bash
# You run:
git commit -m "feat: add feature"

# Behind the scenes:
# 1. Husky intercepts the commit
# 2. Runs commitlint
# 3. If valid → commit proceeds
# 4. If invalid → commit rejected, you see error
```

### How to Check Your Message Before Committing

```bash
# Test your commit message
echo "feat: add user auth" | npx commitlint
# ✓ All good!

echo "added stuff" | npx commitlint
# ✖ Error: type may not be empty
```

### Bypassing Commit Linting (Emergency Only!)

```bash
# Skip all git hooks (including commitlint)
git commit --no-verify -m "emergency fix"

# ⚠️ WARNING: Only use in emergencies!
# Your CI/CD might still fail if it checks commits
```

### Company-Specific Rules

Your company might have custom rules:

```javascript
// Example: Require ticket numbers
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    // Must include JIRA ticket in footer
    'footer-must-include-ticket': [2, 'always'],
    
    // Specific scopes only
    'scope-enum': [
      2,
      'always',
      ['api', 'ui', 'db', 'auth', 'payments', 'core']
    ],
    
    // Subject length limit
    'subject-max-length': [2, 'always', 72]
  }
};
```

**Example commit with ticket**:
```bash
git commit -m "feat(api): Add user export endpoint

Allow administrators to export user data in CSV format.

Refs JIRA-1234"
```

### Tips for Success

1. **Read your project's CONTRIBUTING.md**: It might have specific commit guidelines

2. **Use a commit message template**: Create `.gitmessage`
   ```bash
   # ~/.gitmessage
   # <type>(<scope>): <subject>
   # 
   # <body>
   # 
   # <footer>
   
   # Types: feat, fix, docs, style, refactor, perf, test, chore, ci, build, revert
   ```
   
   Then configure Git:
   ```bash
   git config --global commit.template ~/.gitmessage
   ```

3. **Use Git GUI tools**: Many have built-in conventional commit helpers
   - VS Code extensions: "Conventional Commits"
   - GitKraken, SourceTree, etc.

4. **Write the message first**: Think about the commit message before you commit. It helps you commit logical chunks.

5. **Ask for examples**: Check recent commits in your project
   ```bash
   git log --oneline -20
   ```

### Troubleshooting Linting Issues

#### "Commitlint command not found"
```bash
# Install dependencies
npm install
# or
yarn install
```

#### "Husky hooks not running"
```bash
# Reinstall husky hooks
npm run prepare
# or
npx husky install
```

#### "Can't commit anything!"
```bash
# Check what rules are enforced
cat .commitlintrc.js
# or
cat commitlint.config.js

# Test your message
echo "your message" | npx commitlint --verbose
```

#### "Need to fix commit message after committing"
```bash
# If you haven't pushed yet
git commit --amend
# Edit the message in your editor

# Or directly:
git commit --amend -m "fix: correct commit message"
```

### Real-World Example: PR Review Comments

```
Reviewer: "Please fix your commit messages. They need to follow conventional commits."

Your commits:
❌ "fixed bug"
❌ "updates"
❌ "WIP"

To fix:
```
```bash
# Interactive rebase to fix commit messages
git rebase -i HEAD~3

# Change 'pick' to 'reword' for commits you want to fix
# Save and close

# Git will prompt you to reword each commit
# Change:
#   "fixed bug" → "fix: resolve null pointer in payment"
#   "updates" → "feat: add user profile endpoint"
#   "WIP" → "refactor: simplify validation logic"

# Force push (your branch only!)
git push origin feature/your-branch --force-with-lease
```

---

## Daily Git Operations

### Starting Your Day

```bash
# 1. Check your current branch
git branch

# 2. Switch to develop
git checkout develop

# 3. Get latest changes
git pull origin develop

# 4. Create your feature branch
git checkout -b feature/user-profile-page

# Now you're ready to code!
```

### During Development

```bash
# Check what you've changed
git status
git diff

# Stage and commit frequently (every logical change)
git add src/components/UserProfile.js
git commit -m "feat: Create UserProfile component skeleton"

# Continue working...
git add src/components/UserProfile.js
git add src/styles/profile.css
git commit -m "feat: Add styling to UserProfile component"
```

### Syncing with Team Changes

```bash
# Your teammate merged something to develop
# You want those changes in your branch

git checkout develop
git pull origin develop
git checkout feature/user-profile-page
git merge develop

# Or use rebase (cleaner history)
git checkout feature/user-profile-page
git rebase develop
```

### Finishing Your Feature

```bash
# 1. Make sure everything is committed
git status

# 2. Update from develop one last time
git checkout develop
git pull origin develop
git checkout feature/user-profile-page
git rebase develop

# 3. Push your branch
git push origin feature/user-profile-page

# 4. Create Pull Request on GitHub/GitLab
# 5. After PR approval and merge, clean up
git checkout develop
git pull origin develop
git branch -d feature/user-profile-page  # Delete local branch
```

---

## Real-World Scenarios

### Scenario 1: Merge Conflict 😱

**Situation**: You're trying to merge `develop` into your branch, but Git says there's a conflict.

```bash
git merge develop
# Auto-merging src/api/users.js
# CONFLICT (content): Merge conflict in src/api/users.js
# Automatic merge failed; fix conflicts and then commit the result.
```

**Solution**:
```bash
# 1. Open the conflicting file
# You'll see markers like this:

<<<<<<< HEAD (your changes)
function getUsers() {
  return api.fetch('/users');
}
=======
function getUsers() {
  return api.get('/api/v2/users');
}
>>>>>>> develop (their changes)

# 2. Edit the file to keep what you need
function getUsers() {
  return api.get('/api/v2/users');
}

# 3. Mark as resolved
git add src/api/users.js
git commit -m "merge: Resolve conflict in users API endpoint"
```

**Pro tip**: Talk to the teammate who wrote the conflicting code if you're unsure which version to keep!

---

### Scenario 2: Committed to Wrong Branch 😬

**Situation**: You made commits on `develop` instead of a feature branch.

```bash
# You're on develop (oops!)
git log
# commit abc123 "feat: add new feature" (you shouldn't have done this here)
```

**Solution**:
```bash
# 1. Create a new branch from current position
git branch feature/my-feature

# 2. Reset develop to match remote
git reset --hard origin/develop

# 3. Switch to your new branch
git checkout feature/my-feature

# Your commits are now on the correct branch!
```

---

### Scenario 3: Need to Update PR with Review Changes

**Situation**: Your teammate reviewed your PR and requested changes.

```bash
# 1. Make sure you're on your feature branch
git checkout feature/user-profile-page

# 2. Make the requested changes
# Edit files...

# 3. Commit the changes
git add .
git commit -m "fix: address PR review comments - update validation"

# 4. Push to update the PR
git push origin feature/user-profile-page

# The PR automatically updates!
```

---

### Scenario 4: Accidentally Deleted Important Code 😨

**Situation**: You deleted a function you actually need.

**Solution 1: Not committed yet**
```bash
# Discard all local changes
git checkout .

# Or restore a specific file
git checkout -- src/api/users.js
```

**Solution 2: Already committed**
```bash
# Find the commit with the code
git log --oneline

# Revert that specific commit
git revert abc123

# Or reset to before the deletion (dangerous!)
git reset --hard HEAD~1  # Goes back 1 commit
```

**Solution 3: Already pushed**
```bash
# Never use reset if you pushed! Use revert instead
git revert abc123
git push origin feature/your-branch
```

---

### Scenario 5: Working on Multiple Features

**Situation**: You're working on Feature A, but need to quickly fix a bug (Feature B).

```bash
# You're on feature/user-profile with uncommitted changes

# 1. Stash your current work
git stash save "WIP: user profile styling"

# 2. Create bugfix branch
git checkout develop
git pull origin develop
git checkout -b bugfix/login-error

# 3. Fix the bug
# ... make changes ...
git add .
git commit -m "fix: resolve login redirect issue"
git push origin bugfix/login-error

# 4. Go back to your feature
git checkout feature/user-profile
git stash pop  # Restore your work

# Continue where you left off!
```

---

### Scenario 6: Feature Takes Longer Than Expected

**Situation**: You've been working on your branch for a week. The team has merged 15 PRs to `develop`. You're way behind.

```bash
# Option 1: Merge develop regularly (do this daily!)
git checkout develop
git pull origin develop
git checkout feature/complex-feature
git merge develop
# Resolve any conflicts
git push origin feature/complex-feature

# Option 2: Rebase (cleaner history, but more complex)
git checkout develop
git pull origin develop
git checkout feature/complex-feature
git rebase develop
# Resolve conflicts one commit at a time
git push origin feature/complex-feature --force-with-lease
```

**Best practice**: Sync with `develop` at least once a day to avoid massive conflicts later!

---

### Scenario 7: Typo in Commit Message

**Situation**: You wrote "feat: add usr authentication" (typo!) but haven't pushed yet.

```bash
# Fix the last commit message
git commit --amend -m "feat: add user authentication"

# If you already pushed, you'll need to force push
git push origin feature/your-branch --force-with-lease
```

⚠️ **Warning**: Only amend commits that you haven't pushed, or use `--force-with-lease` carefully!

**Bonus tip**: If your commit was rejected by commit linting, you'll have to amend:
```bash
# Commit rejected because of bad format
git commit -m "Added feature"
# ✖ type may not be empty

# Fix it
git commit -m "feat: Add feature"
```

---

### Scenario 8: Need to Cherry-Pick a Commit

**Situation**: Your teammate fixed a critical bug in their branch. You need that specific fix in your branch.

```bash
# 1. Find the commit hash
git log feature/their-branch --oneline
# abc123 fix: resolve null pointer exception

# 2. Apply it to your branch
git checkout feature/your-branch
git cherry-pick abc123

# Done! That specific fix is now in your branch
```

---

### Scenario 9: Production Hotfix 🔥

**Situation**: Critical bug in production! You need to fix it ASAP.

```bash
# 1. Create hotfix from main (production)
git checkout main
git pull origin main
git checkout -b hotfix/critical-payment-bug

# 2. Fix the bug
# ... make changes ...
git add .
git commit -m "hotfix: fix payment processing error"

# 3. Push and create PR to main
git push origin hotfix/critical-payment-bug
# Create PR to main (not develop!)

# 4. After merging to main, also merge to develop
git checkout develop
git pull origin develop
git merge main
git push origin develop
```

---

### Scenario 10: Clean Up Old Branches

**Situation**: Your local Git has 20 old branches that are already merged.

```bash
# See all branches
git branch -a

# Delete local branch
git branch -d feature/old-feature

# If it complains (not merged), force delete
git branch -D feature/abandoned-experiment

# Clean up remote tracking branches that no longer exist
git fetch --prune

# See merged branches
git branch --merged

# Delete all local branches that are merged to main
git branch --merged main | grep -v "main" | xargs git branch -d
```

---

## GitHub Workflow Best Practices

GitHub (or GitLab/Bitbucket) is where your team collaborates on code. Mastering the platform workflow is just as important as knowing Git commands.

### Pull Requests (PRs)

A Pull Request is your way of saying "Hey team, I've finished this feature. Please review it before merging."

#### Creating a Great PR

**1. Write a Clear Title**
```
✅ Good:
- "feat: Add user authentication with OAuth2"
- "fix: Resolve memory leak in image processing"
- "refactor: Optimize database queries for dashboard"

❌ Bad:
- "Updates"
- "Fix stuff"
- "PR for ticket-123"
```

**2. Write a Detailed Description**

Use a template (many companies provide one):

```markdown
## Description
Implements JWT-based authentication system with refresh tokens.

## Type of Change
- [x] New feature
- [ ] Bug fix
- [ ] Breaking change
- [ ] Documentation update

## What does this PR do?
- Adds login/logout endpoints
- Implements JWT token generation and validation
- Adds refresh token mechanism
- Updates user model with authentication fields

## How to Test
1. Start the server: `npm run dev`
2. POST to `/api/auth/login` with credentials
3. Verify JWT token is returned
4. Use token to access protected endpoints
5. Test token refresh flow

## Screenshots (if applicable)
[Include screenshots for UI changes]

## Related Issues
Closes #234
Refs #189

## Checklist
- [x] Tests added/updated
- [x] Documentation updated
- [x] No breaking changes
- [x] Code follows style guidelines
- [x] Self-reviewed the code
```

**3. Keep PRs Small**
```
✅ Good PR size:
- 1-3 files changed
- <300 lines of code
- Single feature or fix
- Easy to review in 15-30 minutes

❌ Too large:
- 20+ files changed
- 1000+ lines of code
- Multiple features mixed together
- Takes hours to review
```

**Pro tip**: If your PR is getting large, split it into multiple smaller PRs!

```bash
# Instead of one huge PR:
git checkout -b feature/complete-auth-system
# ... 2000 lines of changes ...

# Do this:
git checkout -b feature/auth-models
# Add models only
git checkout -b feature/auth-endpoints
# Add endpoints (depends on models PR)
git checkout -b feature/auth-ui
# Add UI (depends on endpoints PR)
```

#### PR Review Process

**As the Author:**

1. **Self-review first**
   - Read through your own code in the GitHub interface
   - Look for debug logs, commented code, TODOs
   - Check for typos in comments

2. **Request specific reviewers**
   - Tag team members familiar with that area
   - "@john could you review the auth logic?"
   - "@sarah need your eyes on the UI changes"

3. **Respond to comments promptly**
   ```
   Reviewer: "This function is hard to read. Can we simplify?"
   
   ✅ Good response:
   "Good catch! I've refactored it into smaller functions. 
   See commit abc123"
   
   ❌ Bad response:
   "It works fine"
   ```

4. **Don't take feedback personally**
   - Code reviews are about the code, not you
   - Every developer gets feedback
   - It's how we all improve!

5. **Mark conversations as resolved**
   - After addressing feedback, resolve the thread
   - Keeps the review organized

**As a Reviewer:**

1. **Be constructive and kind**
   ```
   ❌ "This code is terrible"
   ✅ "Consider extracting this logic into a separate function 
      for better readability"
   
   ❌ "Why didn't you add tests?"
   ✅ "Could we add a test case for the error handling path?"
   ```

2. **Use PR review features**
   - 💬 **Comment**: Ask questions or suggest improvements
   - ✅ **Approve**: Code looks good, ready to merge
   - 🔄 **Request Changes**: Issues that must be fixed before merge

3. **Focus on important things**
   - **Critical**: Security issues, bugs, breaking changes
   - **Important**: Performance, architecture, test coverage
   - **Nice-to-have**: Code style (if not covered by linter), naming

4. **Test the code**
   ```bash
   # Checkout the PR branch
   git fetch origin
   git checkout feature/user-auth
   
   # Run tests
   npm test
   
   # Try it locally
   npm run dev
   # Test the feature manually
   ```

5. **Approve promptly**
   - Don't leave PRs hanging for days
   - If you can't review soon, say so
   - Unblock your teammates!

#### Common PR Patterns

**Draft PRs**
```markdown
Create a Draft PR when:
- Work in progress, not ready for review
- Want early feedback on approach
- Need CI checks to run

Title: "WIP: add user authentication"
Or use GitHub's "Draft PR" feature
```

**Stacked PRs**
```bash
# PR #1: Database changes
feature/auth-db → develop

# PR #2: API endpoints (depends on #1)
feature/auth-api → feature/auth-db

# PR #3: UI (depends on #2)
feature/auth-ui → feature/auth-api

Merge in order: #1 → #2 → #3
```

**Co-authored commits** (pair programming)
```bash
git commit -m "feat: implement payment processing

Co-authored-by: John Doe <john@company.com>"
```

### GitHub Issues

Issues are how your team tracks bugs, features, and tasks.

#### Creating Good Issues

**Bug Report Template:**
```markdown
## Bug Description
Payment fails when using international credit cards

## Steps to Reproduce
1. Go to checkout page
2. Enter international card (4242424242424242)
3. Click "Pay Now"
4. Error appears: "Invalid card"

## Expected Behavior
Payment should process successfully for international cards

## Actual Behavior
Error message appears and payment fails

## Environment
- Browser: Chrome 120
- OS: macOS Sonoma
- App Version: 2.3.1

## Screenshots
[Attach screenshot of error]

## Additional Context
Works fine with domestic cards. Started after v2.3.0 release.
```

**Feature Request Template:**
```markdown
## Feature Description
Add ability to export user data as CSV

## Use Case
Administrators need to generate reports for compliance audits

## Proposed Solution
- Add "Export" button in admin dashboard
- Generate CSV with all user fields
- Send download link via email for large exports

## Alternatives Considered
- JSON export (not user-friendly for non-technical users)
- Excel export (adds dependency)

## Priority
Medium - needed for Q1 audit
```

#### Linking Issues and PRs

```bash
# In your commit message:
git commit -m "fix: resolve payment validation issue

Closes #123"

# In your PR description:
# Closes #123
# Fixes #234
# Resolves #345
# Refs #456 (related but doesn't close)

# When the PR merges, linked issues auto-close!
```

#### Using Labels

```
🐛 bug          - Something isn't working
✨ enhancement   - New feature or request
📝 documentation - Documentation improvements
🔥 priority:high - Urgent, needs immediate attention
🆘 help wanted   - Good for community/new contributors
🎓 good first issue - Easy pickings for newcomers
🚧 in progress   - Someone is working on this
⏸️  blocked      - Waiting on something else
```

### GitHub Projects & Milestones

#### Using Project Boards

```
Kanban Board:
┌─────────┬────────────┬────────────┬──────┐
│ Backlog │ To Do      │ In Progress│ Done │
├─────────┼────────────┼────────────┼──────┤
│ #123    │ #234 👤John│ #345 👤Sarah│ #456 │
│ #124    │ #235       │ #346 👤Mike │ #457 │
│ #125    │            │            │ #458 │
└─────────┴────────────┴────────────┴──────┘
```

**Move issues through the board:**
- Pick from "To Do" when starting work
- Move to "In Progress" and assign yourself
- Link your PR to the issue
- Auto-moves to "Done" when PR merges

#### Milestones

```markdown
Milestone: v2.0.0 Release
Due: Dec 31, 2025
Progress: 12/20 issues closed

Issues:
- [x] #234 User authentication
- [x] #235 Payment integration
- [ ] #236 Admin dashboard
- [ ] #237 Email notifications
...
```

### Branch Protection Rules

Most companies protect important branches. You'll see these requirements:

#### Common Protection Rules

**1. Require Pull Request Reviews**
```
❌ Can't push directly to main/develop
✅ Must create PR
✅ Must get 1-2 approvals
```

**2. Require Status Checks**
```
✅ All tests must pass
✅ Linting must pass
✅ Build must succeed
✅ Code coverage threshold met
```

**3. Require Branches Up to Date**
```
❌ Can't merge if branch is behind develop
✅ Must update branch first
```

**4. No Force Push**
```
❌ git push --force (blocked on protected branches)
```

#### What This Means for You

```bash
# This won't work on protected branches:
git checkout main
git commit -m "feat: add feature"
git push origin main
# ❌ ERROR: Protected branch

# You must:
git checkout -b feature/my-feature
git commit -m "feat: add feature"
git push origin feature/my-feature
# Create PR on GitHub
# ✅ Get approval
# ✅ Merge via GitHub interface
```

### CI/CD Integration

Continuous Integration runs automatically on every PR.

#### What CI Checks

**Typical CI Pipeline:**
```yaml
1. 🧪 Run tests
   ├── Unit tests
   ├── Integration tests
   └── E2E tests

2. 🎨 Run linters
   ├── ESLint (code quality)
   ├── Prettier (formatting)
   └── Commitlint (commit messages)

3. 🏗️  Build project
   └── Ensure code compiles

4. 📊 Check coverage
   └── Must maintain 80% coverage

5. 🔒 Security scan
   └── Check for vulnerabilities
```

#### When CI Fails

```
Your PR:
❌ CI/CD Failed
  ❌ Tests (3 failures)
  ❌ Lint (5 errors)
  ✅ Build
  ✅ Coverage
```

**How to fix:**
```bash
# 1. Check the CI logs on GitHub
#    Click on the red X → Details

# 2. Run tests locally
npm test

# 3. Fix the issues
# ... make changes ...

# 4. Commit and push
git add .
git commit -m "fix: resolve test failures"
git push origin feature/your-branch

# CI automatically runs again!
```

**Pro tip**: Run CI checks locally before pushing:
```bash
# Run all the things:
npm test
npm run lint
npm run build

# Or use a pre-push hook to do it automatically
```

### GitHub Actions (Quick Overview)

Your repository might use GitHub Actions for automation.

**Common workflows you'll see:**
```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - run: npm install
      - run: npm test
      - run: npm run lint
```

**What triggers workflows:**
- Push to any branch
- Opening/updating a PR
- Merging to main
- Scheduled (daily security scans)
- Manual trigger

### Notifications & Mentions

#### Using @mentions

```markdown
# In PR or issue comments:

@john can you review the authentication logic?

@team/backend-devs heads up, this changes the API

@sarah this might affect your feature-x branch
```

#### Managing Notifications

**GitHub notification levels:**
- 🔔 **Participating**: You're mentioned or involved
- 👀 **Watching**: You're subscribed to the repo
- 🔕 **Ignoring**: No notifications

**Pro tips:**
```
✅ Watch repositories you work on actively
✅ Unwatch repositories after you leave the project
✅ Use email filters to organize GitHub notifications
✅ Check notifications daily (don't ignore your team!)
❌ Don't watch EVERYTHING (notification overload)
```

### GitHub Tips & Tricks

#### Keyboard Shortcuts
```
?          - Show all shortcuts
t          - Search files in repo
/          - Focus search bar
g c        - Go to Code tab
g i        - Go to Issues
g p        - Go to Pull Requests
.          - Open in github.dev (VS Code in browser!)
```

#### Search Like a Pro
```
# Find your open PRs
is:pr author:@me is:open

# Find PRs waiting for your review
is:pr review-requested:@me is:open

# Find issues assigned to you
is:issue assignee:@me is:open

# Search in code
function authentication language:javascript

# Find recent commits
author:john since:2025-11-01
```

#### PR Templates

Your repo might have automatic PR templates:
```
.github/PULL_REQUEST_TEMPLATE.md
```

They auto-fill when you create a PR. Just fill in the blanks!

#### Code Review Comments

**Suggest changes directly:**
```markdown
# Instead of:
"Change this line to use const instead of let"

# GitHub lets you suggest code:
```suggestion
const user = getUser();
```
# The author can apply it with one click!
```

### Collaboration Etiquette

#### ✅ DO

1. **Review PRs promptly**
   - Don't leave teammates blocked for days
   - Even a quick "LGTM" helps

2. **Be responsive to feedback**
   - Acknowledge comments
   - Fix issues or explain why not

3. **Keep discussions on GitHub**
   - Don't discuss changes only in Slack
   - Others need to see the context

4. **Use reactions**
   - 👍 Agree
   - 👀 Looking into it
   - 🎉 Great work!
   - ❤️ Thanks!

5. **Update PR status**
   - Convert to draft if you need more time
   - Comment if you're blocked

#### ❌ DON'T

1. **Don't merge your own PRs** (unless allowed)
   - Wait for approval
   - Respect the review process

2. **Don't approve PRs you don't understand**
   - Ask questions
   - It's okay to say "I'm not familiar with this area"

3. **Don't ignore CI failures**
   - Fix them before requesting review
   - Reviewers shouldn't review failing code

4. **Don't force-push after review starts**
   - Reviewers lose track of changes
   - Add new commits instead
   - Squash when merging

5. **Don't ghost reviewers**
   - If you disagree, discuss
   - If you're busy, say so

### Real Scenarios

#### Scenario 1: Your PR Has Merge Conflicts

```
GitHub says: "This branch has conflicts that must be resolved"
```

**Solution:**
```bash
git checkout develop
git pull origin develop
git checkout feature/your-branch
git merge develop
# Fix conflicts in your editor
git add .
git commit -m "merge: resolve conflicts with develop"
git push origin feature/your-branch
# PR automatically updates!
```

#### Scenario 2: CI Keeps Failing

```
Every time you push, tests fail. But they pass locally! 😤
```

**Common causes:**
```bash
# Different Node version
# Check .nvmrc or package.json
nvm use

# Missing environment variables
# CI needs them in GitHub Settings → Secrets

# Timing issues in tests
# Tests might be flaky

# Database state
# CI uses clean database, yours has data
```

#### Scenario 3: Accidental Merge to Main

```
You clicked "Merge" on a PR to main instead of develop! 😱
```

**Solution:**
```bash
# 1. Immediately notify team in Slack/Teams
# 2. If just merged (< 5 min), revert on GitHub:
#    Go to PR → Revert button
# 3. Or revert via Git:
git checkout main
git pull origin main
git revert -m 1 abc123  # The merge commit hash
git push origin main
# 4. Re-create PR to correct branch
```

#### Scenario 4: Need to Update Branch During Review

```
Reviewer: "Could you also update the documentation?"
```

**Solution:**
```bash
# You're on feature/your-branch
# Make the changes
vim docs/api.md

git add docs/api.md
git commit -m "docs: update API documentation per review"
git push origin feature/your-branch

# PR updates automatically!
# Reviewer gets notified
```

---

## Release Management & Versioning

Releasing new versions is a critical part of software development. Many companies use automated tools to streamline this process.

### Semantic Versioning (SemVer)

Most projects follow **Semantic Versioning**: `MAJOR.MINOR.PATCH`

```
Version: 2.3.5
         │ │ │
         │ │ └─ PATCH: Bug fixes (backward compatible)
         │ └─── MINOR: New features (backward compatible)
         └───── MAJOR: Breaking changes
```

**Examples:**
```
1.0.0 → 1.0.1  (fix: bug fix)
1.0.1 → 1.1.0  (feat: new feature)
1.1.0 → 2.0.0  (feat!: breaking change)
```

**Version bumping rules:**
- `fix:` → Patch version (1.0.0 → 1.0.1)
- `feat:` → Minor version (1.0.0 → 1.1.0)
- `feat!:` or `BREAKING CHANGE:` → Major version (1.0.0 → 2.0.0)
- `chore:`, `docs:`, etc. → No version bump (or patch)

**Special versions:**
```
0.1.0         - Initial development
1.0.0         - First stable release
1.2.0-beta.1  - Pre-release (beta)
1.2.0-rc.1    - Release candidate
1.2.0-alpha.1 - Alpha release
```

### release-it: Automated Release Tool

**release-it** is a popular tool that automates the entire release process. It handles versioning, changelog generation, Git tagging, and publishing.

#### What release-it Does

1. ✅ Determines next version based on commits
2. ✅ Updates version in `package.json`
3. ✅ Generates/updates `CHANGELOG.md`
4. ✅ Creates Git commit for the release
5. ✅ Creates Git tag (e.g., `v1.2.0`)
6. ✅ Pushes changes and tags to remote
7. ✅ Creates GitHub release with notes
8. ✅ Publishes to npm (if configured)

#### Installation & Setup

Your project likely has release-it already configured, but here's how it's set up:

```bash
# Install (usually already in package.json)
npm install --save-dev release-it
```

**Configuration** (`.release-it.json`):
```json
{
  "git": {
    "commitMessage": "chore: release v${version}",
    "tagName": "v${version}",
    "requireBranch": "main",
    "requireCleanWorkingDir": true
  },
  "github": {
    "release": true,
    "releaseName": "Release v${version}"
  },
  "npm": {
    "publish": true
  },
  "plugins": {
    "@release-it/conventional-changelog": {
      "preset": "angular",
      "infile": "CHANGELOG.md"
    }
  }
}
```

**Add to `package.json`:**
```json
{
  "scripts": {
    "release": "release-it",
    "release:minor": "release-it minor",
    "release:major": "release-it major",
    "release:patch": "release-it patch",
    "release:dry": "release-it --dry-run"
  }
}
```

### Release Process: Step by Step

#### Prerequisites

```bash
# 1. Make sure you're on the main/master branch
git checkout main

# 2. Pull latest changes
git pull origin main

# 3. Ensure working directory is clean
git status
# Should show: "nothing to commit, working tree clean"

# 4. Make sure all tests pass
npm test

# 5. Ensure you have GitHub token configured
# Usually in ~/.release-it.json or environment variable
export GITHUB_TOKEN="your_github_token"
```

#### Running a Release

**Option 1: Automatic Version Detection** (Recommended)

```bash
# release-it analyzes commits and suggests version
npm run release
```

**Interactive prompts:**
```
? Select increment (next version): (Use arrow keys)
  patch (1.2.3 → 1.2.4)
❯ minor (1.2.3 → 1.3.0)
  major (1.2.3 → 2.0.0)
  prepatch (1.2.3 → 1.2.4-0)
  preminor (1.2.3 → 1.3.0-0)
  premajor (1.2.3 → 2.0.0-0)

? Commit (chore: release v1.3.0)? Yes
? Tag (v1.3.0)? Yes
? Push? Yes
? Create a release on GitHub (Release v1.3.0)? Yes
? Publish to npm? Yes
```

**Option 2: Specify Version Explicitly**

```bash
# Patch release (bug fixes)
npm run release:patch    # 1.2.3 → 1.2.4

# Minor release (new features)
npm run release:minor    # 1.2.3 → 1.3.0

# Major release (breaking changes)
npm run release:major    # 1.2.3 → 2.0.0

# Specific version
npx release-it 2.1.0
```

**Option 3: Dry Run** (Test without making changes)

```bash
# See what would happen without actually releasing
npm run release:dry

# Or
npx release-it --dry-run
```

This shows you:
- What version will be created
- What will be in the changelog
- What commits will be included
- No actual changes are made!

#### What Happens During Release

```bash
$ npm run release

🔍 Analyzing commits since v1.2.3...
📝 Found 5 commits:
   - feat: add user export functionality
   - fix: resolve login timeout issue
   - docs: update API documentation
   - test: add integration tests
   - chore: update dependencies

🎯 Suggested version: 1.3.0 (minor)
   Reason: Found 'feat' commits

📦 Updating package.json: 1.2.3 → 1.3.0
📝 Updating CHANGELOG.md...
✅ Git add package.json CHANGELOG.md
✅ Git commit "chore: release v1.3.0"
✅ Git tag v1.3.0
✅ Git push origin main
✅ Git push --tags
✅ GitHub release created
✅ Published to npm

🎉 Release complete!
   https://github.com/company/project/releases/tag/v1.3.0
```

### Generated CHANGELOG

release-it automatically generates a changelog from your conventional commits:

**CHANGELOG.md:**
```markdown
# Changelog

## [1.3.0](https://github.com/company/project/compare/v1.2.3...v1.3.0) (2025-12-04)

### Features

* Add user export functionality ([abc123](https://github.com/company/project/commit/abc123))
* Implement OAuth2 integration ([def456](https://github.com/company/project/commit/def456))

### Bug Fixes

* Resolve login timeout issue ([ghi789](https://github.com/company/project/commit/ghi789))
* Correct null pointer in payment ([jkl012](https://github.com/company/project/commit/jkl012))

### Documentation

* Update API documentation ([mno345](https://github.com/company/project/commit/mno345))

## [1.2.3](https://github.com/company/project/compare/v1.2.2...v1.2.3) (2025-11-20)

### Bug Fixes

* fix memory leak in processor ([pqr678](https://github.com/company/project/commit/pqr678))
```

### GitHub Release

release-it also creates a GitHub release with:
- Release title: "Release v1.3.0"
- Release notes (from changelog)
- Git tag reference
- Assets (if configured)

**Example GitHub Release:**
```markdown
# Release v1.3.0

## Features
- Add user export functionality (#234)
- Implement OAuth2 integration (#245)

## Bug Fixes  
- Resolve login timeout issue (#256)
- Correct null pointer in payment (#267)

## Documentation
- Update API documentation (#278)

**Full Changelog**: v1.2.3...v1.3.0
```

### Pre-releases (Beta, RC, Alpha)

#### Creating a Beta Release

```bash
# First beta
npx release-it --preRelease=beta
# 1.2.3 → 1.3.0-beta.0

# Next beta
npx release-it --preRelease=beta
# 1.3.0-beta.0 → 1.3.0-beta.1

# Tag is created as v1.3.0-beta.1
# npm publishes with tag 'beta'
```

**Installing beta versions:**
```bash
npm install package@beta
# or
npm install package@1.3.0-beta.1
```

#### Creating a Release Candidate

```bash
npx release-it --preRelease=rc
# 1.3.0-beta.2 → 1.3.0-rc.0
```

#### Graduating to Stable

```bash
# From pre-release to stable
npx release-it
# 1.3.0-rc.1 → 1.3.0
```

### Release Workflow in a Company

#### Typical Release Cycle

```
┌─────────────────────────────────────────────┐
│ Development Phase                           │
│ - Feature branches → develop                │
│ - Multiple PRs merged daily                 │
│ - Version: 1.2.3                           │
└─────────────┬───────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│ Code Freeze                                 │
│ - Create release branch: release/1.3.0      │
│ - Only bug fixes allowed                    │
│ - QA testing on release branch              │
└─────────────┬───────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│ Beta Release (Optional)                     │
│ - npm run release -- --preRelease=beta      │
│ - Version: 1.3.0-beta.0                     │
│ - Internal testing                          │
└─────────────┬───────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│ Release Candidate (Optional)                │
│ - npm run release -- --preRelease=rc        │
│ - Version: 1.3.0-rc.0                       │
│ - Final testing                             │
└─────────────┬───────────────────────────────┘
              ↓
┌─────────────────────────────────────────────┐
│ Production Release                          │
│ - Merge release/1.3.0 → main                │
│ - npm run release                           │
│ - Version: 1.3.0                            │
│ - Deploy to production                      │
│ - Merge main → develop                      │
└─────────────────────────────────────────────┘
```

#### Who Can Release?

**Usually restricted to:**
- Team leads
- Release managers
- Senior developers
- CI/CD automation (most common)

**As a junior developer:**
- You typically won't run releases yourself
- But you should understand the process
- Your commits directly affect the changelog!
- Good commit messages = good release notes

### Automated Releases with CI/CD

Most companies automate releases using GitHub Actions:

**Example workflow** (`.github/workflows/release.yml`):
```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    runs-on: ubuntu-latest
    if: "!contains(github.event.head_commit.message, 'chore: release')"
    steps:
      - uses: actions/checkout@v3
        with:
          fetch-depth: 0
          token: ${{ secrets.GITHUB_TOKEN }}
      
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          registry-url: 'https://registry.npmjs.org'
      
      - run: npm ci
      - run: npm test
      
      - name: Configure Git
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
      
      - name: Release
        run: npm run release -- --ci
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

**How it works:**
1. Any PR merged to main triggers the workflow
2. Runs tests
3. Analyzes commits since last release
4. Determines version bump
5. Creates release automatically
6. Publishes to npm

### Troubleshooting Releases

#### Problem: "Git working directory not clean"

```bash
# Check what's uncommitted
git status

# Commit or stash changes
git add .
git commit -m "chore: prepare for release"
# Or
git stash
```

#### Problem: "Not on required branch"

```bash
# release-it requires you to be on main/master
git checkout main
git pull origin main
```

#### Problem: "GitHub token not found"

```bash
# Set GitHub token
export GITHUB_TOKEN="ghp_your_token_here"

# Or add to ~/.release-it.json:
{
  "github": {
    "tokenRef": "GITHUB_TOKEN"
  }
}
```

#### Problem: "Release already exists"

```bash
# Check existing tags
git tag -l

# If you need to re-release (dangerous!):
git tag -d v1.3.0
git push origin :refs/tags/v1.3.0

# Then release again
npm run release
```

#### Problem: "npm publish failed"

```bash
# Check if you're logged into npm
npm whoami

# Login if needed
npm login

# Check if version already exists on npm
npm view package-name versions
```

### Manual Release (Without release-it)

If your project doesn't use release-it:

```bash
# 1. Update version in package.json
npm version patch  # or minor, or major
# This creates a commit and tag

# 2. Update CHANGELOG.md manually
vim CHANGELOG.md
git add CHANGELOG.md
git commit --amend --no-edit

# 3. Push with tags
git push origin main --tags

# 4. Create GitHub release manually
# Go to GitHub → Releases → Draft a new release

# 5. Publish to npm
npm publish
```

### Hotfix Releases

**Situation**: Critical bug in production!

```bash
# 1. Create hotfix branch from main
git checkout main
git pull origin main
git checkout -b hotfix/critical-bug

# 2. Fix the bug
vim src/payment.js
git add .
git commit -m "fix: resolve payment processing error"

# 3. Push and create PR to main
git push origin hotfix/critical-bug
# Create PR, get it reviewed and merged

# 4. After merge, release manager runs:
git checkout main
git pull origin main
npm run release:patch  # 1.3.0 → 1.3.1

# 5. Merge hotfix back to develop
git checkout develop
git merge main
git push origin develop
```

### Release Checklist

**Before releasing:**
```
☐ All tests passing
☐ All PRs for this release merged
☐ CHANGELOG reviewed and accurate
☐ Breaking changes documented
☐ Migration guide written (for major versions)
☐ On correct branch (main/master)
☐ Working directory clean
☐ GitHub token configured
☐ npm credentials set (if publishing)
```

**After releasing:**
```
☐ Verify GitHub release created
☐ Verify npm package published
☐ Test installation: npm install package@latest
☐ Deploy to production
☐ Announce release (Slack, email, etc.)
☐ Monitor for issues
☐ Merge main back to develop
```

### Tips for Junior Developers

1. **Write good commit messages**
   - They become your changelog!
   - `feat:` and `fix:` commits show up in release notes
   
2. **Understand SemVer**
   - Know when your change requires a major/minor/patch bump
   - Ask before making breaking changes

3. **Don't run releases yourself** (usually)
   - Wait until you're authorized
   - Mistakes can be costly

4. **Test before releases**
   - Your code might be in the next release
   - Make sure it works!

5. **Read the CHANGELOG**
   - See what's being released
   - Learn from other commits

6. **Ask questions**
   - "Is this a breaking change?"
   - "Should this be in the next release?"
   - "How do I version this?"

### Real-World Example

**Your team's workflow:**

```bash
# Week 1-2: Development
# Multiple developers merge features to develop

# Friday Week 2: Code freeze
# Release manager creates release branch
git checkout -b release/2.1.0

# Week 3: Testing & bug fixes
# Only critical fixes merged to release/2.1.0

# End of Week 3: Release
# Release manager:
git checkout main
git merge release/2.1.0
git push origin main
npm run release  # Creates v2.1.0

# Automatic deployment to production
# GitHub Action triggers
# Docker image built and deployed

# Post-release:
git checkout develop
git merge main
git push origin develop
git branch -d release/2.1.0

# Announce in Slack:
# 🎉 Version 2.1.0 released!
# Release notes: https://github.com/company/project/releases/tag/v2.1.0
# Deployed to production: https://app.company.com
```

---

## ClickUp-GitHub Integration

### Overview

Integrating ClickUp with GitHub creates a seamless workflow between task management and code development. This integration automatically links commits, branches, and pull requests to ClickUp tasks.

### Setting Up ClickUp-GitHub Integration

**Step 1: Enable Integration in ClickUp**
```
1. Go to ClickUp Settings
2. Navigate to Integrations
3. Find and click on GitHub
4. Click "Add to ClickUp"
5. Authorize GitHub access
6. Select repositories to connect
```

**Step 2: Link Your First Task**
```
1. Open a ClickUp task
2. Copy the task ID (e.g., CU-abc123)
3. Use this ID in your Git workflow
```

### Using Task IDs in Your Workflow

**Branch Naming with ClickUp IDs:**
```bash
# Format: type/CU-taskid-brief-description
git checkout -b feature/CU-2x9h4z-user-authentication

# Examples
git checkout -b bugfix/CU-3k8m2p-fix-login-error
git checkout -b hotfix/CU-1a5c7d-patch-security-issue
```

**Commit Messages with ClickUp IDs:**
```bash
# Format: type(scope): Action (#CU-taskid)
git commit -m "feat: Add OAuth login (#CU-2x9h4z)"
git commit -m "fix: Resolve validation error (#CU-3k8m2p)"
git commit -m "docs: Update API documentation (#CU-4j9n1q)"

# Alternative format (ClickUp ID at the start)
git commit -m "CU-2x9h4z feat: Add OAuth login functionality"
```

**Pull Request with ClickUp Integration:**
```markdown
## Description
Implements OAuth 2.0 authentication flow for user login.

## ClickUp Task
- Task ID: #CU-2x9h4z
- Link: https://app.clickup.com/t/2x9h4z

## Changes
- Added OAuth provider configuration
- Implemented login callback handler
- Updated user session management

## Testing
- [ ] Tested with Google OAuth
- [ ] Tested with GitHub OAuth
- [ ] Verified session persistence
```

### Automatic Linking Features

**What Gets Automatically Linked:**

1. **Commits**
   - Any commit with `#CU-taskid` or `CU-taskid` in the message
   - Shows up in ClickUp task activity
   - Displays commit message and author

2. **Branches**
   - Branches containing `CU-taskid` in the name
   - Listed under task attachments
   - Shows branch status (active/merged/deleted)

3. **Pull Requests**
   - PRs with ClickUp task ID in title or description
   - Shows PR status (open/merged/closed)
   - Displays reviewers and approval status

4. **Merge Events**
   - When PR is merged, task is automatically updated
   - Can trigger status changes (e.g., "In Dev" → "In Review")

### ClickUp Commands in GitHub

**Using @clickup Bot in PR Comments:**
```markdown
# Link additional tasks
@clickup link CU-abc123

# Unlink tasks
@clickup unlink CU-abc123

# Update task status
@clickup status CU-abc123 "In Review"

# Add time tracked
@clickup time CU-abc123 2h 30m
```

### Workflow Examples

**Example 1: Feature Development**
```bash
# 1. Pick up task from ClickUp
# Task: CU-5m2n8p "Implement user profile page"

# 2. Create branch
git checkout develop
git pull origin develop
git checkout -b feature/CU-5m2n8p-user-profile-page

# 3. Make changes and commit
git add src/pages/Profile.tsx
git commit -m "feat: Add user profile page layout (#CU-5m2n8p)"

git add src/components/ProfileCard.tsx
git commit -m "feat: Add profile card component (#CU-5m2n8p)"

git add tests/Profile.test.tsx
git commit -m "test: Add profile page tests (#CU-5m2n8p)"

# 4. Push and create PR
git push origin feature/CU-5m2n8p-user-profile-page

# 5. Create PR with task reference
gh pr create \
  --title "feat: Implement user profile page (#CU-5m2n8p)" \
  --body "Closes #CU-5m2n8p
  
  ## Changes
  - Created profile page layout
  - Added profile card component
  - Implemented edit functionality
  
  ## ClickUp Task
  https://app.clickup.com/t/5m2n8p"

# Result: All commits and PR automatically show in ClickUp task
```

**Example 2: Bug Fix with Multiple Tasks**
```bash
# Bug affects multiple features tracked in different tasks
git checkout -b bugfix/CU-7k3p9m-fix-validation-errors

# Commits reference primary task
git commit -m "fix: Resolve form validation errors (#CU-7k3p9m)"

# PR references all related tasks
gh pr create \
  --title "fix: Resolve validation errors (#CU-7k3p9m)" \
  --body "Fixes validation issues affecting multiple forms.

Related ClickUp Tasks:
- #CU-7k3p9m (Primary)
- #CU-8n4q2l (Signup form)
- #CU-9p5r3k (Profile form)

All three tasks will be updated when this PR merges."
```

**Example 3: Sprint Workflow**
```bash
# Monday: Sprint planning in ClickUp
# Tasks assigned with priorities

# Start highest priority task
git checkout -b feature/CU-1a2b3c-payment-integration

# Work on task throughout the week
git commit -m "feat: Add Stripe SDK integration (#CU-1a2b3c)"
git commit -m "feat: Implement payment form (#CU-1a2b3c)"
git commit -m "test: Add payment integration tests (#CU-1a2b3c)"

# ClickUp task automatically tracks:
# - All commits
# - Time spent on branch
# - PR status
# - Review comments

# Friday: Review completed tasks in ClickUp
# All linked commits and PRs are visible
```

### Status Automation

**Configure Automatic Status Changes:**

```yaml
# In ClickUp Settings > Integrations > GitHub > Automation

Triggers:
  - When PR is opened:
      Set status: "In Review"
  
  - When PR is approved:
      Set status: "Approved"
  
  - When PR is merged:
      Set status: "Done"
  
  - When branch is deleted:
      Set status: "Deployed"
```

**Manual Status Updates from Git:**
```bash
# Use ClickUp CLI or API
clickup task update CU-abc123 --status "In Progress"

# Or use commit message conventions (if configured)
git commit -m "feat: Complete login feature [status: Ready for Review] (#CU-abc123)"
```

### Best Practices for ClickUp-GitHub Integration

**1. Consistent Task ID Placement:**
```bash
# ✅ Good - Clear and at the end
git commit -m "feat: Add user authentication (#CU-abc123)"
git commit -m "fix: Resolve memory leak (#CU-def456)"

# ✅ Also good - At the start
git commit -m "CU-abc123 feat: Add user authentication"

# ❌ Bad - Missing task ID
git commit -m "feat: Add user authentication"

# ❌ Bad - Inconsistent format
git commit -m "feat: Add auth CU-abc123"
```

**2. One Primary Task per Branch:**
```bash
# ✅ Good - Focused branch
feature/CU-abc123-user-authentication

# ❌ Bad - Multiple unrelated tasks
feature/CU-abc123-CU-def456-multiple-features
```

**3. Link Related Tasks in PR Description:**
```markdown
## Primary Task
#CU-abc123

## Related Tasks
- #CU-def456 (Dependency)
- #CU-ghi789 (Follow-up work)
```

**4. Use ClickUp Fields in Commits:**
```bash
# Track time
git commit -m "feat: Add payment gateway (#CU-abc123) [time: 3h]"

# Add labels
git commit -m "fix: Security patch (#CU-abc123) [label: security]"
```

### Troubleshooting Integration Issues

**Problem: Task Not Linking Automatically**
```bash
# Check 1: Verify task ID format
# Correct formats:
#CU-abc123
CU-abc123
(#CU-abc123)

# Check 2: Ensure repository is connected in ClickUp
# Settings > Integrations > GitHub > Manage Repositories

# Check 3: Verify commit is pushed
git log --oneline  # See commit locally
git push origin feature-branch

# Check 4: Wait a few minutes
# Integration can take 1-5 minutes to sync
```

**Problem: PR Not Showing in ClickUp**
```markdown
# Solution: Mention task ID in PR title or description
Title: "feat: User authentication (#CU-abc123)"

Or in description:
Implements #CU-abc123
Fixes #CU-abc123
Closes #CU-abc123
```

**Problem: Wrong Task Status After Merge**
```
# Solution: Update automation rules in ClickUp
Settings > Integrations > GitHub > Edit Automation
Verify status mappings are correct
```

### Advanced Integration Features

**ClickUp Slash Commands in PR Comments:**
```markdown
# Update task priority
/clickup priority CU-abc123 urgent

# Assign task
/clickup assign CU-abc123 @username

# Add checklist item
/clickup checklist CU-abc123 "Deploy to staging"

# Add comment to task
/clickup comment CU-abc123 "PR is ready for review"
```

**GitHub Actions Integration:**
```yaml
# .github/workflows/clickup-sync.yml
name: ClickUp Sync

on:
  pull_request:
    types: [opened, closed]

jobs:
  update-clickup:
    runs-on: ubuntu-latest
    steps:
      - name: Update ClickUp Task
        uses: clickup/github-action@v1
        with:
          api-token: ${{ secrets.CLICKUP_API_TOKEN }}
          task-id: ${{ github.event.pull_request.head.ref }}
          status: ${{ github.event.action == 'closed' && 'Done' || 'In Review' }}
```

**Custom Webhooks:**
```javascript
// Webhook listener for custom automation
const express = require('express');
const app = express();

app.post('/clickup-webhook', (req, res) => {
  const { event, task_id, history_items } = req.body;
  
  if (event === 'taskStatusUpdated') {
    // Trigger GitHub Actions workflow
    // Or update GitHub issue labels
    // Or send Slack notification
  }
  
  res.sendStatus(200);
});
```

### Quick Reference: ClickUp-Git Commands

```bash
# Create branch with task
git checkout -b feature/CU-{taskid}-{description}

# Commit with task
git commit -m "{type}: {message} (#CU-{taskid})"

# PR title format
"feat: Feature name (#CU-{taskid})"

# Link multiple tasks in PR
"Closes #CU-task1, #CU-task2"

# Check integration status
# Visit: https://app.clickup.com/settings/integrations/github
```

---

## Best Practices

### ✅ DO

1. **Commit often, push regularly**
   ```bash
   # Small, focused commits are better than huge ones
   git commit -m "feat: add user model"
   git commit -m "feat: add user validation"
   git commit -m "test: add user model tests"
   ```

2. **Pull before you push**
   ```bash
   git pull origin develop  # Always sync first
   git push origin feature/your-branch
   ```

3. **Use descriptive branch names**
   - ✅ `feature/user-authentication`
   - ✅ `bugfix/login-redirect-error`
   - ❌ `fix`
   - ❌ `temp`
   - ❌ `john-branch`

4. **Write meaningful commit messages** (use Conventional Commits)
   ```bash
   # Good
   git commit -m "feat: Implement JWT authentication"
   git commit -m "fix: Resolve race condition in order processing"
   git commit -m "refactor(api): Simplify error handling"
   
   # Bad
   git commit -m "changes"
   git commit -m "wip"
   git commit -m "Fixed stuff"  # Wrong case, no proper type
   ```

5. **Review your changes before committing**
   ```bash
   git diff                 # See what changed
   git diff --staged        # See what's staged
   git status               # See the summary
   ```

6. **Keep your branch up to date**
   ```bash
   # Daily routine
   git checkout develop
   git pull origin develop
   git checkout feature/your-branch
   git merge develop
   ```

### ❌ DON'T

1. **Don't commit directly to main/develop**
   - Always use feature branches
   - These branches are usually protected anyway

2. **Don't commit sensitive information**
   ```bash
   # Never commit:
   # - API keys
   # - Passwords
   # - Database credentials
   # - .env files with secrets
   
   # Use .gitignore!
   ```

3. **Don't rewrite public history**
   ```bash
   # Dangerous if others are using your branch:
   git push --force
   
   # Safer alternative:
   git push --force-with-lease
   ```

4. **Don't create massive commits**
   ```bash
   # Bad: 50 files changed
   git add .
   git commit -m "updated everything"
   
   # Good: Logical, focused commits
   git add src/auth/
   git commit -m "feat: add authentication module"
   git add tests/auth/
   git commit -m "test: add authentication tests"
   ```

5. **Don't ignore merge conflicts**
   - Always test after resolving conflicts
   - Ask for help if you're unsure

---

## Common Mistakes & How to Fix Them

### Mistake 1: "I committed a secret key!" 🔐

```bash
# If you haven't pushed yet
git reset HEAD~1              # Undo the commit
# Remove the secret, add to .gitignore
git add .
git commit -m "feat: add feature without secrets"

# If you already pushed - the secret is in history!
# You need to:
# 1. Revoke the secret/key immediately
# 2. Use git filter-branch or BFG Repo-Cleaner
# 3. Force push (coordinate with team)
# 4. Better: ask your team lead for help!
```

### Mistake 2: "I can't push! 'Updates were rejected'"

```bash
# Someone else pushed changes
# Error: ! [rejected] feature/x -> feature/x (non-fast-forward)

# Solution:
git pull origin feature/your-branch  # Get their changes
# Resolve any conflicts if needed
git push origin feature/your-branch
```

### Mistake 3: "I merged the wrong branch!"

```bash
# You accidentally merged feature-x into your branch

# If you haven't pushed:
git reset --hard HEAD~1  # Undo the merge

# If you pushed:
git revert -m 1 abc123   # Revert the merge commit
```

### Mistake 4: "My branch is a mess!"

```bash
# Start fresh while keeping your changes
git stash                          # Save your work
git checkout develop
git pull origin develop
git checkout -b feature/clean-start
git stash pop                      # Restore your work
git add .
git commit -m "feat: implement feature (clean version)"
```

### Mistake 5: "I need to undo git add"

```bash
# Unstage everything
git reset

# Unstage specific file
git reset src/api/users.js
```

---

## Quick Reference

### Essential Commands

```bash
# Status & Info
git status                          # Check current state
git log --oneline                   # View commit history
git branch                          # List branches
git diff                            # See unstaged changes

# Basic Workflow
git checkout -b feature/name        # Create & switch to branch
git add .                           # Stage all changes
git commit -m "message"             # Commit changes
git push origin branch-name         # Push to remote

# Syncing
git fetch origin                    # Download remote changes
git pull origin branch-name         # Fetch + merge
git merge branch-name               # Merge branch into current

# Branch Management
git checkout branch-name            # Switch branch
git branch -d branch-name           # Delete local branch
git branch -a                       # List all branches

# Undoing Things
git checkout -- file.js             # Discard file changes
git reset HEAD~1                    # Undo last commit (keep changes)
git reset --hard HEAD~1             # Undo last commit (lose changes)
git revert commit-hash              # Create new commit that undoes changes

# Stashing
git stash                           # Save work temporarily
git stash pop                       # Restore stashed work
git stash list                      # See all stashes

# Conflict Resolution
git merge --abort                   # Cancel a merge
git rebase --abort                  # Cancel a rebase
```

### Common Workflows Cheat Sheet

**Start a new feature:**
```bash
git checkout develop
git pull origin develop
git checkout -b feature/my-feature
# code...
git add .
git commit -m "feat: description"
git push origin feature/my-feature
# Create PR
```

**Update your branch:**
```bash
git checkout develop
git pull origin develop
git checkout feature/my-feature
git merge develop
```

**Fix a merge conflict:**
```bash
# After git merge or git pull shows conflict
# 1. Open conflicting files, resolve markers
# 2. git add resolved-file.js
# 3. git commit
```

**Sync with remote branch:**
```bash
git fetch origin
git pull origin branch-name
```

---

## Getting Help

### When Stuck
1. **Check status**: `git status` tells you what state you're in
2. **Read the error message**: Git usually tells you what to do
3. **Google the error**: Chances are, someone else had the same issue
4. **Ask a senior dev**: Don't struggle for hours!

### Useful Resources
- [Official Git Documentation](https://git-scm.com/doc)
- [Oh Shit, Git!?!](https://ohshitgit.com/) - Fixing common mistakes
- [Learn Git Branching](https://learngitbranching.js.org/) - Interactive tutorial
- [Git Advanced Guide for Seniors](./git-advanced-guide-seniors.md) - For when you're ready to level up

### Team Communication
- Before force-pushing to shared branches, ask your team
- When in doubt about conflict resolution, consult the original author
- Use PR comments to discuss approach
- Don't be afraid to ask "stupid" questions - everyone was a beginner once!

---

## SOP Quick Reference for Juniors

### Daily Git Routine
```bash
# Morning
git checkout develop
git pull origin develop
git checkout -b feature/my-task

# Throughout the day
git add .
git commit -m "feat: Add feature description"
git push origin feature/my-task

# Before leaving
git status  # Make sure everything is committed
```

### Before Creating a PR
```
☐ All commits follow conventional commits format
☐ Tests pass locally
☐ Code linted and formatted
☐ No console.logs or debug code
☐ Branch is up to date with develop
☐ PR description is complete
☐ Linked to relevant issue/ticket
```

### When Reviewing a PR
```
☐ Read the description and linked issue
☐ Understand what problem is being solved
☐ Check code for obvious issues
☐ Test locally if possible
☐ Provide constructive feedback
☐ Approve if everything looks good
```

### When You Get Stuck
```
1. Try `git status` - tells you current state
2. Read the error message completely
3. Try `git log --oneline -10` - see recent history
4. Check this guide for the scenario
5. Ask a senior developer (don't struggle alone!)
```

### Git Commands You'll Use Daily
```bash
git status                        # Check current state
git add .                         # Stage all changes
git commit -m "type: Message"     # Commit changes
git push origin branch-name       # Push to remote
git pull origin develop           # Get latest changes
git checkout -b feature/name      # Create new branch
git checkout branch-name          # Switch branches
git log --oneline -10            # View recent commits
```

### Emergency Commands
```bash
# Undo last commit (keep changes)
git reset HEAD~1

# Discard all local changes
git checkout .

# Abort a merge
git merge --abort

# Stash work temporarily
git stash
git stash pop  # Restore later
```

### Good Habits to Build
```
✅ Commit frequently (small, logical chunks)
✅ Pull before starting work each day
✅ Write clear commit messages
✅ Keep PRs small and focused
✅ Respond to PR feedback promptly
✅ Test your code before pushing
✅ Ask questions when unsure
✅ Keep branches short-lived (< 1 week)
```

### Red Flags to Avoid
```
❌ Committing directly to main/develop
❌ Force pushing to shared branches
❌ Committing secrets or API keys
❌ Writing vague commit messages
❌ Creating massive PRs (500+ lines)
❌ Leaving PRs unfinished for weeks
❌ Ignoring CI failures
❌ Not testing before pushing
```

### Getting Help
```
1. This guide (bookmark it!)
2. Team's Git documentation
3. Your assigned mentor/buddy
4. Team Slack/Teams channel
5. Senior developers
6. Stack Overflow (for general Git questions)
```

---

## Final Tips

1. **Practice in a test repository** - Create a personal repo to experiment
2. **Read PR comments carefully** - Code reviews are learning opportunities
3. **Use a Git GUI if helpful** - Tools like GitKraken, SourceTree, or VS Code's Git integration can visualize branches
4. **Commit messages matter** - Your future self (and teammates) will thank you
5. **When in doubt, ask** - Breaking the repo is harder than you think, but ask before doing something scary!

---

## Remember

- **Git is your safety net** - Almost everything can be undone
- **Commits are cheap** - Make them often
- **Branches are cheap** - Create them liberally
- **Communication is key** - Talk to your team
- **Everyone makes mistakes** - Learn from them

Happy coding! 🚀

---

*Questions? Found an error? Open a PR or ask your team lead!*
