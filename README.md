# Called to Code

Course website for https://calledtocode.com, with Stripe-hosted checkout and an interactive prompt builder.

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

Both enrollment links open https://buy.stripe.com/4gM7sL6Ci8lF3h6bwQ97G00 directly, including without JavaScript. No Stripe secret keys are needed for Payment Links.

The website price is $249.99 USD. The existing Stripe link previously loaded a $97 checkout; update its price in Stripe to $249.99 USD to match the website. In Stripe, update the product name from “Applaz Coding Program” to “Called to Code”, review the merchant display name “Frend Of”, and replace the old `theapplaz.com/calledtocode#terms-and-conditions` terms URL with a valid hosted policy before launch. The site footer terms were removed as requested. Review the Payment Link’s after-payment confirmation/redirect and receipt settings in Stripe.

Payment does not automatically grant classroom access: the existing course uses a shared password supplied separately after purchase. No payment was submitted during verification.

## Local checks

Run `python3 -m http.server 4173 --directory dist` for a static preview (Vercel rewrites and the classroom function require Vercel). Run `node scripts/build-prototype-page.cjs` after editing `private/prototype-builder.cjs`. Run `node scripts/test-course.cjs` for classroom access checks.
