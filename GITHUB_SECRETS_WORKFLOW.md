# GitHub Secrets & Workflow Reference Guide

## What You Did ✅
You added GitHub Secrets in your repository settings. Great!

## How to Reference Secrets in Workflows

### Syntax
```yaml
env:
  VARIABLE_NAME: ${{ secrets.SECRET_NAME }}
```

### Key Points
- ✅ Secret name must EXACTLY match what you created in GitHub Settings
- ✅ Secret names are case-sensitive
- ✅ Secrets are available as environment variables in your workflow
- ✅ Your Node.js code reads them via `process.env.VARIABLE_NAME`

---

## Your Secrets Reference

When you added these secrets in GitHub:

| Secret Name | How to Use in Workflow |
|-------------|----------------------|
| `AZURE_OPENAI_ENDPOINT` | `${{ secrets.AZURE_OPENAI_ENDPOINT }}` |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | `${{ secrets.AZURE_OPENAI_DEPLOYMENT_NAME }}` |
| `AZURE_OPENAI_API_VERSION` | `${{ secrets.AZURE_OPENAI_API_VERSION }}` |
| `AZURE_OPENAI_API_KEY` | `${{ secrets.AZURE_OPENAI_API_KEY }}` |
| `PORT` | `${{ secrets.PORT }}` |
| `MONGO_URI` | `${{ secrets.MONGO_URI }}` |
| `AZURE_COGNITIVE_KEY` | `${{ secrets.AZURE_COGNITIVE_KEY }}` |
| `AZURE_COGNITIVE_ENDPOINT` | `${{ secrets.AZURE_COGNITIVE_ENDPOINT }}` |
| `AZURE_TEXT_ANALYTICS_KEY` | `${{ secrets.AZURE_TEXT_ANALYTICS_KEY }}` |
| `AZURE_TEXT_ANALYTICS_ENDPOINT` | `${{ secrets.AZURE_TEXT_ANALYTICS_ENDPOINT }}` |
| `OPENWEATHER_API_KEY` | `${{ secrets.OPENWEATHER_API_KEY }}` |
| `TICKETMASTER_API_KEY` | `${{ secrets.TICKETMASTER_API_KEY }}` |
| `QNA_DEBUG` | `${{ secrets.QNA_DEBUG }}` |

---

## Example: Complete Workflow

```yaml
name: Deploy with Secrets

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm install
    
    # Pass all secrets as environment variables
    - name: Run Application
      env:
        AZURE_OPENAI_ENDPOINT: ${{ secrets.AZURE_OPENAI_ENDPOINT }}
        AZURE_OPENAI_API_KEY: ${{ secrets.AZURE_OPENAI_API_KEY }}
        MONGO_URI: ${{ secrets.MONGO_URI }}
        OPENWEATHER_API_KEY: ${{ secrets.OPENWEATHER_API_KEY }}
        TICKETMASTER_API_KEY: ${{ secrets.TICKETMASTER_API_KEY }}
        PORT: ${{ secrets.PORT }}
      run: npm start
```

---

## How the Flow Works

### Local Development
```
Your Computer
    ↓
.env file (never committed)
    ↓
dotenv loads → process.env.VARIABLE_NAME
    ↓
Your Node.js code reads process.env
```

### GitHub Actions
```
GitHub Repository
    ↓
Workflow File (.github/workflows/ci-cd.yml)
    ↓
${{ secrets.SECRET_NAME }} → environment variable
    ↓
GitHub Actions runner loads → process.env.VARIABLE_NAME
    ↓
Your Node.js code reads process.env (same code!)
```

### Your Code
```javascript
// server-with-azure-ai.js
require('dotenv').config(); // Loads .env locally

// This works EVERYWHERE:
const apiKey = process.env.AZURE_OPENAI_API_KEY;
const endpoint = process.env.AZURE_OPENAI_ENDPOINT;

// Same code works:
// - Locally with .env file
// - In GitHub Actions with secrets
// - In Azure with environment variables
```

---

## Viewing Workflows in Action

1. Push code to GitHub
2. Go to your repo: **https://github.com/Poonam9041/OpenArmsAI**
3. Click **Actions** tab
4. Click on the workflow run
5. Click on a job to see logs
6. Scroll to see "Deploy Application" step with your secrets

---

## Important Security Notes

⚠️ **Secrets are:**
- ✅ Masked in logs (shown as `***`)
- ✅ Encrypted at rest
- ✅ Only readable by authenticated workflows
- ❌ NOT visible in logs or to unauthorized people
- ❌ Should NEVER be committed to git

✅ **Best Practices:**
1. Use different secrets for different environments (dev, staging, prod)
2. Rotate keys regularly
3. Use fine-grained access tokens instead of personal tokens
4. Limit who can approve workflow runs
5. Keep .env.example updated with all keys (but without values)

---

## Troubleshooting

### Secret not working?
1. Check spelling of secret name (case-sensitive!)
2. Verify secret exists in GitHub Settings → Secrets
3. Check workflow file uses exact syntax: `${{ secrets.NAME }}`
4. Reload workflow by pushing a new commit

### Secret appearing in logs?
1. This shouldn't happen - GitHub masks secrets automatically
2. Contact GitHub Support immediately
3. Rotate that secret in all services

### "secret undefined" error?
Make sure the secret name matches exactly:
```yaml
# ✅ Correct
AZURE_OPENAI_API_KEY: ${{ secrets.AZURE_OPENAI_API_KEY }}

# ❌ Wrong (secret doesn't exist)
AZURE_OPENAI_API_KEY: ${{ secrets.AZURE_OPENAI_KEY }}
```

---

## Files in Your Repo

- `.env.example` - Template (commit this)
- `.env` - Actual secrets (in .gitignore, never commit)
- `.github/workflows/ci-cd.yml` - Workflow with secret references
- `SETUP_SECRETS.md` - This guide

All set! Your secrets are now secure and ready to use. 🚀
