# qlang-learn

Learn to program with [qlang](https://github.com/quenti77/qlang), in the browser: lessons whose
code blocks can be edited and run on the spot (qlang is compiled to WebAssembly and runs in a Web
Worker, no server), then exercises. French and English.

## Work on the site

```sh
npm install
QLANG_REPO=../qlang npm run dev     # use a local build of qlang (see below)
```

The site is published on GitHub Pages (https://quenti77.github.io/qlang-learn/) by `.github/workflows/pages.yml`
when `main` changes. To use a newer qlang, change `QLANG_VERSION` (a release that publishes `qlang.wasm`).

## Versions

The site is published once per version of qlang, side by side: `/1.0/fr/…`, …, `/1.9/…`. `/latest/…` and the
addresses from before the versions (`/fr/…`) redirect to the latest. `versions.json` lists them (name,
qlang and std releases, `stable` / `archived` / `next`) and is read by the selector in the header and by the
banner of an old version. `npm run build:versions` builds each one with its own pair of releases (sync,
`check-content`, `verify-lessons`, Astro, search index) into `site/`; `SITE_BASE=/qlang-learn/` for GitHub
Pages, `VERSIONS_FILE=…` for another list, `npm run build:versions -- 1.0` for some versions only, and
`npm run serve:versions` to look at `site/` (http://127.0.0.1:4322/). `npm run build` still builds the
single version of `QLANG_VERSION`, with no selector.

The lessons and exercises are written for the latest version. A version with a `"source"` (a git ref such as
`site-1.0`) takes its hand-written folders (`content/`) from that ref, so its English translation
matches its French source; the code of the site is always the current one. `latest` in `versions.json` must
agree with `QLANG_VERSION` / `STD_VERSION`.

The versions are changed by hand (`versions.json`, `QLANG_VERSION`, `STD_VERSION`): qlang does not tell this repository
about its releases any more. The documentation (language, library, packages, reference) is not here: it lives on the
documentation site (https://doc.easyweb-quality.fr).

`npm run sync` puts `qlang.wasm` and `qlang.mjs` in place: from a local checkout of qlang
(`QLANG_REPO=../qlang`, after `cargo build --profile wasm --target wasm32-unknown-unknown -p qlang-wasm`
there), or, without it, from the release named in `QLANG_VERSION`.

## Structure and search

- Lessons are grouped in parts by their number: see `parts` in `src/content.js` (titles: `part.*` in `src/i18n`).
- `seriesPart` in `src/content.js` says which part of the course each series of exercises goes with.
- Search is [Pagefind](https://pagefind.app): `npm run build` indexes `dist/` after Astro (`build:site` when
  `sync` already ran). The index is built with the site, so search does not work under `npm run dev`.
  Pages opt in with `data-pagefind-body`; `section` is the filter (lessons, exercises).
  `scripts/prepare-search.mjs` runs before Pagefind to keep the exercises' code out of the results.
- Progress (exercises done, lessons read, last lesson opened) stays in the browser: `src/scripts/progress.js`.

## Tests

```sh
npx playwright install chromium firefox     # once
QLANG_REPO=../qlang npm run test:e2e
```

The end-to-end tests (Playwright) build the site and drive it in real browsers (Chromium,
Firefox, a phone-sized Chromium) with the real `qlang.wasm`: running and editing code, errors,
`read()`, the step limit, the timeout that kills a runaway program, recursion, language switch.
`npm run check-content` checks that every lesson exists in every language with the same code blocks.

## Content

```
content/<lang>/cours/NN-name.md     a lesson (front matter: title)
content/<lang>/exercices/NN-name.md a series of exercises
src/i18n/<lang>.json                texts of the interface
```

A ```` ```qlang ```` block becomes an editor with a Run button (and an input field if it calls
`read()`). A lesson has the same file name in every language.

## Decisions

- Static site (Astro), no server, no account: the progress will live in the browser.
- qlang's call depth is limited to 250 in the browser: WebAssembly recursion uses the browser's
  small call stack (Chromium overflows near 500 nested qlang calls). See `src/scripts/engine.js`.
- A program running more than 8 s is killed by terminating its worker.
- Compiler messages (errors, hover texts) are in English in both languages for now.

## Not done (version selector, qlang-learn#64)

The selector, the archived versions (`/1.0/` to `/1.9/`, `/latest/`, `/next/`) and the deploy are done. Not done, and
not needed to read a version:

- a table of the pages and anchors renamed between versions (an old link to a renamed page is a 404 in the new version);
- the differences between two versions generated from the `CHANGELOG` ("what changed in 1.9");

## To do

Convert the 28 lessons of `qlang-algo` (exercises with statement, starter code, hidden tests, hints
and solution; progress in the browser and the deployment are done).
