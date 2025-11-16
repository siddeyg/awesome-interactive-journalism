# Command Reference and Usage Guide

**Awesome Interactive Journalism - Practical Usage Documentation**

This guide provides practical commands, workflows, and examples for working with the Awesome Interactive Journalism repository.

---

## Table of Contents

1. [Getting Started](#1-getting-started)
2. [Repository Navigation](#2-repository-navigation)
3. [Search and Discovery](#3-search-and-discovery)
4. [Contributing Workflow](#4-contributing-workflow)
5. [Git Commands](#5-git-commands)
6. [Maintenance Tasks](#6-maintenance-tasks)
7. [Advanced Usage](#7-advanced-usage)
8. [Troubleshooting](#8-troubleshooting)

---

## 1. Getting Started

### 1.1 Clone the Repository

```bash
# Clone via HTTPS
git clone https://github.com/christopher-moeller/awesome-interactive-journalism.git

# Clone via SSH (if you have SSH keys set up)
git clone git@github.com:christopher-moeller/awesome-interactive-journalism.git

# Navigate to the repository
cd awesome-interactive-journalism
```

**Expected output:**
```
Cloning into 'awesome-interactive-journalism'...
remote: Enumerating objects: 150, done.
remote: Total 150 (delta 0), reused 0 (delta 0)
Receiving objects: 100% (150/150), done.
```

### 1.2 View the Repository Structure

```bash
# List all files
ls -la

# Show directory tree (if tree is installed)
tree

# Simple directory view
find . -type f -name "*.md"
```

**Expected structure:**
```
.
├── README.md
├── claude.md
└── docs/
    ├── index.md
    ├── command-reference.md
    └── artikel-deutsch.md
```

### 1.3 Read the Main List

```bash
# View README in terminal (full content)
cat README.md

# View with line numbers
cat -n README.md

# Page through the content
less README.md

# View first 50 lines
head -n 50 README.md
```

### 1.4 Open in Your Editor

```bash
# Open with default text editor
$EDITOR README.md

# Specific editors
vim README.md
nano README.md
code README.md  # VS Code
atom README.md  # Atom
```

---

## 2. Repository Navigation

### 2.1 Browse by Category

```bash
# View Maps section
grep -A 20 "## Maps" README.md

# View Storytelling section
sed -n '/## Storytelling/,/## Immersive Journalism/p' README.md

# View all category headers
grep "^## " README.md
```

**Example output:**
```
## Maps
## Storytelling
## Immersive Journalism
## Interactives
## Visualizations
## Investigations
## Drone / Satellite
## Who to follow
## Portfolios
```

### 2.2 Count Projects by Category

```bash
# Count total links (projects)
grep -c "^\* \[" README.md

# Count maps projects
sed -n '/## Maps/,/## Storytelling/p' README.md | grep -c "^\* \["

# Count all sections
for section in "Maps" "Storytelling" "Immersive Journalism" "Interactives" "Visualizations" "Investigations"; do
    count=$(grep -A 100 "## $section" README.md | grep -c "^\* \[")
    echo "$section: $count projects"
done
```

### 2.3 Extract All Project URLs

```bash
# Extract all URLs
grep -oP '(?<=\()http[^)]+' README.md

# Extract URLs to a file
grep -oP '(?<=\()http[^)]+' README.md > all_urls.txt

# Count unique domains
grep -oP '(?<=\()http[^)]+' README.md | \
    sed 's|http[s]*://||' | \
    cut -d'/' -f1 | \
    sort | uniq -c | sort -rn
```

**Example output:**
```
     45 www.nytimes.com
     18 www.theguardian.com
     12 www.washingtonpost.com
     10 www.bloomberg.com
      8 projects.propublica.org
```

---

## 3. Search and Discovery

### 3.1 Find Projects by Keyword

```bash
# Search for "election" projects
grep -i "election" README.md

# Search for "climate" or "environment"
grep -iE "climate|environment|warming" README.md

# Search with context (3 lines before and after)
grep -i -C 3 "visualization" README.md

# Case-insensitive search for multiple terms
grep -iE "3D|VR|virtual reality" README.md
```

**Example usage:**
```bash
# Find all New York Times projects
grep "New York Times" README.md

# Output:
# * [New York Times: The Best and Worst places to grow up]...
# * [New York Times: How North Carolina Voted]...
# * [New York Times: Mapping Segregation]...
```

### 3.2 Search by Organization

```bash
# Find all Guardian projects
grep "The Guardian:" README.md | wc -l

# List all unique organizations
grep -oP '(?<=\* \[)[^:]+(?=:)' README.md | sort | uniq -c | sort -rn

# Find projects from specific outlet
grep "ProPublica:" README.md
```

**Example output:**
```
     45 New York Times
     18 The Guardian
     12 Washington Post
     10 Bloomberg
      8 ProPublica
      6 Berliner Morgenpost
```

### 3.3 Find by Topic

```bash
# Topics: Politics
grep -iE "trump|clinton|brexit|election|politics" README.md

# Topics: Sports
grep -iE "olympics|phelps|bolt|tennis|sports" README.md

# Topics: Data/Tech
grep -iE "data|algorithm|machine|bias|code" README.md

# Topics: Environment
grep -iE "climate|warming|environment|satellite|greenland" README.md
```

### 3.4 Search Documentation

```bash
# Search across all documentation
grep -r "scrollytelling" .

# Search only in docs folder
grep -r "D3.js" docs/

# Search for technology mentions in analysis
grep -i "technology" claude.md
```

---

## 4. Contributing Workflow

### 4.1 Preparation

```bash
# Fork the repository on GitHub (via web interface)
# Then clone your fork
git clone https://github.com/YOUR-USERNAME/awesome-interactive-journalism.git
cd awesome-interactive-journalism

# Add upstream remote
git remote add upstream https://github.com/christopher-moeller/awesome-interactive-journalism.git

# Verify remotes
git remote -v
```

**Expected output:**
```
origin    https://github.com/YOUR-USERNAME/awesome-interactive-journalism.git (fetch)
origin    https://github.com/YOUR-USERNAME/awesome-interactive-journalism.git (push)
upstream  https://github.com/christopher-moeller/awesome-interactive-journalism.git (fetch)
upstream  https://github.com/christopher-moeller/awesome-interactive-journalism.git (push)
```

### 4.2 Create a Branch

```bash
# Create and switch to new branch
git checkout -b add-project-name

# Or separately
git branch add-project-name
git checkout add-project-name

# Verify current branch
git branch
```

### 4.3 Add a New Project

**Step 1: Determine the category**

Projects should be added to the most appropriate category:
- Maps - Geographic visualization
- Storytelling - Narrative-driven
- Immersive Journalism - 3D/VR
- Interactives - User participation
- Visualizations - Data charts
- Investigations - Data journalism
- Drone/Satellite - Aerial imagery

**Step 2: Verify quality criteria**

Ensure the project meets at least one criterion:
- [ ] Well designed
- [ ] Uses web technology innovatively
- [ ] Introduces new storytelling/visualization form
- [ ] Based on costly data research/investigation
- [ ] Engages users in new ways
- [ ] Works well on all devices

**Step 3: Format the entry**

```markdown
* [Organization: Project Title](https://url-to-project.com)
```

**Step 4: Insert alphabetically**

```bash
# Open README.md in your editor
$EDITOR README.md

# Add your entry in alphabetical order within the category
# Example: Adding "New York Times: Data Visualization Project"
# Should be placed between other NYT projects alphabetically
```

**Example addition:**
```markdown
## Visualizations

* [Bloomberg: Billionaires](http://www.bloomberg.com/billionaires/2016-09-27/cya)
* [Bloomberg: How Red Meat Joined the 478 Other Things That Might Give You Cancer](...)
* [Dear Data](http://www.dear-data.com/)
* [New York Times: Your New Project](https://example.com)  # ← NEW ENTRY
* [Financial Times: A visual history of women's Tennis](...)
```

### 4.4 Validate Your Addition

```bash
# Check markdown syntax
markdownlint README.md

# Validate URLs (if you have link checker installed)
markdown-link-check README.md

# Manual URL test
curl -I "https://your-new-project-url.com"

# Preview changes
git diff README.md
```

**Example git diff output:**
```diff
+++ README.md
@@ -95,6 +95,7 @@
 * [Dear Data](http://www.dear-data.com/)
+* [New York Times: Your New Project](https://example.com)
 * [Financial Times: A visual history of women's Tennis](...)
```

### 4.5 Commit Your Changes

```bash
# Stage the changes
git add README.md

# Commit with descriptive message
git commit -m "Add New York Times: Your New Project to Visualizations"

# More detailed commit message
git commit -m "Add New York Times: Your New Project

This project demonstrates innovative use of WebGL for
3D data visualization of economic trends. Meets criteria
for innovative technology use and new visualization forms."
```

### 4.6 Push and Create Pull Request

```bash
# Push to your fork
git push origin add-project-name

# If branch doesn't exist on remote
git push -u origin add-project-name
```

**Then on GitHub:**
1. Navigate to your fork
2. Click "Compare & pull request"
3. Write a clear description
4. Submit the pull request

**Good PR description example:**
```markdown
## Project Addition: NYT Data Visualization

**Category:** Visualizations

**Quality Criteria Met:**
- Innovative use of web technology (WebGL 3D rendering)
- New visualization form (interactive 3D economic data)

**Project URL:** https://example.com

This project demonstrates cutting-edge 3D data visualization
techniques and provides an excellent example of WebGL use
in journalism.
```

---

## 5. Git Commands

### 5.1 Basic Git Workflow

```bash
# Check status
git status

# View recent commits
git log --oneline -10

# View detailed commit history
git log --graph --oneline --decorate --all

# View changes
git diff

# View staged changes
git diff --staged
```

### 5.2 Syncing with Upstream

```bash
# Fetch latest changes from upstream
git fetch upstream

# Merge upstream changes into your main branch
git checkout main
git merge upstream/main

# Or rebase (cleaner history)
git rebase upstream/main

# Push updates to your fork
git push origin main
```

### 5.3 Branch Management

```bash
# List all branches
git branch -a

# Delete local branch
git branch -d branch-name

# Delete remote branch
git push origin --delete branch-name

# Rename branch
git branch -m old-name new-name
```

### 5.4 Undo Changes

```bash
# Discard changes in working directory
git checkout -- README.md

# Unstage file
git reset HEAD README.md

# Amend last commit
git commit --amend

# Reset to previous commit (careful!)
git reset --hard HEAD~1
```

---

## 6. Maintenance Tasks

### 6.1 Link Validation

```bash
# Extract all URLs
grep -oP '(?<=\()http[^)]+' README.md > urls.txt

# Check each URL (basic)
while read url; do
    echo "Checking: $url"
    curl -Is "$url" | head -1
done < urls.txt

# Using markdown-link-check (if installed)
npm install -g markdown-link-check
markdown-link-check README.md

# Save results
markdown-link-check README.md > link-check-results.txt 2>&1
```

**Example output:**
```
[✓] https://www.nytimes.com/interactive/... (200)
[✗] https://old-project.com/... (404)
[✓] https://www.theguardian.com/... (200)
```

### 6.2 Find Broken Links

```bash
# Test each URL and show status codes
grep -oP '(?<=\()http[^)]+' README.md | while read url; do
    status=$(curl -o /dev/null -s -w "%{http_code}" "$url")
    echo "$status $url"
done | grep "^404"

# Find HTTP (non-HTTPS) links
grep -oP '(?<=\()http://[^)]+' README.md
```

### 6.3 Update Broken Links

```bash
# Find and replace a broken link
sed -i 's|old-url.com|new-url.com|g' README.md

# Or use interactive mode
vim README.md
# Then use: :%s/old-url/new-url/gc
```

### 6.4 Add Archive Links

For broken links, add Wayback Machine archives:

```bash
# Example: Replace broken link with archive
# Before: [Project](http://broken-link.com)
# After: [Project](https://web.archive.org/web/*/http://broken-link.com)
```

### 6.5 Statistics and Reports

```bash
# Total projects
echo "Total projects: $(grep -c '^\* \[' README.md)"

# Projects per category
echo "=== Projects by Category ==="
for section in "Maps" "Storytelling" "Immersive Journalism" "Interactives" \
               "Visualizations" "Investigations" "Drone / Satellite"; do
    count=$(grep -A 100 "## $section" README.md | grep -c '^\* \[')
    printf "%-25s %3d\n" "$section:" "$count"
done

# Unique domains
echo -e "\n=== Top Organizations ==="
grep -oP '(?<=\* \[)[^:]+' README.md | sort | uniq -c | sort -rn | head -10

# Contributors
echo -e "\n=== Contributors ==="
git shortlog -sn
```

**Example output:**
```
Total projects: 181

=== Projects by Category ===
Maps:                      19
Storytelling:              14
Immersive Journalism:       9
Interactives:              15
Visualizations:            27
Investigations:            13
Drone / Satellite:          7

=== Top Organizations ===
     45 New York Times
     18 The Guardian
     12 Washington Post
     10 Bloomberg

=== Contributors ===
    50  Christopher Möller
     8  Moritz
     5  Dan Nguyen
```

---

## 7. Advanced Usage

### 7.1 Extract Structured Data

```bash
# Extract to CSV format
echo "Organization,Title,URL,Category" > projects.csv
grep '^\* \[' README.md | while IFS= read -r line; do
    org=$(echo "$line" | grep -oP '(?<=\[)[^:]+')
    title=$(echo "$line" | grep -oP '(?<=: )[^\]]+')
    url=$(echo "$line" | grep -oP '(?<=\()[^)]+')
    echo "$org,$title,$url" >> projects.csv
done

# Extract to JSON
cat README.md | grep '^\* \[' | jq -R -s '
    split("\n") |
    map(select(length > 0)) |
    map({
        title: (match("\\[([^]]+)\\]").captures[0].string),
        url: (match("\\(([^)]+)\\)").captures[0].string)
    })
' > projects.json
```

### 7.2 Generate Statistics Report

```bash
# Create a comprehensive stats report
cat > stats.sh << 'EOF'
#!/bin/bash
echo "# Awesome Interactive Journalism - Statistics Report"
echo "Generated: $(date)"
echo ""
echo "## Repository Stats"
echo "Total commits: $(git rev-list --count HEAD)"
echo "Contributors: $(git shortlog -sn | wc -l)"
echo "Last update: $(git log -1 --format=%cd)"
echo ""
echo "## Content Stats"
echo "Total projects: $(grep -c '^\* \[' README.md)"
echo "Total practitioners: $(sed -n '/## Who to follow/,/## Portfolios/p' README.md | grep -c '^\* \[')"
echo "Total organizations: $(sed -n '/## Portfolios/,$p' README.md | grep -c '^\* \[')"
EOF

chmod +x stats.sh
./stats.sh
```

### 7.3 Create Project Index

```bash
# Generate alphabetical index of all projects
grep '^\* \[' README.md | \
    sed 's/^\* \[\([^]]*\)\].*/\1/' | \
    sort > project-index.txt

# With URLs
grep '^\* \[' README.md | \
    sed 's/^\* \[\([^]]*\)\](\([^)]*\))/\1 | \2/' | \
    sort > project-index-with-urls.txt
```

### 7.4 Search Patterns

```bash
# Find projects with video content
grep -i "video\|vr\|virtual reality\|360" README.md

# Find mobile-focused projects
grep -i "mobile\|responsive\|app" README.md

# Find election-related projects
grep -iE "election|voting|ballot|brexit|referendum" README.md

# Find data journalism investigations
sed -n '/## Investigations/,/## Drone/p' README.md
```

### 7.5 Automated Monitoring

```bash
# Create a cron job to check for updates
cat > check-updates.sh << 'EOF'
#!/bin/bash
cd /path/to/awesome-interactive-journalism
git fetch upstream
LOCAL=$(git rev-parse @)
REMOTE=$(git rev-parse upstream/main)

if [ $LOCAL != $REMOTE ]; then
    echo "Updates available!"
    git log HEAD..upstream/main --oneline
fi
EOF

chmod +x check-updates.sh

# Add to crontab (daily check at 9 AM)
# crontab -e
# 0 9 * * * /path/to/check-updates.sh
```

---

## 8. Troubleshooting

### 8.1 Common Git Issues

**Problem: Merge conflicts**
```bash
# See conflicted files
git status

# Edit conflicted files, then:
git add .
git commit -m "Resolve merge conflicts"
```

**Problem: Forgot to create branch**
```bash
# Create branch from current state
git checkout -b new-branch-name

# Previous work is now on the new branch
```

**Problem: Wrong commit message**
```bash
# Amend last commit message
git commit --amend -m "Corrected commit message"

# If already pushed (careful!)
git push --force origin branch-name
```

### 8.2 Link Checking Issues

**Problem: SSL certificate errors**
```bash
# Skip SSL verification (for testing only)
curl -k -I "https://url-with-ssl-issue.com"
```

**Problem: Timeout errors**
```bash
# Increase timeout
curl --max-time 30 -I "https://slow-site.com"
```

### 8.3 Markdown Formatting

**Problem: Link format incorrect**
```bash
# Correct format:
* [Organization: Title](https://url.com)

# Incorrect formats:
[Organization: Title](https://url.com)  # Missing bullet point
*[Organization: Title](https://url.com)  # Missing space after bullet
* Organization: Title (https://url.com)  # Wrong link syntax
```

### 8.4 Alphabetization Issues

```bash
# Check if section is alphabetically sorted
section="Maps"
sed -n "/## $section/,/^## /p" README.md | \
    grep '^\* \[' | \
    sed 's/^\* \[//' | \
    sed 's/:.*//' > temp_list.txt

if [ "$(sort temp_list.txt)" = "$(cat temp_list.txt)" ]; then
    echo "$section is properly sorted"
else
    echo "$section is NOT properly sorted"
    echo "Expected order:"
    sort temp_list.txt
fi
```

---

## 9. Quick Reference

### Essential Commands Cheat Sheet

```bash
# Clone repository
git clone https://github.com/christopher-moeller/awesome-interactive-journalism.git

# Create branch
git checkout -b add-my-project

# Stage changes
git add README.md

# Commit
git commit -m "Add project to category"

# Push
git push origin add-my-project

# Search for keyword
grep -i "keyword" README.md

# Count projects
grep -c '^\* \[' README.md

# Extract URLs
grep -oP '(?<=\()http[^)]+' README.md

# Check links
markdown-link-check README.md
```

### Useful Aliases

```bash
# Add to ~/.bashrc or ~/.zshrc
alias aij='cd ~/awesome-interactive-journalism'
alias aij-search='grep -i --color=auto'
alias aij-stats='grep -c "^\* \[" README.md'
alias aij-update='git fetch upstream && git merge upstream/main'
```

---

## 10. Additional Resources

### Tools
- **markdown-link-check:** `npm install -g markdown-link-check`
- **markdownlint:** `npm install -g markdownlint-cli`
- **jq:** JSON processor for data extraction
- **tree:** Directory structure visualization

### Documentation
- [Git Official Documentation](https://git-scm.com/doc)
- [Markdown Guide](https://www.markdownguide.org/)
- [GitHub Flow](https://guides.github.com/introduction/flow/)

### Community
- [GitHub Discussions](https://github.com/christopher-moeller/awesome-interactive-journalism/discussions)
- [Issues Page](https://github.com/christopher-moeller/awesome-interactive-journalism/issues)

---

**Navigation:** [← Back to Index](./index.md) | [Read Main List](../README.md) | [View Analysis](../claude.md)

*Last updated: 2025-11-16*
