Deploy this project to Vercel by following these steps:

1. Run `npm run build` to make sure the project builds successfully.
2. Check if the user is logged into Vercel by running `~/.npm-global/bin/vercel whoami`. If not logged in, tell the user to run `! ~/.npm-global/bin/vercel login` in the prompt.
3. Deploy with `~/.npm-global/bin/vercel --prod --yes` from the project root directory `/Users/aliciatsao/Desktop/claude_code_treasure_game-initial`.
4. Parse the deployment URL from the command output (it will be a `.vercel.app` URL).
5. Report the live URL to the user.

Important notes:
- The build output directory is `build/` (configured in vite.config.ts).
- The project is a static site (React + Vite), so Vercel should auto-detect it as a static deployment.
- If Vercel asks for framework preset, select "Vite".
- Build command: `npm run build`
- Output directory: `build`
