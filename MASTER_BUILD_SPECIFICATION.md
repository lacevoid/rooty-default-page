# MASTER BUILD SPECIFICATION: rooty-default-page

Status: draft for operator ACC (2026-12-27). NOT deployed anywhere.
Working place: /home/workshop/project/rooty-default-page (workshop container).
Git: branch feat/rooty-default-page, no commits yet (identity untouched).

## 1. Project name and purpose

- Name: rooty-default-page. Stem candidates checked 2026-12-27 (kind app):
  defaultpage, rootydefaultpage, rootydefault all clean in the ledger;
  formal stem acceptance remains an operator decision.
- Purpose: the default landing page shown for hostnames that have no
  real service yet: unmatched *.rooty.id and *.plenger.id traffic, plus
  the apexes rooty.id and plenger.id themselves, routed through the
  Cloudflare Tunnel named "aira" to nginx (deploy phase, after ACC).
- Voice: an absurd greeting for visitors who arrive at an address that
  has no service behind it. Self-aware, plain, no marketing claims.

## 2. Stack (versions recorded after scaffold, from the manifest)

- SvelteKit (major from generated package.json; config home, alias
  form, and state module follow that major per the svelte-frontend pack).
- Declared form: prerendered static site, adapter-static, one route `/`.
  No server load, no form actions, no API endpoints, no database.
- TypeScript (template `ts`), plain CSS in src/app.css (no Tailwind,
  no external fonts, no image assets).
- Node 22.22.1 (official tarball, sha256 9a6bc82f9b491279147219f6a18add1e18424dce90d41d2a5fcd69d4924ba3aa,
  audit-external verdict WARN blocked=0) extracted under /usr/local in
  the workshop container, because the workshop image ships no Node.
- Package manager: npm (scaffold default; scripts read from the
  generated manifest, never guessed).

## 3. Features (single route)

- The visitor hostname shown back to them (client-side only:
  prerendered placeholder text replaced on mount with
  window.location.hostname). No data leaves the browser.
- An absurd greeting as the single h1, from a fixed in-code pool.
- One real control: "Kocok ucapan lain" shuffles to a different
  greeting (no dead buttons, no placeholder controls).
- Plain explanation line: the address has no service behind it yet.
- Footer line naming rooty.id and plenger.id as plain text (no links
  to nonexistent pages).

## 4. Data model

None. No database, no storage, no cookies, no analytics, no env vars.
The greeting pool is a constant array in the page component.
Hostname state is local component state set on mount.

## 5. Main flow

Visitor requests an unmatched hostname -> (at deploy time) Cloudflare
Tunnel "aira" -> nginx catch-all server block -> this static page ->
browser shows their hostname and an absurd greeting -> optional shuffle.

## 6. Design decisions (reason in one line each, antislop R-31)

- Design Read: default landing for lost visitors, playful absurd
  pamphlet style, dials ENERGY 3 / RHYTHM 2 / MOTION 2.
- Paper-cream background #f6f1e7 with ink #211a13: printed-notice feel,
  warm contrast instead of the default dark-tech look.
- One accent burnt orange #9a3412, used only for the button and the
  hostname underline: the single deliberate accent at the key moment.
- Serif display (Georgia stack) for the greeting, system sans for the
  explanation: pamphlet voice versus plain instruction, no webfonts.
- Oversized greeting as the only focal point; everything else defers.
- One short rise animation on greeting change, killed under
  prefers-reduced-motion: motion guides attention to the swap only.
- No icons, no images, no badges, no cards: there is nothing real to
  illustrate, so the page carries typography and copy only.
- Copy rules: Indonesian, no em dashes, no exclamation stacking, no
  buzzwords, no invented statistics or testimonials.

## 7. Accessibility and performance targets

- WCAG AA contrast (body text >= 4.5:1; accent button white on
  #9a3412 >= 4.5:1), landmarks (main/footer), one h1, lang="id",
  unique title, visible focus, keyboard-operable button, 44px target.
- No render-blocking third-party scripts, no external requests,
  static prerendered HTML only.

## 8. Build constraints for this draft phase

- Workshop network egress is opened TEMPORARILY (nat=true plus a
  temporary allow rule replacing the reject) only for scaffolding and
  npm installs, then restored exactly (nat=false, egress reject
  0.0.0.0/0, DNS allows unchanged) and verified.
- No nginx config, tunnel route, or DNS record is changed in this
  phase. Deployment happens only after explicit operator ACC.
- Deploy sketch (later, after ACC): build output to the nginx
  container, catch-all server blocks for rooty.id, *.rooty.id,
  plenger.id, *.plenger.id (exact-name blocks for real services keep
  precedence), Tunnel "aira" ingress for the apexes and wildcards.

## 9. Gates for this draft

- npm run check (when declared by the scaffold) and npm run build
  under adapter-static succeed in the workshop container.
- Built output served locally in workshop and fetched (title, lang,
  greeting text present).
- antislop DURING delivery gate reported with the ACC request;
  anything not executed (for example browser click-through if no
  browser exists in the layer) is reported as unverified, not hidden.
