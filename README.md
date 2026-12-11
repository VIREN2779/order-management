# order-management

## Deploy to Cloudflare Pages

This repository is a static HTML site and does not need a build command.

1. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Select this repository and the branch you want to deploy.
3. Use these build settings:
   - **Framework preset:** None
   - **Build command:** leave empty
   - **Build output directory:** `.`
4. Save and deploy. Cloudflare Pages will publish the HTML files from the repository root.

The root URL (`/`) is internally rewritten to `login/Login.html` by the root
`_redirects` file, so visitors can open the site at `/` without changing the
address bar.

If deploying as a **Worker** with Workers Builds instead, this repository
includes `wrangler.jsonc` for the static assets and Worker settings. Set the
deploy command to `npx wrangler deploy` (not `npx wrangler deploy --assets .`).

> **Demo only:** the sign-in form currently uses static HTML and navigates to
> the dashboard without authenticating anyone. Do not collect real passwords
> or use it as production authentication until a secure backend/auth provider
> is implemented.
