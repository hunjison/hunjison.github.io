# Embedded & Automotive Security Blog — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up `hunjison.github.io` as a Jekyll + Chirpy blog on embedded and automotive cybersecurity, custom-themed and auto-deployed from `main`.

**Architecture:** Chirpy is consumed as a **gem**, so the repo holds only content and overrides. The site is built by GitHub Actions (Chirpy needs plugins GitHub Pages' native build disallows) and published to Pages. Theme customization is done by shadowing one file — `assets/css/jekyll-theme-chirpy.scss` — and redefining Chirpy's CSS custom properties.

**Tech Stack:** Jekyll 4.3, jekyll-theme-chirpy 7.6, Ruby 3.3 (DevKit), GitHub Actions, html-proofer.

**Spec:** `docs/superpowers/specs/2026-08-01-jekyll-security-blog-design.md`

## Global Constraints

- Ruby `~> 3.1` is required by the theme gemspec. Install **3.3.x with DevKit** (native gems need it). CI uses Ruby 3.4.
- Pin `gem "jekyll-theme-chirpy", "~> 7.6"`. Do not float unpinned.
- This is a **user site**: `baseurl: ""`, `url: "https://hunjison.github.io"`. Never introduce a non-empty baseurl.
- `lang: en`, `timezone: Asia/Seoul`. All site copy is English.
- Identity values, exact:
  - site title `Jihun Son`
  - author name `Jihun Son (Hunjison)`
  - tagline `Notes on embedded and automotive security`
  - GitHub `hunjison`
  - email `esby9774@gmail.com` (public, intentional)
  - LinkedIn `https://www.linkedin.com/in/jihun-son-9a749924a/` (public, intentional)
- Chirpy 7.6 switches themes via the **`data-bs-theme`** attribute on `<html>` (Bootstrap 5.3 convention), **not** the older `data-mode`. Overrides keyed on `data-mode` compile fine and silently do nothing.
- Every accent color must meet **WCAG AA (≥4.5:1)** against its own mode's background. Amber that passes on near-black fails on white — the two modes get different tokens.
- Do not invent Chirpy config keys or class names. Verify against the installed gem (`bundle info jekyll-theme-chirpy --path`) before use.

## Deviations from the upstream starter (deliberate)

| Upstream starter | This repo | Why |
|---|---|---|
| `.gitignore` ignores `Gemfile.lock` | **Commits** `Gemfile.lock` | Reproducible builds; local and CI resolve identical versions. The starter ignores it because it is a template meant to float. |
| `assets/lib` git submodule | **Omitted** | It only matters when `assets.self_host.enabled: true`. Default CDN delivery is used, so the submodule is dead weight and adds clone friction. Chirpy's own JS/CSS libs therefore still load from jsDelivr — only *our* fonts are self-hosted. |

## File structure

| Path | Responsibility |
|---|---|
| `Gemfile` | theme + platform gems |
| `Gemfile.lock` | pinned resolution (committed) |
| `_config.yml` | site config and identity |
| `index.html` | home layout marker (from starter) |
| `_plugins/posts-lastmod-hook.rb` | last-modified dates (from starter) |
| `_tabs/{about,archives,categories,tags}.md` | nav tabs |
| `assets/css/jekyll-theme-chirpy.scss` | **all** theme overrides — colors and type |
| `assets/fonts/*.woff2` | self-hosted Inter + JetBrains Mono |
| `assets/img/posts/<slug>/` | per-post images |
| `_posts/*.md` | posts |
| `.github/workflows/pages-deploy.yml` | build + deploy |

Colors and typography share one override file rather than splitting: they are ~120 lines total, always edited together, and Chirpy exposes exactly one shadowing point. Splitting would mean inventing an import graph for no benefit.

---

### Task 1: Ruby toolchain and a Chirpy skeleton that builds

**Files:**
- Create: `Gemfile`, `_config.yml`, `index.html`, `.gitignore`, `.gitattributes`
- Create: `_plugins/posts-lastmod-hook.rb`, `_tabs/about.md`, `_tabs/archives.md`, `_tabs/categories.md`, `_tabs/tags.md`
- Delete: the placeholder `_config.yml` currently in the repo (3 lines, `jekyll-theme-minimal`)

**Interfaces:**
- Produces: a repo where `bundle exec jekyll build` succeeds and `bundle exec jekyll s` serves on `:4000`. Every later task depends on this.

- [ ] **Step 1: Install Ruby with DevKit**

```powershell
winget install --id RubyInstallerTeam.RubyWithDevKit.3.3 --silent --accept-package-agreements --accept-source-agreements
```

Then **open a new shell** — PATH changes do not apply to the current one.

- [ ] **Step 2: Verify the toolchain**

Run: `ruby -v; gem -v; ridk version`
Expected: `ruby 3.3.x`, a gem version, and `ridk` reporting a MSYS2 toolchain. If `ridk` is missing, the non-DevKit package was installed — uninstall and repeat Step 1.

- [ ] **Step 3: Fetch the starter's canonical files**

Clone outside the repo — we keep this repo's existing git history. Task 7 reuses this clone, so do not delete it until then.

```bash
git clone --depth 1 https://github.com/cotes2020/chirpy-starter.git \
  "$LOCALAPPDATA/Temp/chirpy-starter"
```

Copy in only these, overwriting the placeholder `_config.yml`:

```
Gemfile  _config.yml  index.html  .gitignore  .gitattributes  .nojekyll
_plugins/posts-lastmod-hook.rb
_tabs/about.md  _tabs/archives.md  _tabs/categories.md  _tabs/tags.md
_data/contact.yml  _data/share.yml
```

`_data/` is **required**, not optional. Jekyll reads `_layouts`, `_includes`, `_sass`, and `assets` from a gem theme but **not `_data`** — which is why the starter bundles it. `_data/contact.yml` drives the sidebar contact icons; without it they vanish.

Do **not** copy `.gitmodules`, `.devcontainer/`, `tools/`, `LICENSE`, or `README.md`.

- [ ] **Step 4: Commit `Gemfile.lock` instead of ignoring it**

Remove the `Gemfile.lock` line from `.gitignore`. Confirm it is gone:

Run: `grep -n "Gemfile.lock" .gitignore`
Expected: no output.

- [ ] **Step 5: Install dependencies**

```bash
bundle install
```

- [ ] **Step 6: Add the Linux platform to the lockfile**

This is not optional. `bundle install` on Windows records only `x64-mingw-ucrt`. CI runs Linux and fails with *"Your bundle only supports platforms ... but your local platform is x86_64-linux"*. Adding the platform now prevents a first-deploy failure in Task 7.

```bash
bundle lock --add-platform x86_64-linux
```

Run: `grep -A5 "^PLATFORMS" Gemfile.lock`
Expected: the list includes both `x64-mingw-ucrt` and `x86_64-linux`.

- [ ] **Step 7: Verify the site builds**

Run: `bundle exec jekyll build`
Expected: exits 0, no error. `_site/index.html` exists.

- [ ] **Step 8: Verify it serves**

Run: `bundle exec jekyll s`
Expected: `Server address: http://127.0.0.1:4000/`. Load it — Chirpy renders with stock blue styling and placeholder identity. Stop with Ctrl-C.

- [ ] **Step 9: Commit**

```bash
git add -A
git commit -m "feat: scaffold Chirpy 7.6 site skeleton"
```

---

### Task 2: Site configuration and identity

**Files:**
- Modify: `_config.yml`, `_data/contact.yml`

**Interfaces:**
- Consumes: the skeleton from Task 1.
- Produces: `site.title`, `site.social.name`, `site.social.links` populated — read by the sidebar, post bylines, and SEO tags in every later task.

- [ ] **Step 1: Set identity and site keys**

Edit `_config.yml`, changing only these keys and leaving all others at their starter defaults:

```yaml
lang: en
timezone: Asia/Seoul

title: Jihun Son
tagline: Notes on embedded and automotive security
description: >-
  Research notes on embedded and automotive cybersecurity — CAN and UDS,
  firmware reverse engineering, secure boot, hardware attacks, and the
  standards that govern them.

url: "https://hunjison.github.io"

github:
  username: hunjison

social:
  name: Jihun Son (Hunjison)
  email: esby9774@gmail.com
  links:
    - https://github.com/hunjison
    - https://www.linkedin.com/in/jihun-son-9a749924a/
```

Leave `theme_mode` **empty**. It looks like the way to express the spec's dark-first intent, but it is a hard lock, not a default: `_base.scss` computes `$enable-light: $theme == light or $enable-dual`, so setting `dark` stops the light block being emitted at all — the Task 3 light palette becomes dead code and the sidebar toggle disappears. Empty enables dual mode: follow the OS preference, with a working toggle.

Delete the `twitter:` block and the `- https://twitter.com/username` link entry — an unset Twitter handle emits a broken SEO meta tag.

Leave `comments.provider` and every `analytics.*` id **empty** — the spec defers both.

- [ ] **Step 1b: Add the LinkedIn icon to the sidebar**

`social.links` in `_config.yml` only feeds SEO metadata. The sidebar icon row is driven separately by `_data/contact.yml`, where LinkedIn ships commented out. Edit `_data/contact.yml`: delete the `twitter` block, and uncomment the `linkedin` block with the real URL, so the list reads:

```yaml
- type: github
  icon: "fab fa-github"

- type: linkedin
  icon: "fab fa-linkedin"
  url: "https://www.linkedin.com/in/jihun-son-9a749924a/"

- type: email
  icon: "fas fa-envelope"
  noblank: true

- type: rss
  icon: "fas fa-rss"
  noblank: true
```

- [ ] **Step 2: Rebuild**

Run: `bundle exec jekyll build`
Expected: exits 0.

- [ ] **Step 3: Verify identity reached the rendered HTML**

The point is to catch a key that was set but never read — a silent no-op.

Run:
```bash
grep -c "Jihun Son" _site/index.html
grep -c "jihun-son-9a749924a" _site/index.html
grep -c "fa-linkedin" _site/index.html
grep -c "'esby9774','gmail.com'" _site/index.html
```
Expected: each returns a count ≥ 1.

Note the email check. Chirpy **obfuscates** the sidebar address against scrapers, emitting

```html
href="javascript:void(location.href = 'mailto:' + ['esby9774','gmail.com'].join('@'))"
```

so the literal `esby9774@gmail.com` never appears in the sidebar HTML and grepping for it returns 0 even when everything is correct.

- [ ] **Step 4: Verify no stale placeholders survive**

Run: `grep -rn "your_full_name\|example@domain.com\|twitter_username\|github_username" _site/ _config.yml`
Expected: no output.

- [ ] **Step 5: Commit**

```bash
git add _config.yml
git commit -m "feat: configure site identity and metadata"
```

---

### Task 3: Custom color palette

**Files:**
- Create: `assets/css/jekyll-theme-chirpy.scss`

**Interfaces:**
- Consumes: Task 2's config (`theme_mode: dark`).
- Produces: the override file. Task 4 appends its `@font-face` and font-family rules to this same file, below the color block.

- [ ] **Step 1: Confirm the theme attribute before writing overrides**

Do not skip this. If Chirpy changed the attribute, every rule below compiles cleanly and applies nothing.

```bash
grep -rn "theme-attr\|data-bs-theme" "$(bundle info jekyll-theme-chirpy --path)/_sass/abstracts/_variables.scss"
```
Expected: `$theme-attr: 'data-bs-theme';`. If it reports something else, use that attribute name throughout this task instead.

- [ ] **Step 2: Create the override file**

The first half reproduces the gem's own entry point verbatim — the shadowing file replaces it entirely, so omitting this yields an unstyled site. Custom rules go below the marker comment.

```scss
---
---

@use 'abstracts/variables' with (
  $theme: '{{ site.theme_mode }}'
);

/* prettier-ignore */
@use 'main
{%- if jekyll.environment == 'production' -%}
  .bundle
{%- endif -%}
';

/* append your custom style below */

/* ── Diagnostic-instrumentation palette ───────────────────────────
   Dark: cool near-black, amber primary, cyan secondary.
   Light: same hues, darkened — amber on white is ~1.9:1 and unusable.
   Contrast ratios noted per token, measured against that mode's --main-bg.

   Selectors must be ':root[...]', not 'html[...]'. Chirpy defines its own
   colors at ':root[data-bs-theme="dark"]' — specificity (0,2,0). An
   'html[...]' rule is (0,1,1) and loses, so the overrides compile but never
   apply. Matching ':root' ties specificity, and source order (we are
   appended after '@use main') decides in our favour.
   ---------------------------------------------------------------- */

@mixin palette-dark {
  --main-bg: #0d0f12;
  --sidebar-bg: #090b0e;
  --card-bg: #12151a;
  --main-border-color: #1c2026;
  --sidebar-border-color: #1c2026;

  --text-color: #b8bec6;              /* 10.3:1 */
  --heading-color: #e6edf3;           /* 15.4:1 */
  --sidebar-active-color: #ffffff;

  --link-color: #ffa726;              /*  9.9:1 */
  --link-underline-color: #8c5a14;
  --site-title-color: #ffa726;
  --toc-highlight: #ffa726;

  --btn-share-hover-color: #4dd0e1;   /* 10.5:1 */
  --checkbox-checked-color: #ffa726;
}

@mixin palette-light {
  --link-color: #9a5b00;              /*  5.4:1 on white */
  --link-underline-color: #e0c9a6;
  --site-title-color: #9a5b00;
  --toc-highlight: #9a5b00;

  --btn-share-hover-color: #00707f;   /*  5.8:1 on white */
  --checkbox-checked-color: #9a5b00;
}

/* Explicit choice — the visitor has used the sidebar toggle. */
:root[data-bs-theme='dark'] { @include palette-dark; }
:root[data-bs-theme='light'] { @include palette-light; }

/* No choice yet — first visit, no attribute set. Without this branch a
   first-time visitor sees stock Chirpy colors. */
:root:not([data-bs-theme]) {
  @media (prefers-color-scheme: dark) { @include palette-dark; }
  @media (prefers-color-scheme: light) { @include palette-light; }
}
```

- [ ] **Step 3: Rebuild**

Run: `bundle exec jekyll build`
Expected: exits 0 with no Sass warnings. A Sass error here usually means the front matter `---` fence or the `@use` block was altered.

- [ ] **Step 4: Verify the overrides compiled into the stylesheet**

Run:
```bash
grep -o "data-bs-theme=.dark." _site/assets/css/jekyll-theme-chirpy.css | head -1
grep -c "ffa726" _site/assets/css/jekyll-theme-chirpy.css
grep -c "9a5b00" _site/assets/css/jekyll-theme-chirpy.css
```
Expected: the selector is found, and both color counts are ≥ 1.

- [ ] **Step 5: Verify visually in both modes**

Run `bundle exec jekyll s`, open `http://127.0.0.1:4000`.
Expected: dark background is near-black with a cool cast; links and site title are amber. Toggle to light mode with the sidebar switch (bottom left) — links are dark amber and **legible on white**. If light-mode links look washed out, the light block did not apply; re-check Step 1.

- [ ] **Step 6: Commit**

```bash
git add assets/css/jekyll-theme-chirpy.scss
git commit -m "feat: add diagnostic-instrumentation color palette"
```

---

### Task 4: Self-hosted typography

**Files:**
- Create: `assets/fonts/inter-latin-wght-normal.woff2`, `assets/fonts/jetbrains-mono-latin-wght-normal.woff2`
- Create: `assets/css/fonts.css` (the `@font-face` rules)
- Create: `_data/origin/cors.yml` (shadows the gem's, to drop Google Fonts)
- Modify: `assets/css/jekyll-theme-chirpy.scss`

**Interfaces:**
- Consumes: `assets/css/jekyll-theme-chirpy.scss` from Task 3.

**Chirpy loads its own Google Fonts.** `_includes/head.html` emits a `<link>` built from `site.data.origin[type].webfonts`, which in the gem's `_data/origin/cors.yml` points at `fonts.googleapis.com` for Lato and Source Sans Pro. Adding `@font-face` rules does **not** remove that request — the spec's "no third-party font request" goal is only met by also shadowing that data file. Jekyll data files replace rather than merge, so the shadow must be a complete copy; note the re-sync obligation on theme upgrade.

**Override the SCSS variables, don't fight them in CSS.** `_sass/abstracts/_variables.scss` declares `$font-family-base` and `$font-family-heading` as `!default`, so they can be set in the existing `@use 'abstracts/variables' with (...)` block. Every theme rule that references them follows automatically — `h1`–`h5` get the heading font through the `%heading` placeholder. Only four selectors hardcode a family and need CSS: `kbd`, `.pagination`, `#archives .day`, `#tags .tag span`.

**Watch specificity again.** The theme styles the site title as `#sidebar .site-title` (1,1,0). A bare `.site-title` override (0,1,0) loses silently — the same class of bug as Task 3.

- [ ] **Step 1: Download the variable fonts**

Self-hosted so no third-party request fires on page load.

```bash
mkdir -p assets/fonts
curl -fL -o assets/fonts/inter-latin-wght-normal.woff2 \
  https://cdn.jsdelivr.net/npm/@fontsource-variable/inter/files/inter-latin-wght-normal.woff2
curl -fL -o assets/fonts/jetbrains-mono-latin-wght-normal.woff2 \
  https://cdn.jsdelivr.net/npm/@fontsource-variable/jetbrains-mono/files/jetbrains-mono-latin-wght-normal.woff2
```

- [ ] **Step 2: Verify real fonts downloaded, not error pages**

`curl -f` catches HTTP errors, but a redirect to an HTML page would still save a small file. Check size and magic bytes.

Run:
```bash
ls -l assets/fonts/
file assets/fonts/*.woff2
```
Expected: each file is >20 KB and identified as WOFF2 (or at minimum, not HTML/ASCII). If either is a few hundred bytes, the path moved — find the current one at `https://www.jsdelivr.com/package/npm/@fontsource-variable/inter` and retry.

- [ ] **Step 3: Append font rules to the override file**

```scss

/* ── Typography ───────────────────────────────────────────────────
   Mono for headings and metadata, sans for body: reads as engineering
   notes without hurting long-form legibility. Self-hosted, no CDN.
   ---------------------------------------------------------------- */

@font-face {
  font-family: 'Inter var';
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
  src: url('/assets/fonts/inter-latin-wght-normal.woff2') format('woff2-variations');
}

@font-face {
  font-family: 'JetBrains Mono var';
  font-style: normal;
  font-weight: 100 800;
  font-display: swap;
  src: url('/assets/fonts/jetbrains-mono-latin-wght-normal.woff2') format('woff2-variations');
}

:root {
  --bs-body-font-family: 'Inter var', -apple-system, BlinkMacSystemFont,
    'Segoe UI', Roboto, sans-serif;
  --bs-font-monospace: 'JetBrains Mono var', ui-monospace, 'Cascadia Mono',
    Consolas, monospace;
}

body {
  font-family: var(--bs-body-font-family);
}

h1, h2, h3, h4, h5, h6,
#site-title,
.post-meta,
#access-lastmod,
.terms-tag {
  font-family: var(--bs-font-monospace);
  letter-spacing: -0.01em;
}

code, pre, kbd, .highlight {
  font-family: var(--bs-font-monospace);
}
```

- [ ] **Step 4: Rebuild**

Run: `bundle exec jekyll build`
Expected: exits 0.

- [ ] **Step 5: Verify the fonts are served and referenced**

Run:
```bash
ls -l _site/assets/fonts/
grep -c "Inter var" _site/assets/css/jekyll-theme-chirpy.css
grep -c "JetBrains Mono var" _site/assets/css/jekyll-theme-chirpy.css
```
Expected: both `.woff2` files present in `_site`, both counts ≥ 1.

- [ ] **Step 6: Verify in the browser**

Serve, open the site, and open DevTools → Network → Font.
Expected: both `.woff2` files load with status 200 from `127.0.0.1` — **not** from `fonts.gstatic.com` or any external host. Headings and post metadata render monospace; body text renders sans.

- [ ] **Step 7: Commit**

```bash
git add assets/fonts assets/css/jekyll-theme-chirpy.scss
git commit -m "feat: self-host Inter and JetBrains Mono"
```

---

### Task 5: About page

**Files:**
- Modify: `_tabs/about.md`

**Interfaces:**
- Consumes: identity from Task 2.
- Produces: `/about/`.

- [ ] **Step 1: Replace the placeholder About content**

Keep the starter's front matter (`icon`, `order`) and replace the body:

```markdown
---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
---

I am **Jihun Son** (`hunjison`), and I work on the security of systems that
were not originally designed with attackers in mind — vehicles and embedded
devices.

This site is where I keep my notes. Most posts start as something I had to
work out for myself and could not find written down clearly anywhere else.

## What I write about

- **Automotive security** — CAN and CAN-FD, UDS diagnostics, DoIP, SecOC,
  AUTOSAR, keyless entry and immobilizer systems
- **Embedded security** — firmware reverse engineering, secure boot chains,
  ARM TrustZone, JTAG/SWD, voltage glitching, side-channel analysis
- **Tooling** — the hardware and software I actually use, and how to set it up
- **Standards** — ISO/SAE 21434, UN R155 and R156, and where they meet
  ISO 26262

## A note on scope

Everything here is written for defensive and research purposes. Posts describe
techniques against hardware I own or am authorized to test. Nothing is
published against a live vehicle or a system I do not have permission to
analyze.

## Contact

- GitHub — [@hunjison](https://github.com/hunjison)
- LinkedIn — [Jihun Son](https://www.linkedin.com/in/jihun-son-9a749924a/)
- Email — [esby9774@gmail.com](mailto:esby9774@gmail.com)
```

- [ ] **Step 2: Rebuild and verify the page rendered**

Run:
```bash
bundle exec jekyll build
grep -c "Automotive security" _site/about/index.html
```
Expected: build exits 0, count ≥ 1.

- [ ] **Step 3: Commit**

```bash
git add _tabs/about.md
git commit -m "feat: write About page"
```

---

### Task 6: Seed posts

**Files:**
- Create: `_posts/2026-08-01-welcome.md`
- Create: `_posts/2026-08-01-uds-security-access.md`
- Create: `assets/img/posts/2026-08-01-uds-security-access/` (directory)

**Interfaces:**
- Consumes: nothing beyond a building site.
- Produces: the reference post, which is the template every future post is copied from. Its front matter keys (`categories`, `tags`, `media_subpath`, `mermaid`) are the documented per-post interface.

**On the category spine:** the spec names five categories, but Chirpy derives categories from post front matter via `jekyll-archives` — there is no file that declares them. Do not go looking for one. These two posts create `Notes` and `Automotive Security`; the remaining three (`Embedded Security`, `Tooling`, `Standards`) come into existence when the first post in each is written. Spell them exactly as the spec does, since a typo silently creates a sixth category.

- [ ] **Step 1: Write the welcome post**

```markdown
---
title: Starting a Notebook on Embedded and Automotive Security
date: 2026-08-01 10:00:00 +0900
categories: [Notes]
tags: [meta]
---

Vehicles became computers on wheels faster than most of the security industry
noticed. A modern car runs a hundred-odd ECUs across CAN, LIN, FlexRay, and
automotive Ethernet, and a great deal of that stack was designed when physical
access to the bus was a reasonable trust boundary.

That assumption has not survived.

This site collects what I learn working in that space. The posts here fall
into four buckets — automotive protocols and their security mechanisms,
embedded and firmware-level attacks, the tooling that makes any of it
practical, and the standards that increasingly decide what ships.

I write these mostly for myself. Notes I take carefully are notes I can use
again in two years. If they are useful to you as well, that is a good
side effect.
```

- [ ] **Step 2: Write the reference post**

This post is *also* documentation — it demonstrates every formatting feature, so future posts can be started by copying it. `media_subpath` is what lets the body reference images by bare filename.

```markdown
---
title: "UDS Security Access: How the Seed-and-Key Handshake Fails"
date: 2026-08-01 14:00:00 +0900
categories: [Automotive Security]
tags: [uds, can, iso-14229, reverse-engineering]
media_subpath: /assets/img/posts/2026-08-01-uds-security-access
mermaid: true
---

Unified Diagnostic Services (UDS, ISO 14229) gates privileged operations —
flashing firmware, writing calibration, clearing immobilizer state — behind
service `0x27`, **Security Access**. The design is a challenge-response
handshake. The weakness is almost never the handshake itself.

## The handshake

The tester requests a seed, the ECU returns a random value, and the tester
must return a key derived from it. Only the correct key unlocks the session.

```mermaid
sequenceDiagram
    participant T as Tester
    participant E as ECU
    T->>E: 27 01 (requestSeed)
    E-->>T: 67 01 <4-byte seed>
    Note over T: key = f(seed)
    T->>E: 27 02 <4-byte key>
    E-->>T: 67 02 (positive response)
    Note over T,E: session unlocked
```

## Where it actually breaks

The security of `0x27` rests entirely on `f()` — the key derivation — staying
secret. In practice it frequently does not:

| Weakness | Why it happens |
|---|---|
| `f()` is a fixed algorithm in the tester binary | Recoverable by reverse engineering an OEM diagnostic tool |
| Seed is not random | Some ECUs return a counter, or a constant after reset |
| No attempt limiting | Brute force against a 16-bit key becomes practical |
| Same `f()` across a whole vehicle line | One recovery compromises every ECU in the family |

> Seed entropy is worth checking first. Request a seed, reset the ECU, request
> again. If the value repeats, the handshake is replayable and no key recovery
> is needed at all.
{: .prompt-tip }

## Reading it off the bus

The exchange is plain on CAN. With `can-utils` against a SocketCAN interface:

```bash
# ISO-TP request/response on the usual diagnostic pair
isotpsend -s 7E0 -d 7E8 can0 <<< "27 01"
isotprecv -s 7E8 -d 7E0 can0
```

A captured frame pair looks like this:

![UDS 0x27 exchange captured in candump](uds-seed-key-capture.png)_Seed request and response on `can0`, addressed to ECU `0x7E0`_

> Never run this against a vehicle you do not own or are not authorized to
> test. Unlocking a programming session on a live car can leave an ECU in a
> non-bootable state, and on a moving vehicle it is genuinely dangerous.
{: .prompt-danger }

## What good looks like

ISO/SAE 21434 pushes toward treating key derivation as a managed secret rather
than an obfuscated constant[^1]. Concretely: per-ECU keys provisioned at
manufacture, an HSM holding the derivation, real attempt limiting with
exponential backoff, and seeds from a hardware RNG.

The gap between that and a fixed algorithm compiled into a tester binary is
the entire attack surface.

[^1]: ISO/SAE 21434:2021, *Road vehicles — Cybersecurity engineering*, clause 10.
```

- [ ] **Step 3: Create the image directory and a real placeholder PNG**

The post references `uds-seed-key-capture.png`. This must be an actual image file, not just a directory — `html-proofer` runs in CI (Task 7) and **fails the build** on a missing internal image. Markdown renders the `<img>` tag either way, so a missing file passes local greps and only breaks at deploy.

Generate a genuine PNG:

```powershell
New-Item -ItemType Directory -Force assets/img/posts/2026-08-01-uds-security-access
Add-Type -AssemblyName System.Drawing
$bmp = New-Object System.Drawing.Bitmap 800,240
$g = [System.Drawing.Graphics]::FromImage($bmp)
$g.Clear([System.Drawing.Color]::FromArgb(13,15,18))
$font = New-Object System.Drawing.Font('Consolas',18)
$brush = New-Object System.Drawing.SolidBrush([System.Drawing.Color]::FromArgb(255,167,38))
$g.DrawString("placeholder - replace with real candump capture",$font,$brush,24,100)
$g.Dispose()
$bmp.Save((Resolve-Path assets/img/posts/2026-08-01-uds-security-access).Path + "\uds-seed-key-capture.png",
  [System.Drawing.Imaging.ImageFormat]::Png)
$bmp.Dispose()
```

Run: `ls -l assets/img/posts/2026-08-01-uds-security-access/`
Expected: `uds-seed-key-capture.png` exists and is >1 KB.

- [ ] **Step 4: Build**

Run: `bundle exec jekyll build`
Expected: exits 0.

- [ ] **Step 5: Verify both posts rendered and are categorized**

Run:
```bash
ls _site/posts/
grep -c "requestSeed" _site/posts/uds-security-access/index.html
ls _site/categories/
```
Expected: both post directories exist; the grep count is ≥ 1; `_site/categories/` contains one entry per category used — two of them, slugified from `Automotive Security` and `Notes`. If the slug form differs from what you expected, that is fine; what matters is that two entries exist and neither is empty.

- [ ] **Step 6: Verify the features that fail silently**

Mermaid and captioned images render as broken output rather than build errors, so check them explicitly.

Run:
```bash
grep -c "mermaid" _site/posts/uds-security-access/index.html
grep -c "uds-seed-key-capture.png" _site/posts/uds-security-access/index.html
grep -c "prompt-danger" _site/posts/uds-security-access/index.html
grep -c "footnote" _site/posts/uds-security-access/index.html
```
Expected: all counts ≥ 1.

- [ ] **Step 7: Verify visually**

Serve and open `http://127.0.0.1:4000/posts/uds-security-access/`.
Expected: the sequence diagram renders as an **actual diagram**, not a code block; the tip and danger callouts are colored boxes with icons; the image displays with its caption below; the footnote links to the bottom and back; the table is styled; the TOC appears in the right column.

If the diagram renders as a plain code block, `mermaid: true` is missing from the front matter.

- [ ] **Step 8: Commit**

```bash
git add _posts assets/img
git commit -m "feat: add welcome post and UDS reference post"
```

---

### Task 7: Deploy via GitHub Actions

**Files:**
- Create: `.github/workflows/pages-deploy.yml`

**Interfaces:**
- Consumes: everything above, including the `x86_64-linux` platform added to `Gemfile.lock` in Task 1 Step 6.
- Produces: the live site at `https://hunjison.github.io`.

This task contains the only step that cannot be automated — flipping the Pages source in repo settings.

- [ ] **Step 1: Copy the starter's deploy workflow**

```bash
mkdir -p .github/workflows
cp "$LOCALAPPDATA/Temp/chirpy-starter/.github/workflows/pages-deploy.yml" .github/workflows/
```

- [ ] **Step 2: Confirm the workflow's trigger branch matches**

Run: `grep -A4 "^on:" .github/workflows/pages-deploy.yml; git branch --show-current`
Expected: the branch list includes `main`, and the current branch is `main`. If the workflow only lists `master`, add `main`.

- [ ] **Step 3: Set the Pages source — manual, in the browser**

Go to `https://github.com/hunjison/hunjison.github.io/settings/pages` → **Build and deployment** → **Source** → select **GitHub Actions**.

This must happen before the push, or the deploy job fails with a permissions error even though the build succeeded.

- [ ] **Step 4: Commit and push**

```bash
git add .github/workflows/pages-deploy.yml
git commit -m "ci: build and deploy to GitHub Pages via Actions"
git push origin main
```

- [ ] **Step 5: Verify the workflow succeeded**

Run: `gh run watch`
Expected: both `build` and `deploy` jobs succeed.

If build fails on `bundle install` with a platform error, Task 1 Step 6 was skipped — run `bundle lock --add-platform x86_64-linux`, commit the lockfile, and push again.

If the `html-proofer` step fails, read which link it rejected. Broken internal links are real and should be fixed; if it rejects only the external LinkedIn URL (rate-limiting is common), that is a false positive.

- [ ] **Step 6: Verify the live site**

Run: `curl -sI https://hunjison.github.io | head -1`
Expected: `HTTP/2 200`.

Then open it in a browser and confirm, on the **live** site: amber accents, monospace headings, both posts listed, the Mermaid diagram rendering, `/about/` reachable, and the dark/light toggle working. A first deploy can take a few minutes to propagate.

- [ ] **Step 7: Final verification against the spec**

Run: `bundle exec jekyll build 2>&1 | tail -20`
Expected: exits 0 with no warnings.

Confirm each spec success criterion:
1. local serve with live reload — Task 1
2. push deploys automatically — this task
3. new post = one Markdown file + images + push — Task 6 established the pattern
4. visibly distinct from stock Chirpy — Tasks 3 and 4
5. reference post demonstrating every feature — Task 6

---

## Post-implementation notes for the site owner

Not tasks — things to hand over at the end:

- **New post workflow:** copy `_posts/2026-08-01-uds-security-access.md`, rename with today's date, create the matching `assets/img/posts/<slug>/` directory, update `media_subpath`.
- **Future-dated posts vanish.** Jekyll skips any post whose `date` is later than build time, printing only a quiet `Skipping: ... has a future date`. A post that "did not appear" is almost always this. Either correct the date or set `future: true` in `_config.yml`.
- **Mermaid does not re-theme on a live toggle.** It reads the theme once at init, so switching light↔dark without reloading leaves the diagram in the previous theme. Upstream Chirpy behaviour; a reload fixes it. Not worth patching.
- **Ruby is not on the inherited PATH** in some shells even though the installer registered it. If `bundle` is not found, prepend `C:\Ruby33-x64\bin` to `PATH` for that shell.
- **Image pasting:** install the VS Code *Paste Image* extension and set its target directory to the post's image folder, so a screenshot paste writes the file and inserts the path in one step.
- **Deferred by the spec:** giscus comments, analytics, avatar, custom domain. Each is a `_config.yml` change when wanted.
- **Email exposure:** the **sidebar** icon is already scraper-resistant — Chirpy emits the address split across a JS array rather than a plain `mailto:`. The **About page** link is a plain `mailto:` and *is* scrapeable. If spam becomes a problem, that one link is the thing to change.
