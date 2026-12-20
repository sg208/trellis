# Trellis

Vue starters and a small accessible component library, in one repo. Live at https://trellis.engg.app.

| App | Live | Folder |
| --- | --- | --- |
| Vue 3 starter (Tailwind, Pinia, i18n) | https://trellis-vue.engg.app | `apps/vue-starter` |
| Nuxt 4 starter (Tailwind, Pinia, i18n, VueUse) | https://trellis-nuxt.engg.app | `apps/nuxt-starter` |
| Button library (`sg208-button` on npm) | https://trellis-button.engg.app | `apps/button-library` |

Each app keeps its own `package.json`, lockfile, tests and Cloudflare Worker (`wrangler.jsonc`). `site/` is the hub page.

History from `sg-vue3-fancy`, `sg-nuxt-bridge` and `sg-vue-pkg` is kept (merged with `git subtree`).

## Deploy

Branches: `develop` is the base, `main` is what ships. From `main`: `pnpm -C apps/<app> install && pnpm -C apps/<app> run deploy`, then `pnpm run deploy:site`. Needs `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.
