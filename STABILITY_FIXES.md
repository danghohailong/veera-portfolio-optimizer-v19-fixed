# Veera Netlify Stability Fixes

This package was updated to reduce Netlify timeout/crash risk.

## What changed

1. Frontend does not call live data APIs immediately after market selection.
   - FX and price data are requested only after the user clicks **Run Portfolio Optimizer**.

2. Frontend API calls now use AbortController timeouts.
   - US/FX APIs timeout instead of hanging.
   - Vietnam data has a longer timeout because VN providers are slower.
   - If one API alias fails, the app tries the next route.

3. Netlify Functions now return CDN cache headers.
   - `Cache-Control`
   - `CDN-Cache-Control`
   - `Netlify-CDN-Cache-Control`
   - `stale-while-revalidate` is enabled for successful API responses.

4. Server-side fetches are capped with short upstream timeouts.
   - External providers cannot hang the function forever.
   - Warm lambdas may return stale real cached data instead of crashing.

5. Vietnam data loading is faster.
   - Primary providers are tried first.
   - Symbols are loaded concurrently.
   - Slow fallback chains were shortened.

## Deploy on Netlify

Upload this full folder/zip to Netlify or connect it to GitHub.

Recommended settings:

- Build command: leave blank
- Publish directory: `.`
- Functions directory: `netlify/functions`
- Node version: 18 or newer

After deployment, test in this order:

1. Open homepage only.
2. Click Experience Now.
3. Complete quiz.
4. Select market.
5. Confirm no API loading/error appears before clicking Run.
6. Click Run Portfolio Optimizer.

If a data provider is temporarily slow, the app should show a clean error/status message instead of freezing.
