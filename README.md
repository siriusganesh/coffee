# coffee

Espresso brew log: flow rate against days off roast, one curve per bean.

[Live site →](https://coffee.siriusganesh.com)

Split from [siriusganesh.com](https://github.com/siriusganesh/siriusganesh.com)
with history. `#N` in commits from before the split refers to PRs in that repo.

## Data

`src/data/coffee.ts` is the source of truth. Shots are logged at
[shot-logger.siriusganesh.com](https://shot-logger.siriusganesh.com), which
opens a PR here and merges it when checks pass. See `tools/shot-logger/README.md`.

## Local

Astro static site, deployed on Cloudflare Pages. The shot logger page is
deployed on GitHub Pages by `.github/workflows/shot-logger.yml`.

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # output in dist/
node tools/shot-logger/scale-protocol.test.mjs
```
