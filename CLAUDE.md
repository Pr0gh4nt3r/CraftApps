# CLAUDE.md

Notes for Claude in this repo. The general commit rules are in `~/.claude/CLAUDE.md`.

## Checks before every commit

For the changed files, each without errors:

- **`admin/`:** run `npm run lint` (ESLint) and `npm run build` (`tsc` for UI and server,
  Vite build as in CI) there. Run `npm ci` first if `node_modules` is missing.
- **`docker-compose.yml`, `docker-compose.dev.yml`:** `docker compose -f <file> config -q`;
  for `docker-compose.yml`, set the required variables `CRAFTAPPS_*` to placeholders.
- **`nginx.conf`:** `nginx -t` in the container `nginx:alpine`, with the file mounted as
  `/etc/nginx/conf.d/default.conf`.
- **`.gitea/workflows/*.yaml`, `.github/workflows/*.yaml`:** valid YAML.
- **`dev.sh`:** `bash -n dev.sh` and shellcheck, e.g.
  `docker run --rm -v "$PWD:/mnt" koalaman/shellcheck:stable dev.sh`.
- **`*.md`:** `npx --yes markdownlint-cli2 "**/*.md" "#**/node_modules" "#admin/data"` with the
  rules in `.markdownlint.jsonc`.

`.gitea/workflows/checks.yaml` runs the same checks on every pull request to `dev` –
keep it in line with this list. On a pull request to `main` (the release pull request from
`dev`) it skips the steps, they ran already; the job still passes, so the status exists. Its status `Prüfen / checks (pull_request)` is what
the branch protection of `main` requires before a merge.

## Running locally

`./dev.sh` starts MySQL from `docker-compose.dev.yml`, server and Vite in `admin/` and nginx
for the start page; Ctrl+C stops everything again. The single steps are in the README,
section "Development".

## Database

The server brings the schema up to date by itself at startup: `MIGRATIONS` in
`admin/src/server/core/db.ts`, under the MySQL lock `craftapps_migrate`, so several instances
wait for each other. Only append new migrations, never change what an existing one does. Every
step has to be repeatable – a failed migration starts over from its first step on the next
start: tables with `CREATE TABLE IF NOT EXISTS`, columns with `addColumn`, data changes that
find nothing left to do the second time.

## Documentation

Besides the READMEs, the comments in `docker-compose.yml`, `nginx.conf`, `dev.sh`,
`admin/Dockerfile` and in the workflows for Gitea and GitHub explain how everything fits
together – keep them up to date with every change. Screenshots in `docs/images/` only show
example values such as `gitea.example.com` and the account `user`, never real domains or
accounts.

## Styles

The admin UI's styles are SCSS, compiled by Vite with `sass`. Each component keeps its partial
in its own folder (`admin/src/web/App/`, `components/*/`, `pages/*/`); `admin/src/web/styles/`
holds the global ones: `_shared.scss` with everything that recurs (colors, hairlines, the
breakpoints, the width of the form pages, tone colors, the label mixin), plus base, buttons,
page frame, forms and tables. `styles/index.scss` loads all partials – add new ones there;
their order is the cascade order, so on equal specificity a later partial wins. Colors stay
CSS custom properties – React sets the app color `--c` at runtime. Drop-downs use the
component `Select` (one choice, the browser's select) or `MultiSelect` (several) – both draw
the arrow with the mixin `chevron` from `_shared.scss`, so there is no bare `<select>`. There
are two designs: dark is the default in `:root`, light comes from the mixin `light-colors`
(with `data-theme="light"` or, without a choice, `prefers-color-scheme`) – every new color
needs a value in both, never a fixed color in a component; text in an app's color uses the
mixin `app-ink`; a color of a component's own sets its light value with the mixin `light`.

The start page's styles are SCSS as well, in `admin/src/overview/` (entry `overview.scss`,
its partials in cascade order). Vite builds them as a second entry into
`dist/web/overview/overview.css`, and the admin copies the file next to the `index.html` that
`admin/src/server/apps/overview.ts` writes. They use `_shared.scss` too – the same palettes,
fonts and mixins. No style code in TypeScript: the only inline styles are the app color `--c`
set at runtime (it comes from the launcher) and the HTML of the emails in
`notify/drivers.ts`, which mail clients only read inline.

## Icons

`admin/public/icon.svg` (admin UI) and `admin/public/overview/icon.svg` (start page; the
admin copies this set into the data volume) are the sources. `favicon.ico` (16, 32 and
48 px) and `apple-touch-icon.png` (180 px, the same motif on a square background) next to
them are rendered from the SVGs, e.g. with `rsvg-convert` – always update all three
together.

The icons inside both pages (design switch, tiles | list, info, paging, closing, user, logout)
are SVG files in `admin/src/assets/icons/`: 24×24, stroke 1.8, round caps and joins, black –
only their shape counts. The component `Icon` (`admin/src/web/components/Icon/`) draws them
as a CSS mask over the text color, so they follow the button and the design; the start page
uses the same classes (`<span class="ui-icon ui-icon-sun" aria-hidden="true">`). A new icon
needs its file, a rule in `_icon.scss` and its name in `IconName` – no SVG markup in TS/TSX.

## Language

Comments in code and configuration – including the code examples in the READMEs – always in
English. The README exists in English (`README.md`, shown by default) and in German
(`README.de.md`) – keep both in sync. The labels in the READMEs' Mermaid diagrams follow the
language of the respective README, as do the screenshots of the admin UI and the start page
(`docs/images/*-en.png` and `*-de.png`).

The admin UI and the start page exist in German and English. UI texts live in
`admin/src/web/i18n/locales/de.json` and `en.json`, messages the server generates (activity
log, errors, job progress, notifications) in `admin/src/shared/messages.ts` as key +
parameters – add every new text in both languages. Log messages, the output of `dev.sh` and
the workflows' step names stay German.

## Notification channels

The channel types and their fields are defined once in `admin/src/shared/channels.ts`: the
server checks and sends with them (`admin/src/server/notify/`), the UI builds its form from
them. A new type needs an entry there, a driver in `notify/drivers.ts` and its texts in both
locales – `channels.type.<type>`, `channels.field.<type>.<key>` and optionally
`channels.hint.<type>.<key>`; a missing label fails the build. Secret fields never go back to
the UI.

## Push

Pull requests go to `dev` first; `dev` reaches `main` by pull request. A push to `dev` builds
no image and creates no release – the workflows only react to `main`, releases are tagged
there.

A push to `main` goes straight into production: on changes in `admin/`, GitHub Actions (via
the mirror from Gitea to GitHub) and Gitea Actions build the admin image. Watchtower deploys
the image from `ghcr.io` and Portainer redeploys changes to `docker-compose.yml` or
`nginx.conf` – or, with the repo secret `PORTAINER_WEBHOOK`, Portainer deploys everything
right after the workflow.
