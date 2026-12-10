# DS LIVE 78 — Gaming Channel Website

A static, responsive gaming-channel website with a black and fire-orange theme.

## Project files

- `index.html` — complete website source (HTML, CSS and JavaScript).
- `assets/ds-live-78-logo.jpg` — supplied DS LIVE 78 channel artwork used as the logo, hero artwork and favicon.

## Run in VS Code

1. Extract the ZIP file.
2. Open the `ds_live_78_project` folder in Visual Studio Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.

You can also open `index.html` directly in a browser.

## Connected links

- YouTube: https://www.youtube.com/@DS_LIVE_1M-e2y
- Discord profile: https://discord.com/users/1580443113758003241

The Discord button opens the supplied user profile; it is not a server invitation link.

## Customize

Open `index.html` and search for the YouTube or Discord URLs to update them.
The video cards currently link to the channel page. Replace their `href` values with individual video URLs and update their titles/descriptions to feature specific uploads.

## Security and deployment

- The page uses a Content Security Policy, disables plugins and embedded frames, and loads JavaScript from the local `script.js` file. Inline CSS remains enabled for the current design; Google Fonts are explicitly allowed.
- Links that open third-party sites use `rel="noopener noreferrer"`.
- The included Python/Live Server preview is for local testing only, not public hosting.
- For a public HTTPS deployment, configure your host to send security headers, including `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`, and `X-Frame-Options: DENY` (or a CSP `frame-ancestors 'none'` header). Enable HSTS only after HTTPS is correctly configured. Response headers must be set by the hosting provider; the page's CSP meta tag cannot replace all of them.
- GitHub Pages does not support custom response headers in the project. The CSP meta policy still applies, but the additional headers above require a CDN or proxy that supports them.
- Public hosting and a custom domain require a hosting provider/account and control of the domain's DNS. Neither has been configured in this project.

## Publish with GitHub Pages

The included `.github/workflows/deploy.yml` deploys the site when changes are pushed to the `main` branch, or when manually started from GitHub Actions.

1. Add this project to a GitHub repository on the `main` branch.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the build and deployment source.
3. Push the workflow and site files. Check the **Actions** tab for the deployment URL.

The local workspace is not connected to a GitHub repository, so the site has not been published yet. A custom domain can be connected after you purchase it and configure its DNS to point to GitHub Pages.
