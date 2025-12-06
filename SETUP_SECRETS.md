# Setting Up Secrets & Environment Variables

## How It Works

Your application uses **environment variables** to access secrets safely:
- ✅ Secrets are never committed to git
- ✅ Code works the same everywhere (local, GitHub, production)
- ✅ Easy to rotate keys without code changes

## Local Development Setup

### 1. Copy the template
```bash
cp .env.example .env
```

### 2. Fill in your actual values
Edit `.env` with your real API keys and credentials:
```
AZURE_OPENAI_API_KEY=your-actual-key-here
MONGO_URI=your-connection-string-here
# ... etc
```

### 3. Run your app
```bash
npm install
npm start
```

The `dotenv` package (already in your code) automatically loads `.env` into `process.env`.

---

## GitHub Setup (for CI/CD & Deployments)

### 1. Go to GitHub Repository Settings
1. Navigate to: **https://github.com/Poonam9041/OpenArmsAI**
2. Go to **Settings** → **Secrets and variables** → **Actions**

### 2. Add Each Secret
Click "New repository secret" and add:

| Name | Value |
|------|-------|
| `AZURE_OPENAI_ENDPOINT` | `https://openaiinstanceshir.openai.azure.com/` |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | `gpt-4` |
| `AZURE_OPENAI_API_VERSION` | `2024-08-01-preview` |
| `AZURE_OPENAI_API_KEY` | `your-key-here` |
| `PORT` | `3000` |
| `MONGO_URI` | `your-connection-string` |
| `AZURE_COGNITIVE_KEY` | `your-key-here` |
| `AZURE_COGNITIVE_ENDPOINT` | `your-endpoint` |
| `AZURE_TEXT_ANALYTICS_KEY` | `your-key-here` |
| `AZURE_TEXT_ANALYTICS_ENDPOINT` | `your-endpoint` |
| `OPENWEATHER_API_KEY` | `your-key-here` |
| `TICKETMASTER_API_KEY` | `your-key-here` |

### 3. Use Secrets in GitHub Actions
In any `.github/workflows/` file:
```yaml
env:
  AZURE_OPENAI_API_KEY: ${{ secrets.AZURE_OPENAI_API_KEY }}
  MONGO_URI: ${{ secrets.MONGO_URI }}
  # ... all other secrets
```

---

## Azure Deployment Setup

### Option A: Azure Key Vault (Recommended)
Store secrets in Azure Key Vault and reference them in your deployment.

### Option B: Azure App Service Environment Variables
1. Go to Azure Portal → Your App Service
2. Settings → Configuration → Application settings
3. Add each environment variable
4. Click Save

---

## Important Notes

⚠️ **NEVER commit `.env` file!** Check `.gitignore` includes:
```
.env
.env.local
encrypted_env_file
```

✅ **Always use `.env.example`** as a template for developers.

✅ **Rotate keys regularly** in your Azure/API dashboards.

✅ **Use GitHub Secrets** for automated deployments - never hardcode in workflows.

---

## Troubleshooting

### Environment variables not loading?
1. Ensure `dotenv` is installed: `npm install dotenv`
2. Check that `require('dotenv').config()` is at the top of `server-with-azure-ai.js`
3. Restart your application

### .env file still in git history?
If you accidentally committed it:
```bash
git rm --cached .env
git commit -m "Remove .env from tracking"
git push
```

To remove from history completely:
```bash
git filter-branch --tree-filter 'rm -f .env' HEAD
```

---

## Team Members

When cloning the repo:
1. Clone the repository
2. Copy `.env.example` to `.env`
3. Fill in YOUR local credentials
4. Never commit `.env`
5. Ask Poonam for GitHub Secrets access if needed

