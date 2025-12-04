# Git Advanced Guide for Senior Developers: SOP & Best Practices

A comprehensive guide to advanced Git workflows, team leadership, and Standard Operating Procedures for senior developers.

## Table of Contents
- [Introduction](#introduction)
- [Senior Developer Responsibilities](#senior-developer-responsibilities)
- [Advanced Git Techniques](#advanced-git-techniques)
- [Repository Management](#repository-management)
- [Code Review Leadership](#code-review-leadership)
- [Release Management](#release-management)
- [Git Hooks & Automation](#git-hooks--automation)
- [Troubleshooting & Recovery](#troubleshooting--recovery)
- [Team Standards & SOPs](#team-standards--sops)
- [Performance & Optimization](#performance--optimization)
- [Security Best Practices](#security-best-practices)
- [Disaster Recovery](#disaster-recovery)
- [Mentoring Junior Developers](#mentoring-junior-developers)

---

## Introduction

As a senior developer, you're not just writing code—you're establishing standards, mentoring team members, managing releases, and ensuring repository health. This guide covers advanced Git techniques and Standard Operating Procedures (SOPs) that separate senior developers from the rest.

### Your Role
- **Technical Leadership**: Set Git standards and workflows
- **Code Quality Guardian**: Ensure high-quality commits and PRs
- **Release Manager**: Coordinate and execute releases
- **Mentor**: Guide junior developers through Git challenges
- **Problem Solver**: Handle complex Git issues and conflicts
- **Process Architect**: Design and improve development workflows

---

## Senior Developer Responsibilities

### Daily Responsibilities

**Morning Routine:**
```bash
# 1. Check overnight CI/CD results
# Review failed builds, broken tests

# 2. Review pending PRs
# Prioritize blocking/urgent reviews

# 3. Check repository health
git fetch --all --prune
git log --oneline --graph --all --decorate -20

# 4. Monitor branch proliferation
git branch -r | wc -l
# Alert if > 50 remote branches

# 5. Check for security alerts
# GitHub Security tab, Dependabot alerts
```

**Throughout the Day:**
- Review PRs within 4 hours
- Mentor junior developers on Git issues
- Enforce commit message standards
- Monitor CI/CD pipeline health
- Address merge conflicts in critical PRs

**Before EOD:**
- Ensure no PRs are blocked on you
- Clean up stale branches
- Update team on any blocking issues
- Plan next day's releases/merges

### Weekly Responsibilities

```bash
# Monday: Release planning
- Review milestone progress
- Plan week's release schedule
- Identify risky/large PRs

# Wednesday: Mid-week health check
- Review branch age report
- Check for abandoned PRs
- Audit recent commits quality

# Friday: Release execution
- Create release branch (if applicable)
- Execute release process
- Update documentation
- Clean up merged branches
```

### Monthly Responsibilities

1. **Repository Audit**
   - Review .gitignore effectiveness
   - Check repository size/growth
   - Audit Git LFS usage
   - Review branch protection rules

2. **Process Improvement**
   - Analyze PR cycle time metrics
   - Review commit message quality
   - Update SOP documentation
   - Team retrospective on Git workflow

3. **Security Review**
   - Audit commit signing usage
   - Review access permissions
   - Check for leaked secrets (using tools)
   - Update security policies

---

## Advanced Git Techniques

### Interactive Rebase Mastery

**Cleaning up commit history:**
```bash
# Rebase last 5 commits interactively
git rebase -i HEAD~5

# Commands in editor:
# pick   = use commit
# reword = use commit, but edit message
# edit   = use commit, but stop for amending
# squash = meld into previous commit
# fixup  = like squash, but discard message
# drop   = remove commit
```

**Real scenario: Clean up feature branch before merge:**
```bash
# Current messy history:
# abc123 feat: Add user service
# def456 wip
# ghi789 fix typo
# jkl012 feat: Add validation
# mno345 fix: Fix validation
# pqr678 update

git rebase -i HEAD~6

# Change to:
pick abc123 feat: Add user service
fixup def456 wip
drop ghi789 fix typo
pick jkl012 feat: Add validation
fixup mno345 fix: Fix validation
reword pqr678 update

# Result: 2 clean commits
# abc123 feat: Add user service
# jkl012 feat: Add user validation with error handling
```

**Autosquash workflow:**
```bash
# Make a commit to fix previous commit
git commit --fixup abc123

# Later, autosquash during rebase
git rebase -i --autosquash HEAD~5
# Automatically arranges fixup commits!
```

### Advanced Merging Strategies

**Understanding merge strategies:**
```bash
# 1. Recursive (default) - standard 3-way merge
git merge feature-branch

# 2. Ours - keep our changes in conflicts
git merge -X ours feature-branch

# 3. Theirs - prefer their changes
git merge -X theirs feature-branch

# 4. Octopus - merge multiple branches
git merge feature-1 feature-2 feature-3

# 5. Subtree - merge external project
git merge -s subtree external-repo/main
```

**Custom merge drivers:**
```bash
# .gitattributes
package-lock.json merge=npm-merge-driver
yarn.lock merge=yarn-merge-driver

# .git/config
[merge "npm-merge-driver"]
    name = automatically merge npm lockfiles
    driver = npx npm-merge-driver merge %A %O %B %P
```

### Cherry-Pick Like a Pro

**Cherry-pick range:**
```bash
# Pick commits from abc123 to def456
git cherry-pick abc123^..def456

# Pick without committing (review first)
git cherry-pick -n abc123

# Cherry-pick and modify message
git cherry-pick -e abc123
```

**Cherry-pick with conflict resolution:**
```bash
git cherry-pick abc123
# CONFLICT!

# Fix conflicts
vim conflicted-file.js
git add conflicted-file.js
git cherry-pick --continue

# Or abort
git cherry-pick --abort
```

### Reflog: The Time Machine

**Recover lost commits:**
```bash
# Oh no! Accidentally reset --hard
git reset --hard HEAD~5

# Find lost commits
git reflog
# abc123 HEAD@{0}: reset: moving to HEAD~5
# def456 HEAD@{1}: commit: feat: Important feature

# Recover!
git reset --hard def456
```

**Recover deleted branch:**
```bash
# Accidentally deleted feature branch
git branch -D feature/important

# Find it in reflog
git reflog | grep feature/important
# abc123 HEAD@{10}: checkout: moving from feature/important

# Restore
git checkout -b feature/important abc123
```

### Bisect for Bug Hunting

**Automated bisect:**
```bash
# Find commit that introduced bug
git bisect start
git bisect bad                    # Current commit is bad
git bisect good v1.2.0           # v1.2.0 was good

# Git checks out middle commit
# Test it
npm test

git bisect good   # or git bisect bad
# Repeat until found

git bisect reset  # Done
```

**Automated bisect with script:**
```bash
git bisect start HEAD v1.2.0
git bisect run npm test

# Git automatically tests each commit
# Finds the bad commit!
```

### Submodules & Subtrees

**Git Submodules:**
```bash
# Add submodule
git submodule add https://github.com/company/shared-lib.git libs/shared

# Clone repo with submodules
git clone --recursive https://github.com/company/project.git

# Update submodules
git submodule update --remote --recursive

# Remove submodule
git submodule deinit libs/shared
git rm libs/shared
rm -rf .git/modules/libs/shared
```

**Git Subtree (alternative to submodules):**
```bash
# Add subtree
git subtree add --prefix=libs/shared https://github.com/company/shared-lib.git main --squash

# Pull updates
git subtree pull --prefix=libs/shared https://github.com/company/shared-lib.git main --squash

# Push changes back
git subtree push --prefix=libs/shared https://github.com/company/shared-lib.git main
```

### Worktrees for Parallel Work

**Multiple working directories:**
```bash
# Create worktree for hotfix
git worktree add ../project-hotfix main

# Work on hotfix in parallel
cd ../project-hotfix
git checkout -b hotfix/critical-bug
# Fix bug...
git commit -m "fix: Resolve critical payment bug"
git push

# Back to main work
cd ../project
# Continue feature work

# List worktrees
git worktree list

# Remove worktree
git worktree remove ../project-hotfix
```

---

## Repository Management

### Branch Management SOP

**Branch Naming Standards:**
```bash
# Production branches
main                              # Production code
master                            # Legacy name for main
develop                           # Integration branch

# Feature branches
feature/JIRA-123-user-auth       # With ticket reference
feature/oauth-integration         # Descriptive name

# Maintenance branches
bugfix/fix-login-redirect
hotfix/critical-payment-bug
release/v2.1.0
support/v1.x                     # Long-term support

# Temporary branches
spike/performance-testing         # Research/exploration
experiment/new-architecture       # Experimental work
```

**Branch Lifecycle Management:**
```bash
# Weekly branch cleanup script
#!/bin/bash

# Find branches merged to main
git branch --merged main | grep -v "main\|develop" > merged-branches.txt

# Review and delete
while IFS= read -r branch; do
    echo "Delete $branch? (y/n)"
    read -r response
    if [[ "$response" == "y" ]]; then
        git branch -d "$branch"
        git push origin --delete "$branch"
    fi
done < merged-branches.txt

# Find stale branches (no commits in 30+ days)
git for-each-ref --format='%(refname:short) %(committerdate:relative)' refs/heads/ | \
    grep 'months\|years' > stale-branches.txt
```

**Automated branch protection:**
```bash
# GitHub API - protect main branch
curl -X PUT \
  -H "Authorization: token $GITHUB_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  https://api.github.com/repos/company/project/branches/main/protection \
  -d '{
    "required_status_checks": {
      "strict": true,
      "contexts": ["ci/test", "ci/lint", "ci/build"]
    },
    "enforce_admins": true,
    "required_pull_request_reviews": {
      "dismissal_restrictions": {},
      "dismiss_stale_reviews": true,
      "require_code_owner_reviews": true,
      "required_approving_review_count": 2
    },
    "restrictions": null
  }'
```

### Repository Health Monitoring

**Daily health check script:**
```bash
#!/bin/bash
# repo-health-check.sh

echo "=== Repository Health Report ==="
echo "Date: $(date)"
echo ""

# Repository size
echo "Repository size:"
du -sh .git

# Number of branches
echo ""
echo "Branch count:"
echo "  Local: $(git branch | wc -l)"
echo "  Remote: $(git branch -r | wc -l)"

# Recent activity
echo ""
echo "Commits this week:"
git log --since="1 week ago" --oneline | wc -l

# Large files
echo ""
echo "Largest files in repo:"
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  sed -n 's/^blob //p' | \
  sort --numeric-sort --key=2 --reverse | \
  head -10

# Detect potential issues
echo ""
echo "Potential issues:"

# Check for large commits
large_commits=$(git log --all --pretty=format:'%H %an' --shortstat | \
  awk '/^ [0-9]/ { files += $1; inserted += $4; deleted += $6 } 
       /^[a-f0-9]/ { if (files > 50) print files " files in " $0; files=0; inserted=0; deleted=0 }' | \
  head -5)

if [ -n "$large_commits" ]; then
    echo "⚠️  Large commits detected:"
    echo "$large_commits"
fi

# Check for uncommitted changes
if [[ -n $(git status -s) ]]; then
    echo "⚠️  Uncommitted changes in main/develop"
fi

# Check for unmerged branches
old_branches=$(git for-each-ref --sort=committerdate refs/heads/ --format='%(refname:short) %(committerdate:relative)' | \
  grep 'month\|year' | head -5)

if [ -n "$old_branches" ]; then
    echo "⚠️  Stale branches (>1 month old):"
    echo "$old_branches"
fi

echo ""
echo "=== End Report ==="
```

### Git LFS Management

**Setting up Git LFS:**
```bash
# Install Git LFS
git lfs install

# Track large files
git lfs track "*.psd"
git lfs track "*.mp4"
git lfs track "*.zip"
git lfs track "design/**/*.ai"

# Commit .gitattributes
git add .gitattributes
git commit -m "chore: Add Git LFS tracking"

# Migrate existing files
git lfs migrate import --include="*.psd,*.mp4" --everything
```

**LFS storage monitoring:**
```bash
# Check LFS usage
git lfs ls-files

# Show LFS file sizes
git lfs ls-files -s

# Prune old LFS objects
git lfs prune

# Fetch all LFS objects
git lfs fetch --all
```

---

## Code Review Leadership

### Code Review SOP

**As Lead Reviewer:**

**1. Initial Review (5 minutes):**
```markdown
Quick checks:
- [ ] PR description is complete
- [ ] Linked to issue/ticket
- [ ] CI/CD passing
- [ ] No merge conflicts
- [ ] Reasonable size (<500 lines)
- [ ] Tests included
```

**2. Deep Review (20-30 minutes):**
```markdown
Code quality:
- [ ] Follows coding standards
- [ ] No code smells
- [ ] Proper error handling
- [ ] Security considerations
- [ ] Performance implications

Architecture:
- [ ] Fits existing patterns
- [ ] No unnecessary complexity
- [ ] Proper abstraction levels
- [ ] SOLID principles followed

Testing:
- [ ] Unit tests cover edge cases
- [ ] Integration tests if needed
- [ ] Test names are descriptive
- [ ] No flaky tests

Documentation:
- [ ] Code comments where needed
- [ ] API docs updated
- [ ] README updated if needed
- [ ] Migration guide for breaking changes
```

**3. Feedback Template:**
```markdown
## Summary
[One-line summary of changes]

## Review Feedback

### 🔴 Critical (Must Fix)
- [ ] Security: Credentials exposed in line 45
- [ ] Bug: Null pointer possible in error path

### 🟡 Important (Should Fix)
- [ ] Performance: N+1 query in user loop
- [ ] Architecture: Direct DB access in controller

### 🟢 Suggestions (Nice to Have)
- Consider extracting this logic to a helper function
- This could be simplified using array destructuring

### ✅ Good Work
- Excellent test coverage
- Clear variable naming
- Good error messages

## Decision
- [ ] Approve
- [x] Request Changes
- [ ] Comment Only

## Estimated Re-review Time
~15 minutes after changes
```

### Review Efficiency Techniques

**Batch reviews:**
```bash
# Review all PRs from specific author
gh pr list --author=johndoe --state=open

# Review PRs by label
gh pr list --label="ready-for-review"

# Checkout and test PR locally
gh pr checkout 123
npm test
npm run lint
```

**Code review checklist automation:**
```yaml
# .github/pr-review-checklist.yml
name: PR Review Checklist

on:
  pull_request:
    types: [opened]

jobs:
  add-checklist:
    runs-on: ubuntu-latest
    steps:
      - name: Add review checklist
        uses: actions/github-script@v6
        with:
          script: |
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## Review Checklist
              - [ ] Code follows style guidelines
              - [ ] Tests added/updated
              - [ ] Documentation updated
              - [ ] No breaking changes (or documented)
              - [ ] Performance considered
              - [ ] Security reviewed`
            })
```

### Handling Difficult Reviews

**When rejecting a PR:**
```markdown
Thank you for the contribution! I've identified some concerns that need to 
be addressed before we can merge:

**Critical Issues:**
1. [Specific issue with code example]
   
   Current code:
   ```javascript
   // problematic code
   ```
   
   Suggestion:
   ```javascript
   // better approach
   ```
   
   Rationale: [explain why]

2. [Another issue]

**Next Steps:**
1. Please address the critical issues
2. Add unit tests for the new validation logic
3. I'm happy to pair program on this if helpful

Let me know if you have questions! I want to help get this merged.
```

**When multiple reviews conflict:**
```markdown
Team, I see different opinions on the approach here. Let's align:

**Context:** [summarize the debate]

**Options:**
1. Approach A: [pros/cons]
2. Approach B: [pros/cons]

**My recommendation:** [decision with reasoning]

**Decision:** We'll go with [choice]. @author please update accordingly.

If anyone strongly disagrees, let's take this to a sync call.
```

---

## Release Management

### Release SOP

**Pre-Release Checklist (T-7 days):**
```bash
#!/bin/bash
# pre-release-check.sh

echo "=== Pre-Release Checklist ==="

# 1. All features merged?
echo "Checking milestone completion..."
gh issue list --milestone "v2.1.0" --state open

# 2. All tests passing?
echo "Checking CI status..."
gh run list --branch develop --limit 5

# 3. Documentation updated?
echo "Checking for doc changes..."
git diff origin/main...origin/develop -- docs/ README.md CHANGELOG.md

# 4. Dependencies up to date?
echo "Checking outdated dependencies..."
npm outdated

# 5. Security vulnerabilities?
echo "Checking for vulnerabilities..."
npm audit

# 6. Performance regression?
echo "Checking bundle size..."
npm run build
ls -lh dist/

echo ""
echo "=== Action Items ==="
echo "Review output above and address issues before release."
```

**Release Day Process:**

**Step 1: Create Release Branch**
```bash
# Create release branch from develop
git checkout develop
git pull origin develop
git checkout -b release/v2.1.0

# Bump version
npm version minor --no-git-tag-version
# Updates package.json: 2.0.5 -> 2.1.0

git add package.json package-lock.json
git commit -m "chore: Bump version to 2.1.0"
git push origin release/v2.1.0
```

**Step 2: Code Freeze & Testing**
```bash
# Announce in Slack/Teams
"🚨 Code freeze for v2.1.0 release
 
Release branch: release/v2.1.0
Only critical bug fixes will be accepted
Testing period: 2 days
Expected release: Friday 3 PM"

# Run full test suite
npm test
npm run test:e2e
npm run test:integration

# Perform manual testing
# - Smoke tests on staging
# - Critical user paths
# - Cross-browser testing
```

**Step 3: Bug Fixes (if needed)**
```bash
# Create bugfix on release branch
git checkout release/v2.1.0
git checkout -b bugfix/fix-critical-issue

# Fix bug
git commit -m "fix: Resolve critical payment issue"
git push origin bugfix/fix-critical-issue

# Create PR to release branch
gh pr create --base release/v2.1.0 --title "fix: Resolve critical payment issue"

# After merge, also cherry-pick to develop
git checkout develop
git cherry-pick <commit-hash>
git push origin develop
```

**Step 4: Create Release**
```bash
# Merge release branch to main
git checkout main
git pull origin main
git merge --no-ff release/v2.1.0
git push origin main

# Run release-it
npm run release -- --ci

# Or manual:
git tag -a v2.1.0 -m "Release version 2.1.0"
git push origin v2.1.0

# Create GitHub release
gh release create v2.1.0 \
  --title "Release v2.1.0" \
  --notes-file RELEASE_NOTES.md

# Merge back to develop
git checkout develop
git merge main
git push origin develop

# Clean up
git branch -d release/v2.1.0
git push origin --delete release/v2.1.0
```

**Step 5: Post-Release**
```bash
# Announce release
"✅ v2.1.0 Released!

📦 NPM: https://www.npmjs.com/package/project/v/2.1.0
📝 Release Notes: https://github.com/company/project/releases/tag/v2.1.0
🚀 Deployed to production

Key changes:
- User authentication improvements
- Performance optimizations
- Bug fixes

Thanks to all contributors! 🎉"

# Monitor production
# - Check error rates
# - Monitor performance metrics
# - Watch for user reports

# Document any issues
# Update runbook if needed
```

### Hotfix SOP

**Emergency hotfix process:**
```bash
# 1. Create hotfix branch from main (production)
git checkout main
git pull origin main
git checkout -b hotfix/critical-security-fix

# 2. Fix the issue
# Keep changes minimal!
git commit -m "fix: Patch critical security vulnerability CVE-2025-1234"

# 3. Test thoroughly
npm test
# Manual testing on production-like environment

# 4. Create PR to main (expedited review)
gh pr create --base main \
  --title "HOTFIX: Critical security vulnerability" \
  --label "priority:critical,hotfix"

# 5. After approval, merge and release immediately
git checkout main
git merge --no-ff hotfix/critical-security-fix
git push origin main

# 6. Create hotfix release
npm version patch  # 2.1.0 -> 2.1.1
git tag -a v2.1.1 -m "Hotfix: Security vulnerability patch"
git push origin v2.1.1
gh release create v2.1.1 --title "Hotfix v2.1.1" --notes "Security patch"

# 7. Deploy immediately
# Trigger production deployment

# 8. Merge to develop
git checkout develop
git merge main
git push origin develop

# 9. Clean up
git branch -d hotfix/critical-security-fix

# 10. Post-mortem (within 24 hours)
# Document what happened, why, and how to prevent
```

---

## Git Hooks & Automation

### Essential Git Hooks

**Pre-commit hook (`.husky/pre-commit`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🔍 Running pre-commit checks..."

# 1. Lint staged files
npx lint-staged

# 2. Check for console.logs
if git diff --cached | grep -E "console\.(log|debug|info)"; then
    echo "❌ Found console statements. Remove them before committing."
    exit 1
fi

# 3. Check for TODOs in staged files
if git diff --cached | grep -E "TODO|FIXME"; then
    echo "⚠️  Found TODO/FIXME comments. Create issues for them."
    # Warning only, don't block
fi

# 4. Check file sizes
large_files=$(git diff --cached --name-only | xargs ls -l 2>/dev/null | awk '$5 > 1048576 {print $9, $5}')
if [ -n "$large_files" ]; then
    echo "❌ Large files detected (>1MB). Use Git LFS:"
    echo "$large_files"
    exit 1
fi

echo "✅ Pre-commit checks passed"
```

**Commit-msg hook (`.husky/commit-msg`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

# Enforce conventional commits
npx commitlint --edit $1

# Additional custom checks
commit_msg=$(cat "$1")

# Check for ticket reference (optional)
if [[ ! "$commit_msg" =~ JIRA-[0-9]+ ]] && [[ ! "$commit_msg" =~ chore|docs ]]; then
    echo "⚠️  No JIRA ticket reference found. Consider adding it."
    # Warning only
fi

# Check for minimum length
if [ ${#commit_msg} -lt 20 ]; then
    echo "❌ Commit message too short. Provide more context."
    exit 1
fi
```

**Pre-push hook (`.husky/pre-push`):**
```bash
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

echo "🧪 Running pre-push checks..."

# 1. Run tests
npm test -- --coverage --passWithNoTests

if [ $? -ne 0 ]; then
    echo "❌ Tests failed. Fix them before pushing."
    exit 1
fi

# 2. Check for secrets
if git diff origin/$(git branch --show-current) | grep -E "(api_key|password|secret|token)" -i; then
    echo "⚠️  Potential secrets detected. Review carefully!"
    read -p "Continue? (y/n) " -n 1 -r
    echo
    if [[ ! $REPLY =~ ^[Yy]$ ]]; then
        exit 1
    fi
fi

# 3. Lint check
npm run lint

echo "✅ Pre-push checks passed"
```

**Post-merge hook (`.git/hooks/post-merge`):**
```bash
#!/bin/sh

echo "📦 Post-merge tasks..."

# Check if package.json changed
if git diff --name-only HEAD@{1} HEAD | grep -q "package.json"; then
    echo "📦 package.json changed. Running npm install..."
    npm install
fi

# Check if migrations exist
if [ -d "prisma/migrations" ] && git diff --name-only HEAD@{1} HEAD | grep -q "prisma/migrations"; then
    echo "🗃️  Database migrations detected. Run: npm run migrate"
fi

echo "✅ Post-merge tasks complete"
```

### Server-Side Hooks

**Pre-receive hook (server-side validation):**
```bash
#!/bin/bash
# On Git server (GitHub Enterprise, GitLab)

while read oldrev newrev refname; do
    # Prevent force push to main
    if [[ "$refname" == "refs/heads/main" ]]; then
        if [ "$oldrev" != "0000000000000000000000000000000000000000" ]; then
            # Check if force push
            if ! git merge-base --is-ancestor "$oldrev" "$newrev"; then
                echo "❌ Force push to main is not allowed!"
                exit 1
            fi
        fi
    fi
    
    # Validate commit messages
    for commit in $(git rev-list "$oldrev..$newrev"); do
        message=$(git log -1 --pretty=%B "$commit")
        
        # Check conventional commit format
        if ! echo "$message" | grep -qE "^(feat|fix|docs|style|refactor|test|chore|perf|ci|build|revert)(\(.+\))?: .+"; then
            echo "❌ Invalid commit message format in $commit"
            echo "   Must follow conventional commits"
            exit 1
        fi
    done
done

exit 0
```

---

## Troubleshooting & Recovery

### Advanced Conflict Resolution

**Complex three-way merge:**
```bash
# Understand the conflict
git log --merge --left-right --oneline

# See all versions
git show :1:file.txt  # Common ancestor
git show :2:file.txt  # Ours (current branch)
git show :3:file.txt  # Theirs (merging branch)

# Use mergetool for complex conflicts
git mergetool --tool=vimdiff
# Or: meld, kdiff3, p4merge

# Accept entire file from one side
git checkout --ours file.txt
git checkout --theirs file.txt
```

**Binary file conflicts:**
```bash
# Conflict in binary file (image, PDF, etc.)
# Choose one version
git checkout --ours image.png
git add image.png

# Or keep both
git checkout --ours image.png
mv image.png image-ours.png
git checkout --theirs image.png
mv image.png image-theirs.png
# Manually decide later
```

### Rewriting History Safely

**Interactive rebase with backup:**
```bash
# Create backup branch
git branch backup-before-rebase

# Perform rebase
git rebase -i HEAD~10

# If something goes wrong
git rebase --abort
git reset --hard backup-before-rebase

# If successful, delete backup
git branch -d backup-before-rebase
```

**Cleaning sensitive data from history:**
```bash
# Using BFG Repo-Cleaner (faster than filter-branch)
# https://rtyley.github.io/bfg-repo-cleaner/

# Remove file from all history
bfg --delete-files secrets.txt

# Remove passwords from all files
bfg --replace-text passwords.txt

# Clean up
git reflog expire --expire=now --all
git gc --prune=now --aggressive

# Force push (coordinate with team!)
git push --force --all
git push --force --tags
```

**Change author in history:**
```bash
# Change author for last commit
git commit --amend --author="New Author <email@example.com>"

# Change author for range
git rebase -i HEAD~10
# Mark commits as 'edit'
# For each:
git commit --amend --author="New Author <email@example.com>"
git rebase --continue
```

### Recovering from Disasters

**Repository corruption:**
```bash
# Check repository integrity
git fsck --full

# Fix corruption (if possible)
git fsck --full --no-reflog

# Clone fresh copy
cd ..
git clone --mirror original-repo recovered-repo
cd recovered-repo

# Recover specific objects
git cat-file -p <corrupted-hash>
```

**Detached HEAD recovery:**
```bash
# You're in detached HEAD and made commits
git log --oneline  # Note the commit hash

# Create branch from these commits
git branch recovery-branch <commit-hash>
git checkout main
git merge recovery-branch
```

**Accidentally deleted main branch:**
```bash
# Find last commit of main
git reflog show main
# main@{0}: commit: Last commit message

# Recreate main
git checkout -b main <commit-hash>
git push -f origin main  # If deleted remotely too
```

---

## Team Standards & SOPs

### Repository Setup SOP

**New repository checklist:**
```markdown
## Repository Initialization

### Step 1: Create Repository
- [ ] Create repo on GitHub/GitLab
- [ ] Choose visibility (public/private)
- [ ] Add description
- [ ] Add topics/tags

### Step 2: Initial Structure
```bash
# Initialize repo
git init
git branch -M main

# Create directory structure
mkdir -p src tests docs .github/workflows

# Create essential files
touch README.md
touch .gitignore
touch .gitattributes
touch LICENSE
touch CONTRIBUTING.md
touch CODE_OF_CONDUCT.md
touch SECURITY.md
```

### Step 3: Configuration Files
```bash
# .gitignore
node_modules/
.env
.env.local
dist/
build/
*.log
.DS_Store

# .gitattributes
* text=auto
*.js text eol=lf
*.jsx text eol=lf
*.json text eol=lf
*.md text eol=lf
*.yml text eol=lf

# .editorconfig
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 2
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
```

### Step 4: Branch Protection
- [ ] Protect main branch
- [ ] Require PR reviews (2 approvals)
- [ ] Require status checks
- [ ] Require branches up to date
- [ ] Enable conversation resolution

### Step 5: CI/CD Setup
- [ ] Create GitHub Actions workflows
- [ ] Configure automated tests
- [ ] Set up linting
- [ ] Configure deployment

### Step 6: Documentation
- [ ] README with setup instructions
- [ ] CONTRIBUTING guide
- [ ] Code of Conduct
- [ ] Architecture documentation
- [ ] API documentation

### Step 7: Team Access
- [ ] Add team members
- [ ] Configure permissions
- [ ] Set up CODEOWNERS

### Step 8: Integrations
- [ ] Connect project management tool
- [ ] Set up notifications
- [ ] Configure webhooks
- [ ] Enable Dependabot
```

### Commit Message Standards

**Comprehensive commit message guide:**
```markdown
# Commit Message Standards

## Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

## Types
- feat: New feature
- fix: Bug fix
- docs: Documentation only
- style: Formatting (no code change)
- refactor: Code restructuring
- perf: Performance improvement
- test: Adding/updating tests
- chore: Maintenance tasks
- ci: CI/CD changes
- build: Build system changes
- revert: Revert previous commit

## Rules
1. Subject line: 50 chars max
2. Capitalize first letter
3. No period at end
4. Imperative mood ("Add" not "Added")
5. Body: 72 chars per line
6. Separate subject from body with blank line
7. Use body to explain what and why, not how

## Examples

### Good
```
feat(auth): Add OAuth2 support

Implement OAuth2 authentication flow with Google and GitHub providers.
Add configuration for client IDs and secrets.
Include tests for authentication flow.

Closes #123
```

### Bad
```
fixed stuff
```

## Breaking Changes
```
feat(api)!: Change user endpoint response format

BREAKING CHANGE: The /api/users endpoint now returns user data
in a different structure. Clients must update to handle new format.

Migration guide: docs/migration-v2.md

Closes #456
```

## Scope
Use scope to indicate area of change:
- (api): API changes
- (ui): UI changes
- (auth): Authentication
- (db): Database
- (docs): Documentation

## Co-authors
```
feat: Add payment processing

Co-authored-by: Jane Doe <jane@example.com>
Co-authored-by: John Smith <john@example.com>
```
```

### PR Template

**`.github/PULL_REQUEST_TEMPLATE.md`:**
```markdown
## Description
<!-- Provide a detailed description of your changes -->

## Type of Change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature causing existing functionality to break)
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code refactoring
- [ ] Test improvements

## Related Issues
<!-- Link related issues: Closes #123, Refs #456 -->
Closes #

## Changes Made
<!-- List the specific changes made -->
- 
- 
- 

## Testing
<!-- Describe testing performed -->

### Test Coverage
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] E2E tests added/updated
- [ ] Manual testing completed

### How to Test
1. 
2. 
3. 

## Screenshots/Videos
<!-- If applicable, add screenshots or videos -->

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No new warnings generated
- [ ] Tests pass locally
- [ ] Dependent changes merged
- [ ] Migration guide created (if breaking change)

## Performance Impact
<!-- Describe any performance implications -->
- [ ] No performance impact
- [ ] Performance improved
- [ ] Potential performance concern (explain below)

## Security Considerations
<!-- Describe security implications -->
- [ ] No security impact
- [ ] Security review completed
- [ ] Secrets management verified

## Deployment Notes
<!-- Any special deployment considerations -->

## Rollback Plan
<!-- How to rollback if issues arise -->
```

---

## Performance & Optimization

### Repository Performance

**Reducing repository size:**
```bash
# Check repository size
du -sh .git

# Find large objects
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  sed -n 's/^blob //p' | \
  sort --numeric-sort --key=2 --reverse | \
  head -20

# Remove large files from history
git filter-branch --tree-filter 'rm -f path/to/large/file' HEAD
# Or use BFG (faster)
bfg --strip-blobs-bigger-than 10M

# Aggressive garbage collection
git gc --aggressive --prune=now
```

**Shallow clones for CI:**
```yaml
# GitHub Actions
- uses: actions/checkout@v3
  with:
    fetch-depth: 1  # Shallow clone

# Or
- run: git clone --depth 1 https://github.com/company/project.git
```

**Sparse checkout:**
```bash
# Clone only specific directories
git clone --filter=blob:none --sparse https://github.com/company/project.git
cd project
git sparse-checkout set src/ tests/
```

### Optimizing Git Operations

**Parallel operations:**
```bash
# Parallel fetch
git config fetch.parallel 4

# Parallel submodule update
git submodule update --jobs 4
```

**Caching credentials:**
```bash
# Cache for 1 hour
git config --global credential.helper 'cache --timeout=3600'

# Use OS keychain
git config --global credential.helper osxkeychain  # macOS
git config --global credential.helper manager      # Windows
```

**Repack for performance:**
```bash
# Optimize object database
git repack -ad --depth=250 --window=250

# Even more aggressive
git repack -Ad --window=1000 --depth=100
```

---

## Security Best Practices

### Commit Signing

**Setting up GPG signing:**
```bash
# Generate GPG key
gpg --full-generate-key

# List keys
gpg --list-secret-keys --keyid-format=long

# Configure Git
git config --global user.signingkey YOUR_KEY_ID
git config --global commit.gpgsign true
git config --global tag.gpgsign true

# Sign commits
git commit -S -m "feat: Add signed commit"

# Verify signatures
git log --show-signature
```

**SSH commit signing (modern approach):**
```bash
# Use SSH key for signing
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

### Secret Scanning

**Pre-commit secret detection:**
```bash
# Using detect-secrets
pip install detect-secrets

# Create baseline
detect-secrets scan > .secrets.baseline

# Add to pre-commit hook
detect-secrets-hook --baseline .secrets.baseline $(git diff --cached --name-only)
```

**GitHub secret scanning:**
```yaml
# Enable in repository settings
Settings → Security → Code security → Secret scanning
```

### Access Control

**CODEOWNERS file:**
```bash
# .github/CODEOWNERS

# Default owners
* @company/core-team

# Specific areas
/src/auth/** @company/security-team
/src/api/** @company/backend-team
/src/ui/** @company/frontend-team
/docs/** @company/docs-team
/.github/** @company/devops-team

# Specific files
package.json @company/core-team @company/devops-team
tsconfig.json @company/core-team
```

---

## Disaster Recovery

### Backup Strategies

**Automated repository backup:**
```bash
#!/bin/bash
# backup-repos.sh

BACKUP_DIR="/backup/git-repos"
DATE=$(date +%Y-%m-%d)

# List of critical repositories
REPOS=(
    "company/project-main"
    "company/project-api"
    "company/project-ui"
)

for repo in "${REPOS[@]}"; do
    echo "Backing up $repo..."
    mkdir -p "$BACKUP_DIR/$DATE"
    
    # Clone mirror
    git clone --mirror "https://github.com/$repo.git" \
        "$BACKUP_DIR/$DATE/$repo.git"
    
    # Create archive
    tar -czf "$BACKUP_DIR/$DATE/$repo.tar.gz" \
        -C "$BACKUP_DIR/$DATE" "$repo.git"
    
    rm -rf "$BACKUP_DIR/$DATE/$repo.git"
done

# Keep only last 30 days
find "$BACKUP_DIR" -type f -mtime +30 -delete
```

### Incident Response

**Emergency response checklist:**
```markdown
## Incident Response: Repository Compromise

### Immediate Actions (First 15 minutes)
- [ ] Identify compromised branches/commits
- [ ] Lock repository (disable pushes)
- [ ] Notify team via emergency channel
- [ ] Create incident ticket

### Investigation (30 minutes)
- [ ] Review recent commits: `git log --all --since="24 hours ago"`
- [ ] Check for unauthorized access
- [ ] Identify blast radius
- [ ] Document timeline

### Containment (1 hour)
- [ ] Revert malicious commits
- [ ] Force push clean history (if necessary)
- [ ] Rotate all credentials
- [ ] Reset GitHub tokens
- [ ] Update branch protection rules

### Recovery (2-4 hours)
- [ ] Restore from backup if needed
- [ ] Verify repository integrity: `git fsck`
- [ ] Rebuild affected deployments
- [ ] Run security scans

### Post-Incident (24 hours)
- [ ] Conduct post-mortem
- [ ] Update security procedures
- [ ] Implement additional protections
- [ ] Team debrief
- [ ] Document lessons learned

### Communication Template
```
SECURITY INCIDENT: Repository Compromise Detected

WHEN: [timestamp]
WHAT: [brief description]
IMPACT: [affected systems]
STATUS: [investigating/contained/resolved]

ACTIONS TAKEN:
1. [action 1]
2. [action 2]

NEXT STEPS:
- [next step 1]
- [next step 2]

POINT OF CONTACT: [name, contact]
```
```

---

## Mentoring Junior Developers

### Teaching Git Effectively

**Week 1: Fundamentals**
```markdown
## Topics
- Git mental model (working dir, staging, repo)
- Basic commands (add, commit, push, pull)
- Branch basics
- Reading git status

## Hands-on Exercise
1. Create feature branch
2. Make changes
3. Stage and commit
4. Push to remote
5. Create PR

## Common Mistakes to Watch For
- Committing directly to main
- Not pulling before pushing
- Unclear commit messages
- Committing too much at once
```

**Week 2: Branching & Merging**
```markdown
## Topics
- Feature branch workflow
- Merge conflicts
- Keeping branches in sync
- PR process

## Exercise
1. Create branch from develop
2. Meanwhile, simulate teammate merging to develop
3. Update feature branch
4. Resolve conflicts
5. Complete PR

## Teaching Moments
- Show how to read conflict markers
- Demonstrate `git log --graph`
- Practice resolving real conflicts
```

**Week 3: Advanced Concepts**
```markdown
## Topics
- Interactive rebase
- Cherry-pick
- Stash
- Reflog basics

## Exercise
1. Clean up messy commit history
2. Cherry-pick specific fix
3. Use stash for context switching
4. Recover "lost" commit

## Real-World Scenarios
- "I committed to wrong branch"
- "I need to undo my last commit"
- "I need changes from another branch"
```

### Common Junior Developer Issues

**Issue: Merge conflicts scare them**
```bash
# Teaching approach
# 1. Create artificial conflict together
git checkout -b demo-conflict
echo "version A" > file.txt
git add file.txt
git commit -m "Version A"

git checkout -b demo-conflict-2 HEAD~1
echo "version B" > file.txt
git add file.txt
git commit -m "Version B"

git merge demo-conflict
# CONFLICT!

# 2. Walk through resolution together
# 3. Show git status frequently
# 4. Emphasize: "You can't break anything"

# 5. Practice resolving conflicts
# Multiple practice rounds with different scenarios
```

**Issue: Unclear commit messages**
```bash
# Teaching approach
# 1. Show good vs bad examples
# Bad: "updates"
# Good: "feat: Add email validation to registration form"

# 2. Teach the "why" not just "what"
# 3. Use commit message template
# 4. Review their commits together

# 5. Set up commit linting early
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

**Issue: Fear of git commands**
```bash
# Teaching approach
# 1. Create safe practice repository
# 2. Demonstrate "Git is forgiving"
# 3. Show reflog recovery

# Example: "Breaking" things safely
git reset --hard HEAD~5
# "Oh no! Lost commits!"
git reflog
git reset --hard HEAD@{1}
# "They're back!"

# 4. Build confidence gradually
```

### Pair Programming Git Sessions

**Session structure:**
```markdown
## 30-Minute Pair Session

### 0-5 min: Setup
- Junior shares screen
- Review current task
- Discuss Git approach

### 5-20 min: Implementation
- Junior drives, senior navigates
- Encourage junior to explain their thinking
- Pause at decision points

### 20-25 min: Review
- Review git log together
- Check commit messages
- Ensure tests pass

### 25-30 min: Reflection
- What did we learn?
- What would you do differently?
- Any lingering questions?

### Follow-up
- Share relevant documentation
- Assign practice exercise
- Schedule next session
```

### Building Git Confidence

**Progressive challenge ladder:**
```markdown
## Level 1: Comfortable
- Creating branches
- Basic commits
- Opening PRs
- Reviewing others' PRs

## Level 2: Proficient  
- Resolving conflicts
- Interactive rebase (simple)
- Cherry-picking commits
- Using stash effectively

## Level 3: Advanced
- Complex rebases
- Reflog recovery
- Bisect for debugging
- Git hooks

## Level 4: Expert
- Repository management
- Release coordination
- Teaching others
- Setting standards
```

### Resources for Junior Developers

**Curated learning path:**
```markdown
## Week 1-2: Fundamentals
- Git Tutorial: https://git-scm.com/docs/gittutorial
- Learn Git Branching: https://learngitbranching.js.org/
- Company Git guide (junior guide you reviewed)

## Week 3-4: Practice
- Contribute to test project
- Review others' PRs
- Resolve practice conflicts

## Month 2: Real Work
- Take ownership of small features
- Participate in code reviews
- Practice commit hygiene

## Month 3: Mastery
- Handle complex merges
- Help newer juniors
- Suggest workflow improvements

## Ongoing
- Git newsletter/tips channel
- Weekly Git tip-of-the-week
- Bi-weekly Git Q&A sessions
```

---

## Appendix: SOP Quick Reference

### Daily Checklist
```
Morning:
☐ Check CI/CD status
☐ Review pending PRs
☐ Check for security alerts

Throughout Day:
☐ Review PRs within 4 hours
☐ Mentor juniors as needed
☐ Monitor pipeline health

Before EOD:
☐ Unblock pending PRs
☐ Clean stale branches
☐ Update team on blockers
```

### Weekly Checklist
```
Monday:
☐ Review sprint backlog
☐ Plan release schedule
☐ Identify risky changes

Wednesday:
☐ Mid-week health check
☐ Review branch age
☐ Check for abandoned PRs

Friday:
☐ Execute releases
☐ Clean merged branches
☐ Update documentation
```

### Monthly Checklist
```
☐ Repository audit
☐ Process improvement review
☐ Security audit
☐ Team retrospective
☐ Update SOPs
```

### Emergency Contacts
```
Repository Issues:
- DevOps Lead: [name] [contact]
- Git Admin: [name] [contact]

Security Incidents:
- Security Team: [contact]
- Incident Commander: [name] [contact]

Release Issues:
- Release Manager: [name] [contact]
- On-call Engineer: [rotation]
```

---

## Conclusion

Senior developers are the backbone of Git hygiene and repository health. Your expertise, standards, and mentorship shape how the entire team works with Git.

### Key Takeaways

1. **Lead by Example**: Your commits, PRs, and reviews set the standard
2. **Automate Ruthlessly**: Use hooks, CI/CD, and tooling to enforce standards
3. **Document Everything**: SOPs prevent mistakes and onboard new members
4. **Mentor Constantly**: Building great Git users is a senior's responsibility
5. **Stay Vigilant**: Regular audits prevent problems before they start

### Continuous Improvement

- Review and update SOPs quarterly
- Stay current with Git features and best practices
- Gather team feedback on workflows
- Measure and optimize key metrics (PR cycle time, commit quality, etc.)
- Share learnings with the broader community

### Final Thoughts

Being a senior developer means being responsible for more than just code—you're responsible for the health of the repository, the efficiency of the team, and the growth of junior developers. Use this guide as a foundation, but always adapt to your team's specific needs.

Remember: **Great senior developers make everyone around them better at Git.**

---

*Questions? Improvements? This is a living document. Contribute your learnings!*
