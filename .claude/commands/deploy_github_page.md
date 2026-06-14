Deploy this project to GitHub Pages by following these steps:

1. Run `npm run build` to verify the project builds successfully.
2. Check if `gh-pages` is installed: `npm list gh-pages --depth=0`. If not, install it: `npm install --save-dev gh-pages`.
3. Check if a git repository exists in the project root. If not, initialize one: `git init && git add . && git commit -m "Initial commit"`.
4. Check if a GitHub remote is set: `git remote -v`. If no remote exists:
   a. Check GitHub CLI auth: `gh auth status`. If not logged in, tell the user to run `! gh auth login` in the prompt.
   b. Create a GitHub repo: `gh repo create claude-code-treasure-game --public --source=. --remote=origin --push`
5. Add a `deploy` script to `package.json` if it doesn't exist:
   - `"predeploy": "npm run build"`
   - `"deploy": "gh-pages -d build"`
6. Set the correct `base` in `vite.config.ts` to match the repo name (e.g., `base: '/claude-code-treasure-game/'`).
7. Rebuild: `npm run build`.
8. Run `npm run deploy` to push the `build/` folder to the `gh-pages` branch.
9. Enable GitHub Pages on the repo (source: `gh-pages` branch): `gh api repos/{owner}/{repo}/pages -X POST -f source='{"branch":"gh-pages","path":"/"}'` or instruct the user to enable it in Settings > Pages.
10. Report the live GitHub Pages URL to the user: `https://{github-username}.github.io/{repo-name}/`

Important notes:
- Build output directory is `build/` (configured in vite.config.ts).
- The `base` path in vite.config.ts must match the GitHub repo name for assets to load correctly.
- GitHub Pages may take 1-2 minutes to go live after the first deployment.
- If `gh` CLI is not available, install it with `brew install gh` or download from https://cli.github.com/.
