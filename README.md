# Vercel Chunk Upload Investigation

This folder contains the evidence we attached to the support ticket about missing page-level chunks for pinpointanswertoday.app.

## Context
- Next.js 15.5.6, Node 20, project lng12s-projects/pinpointanswertoday-app.
- Page route: src/app/[locale]/puzzles/[puzzleSlug]/page.tsx (dynamic = 'force-dynamic').
- Two deployments both reference the same chunk hash, but the file never appears on the CDN:
  - dpl_9umNPFK1ACwJfkFd8XKAg5LQto8s (prebuilt upload)
  - dpl_CSdgdTfeCbitJMnds1Kmtsfc8PDB (regular ercel deploy --prod)
- curl -I -L https://pinpointanswertoday.app/_next/static/chunks/app/%5Blocale%5D/puzzles/%5BpuzzleSlug%5D/page-7d8dd043543c4d7e.js?dpl=dpl_CSdgdTfeCbitJMnds1Kmtsfc8PDB → 404 /_next/static/not-found.txt.

## Files
| File | Description |
| --- | --- |
| config.json | .vercel/output/config.json produced by ercel build, proving the build succeeded. |
| uilds.json | .vercel/output/builds.json with the exact build steps and timestamps. |
| diagnostics.tgz | Archived .vercel/output/diagnostics/ logs (upload steps, static analysis info). |
| chunk-proof.tgz | Tarball of .vercel/output/static/_next/static/chunks/app/[locale]/puzzles/[puzzleSlug]/page-*.js showing the chunk exists locally (page-77c02b7120ba3c03.js). |
| check-app-chunks.log | Output of 
ode_modules/.bin/tsx scripts/check-app-chunks.ts, confirming all 210 app chunks were generated. |

## Reproduction Steps
1. SKIP_DB=1 USE_STATIC_PUZZLES=1 npm run build
2. 
px vercel build --prod --token <TOKEN> or 
px vercel deploy --prod
3. Observe that /static/_next/static/chunks/app/[locale]/puzzles/[puzzleSlug]/page-*.js exists in .vercel/output, but requesting the same URL from the deployment always 404s.

Please let us know if any other artifacts would help.
