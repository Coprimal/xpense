# Contributing to Xpense

See the [README](README.md) to run, build and test the app locally (`pnpm install`, `pnpm dev`,
`pnpm test`, `pnpm build`).

## Hosting

- The app is served by GitHub Pages at https://xpense.coprimal.dev/.
  `.github/workflows/pages.yml` builds it (`pnpm build`) and deploys `dist/` on every push to `main`.
  Settings > Pages > Source must stay "GitHub Actions".
- The router is `createBrowserRouter` and Pages has no rewrites, so the workflow copies
  `dist/index.html` twice: `dist/share.html` serves `/share` with HTTP 200 (link previews of
  shared `/share#g=...` links need the OG/Twitter tags), and `dist/404.html` serves the other
  deep links (`/g/:id`, `/g/:id/print`) with HTTP 404, which browsers ignore for rendering.
- Custom domain: Cloudflare zone `coprimal.dev` has a CNAME `xpense` -> `coprimal.github.io`
  (DNS only), and the repo's Pages custom domain is `xpense.coprimal.dev` with HTTPS enforced.

## Old addresses

- The repo moved from `dinhanhthi/xpense` to `Coprimal/xpense` on 2026-11-19. GitHub redirects
  the old repo URLs.
- The app used to run on Vercel at `xp.dinhanhthi.com`. That host now 301s to
  `xpense.coprimal.dev`, path and query kept, through a Cloudflare redirect rule on zone
  `dinhanhthi.com` ("xpense moved to xpense.coprimal.dev"). The rule only runs because the
  `xp.dinhanhthi.com` DNS record is proxied. Old share links keep working: browsers carry the
  `#g=...` fragment across the redirect.
- Data saved in IndexedDB on the old origin (`xp.dinhanhthi.com`) is not carried over: storage
  belongs to an origin, so those groups stay in the old origin's storage.
- The old project site `dinhanhthi.github.io/xpense` is gone.
- **Never:** create a repo named `dinhanhthi/xpense` (it would break GitHub's redirects), delete
  the redirect rule, un-proxy the `xp.dinhanhthi.com` record, or remove the Pages custom domain.
- **Checks:** `curl -sI 'https://xp.dinhanhthi.com/share?x=1'` answers 301 with
  `location: https://xpense.coprimal.dev/share?x=1`, and `curl -sI https://xpense.coprimal.dev/`
  and `curl -sI https://xpense.coprimal.dev/share` answer 200.

## License

Xpense is released under the [MIT License](LICENSE). By submitting a contribution, you agree
that it is licensed under the same terms.
