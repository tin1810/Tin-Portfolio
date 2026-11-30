# GitHub Actions Workflow Update

Since your Personal Access Token doesn't have the `workflow` scope, you need to manually update the workflow file on GitHub.

## Steps to Update the Workflow:

1. Go to your GitHub repository: https://github.com/tin1810/Tin-Portfolio
2. Navigate to: `.github/workflows/static.yml`
3. Click the **pencil icon** (Edit) button
4. Replace the entire content with the code below
5. Click **Commit changes**

## Updated Workflow Content:

```yaml
# Flutter web deployment workflow for GitHub Pages
name: Deploy Flutter Web to GitHub Pages

on:
  # Runs on pushes targeting the default branch
  push:
    branches: ["main"]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# Sets permissions of the GITHUB_TOKEN to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow only one concurrent deployment, skipping runs queued between the run in-progress and latest queued.
# However, do NOT cancel in-progress runs as we want to allow these production deployments to complete.
concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  # Build and deploy Flutter web app
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.0'
          channel: 'stable'

      - name: Get dependencies
        run: flutter pub get

      - name: Build web
        run: flutter build web --base-href "/Tin-Portfolio/" --release

      - name: Setup Pages
        uses: actions/configure-pages@v5

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          # Upload the built web app
          path: './build/web'

      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## After Updating:

1. Go to **Settings** → **Pages** in your repository
2. Under **Source**, select:
   - Branch: `gh-pages`
   - Folder: `/ (root)`
3. Click **Save**

The workflow will automatically run and deploy your Flutter web app!

