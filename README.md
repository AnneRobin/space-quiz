# Orbit: Space Exploration Quiz

A 10-question space exploration quiz with instant feedback, facts, and a final score. The app is a self-contained HTML file with no dependencies or build step.

## Run locally

Open `index.html` directly in a web browser. No server is required.

## GitHub Pages

After review and merge, pushes to `main` package the site and deploy it using GitHub Actions. In the repository's **Settings > Pages**, set the build and deployment source to **GitHub Actions**. Actions must be enabled, and the workflow needs `contents: read`, `pages: write`, and `id-token: write` permissions. Any protection rules on the `github-pages` environment must also allow the deployment to proceed.
