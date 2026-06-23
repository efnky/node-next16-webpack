# node-next16-webpack ✅

**Next.js 16** that opts back into webpack with **`next build --webpack`**.

## Expected on deploy
**Safe → DZNODE001 passes.** Even on Next ≥16, forcing the webpack bundler
(`--webpack`) avoids the Turbopack symlink panic. The `BuildpackPreflightLinter`
sees an explicit `--webpack` and lets the build through. Should build and serve.

## Run
```bash
npm install
npm run build
npm start
```
