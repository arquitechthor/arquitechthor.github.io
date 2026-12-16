# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal "about me" site of Héctor Guzmán (arquitechthor), served by GitHub Pages as the
**user site** at `https://arquitechthor.github.io/` (repo `arquitechthor/arquitechthor.github.io`,
published from `main`, root folder — every push redeploys). Plain HTML/CSS, no build step, no
dependencies. `.nojekyll` disables Jekyll processing.

Because it's the user site, the account's project sites are served under it:
`aws-trainer`, `tech-trainer`, `ai-trainer`, `english-trainer`, `italian-trainer`, `json-formatter` and `emojis` at their own paths, and the profile repo `arquitechthor` at `/arquitechthor/`
(which only holds a redirect back here — the site briefly lived there). Don't add folders
named like those repos (`aws-trainer`, `tech-trainer`, `ai-trainer`, `english-trainer`, `italian-trainer`, `json-formatter`, `emojis`, `arquitechthor`) here — they would shadow those project sites.

`404.html` is the 404 page of the whole domain. Its inline script redirects the old paths of renamed repos
(2026-12-16): `/aws-cert-study/*` → `/aws-trainer/*`, `/arquitechthor-spider/*` → `/tech-trainer/*`, `/dev-tools/emojis.html`
→ `/emojis/`, any other `/dev-tools/*` → `/json-formatter/`. Never create repos or folders with those old names (they would
stop the redirect).

```
index.html          # home: #top (Sobre mí hero) → #certificaciones → #conocimiento → #proyectos (intro) → #aws-trainer → #tech-trainer → #ai-trainer → #english-trainer → #italian-trainer → #kopi → #kopi-chess → #prompt-quest → #herramientas (JSON Formatter + Emojis)
                    # menu: Inicio · Certificaciones · Conocimiento · "Mis proyectos" dropdown (Todos, AWS Trainer, Tech Trainer, AI Trainer, English Trainer, Italian Trainer, Kopi Tools, Kopi Chess, Prompt Quest, Herramientas)
                    #       · "Aprendizajes de" dropdown (Kopi Chess, Kopi Tools, Prompt Quest); the Kopi Tools, Kopi Chess and Prompt Quest sections have an "Aprendizajes" button
aprendizajes/       # case studies, one static page per project (kopi-chess, kopi-tools, prompt-quest) — see "Aprendizajes"
conocimiento.html   # Tema detail page (?tema=<id>), rendered client-side by assets/conocimiento.js — see "Conocimiento"
styles.css          # same palette/tokens as kopi-web and aws-trainer (copied, not shared)
robots.txt          # the domain-wide robots.txt (crawlers only read /robots.txt): lists this site's sitemap.xml and those of aws-trainer, json-formatter and emojis
sitemap.xml         # home + one URL per Conocimiento Tema; regenerate with `node scripts/generate-sitemap.mjs` (reads the API) and commit it
scripts/generate-sitemap.mjs  # no deps, Node 18+; there's no CI here, so run it by hand when index.html or the Temas change
assets/
  arquitechthor.jpg      # profile photo (also the source of the favicons)
  kopi-mascot.jpg        # 560px downscale of kopi-web/assets/kopi-mascot.png
  kopi-chess-review.jpg  # 720px downscale of kopi-chess/docs/img/review.png
  prompt-quest-arena.jpg # 720px downscale of prompt-quest/docs/img/stand-partida.png
  insignias/*.png        # Credly badge images, downscaled to 240px
  conocimiento.js        # fetches the public Conocimiento API of Kopi — see "Conocimiento"
  aprendizajes.js        # only on aprendizajes/*.html: tiny syntax colouring of <pre><code data-lang> and the active entry of the side index
  nav.js                 # mobile menu toggle + active-link highlight (same block as kopi-web and aws-trainer; policy "Mismo menú y pie en las tres webs" in ../kopi-docs/politicas.md) + the "Mis proyectos" dropdown, which only this site has
```

## Relationship with the other sites

- This page replaced the old `#sobre-mi` section of `kopi-web`. Both `kopi-web` and
  `aws-trainer` link their "Arquitechthor" entries here.
- Conocimiento moved here from `kopi-web` on 2026-10-29. `kopitools.link/conocimiento.html?tema=<id>`
  and `kopitools.link/#conocimiento` redirect here, and kopi-web's menus link to `#conocimiento`.

## Conocimiento

