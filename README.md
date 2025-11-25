# GitHub PR to Project Automation

Automatically track and manage Pull Requests across all repositories in your GitHub organization using GitHub Projects.

---

## 📋 Overview

This automation system:
- **Automatically adds PRs** to a centralized GitHub Project when created
- **Extracts and displays** Release Notes, Deployment Notes, and Dependencies
- **Tracks merge status** (Merged/Not Merged)
- **Auto-merges PRs** when required fields are filled
- **Works across all repositories** in your organization

---

## 🏗️ Architecture

```
Organization: test-org-payal
│
├── .github (Central automation repo)
│   └── workflows/
│       └── add-workflow-to-all-repos.yml  ← Deployment workflow (run once)
│
├── Repository 1
│   └── .github/workflows/
│       └── pr-to-project.yml  ← Auto-added by deployment workflow
│
├── Repository 2
│   └── .github/workflows/
│       └── pr-to-project.yml  ← Auto-added by deployment workflow
│
└── Repository N...
    └── .github/workflows/
        └── pr-to-project.yml  ← Auto-added by deployment workflow
```

---

## 📁 Files

### 1. `add-workflow-to-all-repos.yml`
**Location:** `.github` repository (organization-level)  
**Purpose:** Deployment script that adds `pr-to-project.yml` to all repositories  
**Run:** Once (or when you need to update the workflow across all repos)

### 2. `pr-to-project.yml`
**Location:** Each repository's `.github/workflows/` directory  
**Purpose:** Monitors PRs and syncs them to GitHub Project  
**Run:** Automatically on every PR event (open, edit, commit, close)

---

## 🚀 Setup Instructions

### Prerequisites

1. **GitHub Organization** with admin access
2. **GitHub Project** (Projects) in your organization
3. **Personal Access Token** with permissions:
   - `repo` (full control)
   - `project` (read/write)
   - `workflow` (read/write)

---

### Step 1: Create GitHub Project

1. Go to your organization: `github.com/orgs/test-org-payal`
2. Click **Projects** → **New project**
3. Choose **Table** view
4. Note the project number (from URL: `/projects/2` → number is `2`)

---

### Step 2: Add Project Fields

In your project, add these fields:

| Field Name | Type | Options (for Single Select) |
|------------|------|----------------------------|
| Release Notes | Text | - |
| Deployment Notes | Text | - |
| Dependencies | Text | - |
| Merge Status | Single Select | `Not Merged`, `Merged` |

**How to add:**
- Click **+** at the end of columns
- Select **New field**
- Enter field name and select type
- For "Merge Status", add both options with colors (Gray for Not Merged, Green for Merged)

---

### Step 3: Create Organization Secret

1. Go to: `github.com/organizations/test-org-payal/settings/secrets/actions`
2. Click **New organization secret**
3. Name: `TOKEN`
4. Value: Your Personal Access Token
5. Repository access: **All repositories**
6. Click **Add secret**

---

### Step 4: Create `.github` Repository

If not exists:
1. Create a new repository named `.github` in your organization
2. This is a special repo for organization-wide configurations

---

### Step 5: Add Deployment Workflow

1. In `.github` repository, create file:
   ```
   .github/workflows/add-workflow-to-all-repos.yml
   ```

2. Copy content from `add-workflow-to-all-repos.yml`

3. Update these values in the file:
   ```yaml
   const org = 'test-org-payal';  # Your organization name
   const projectNumber = 2;        # Your project number
   ```

4. Commit the file

---

### Step 6: Run Deployment Workflow

1. Go to `.github` repository → **Actions** tab
2. Click **Add PR Workflow to All Repos**
3. Click **Run workflow** → **Run workflow**
4. Wait for completion (check logs for success/failure)

**Result:** All repositories now have `.github/workflows/pr-to-project.yml`

---

### Step 7: Create PR Template (Optional)

1. In `.github` repository, create file:
   ```
   PULL_REQUEST_TEMPLATE.md
   ```

2. Add this content:
   ```markdown
   ## Description
   <!-- Describe your changes -->

   ## Release Notes
   <!-- REQUIRED: What's changing for users? -->

   ## Deployment Notes
   <!-- REQUIRED: Any deployment steps, migrations, environment variables? -->

   ## Dependencies
   <!-- OPTIONAL: New or updated dependencies -->
   ```

3. Commit the file

This template will be used by all repos without their own template.

---


## ⚙️ Workflow Behavior

### Triggers

The workflow runs on these PR events:
- **opened** - New PR created
- **edited** - PR description changed
- **reopened** - Previously closed PR reopened
- **synchronize** - New commits pushed
- **closed** - PR closed or merged

### Auto-Merge Conditions

PR is auto-merged when:
- ✅ Release Notes section is filled (not empty, not HTML comment)
- ✅ Deployment Notes section is filled (not empty, not HTML comment)

If conditions not met:
- ❌ Workflow adds a comment listing missing fields
- ❌ PR stays open until fields are filled
