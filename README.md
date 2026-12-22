# Called to Code

Course website for https://calledtocode.com, with Stan Store checkout and an interactive prompt builder.

## Vercel

Git-triggered deployments are enabled only for `main`. Set the Vercel Production Branch to `main` as well.

Import `constancebc/calledtocode`. The Git repository root contains `vercel.json`; use that root as the Vercel Root Directory (the local checkout folder is named `applaz`). Framework: Other. Output Directory: `dist`. No dependency installation or build step is required.

Add `calledtocode.com` and `www.calledtocode.com` in the Vercel project domain settings, apply the DNS records Vercel supplies, and redirect www to the apex domain.

- `/`: Called to Code homepage with a $249.99 USD program price and enrollment links.
- `/prompt-builder`: public prompt builder; drafts stay in the visitor’s browser.
- `/calledtocode/classroom`: password-protected classroom.
- `/calledtocode` and `/fund`: permanent redirects to `/`.
- `/prototype-builder`: permanent redirect to `/prompt-builder`.

## Checkout

Both enrollment buttons open https://stan.store/Artwithconstance/p/called-to-code-program-ril2hy7w directly, including without JavaScript. The website displays $249.99 USD; manage checkout pricing and fulfillment in Stan Store.

The classroom currently uses a shared password supplied separately after purchase.

## Local checks

Run `python3 -m http.server 4173 --directory dist` for a static preview (Vercel rewrites and the classroom function require Vercel). Run `node scripts/build-prototype-page.cjs` after editing `private/prototype-builder.cjs`. Run `node scripts/test-course.cjs` for classroom access checks.
