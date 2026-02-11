# GitHub Actions Workflows

This directory contains GitHub Actions workflows for the UIGen project.

## Available Workflows

### 🔍 CI (`ci.yml`)
Continuous Integration workflow.

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

**Steps:**
1. Install dependencies
2. Generate Prisma client
3. Run ESLint
4. Run Vitest tests
5. Build Next.js application
6. Upload build artifacts

### 🚀 Deploy (`deploy.yml`)
Deployment workflow to Vercel.

**Triggers:**
- Push to `main` branch
- Manual trigger via workflow_dispatch

**Requirements:**
You need to set up the following GitHub repository secrets:
- `VERCEL_TOKEN` - Your Vercel authentication token
- `VERCEL_ORG_ID` - Your Vercel organization ID
- `VERCEL_PROJECT_ID` - Your Vercel project ID

**Setup Instructions:**
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel link` in this directory
3. Get your org and project IDs from `.vercel/project.json`
4. Create a Vercel token at https://vercel.com/account/tokens
5. Add the secrets to your GitHub repository settings

### 🔒 Security Scan (`security.yml`)
Automated security scanning for vulnerabilities.

**Triggers:**
- Push to `main` or `develop` branches
- Pull requests
- Weekly schedule (Mondays at 9am UTC)
- Manual trigger via workflow_dispatch

**Steps:**
1. Run `npm audit` to check for vulnerabilities
2. Show potential fixes with `npm audit fix --dry-run`
3. Check for outdated packages

## Required GitHub Secrets

Add these secrets in your repository settings (`Settings` → `Secrets and variables` → `Actions`):

### For Build & Test
- `ANTHROPIC_API_KEY` - (Optional) Your Anthropic API key for Claude AI
- `JWT_SECRET` - Secret key for JWT authentication

### For Vercel Deployment
- `VERCEL_TOKEN` - Vercel authentication token
- `VERCEL_ORG_ID` - Vercel organization ID
- `VERCEL_PROJECT_ID` - Vercel project ID

## Getting Started

1. **Initialize git repository**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit with GitHub Actions"
   ```

2. **Create GitHub repository and push**:
   ```bash
   git remote add origin https://github.com/YOUR_USERNAME/uigen.git
   git branch -M main
   git push -u origin main
   ```

3. **Add secrets** in GitHub repository settings

4. **Verify workflows** in the "Actions" tab on GitHub

## Status Badges

Add these to your README to show workflow status:

```markdown
![CI](https://github.com/YOUR_USERNAME/uigen/workflows/CI/badge.svg)
![Deploy](https://github.com/YOUR_USERNAME/uigen/workflows/Deploy%20to%20Vercel/badge.svg)
![Security](https://github.com/YOUR_USERNAME/uigen/workflows/Security%20Scan/badge.svg)
```

## Manual Workflow Triggers

Some workflows can be triggered manually:
1. Go to the "Actions" tab in GitHub
2. Select the workflow
3. Click "Run workflow"
4. Choose the branch and run
