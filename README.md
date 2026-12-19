# conex-ui

The header, footer and design tokens of the ConEx Research Group's website
([conex.fsv.cvut.cz](https://conex.fsv.cvut.cz)), shared by the site and every lab app, so they all look the same and
there is one place to change them.

For Astro 7 + Tailwind 4. Source components, no build step: the site and the apps compile them.

## What is in it

| | |
|---|---|
| `components/ConexHead.astro` | Figtree font, favicon, theme script (inside `<head>`) |
| `components/Header.astro` | ConEx wordmark, main navigation, CTU / CTU FCE links, EN \| CS switch, theme toggle, mobile menu |
| `components/AppBar.astro` | an app's own bar under the header: its name, its links (e.g. the guide), an `actions` slot |
| `components/PageIndex.astro` | a page's table of contents ("On this page"): sticky list beside the content on wide screens, chips below; highlights the section in view (the site's Publications, the cfrp guide) |
| `components/Footer.astro` | group name, affiliation, FSv and ČVUT logos, navigation, contact |
| `components/ConEx.astro`, `PostalAddress.astro`, `ContactRow.astro`, `InstitutionLogos.astro`, `Icon.astro` | parts of the above, also used by the site's pages |
| `conex.css` | colours (light and dark, status colours included), font, motion tokens, focus ring, view transitions, no-JS fallbacks |
| `components.css` (imported by `conex.css`) | the shared look of the apps: headings, buttons, links, view switches, disclosures, notices, form fields and hints, tables, results, formulas, charts, diagrams, drawings, maps, dialogs, menus, long text, print and motion (see "Components") |
| `@conex-ctu/ui/build` | `gitBuild()`: the commit and build time for the footer's build line (build time only) |
| `@conex-ctu/ui` (index) | languages and addresses (`localePath`, `alternatePath`, `langFromPath`), navigation items, links, default contact, the header/footer texts (`shellStrings`) |

Not in it: the apps' markup and behaviour (a number field's parsing, a chart). The controls' look is shared as CSS classes; the markup stays in each app.

## Addresses and languages

English is the default and has no prefix; Czech lives under `/cs/`. Apps follow the same rule:

| | English | Czech |
|---|---|---|
| site page | `/people/` | `/cs/people/` |
| app | `/apps/<slug>/` | `/cs/apps/<slug>/` |

