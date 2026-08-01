# Design: Embedded & Automotive Security Blog (Jekyll + Chirpy)

- **Date:** 2026-08-01
- **Repo:** `hunjison/hunjison.github.io`
- **Live URL:** https://hunjison.github.io
- **Status:** Approved

## 1. Goal

Stand up a technical blog on embedded and automotive cybersecurity, published from a
GitHub Pages user site. Content is written in English. The visual theme should read as
purpose-built for the subject rather than as a stock blog template.

Success criteria:

1. `bundle exec jekyll s` serves the site locally with live reload.
2. Pushing to `main` builds and deploys automatically; the live site reflects the push.
3. A new post requires only: create one Markdown file, drop images beside it, `git push`.
4. Colors and typography are visibly distinct from stock Chirpy.
5. A sample post exists that demonstrates every formatting feature, to be copied as a
   starting point for real posts.

Explicit non-goals: multi-language support, comments, analytics, custom domain. Each is
deferrable and none constrains the initial structure.

## 2. Stack

| Concern | Choice |
|---|---|
| Generator | Jekyll |
| Theme | `jekyll-theme-chirpy`, consumed as a **gem** (chirpy-starter layout) |
| Build | GitHub Actions |
| Host | GitHub Pages |
| Ruby | Installed locally via `winget` (RubyInstaller + DevKit) |

### Why the gem, not a fork of the theme source

Chirpy can be adopted two ways: fork the full theme repository, or depend on it as a gem
and keep only site content in the repo. The gem approach is chosen because the repo stays
small and readable (content only, no theme internals), and upgrades are a version bump in
the `Gemfile` rather than a merge against upstream.

The cost is that overriding a layout requires copying that single file out of the gem into
the repo, where it then shadows the gem's copy. This is acceptable: the customization
planned here is styling, which Chirpy exposes through SCSS variables and does not require
touching layouts.

### Why GitHub Actions rather than the native Pages build

GitHub Pages' native Jekyll build only permits a fixed allowlist of plugins. Chirpy depends
on plugins outside that list, so the native build cannot render it. Building in Actions and
publishing the resulting artifact to Pages removes the plugin restriction entirely.

## 3. Visual direction

Concept: **diagnostic instrumentation.** The reference points are oscilloscope displays,
CAN bus analyzers, and diagnostic tooling — not the green-on-black "hacker terminal"
cliché, and not Chirpy's stock blue.

- **Base:** near-black with a cool cast for dark mode; a light mode is also tuned, since
  Chirpy ships both and an untuned light mode looks broken.
- **Primary accent:** amber / signal orange. Reads as automotive warning-lamp and
  diagnostic tooling, and is the clearest single break from stock Chirpy.
- **Secondary accent:** cyan, used for link hover and code highlighting. Amber and cyan sit
  opposite each other in hue, which keeps interactive elements legible against the primary.
- **Type:** JetBrains Mono for headings, metadata, and code; Inter for body text. The
  monospace/sans split signals "engineering notes" without hurting long-form readability.

Contrast for body text and accents must meet WCAG AA in **both** modes. Amber on near-black
passes comfortably; amber on white does not, so the light mode uses a darkened amber rather
than the same token.

Fonts are self-hosted rather than loaded from Google Fonts, to avoid a third-party request
on every page load.

## 4. Information architecture

Categories:

| Category | Scope |
|---|---|
| Automotive Security | CAN / CAN-FD, UDS, DoIP, SecOC, AUTOSAR, keyless & immobilizer |
| Embedded Security | firmware RE, secure boot, TrustZone, JTAG/SWD, glitching, side-channel |
| Tooling | hardware and software tools, setup and workflow guides |
| Standards | ISO/SAE 21434, UN R155 / R156, and their ISO 26262 overlap |
| Notes | short-form notes and TIL |

Tags are free-form and per-post; categories are the fixed spine above.

Pages are Chirpy's defaults — Home, Categories, Tags, Archives, About — with no additions.
Search is built into the theme and needs no configuration.

## 5. Image handling

Images live beside the post that uses them, under a per-post directory:

```
assets/img/posts/<post-slug>/
```

Each post sets `media_subpath` in its front matter to that directory, so the body references
images by bare filename. This keeps Markdown readable and makes a post plus its assets easy
to move or delete as a unit.

Known long-term tradeoff: images committed to the repo remain in git history permanently, so
the repo grows monotonically. This is accepted for now — it only becomes material after a
large volume of screenshots. If it does, the fallback is to host large images outside the
repo and reference them by URL. No action is taken for this now.

## 6. Identity and configuration

| Field | Value |
|---|---|
| Site title (`title`, sidebar + browser tab) | Jihun Son |
| Author name (`social.name`, post bylines) | Jihun Son (Hunjison) |
| Tagline | Notes on embedded and automotive security |
| Language | `en` |
| Timezone | `Asia/Seoul` |
| GitHub | `hunjison` |
| Email | `esby9774@gmail.com` — **public** |
| LinkedIn | https://www.linkedin.com/in/jihun-son-9a749924a/ — **public** |
| Avatar | none initially; theme default |
| Comments | disabled |
| Analytics | none |

Email and LinkedIn are published on the About page and in the sidebar, at the site owner's
explicit direction.

## 7. Seed content

Three files, all real rather than placeholder:

1. **Welcome post** — what the blog covers and who writes it. Short.
2. **Reference post** — a genuine technical post that also exercises every formatting
   feature: fenced code with syntax highlighting, a Mermaid diagram, an image with caption
   and explicit dimensions, footnotes, tables, and Chirpy's tip/warning/danger callouts.
   Its purpose is to be copied when starting a real post, so it doubles as documentation.
3. **About page** — bio, focus areas, contact links.

## 8. Repository layout

```
.
├── .github/workflows/pages-deploy.yml   # build + deploy to Pages
├── _config.yml                          # site configuration
├── _posts/                              # published posts
├── _tabs/                               # About page (Chirpy tab convention)
├── _sass/                               # color and typography overrides
├── assets/img/posts/<slug>/             # per-post images
├── Gemfile                              # jekyll-theme-chirpy dependency
└── docs/superpowers/specs/              # design docs
```

`_site/`, `.jekyll-cache/`, `vendor/`, and `Gemfile.lock` handling are covered by
`.gitignore`. `Gemfile.lock` is committed, so local and CI builds resolve identical gem
versions.

## 9. Risks

| Risk | Handling |
|---|---|
| Ruby/DevKit install fails on Windows | `winget` is present; `choco` is a fallback. Native gem builds need DevKit, so the DevKit variant is installed, not plain Ruby. |
| Chirpy version pin drifts from its docs | Pin an explicit minor version in the `Gemfile` and verify option names against the installed gem, not from memory. |
| SCSS override hook differs across Chirpy majors | Read the installed gem's SCSS entry point before writing overrides rather than assuming a filename. |
| Actions deploy fails on first run | Pages source must be set to "GitHub Actions" in repo settings — a one-time manual step, called out during implementation. |

## 10. Verification

The work is complete when, checked in order:

1. `bundle exec jekyll build` completes with no errors or warnings.
2. The local server renders home, a post, categories, tags, archives, and about.
3. Dark and light modes both render correctly, and accent contrast passes AA in each.
4. The reference post renders every feature it claims to demonstrate — in particular the
   Mermaid diagram and the captioned image, which fail silently if misconfigured.
5. The Actions run succeeds and https://hunjison.github.io serves the built site.