`#conocimiento` (Tema card grid) and `conocimiento.html` (one Tema) are rendered client-side by
`assets/conocimiento.js`, copied from kopi-web together with its CSS (the "Conocimiento" block in
`styles.css`). The content is managed in Kopi Media Admin and read from the **public,
unauthenticated** Kopi API: `GET https://api.kopitools.link/public/knowledge/topics`,
`.../topics/{id}` and `.../resources/{id}` (see
`kopi-media-admin/documentation/arquitectura/rutas-api.md#conocimiento`), which only return the
content of one fixed `ownerId`. Cards use the API's `thumbnailUrl` and fall back to `imageUrl`.
**Two-tier load**: `topics/{id}` returns only the structure; each resource's body (rich-text HTML
or a presigned S3 URL, 1 h TTL) is fetched from `resources/{id}` when it's expanded / its Tópico
is opened. Because those URLs expire, the content can't be snapshotted into static files.

**CORS**: the API (HTTP API `kopi-api`) must keep `https://arquitechthor.github.io` in its
allow-origins, or every `fetch` fails ("No se pudo cargar…"). For local preview serve on port
4200 (`python -m http.server 4200`): `http://localhost:4200` is also allowed, other ports aren't.

## Aprendizajes

`aprendizajes/*.html` are long, hand-written case studies of the owner's projects (Spanish), sharing the
"Aprendizajes" block of `styles.css` and `assets/aprendizajes.js`. Each page repeats the site nav (with
`../` paths and `aria-current="page"` on its own entry in "Aprendizajes de") and footer. Building blocks:
`.cs-hero` + `.cs-stats`, the side index `details.cs-toc` (sticky; a collapsible box under 1000 px),
`<section id>` per chapter with `<h2><span class="num">NN</span>…`, `figure.code` (figcaption with a link
to the file on GitHub; code escaped by hand, `data-lang="java|ts|sql|json|txt"`), `.callout`
(`.leccion`, `.ojo`), `ol.pasos`, `.tarjetas`, `.anillos` (hexagonal rings), `.flujo` (service flow),
`ol.lecciones` and `.profundiza` (links to Tech Trainer fichas — `temas/<id>.html` if published, else
`tema.html?id=<id>` — and to AWS Trainer guides). Facts must come from the projects' code and docs
(`../../kopi/kopi-chess`, `../prompt-quest`, `../../kopi/kopi-media-admin/documentation`). Kopi Tools'
code is private: describe decisions, never identifiers (account, pool or client IDs, bucket names,
domains). The AWS Trainer guides have matching "Así lo uso en Prompt Quest / Kopi Chess" sections
(`#prompt-quest`, `#kopi-chess`) and Tech Trainer fichas a `#caso-real` section that link back here: keep
the anchors in sync when renaming chapters. New pages go in `APRENDIZAJES` in `scripts/generate-sitemap.mjs`.

**One page per topic.** A project can be a case study of several topics. Each topic is its own page:
`aprendizajes/<project>.html` is the first one (Kopi Chess: hexagonal architecture) and the rest are
`aprendizajes/<project>-<topic>.html` (`kopi-chess-solid.html`). The hero's `<h1>` reads "<Project>, un caso
de estudio de <topic>" and is followed by `nav.cs-temas`: one card per topic (own stroke SVG icon, name, one
line, number of chapters), the current one with `aria-current="page"`, a gradient border and an "Estás aquí"
badge. The row scrolls sideways when the cards don't fit, with ‹ › buttons that `assets/aprendizajes.js` only
shows when there is more to see. **When adding a topic, add its card to every page of that project** (same
order, same text), keep "Kopi Chess" as the `aria-current` entry of the "Aprendizajes de" menu on all of them,
add it to "Otros temas de este caso de estudio" in each page's Profundiza, and list it in `APRENDIZAJES` and
`sitemap.xml`. With many topics (Java, Spring Boot…), keep one row and let it scroll; group them by category
only if the row stops being usable.

## Certificaciones

Hardcoded from the public Credly profile
(`https://www.credly.com/users/hector-guzman.61ef69dd`). Only **currently valid** badges are
shown (expired ones — e.g. the 2020 Scrum Foundation / Lifelong Learning — are omitted). To
refresh: `curl -s -H "Accept: application/json" "https://www.credly.com/users/hector-guzman.61ef69dd/badges.json"`
lists every badge with `issued_at_date`, `expires_at_date`, template name/image and badge `id`
(public link: `https://www.credly.com/badges/<id>/public_url`). Keep the JSON-LD
`hasCredential` list in `<head>` in sync with the certifications (not the plain badges).

## UI language

All user-facing text is in **Spanish**.
