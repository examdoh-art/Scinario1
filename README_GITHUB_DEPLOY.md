# GitHub Pages Deploy

I added a GitHub Actions workflow for deploying this static quiz to GitHub Pages.

## Files added

- `.github/workflows/deploy.yml` — GitHub Pages deployment workflow
- `.nojekyll` — prevents GitHub Pages/Jekyll processing issues
- `index.html` — the deploy-ready quiz app entry point

## How to deploy

1. Create a new GitHub repository.
2. Upload/push this project folder to the repository.
3. Make sure your default branch is `main`.
4. In GitHub, go to:

   `Settings` → `Pages`

5. Under **Build and deployment**, set **Source** to:

   `GitHub Actions`

6. Push to `main`, or open:

   `Actions` → `Deploy static quiz to GitHub Pages` → `Run workflow`

After the action finishes, your quiz will be available at the GitHub Pages URL shown in the workflow summary.

## Local git commands

If you are starting from this folder:

```bash
git init
git add .
git commit -m "Deploy paramedic quiz to GitHub Pages"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME` and `YOUR_REPOSITORY` with your GitHub details.
