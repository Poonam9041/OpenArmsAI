# Quick Reference: GitHub Secrets in Workflows

## TL;DR

You added secrets in GitHub → Use them in workflows with `${{ secrets.NAME }}`

## Your Secrets Workflow Usage

### In `.github/workflows/ci-cd.yml`

```yaml
env:
  AZURE_OPENAI_ENDPOINT: ${{ secrets.AZURE_OPENAI_ENDPOINT }}
  AZURE_OPENAI_DEPLOYMENT_NAME: ${{ secrets.AZURE_OPENAI_DEPLOYMENT_NAME }}
  AZURE_OPENAI_API_VERSION: ${{ secrets.AZURE_OPENAI_API_VERSION }}
  AZURE_OPENAI_API_KEY: ${{ secrets.AZURE_OPENAI_API_KEY }}
  PORT: ${{ secrets.PORT }}
  MONGO_URI: ${{ secrets.MONGO_URI }}
  AZURE_COGNITIVE_KEY: ${{ secrets.AZURE_COGNITIVE_KEY }}
  AZURE_COGNITIVE_ENDPOINT: ${{ secrets.AZURE_COGNITIVE_ENDPOINT }}
  AZURE_TEXT_ANALYTICS_KEY: ${{ secrets.AZURE_TEXT_ANALYTICS_KEY }}
  AZURE_TEXT_ANALYTICS_ENDPOINT: ${{ secrets.AZURE_TEXT_ANALYTICS_ENDPOINT }}
  OPENWEATHER_API_KEY: ${{ secrets.OPENWEATHER_API_KEY }}
  TICKETMASTER_API_KEY: ${{ secrets.TICKETMASTER_API_KEY }}
```

## How It Works

| Step | What Happens |
|------|--------------|
| 1 | You add secret in GitHub Settings → Secrets |
| 2 | Workflow file references it: `${{ secrets.SECRET_NAME }}` |
| 3 | GitHub injects it as environment variable during workflow run |
| 4 | Your Node.js code reads: `process.env.SECRET_NAME` |
| 5 | Same code works locally (reads from .env) and on GitHub (reads from secrets) |

## Files We Created

```
.github/
  └── workflows/
       └── ci-cd.yml              ← References all your secrets
       └── deploy.yml             ← Alternative deployment workflow

SETUP_SECRETS.md                  ← Local development setup
GITHUB_SECRETS_WORKFLOW.md        ← Full reference guide
.env.example                      ← Template (commit this)
.gitignore                        ← Prevents .env from being committed
```

## Next Steps

1. ✅ Secrets added in GitHub
2. ✅ Workflows created with secret references
3. 📝 Copy `.env.example` to `.env` locally
4. 📝 Fill in your real values in `.env`
5. 🚀 Push to GitHub
6. 🔍 Watch Actions tab to see workflows run

## Important

- `.env` file = NOT committed (in .gitignore)
- Workflow files = Committed and public (secrets are masked)
- Your code = Same everywhere (uses `process.env`)

That's it! Your secrets are now secure and ready to use. 🔒