The components take the language from the page's address (`/cs/...` is Czech) unless a `lang` prop is given, and the
language switch links to the same address with the prefix swapped. An app builds its files under `apps/<slug>/`
(including its assets, so they never mix with the site's `/_astro/`) and uploads only its two folders; the site's
upload leaves `apps/*/` and `cs/apps/*/` alone.

## Using it in an app or the site

```bash
npm install github:conex-ctu/conex-ui#v0.1.0
```

`package.json` then has `"@conex-ctu/ui": "github:conex-ctu/conex-ui#v0.1.0"`. Peer dependencies: `astro` 7 and
`tailwindcss` 4 (with `@tailwindcss/vite`).

The global stylesheet:

```css
@import "tailwindcss";
@import "@conex-ctu/ui/conex.css";
```

A page layout (an app with a light theme only, here):

```astro
---
import ConexHead from '@conex-ctu/ui/components/ConexHead.astro';
import Header from '@conex-ctu/ui/components/Header.astro';
import AppBar from '@conex-ctu/ui/components/AppBar.astro';
import Footer from '@conex-ctu/ui/components/Footer.astro';
import { langFromPath, localePath } from '@conex-ctu/ui';
import '../styles/global.css';

const lang = langFromPath(Astro.url.pathname);
const home = localePath(lang, 'apps/example/');
---
<html lang={lang}>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Example app | ConEx</title>
    <ConexHead theme="light" />
  </head>
  <body class="flex min-h-screen flex-col bg-background font-sans text-foreground antialiased">
    <Header themeToggle={false} />
    <AppBar title="Example app" href={home} links={[{ href: `${home}guide/`, label: 'About and guide' }]} />
    <main class="mx-auto w-full max-w-7xl flex-1 px-4 py-10 sm:px-6 lg:px-8"><slot /></main>
    <Footer />
  </body>
</html>
```

`demo/` has a complete example (`npm run dev`, then <http://localhost:4321/apps/example/>).

Props worth knowing:

- `Header`: `lang`, `alternates` (the other language's address when it is not the prefix swap, e.g. on a 404 page),
  `themeToggle` (default `true`).
- `ConexHead`: `theme` `'auto'` (stored choice or system; the site) or `'light'` (apps without a dark theme).
- `Footer`: `lang`, `contact` (default: the group's PI from `lib/site.ts`; the site passes its synced people entry),
  `build`: a small line at the bottom, "Build b9aeeb8 · 18 Nov 2026" / "Verze b9aeeb8 · 18. 11. 2026", linked to the
  commit (`rel="nofollow"`), the full hash and the build time on hover. Get it at build time in the layout's
  frontmatter: `import { gitBuild } from '@conex-ctu/ui/build'; … <Footer build={gitBuild('conex-ctu/<repo>')} />`
  (`GITHUB_SHA` in GitHub Actions, else `git rev-parse HEAD`; outside a checkout, no line). Node only: never import
  `@conex-ctu/ui/build` into browser code.
- `LangSwitch` marks itself `data-lang-switch`: an app that carries state across the switch (e.g. a filled form)
  listens for clicks on `[data-lang-switch] a`.

Links in the header and footer are root-relative (`/people/`), so they work from any app on conex.fsv.cvut.cz. In an
app's dev server they lead to pages that do not exist locally; that is expected.

## Components

Plain CSS classes, prefix `cx-`, in the components layer: a Tailwind utility on the same element still wins
(`cx-button w-full`). They work in Astro pages and in Svelte islands alike. `demo/pages/components.astro`
(`/components/` in the demo) shows each one in light and dark.

| Class | Use it for |
|---|---|
| `cx-h1`, `cx-h2`, `cx-h3`, `cx-h4`, `cx-heading-number`, `cx-heading-aside` | The page title once; a section heading with a grey line and a short blue mark under it (as the site), with an optional number and a result at the right; a subheading; a small heading over a chart, a map or a table. |
| `cx-button`, `cx-button cx-button-primary` | One size. Primary for the page's main action (run, continue), at most one in view; plain for the rest. `cx-button-small` only in a tool bar beside a chart or a map. |
| `cx-link`, `cx-link-quiet` | Blue in running text and for actions; in lists and navigation the text colour, blue on hover. |
| `cx-switch` | Several views of the same thing; the chosen item has `aria-pressed="true"`, `aria-selected="true"`, `aria-current` or `data-state="on"` and is underlined. Not for actions or filters that add up. |
| `cx-disclosure` (on `<details>`), `cx-disclosure-trigger` (on a button with `aria-expanded`), `cx-disclosure-quiet` | Hides what most people need not see: more inputs, the calculation steps. Quiet (grey, smaller) for the data under a chart. |
| `cx-notice`, `cx-notice-info`, `cx-notice-warning`, `cx-notice-error` | A bar on the left and small text; the colour says how serious it is. No filled boxes. A warning or an error starts with a word ("Warning:", "Pozor:"), so the colour is not the only sign. |
| `cx-input`, `cx-input-number`, `cx-field-message` | Inputs and selects: the message about a wrong value right under the input (`aria-invalid="true"` turns the border red). Read-only or disabled: grey. |
| `cx-form`, `cx-form-row`, `cx-label`, `cx-check`, `cx-changed`, `cx-indent` | One input per line: label, input, unit, a line under each row; checkboxes; a value changed from the default marked, with the way back; the indented group inside "Advanced". |
| `cx-hint`, `cx-hint-popover` | **Every hint sits behind a "?" next to the label, never as text under the field** (the maintainer, 2026-12-19). The "?" is the site's circled question-mark icon, grey, blue on hover, focus or while open; the button keeps the text "?" and an `aria-label`. The app supplies the behaviour: `popover="hint"` with `interestfor` and `popovertarget` (a click toggles it; no `popovertargetaction="show"`, which could not be closed where `hint` is not supported), or its own tooltip, which positions the box itself. The input names the popover in `aria-describedby`, so screen readers read the hint with the field. Where anchor positioning is missing, the popover shows in the middle of the window. |
| `cx-table`, `cx-table-wrap` | Tables of values: one row height; `data-num` right-aligns a number, `data-no` is the row number, `data-shade` shades a column (the state before strengthening), `cx-cell-note` a grey note under a name. A table wider than the screen goes in `cx-table-wrap`. |
| `cx-app`, `cx-app-sidebar`, `cx-app-title`, `cx-app-subtitle`, `cx-sections` | An app page: the title and a line under it, the work column and a sidebar that stays in view (below 64rem it goes under). |
| `cx-steps`, `cx-step-no`, `cx-step-done`, `cx-step-error`, `cx-step-nav`, `cx-step-panel` | The step tabs: number, a check mark once complete (or "!"), the current one (`aria-current="step"`) underlined; back and continue at the bottom. The mark is `aria-hidden="true"` with a word beside it in `sr-only` ("complete", "has errors"). A printout shows every `cx-step-panel`, also the hidden ones. |
| `cx-verdict`, `cx-status-pass`, `cx-status-fail`, `cx-status-warning`, `cx-status-none`, `cx-tag` | The verdict in words ("Section passes"), status words in their colour, small grey tags (governing, J.8.1). |
| `cx-summary` | The results beside the work: one row per check (name and tag, utilisation, status); `data-governing` shades a row. |
| `cx-values`, `cx-values-small` | Name, value, unit lists (`<dl>` with a `<div>` per row); the small one for version details. |
| `cx-error-list` | The input errors after a check: a red bar, one line each, a link to the field. |
| `cx-sym`, `cx-sym-sub`, `cx-calc`, `cx-calc-stage`, `cx-calc-line`, `cx-calc-ref` | Symbols: the letter in italics, the subscript upright, in the formula face (`--math-font`; the app loads STIX Two Text). The calculation steps: no bold, every "=" holds, the clause at the right. |
| `cx-chart-area`, `cx-chart-neutral-axis`, `cx-chart-row` | Section diagrams: filled where a quantity spreads over the section, the neutral axis dash-dotted, narrow charts side by side. |
| `cx-drawing`, `cx-draw-concrete`, `-cover`, `-stirrups`, `-steel`, `-cfrp`, `-dim`, `-face-fire`, `-face-ambient`, `-face-adiabatic`, `cx-swatch-thick` | Technical drawings: concrete, cover, stirrup band, steel, CFRP, dimensions; faces exposed to fire (solid), ambient (dashed, so it differs also without colour), adiabatic. |
| `cx-colorbar` | The colour bar under a field map; `--colormap: var(--colormap-temperature)` or `var(--colormap-stress)`. |
| `cx-progress`, `cx-stale`, `cx-empty`, `cx-confirm` | While it calculates: a native `<progress>` (no value: waiting), results greyed while out of date (always with the notice that says so), the text before the first result, a short "Copied". For "Copied" the app keeps an empty `role="status"` element in the page, puts the text in it and takes it out after about 2.5 s. |
| `cx-menu`, `cx-dialog`, `cx-dialog-title`, `cx-dialog-actions` | A popover menu under its button (examples); a native `<dialog>` opened with `showModal()`, only when the user must decide before going on. A file input goes inside a `<label class="cx-button">` with `sr-only`. |
| `cx-prose`, `cx-references` | Guides and text pages: a readable width, headings with a line under them, lists, figures, numbered references. |
| `cx-print-only`, `cx-no-print` | Printouts are light, without the controls (steps, tool bars, hints); headings stay with what follows, table rows and figures do not break. `cx-print-only` keeps the element's own display in print (e.g. `flex`). |
| `cx-toolbar`, `cx-toolbar-group`, `cx-toolbar-label`, `cx-range`, `cx-readout`, `cx-button-icon` | The flat bar of settings over a chart or a map. Many time steps: the slider with − and + (`cx-button-icon`) and the value at the right; a few fixed times: `cx-switch`. |
| `cx-figure`, `cx-figure-note`, `cx-legend`, `cx-swatch`, `cx-swatch-dashed`, `cx-chart`, `cx-chart-*` | Charts: a title and what it shows, a legend for two series or more, the SVG plot (`cx-chart-plot`, `-grid`, `-axis`, `-tick`, `-title`, `-line`, `-ref`, `-marker`, `-label`, `-crosshair`, `-tooltip`), the data under it in a quiet disclosure. Every chart has the legend and the data, because some series differ by colour only. A series takes its colour from `--series` (a style property on the element). Labels go last in the SVG, clear of the lines. |

Text and controls are 14 px (`text-sm`); small text (`text-xs`: hints, notes, tags, captions) is Tailwind's 12 px on the site and in every app (the maintainer,
2026-12-19, after trying 13 px).

Motion answers what the user does (the maintainer, 2026-12-19: the apps should feel light and responsive): buttons give
under the press, the underline of a view switch or step tab grows under the chosen one, disclosures slide open, hints,
menus and dialogs come from their trigger, the message under a wrong value drops in, a new step (`cx-step-panel`)
slides up, a running button shows a small ring (`aria-busy="true"`). After a check the app mounts the results anew in
`cx-reveal` (rows come in one after another) and marks what changed with `cx-flash`; `cx-confirm` fades out (the app
takes the text out, see above). A running button also changes its text ("Checking"), because the ring stands still when
less motion is asked for. Short (60-250 ms), never on numbers, off under `prefers-reduced-motion`. What is on the page
when it opens enters once with it; the only motion of its own is a waiting progress bar, which moves slowly when less
motion is asked for.

Status colours as Tailwind colours: `text-success` (passed), `text-warning-foreground` (warning as text),
`text-destructive` (error, failed); `border-input` for field borders (at least 3:1 against the background);
`rounded-control` for the controls' corner radius.

Chart colours: `--chart-1` to `--chart-3` for different things (blue, orange, green; validated for colour-blind
readers in light and dark), `--chart-heat-1` to `--chart-heat-5` for one quantity at several times (early faint,
late strong), and `--chart-surface`, `--chart-grid`, `--chart-axis` for the plot.

Drawings and maps: `--draw-concrete`, `--draw-line`, `--draw-hidden`, `--draw-band`, `--draw-steel`, `--draw-cfrp`;
`--face-fire`, `--face-ambient`, `--face-adiabatic`; `--colormap-temperature` and `--colormap-stress` (gradients, the
same in light and dark). Formulas: `--math-font` (Tailwind `font-math`).

## Changing the header or footer

Work on a branch here, and try the change in the site or an app with a local copy instead of a release:

```bash
# in the site or the app
npm install ../conex-ui          # links your local checkout; edits show up on reload
# ... when done, before committing there:
npm install github:conex-ctu/conex-ui#v0.2.0
```

Never commit a `file:` dependency in the site or an app.

## Releasing a version

1. PR here; CI (type check and demo build) must be green; screenshots of the demo before merging.
2. After the merge, tag `main`: `git tag v0.2.0 && git push origin v0.2.0` (semantic versions: a changed prop or
   removed export is a new major version; while at 0.x, a new minor).
3. In the site and each app, a PR that updates the dependency (`npm install github:conex-ctu/conex-ui#v0.2.0`) and
   shows the pages before and after. A change reaches a page only when that site or app is rebuilt and deployed.

## Rules

- Semantic tokens only (`bg-background`, `text-primary`, ...), never raw colours; colours change in `conex.css` only.
- The ČVUT and FSv logos are registered trademarks, taken from the ČVUT graphic manual
  (cvut.cz/logo-a-graficky-manual): never redraw, recolour or re-crop them. Each file's viewBox is cropped to its
  artwork, so the emblems match in size; a new logo file needs the same crop.
- Icons are Lucide (ISC licence), copied unchanged.
- No new dependencies without asking the maintainer.

No licence is granted for the code yet (all rights reserved); the logos are not ours to license in any case.
