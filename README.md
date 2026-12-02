# 🥋 Chuck Norris Facts

**Search, browse by category or roll a random Chuck Norris fact. Vue 2 with TypeScript class components, a decorated Vuex module, Jest and Cypress, shipped as a PWA.**
Built as a technical challenge in late 2020, kept as a reference for how I structured a Vue 2 app with TypeScript, a typed store and a full test pyramid.

🔗 **Live:** https://chuck-norris-app-git-main.hebertpazian.vercel.app

[![Tests](https://github.com/hebertpaziam/chuck-norris-facts-vue/actions/workflows/tests.yml/badge.svg)](https://github.com/hebertpaziam/chuck-norris-facts-vue/actions/workflows/tests.yml)
[![Vue](https://img.shields.io/badge/Vue-2.6-4FC08D?logo=vuedotjs&logoColor=white)](https://v2.vuejs.org)
[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/)
[![License](https://img.shields.io/github/license/hebertpaziam/chuck-norris-facts-vue)](LICENSE)

---

## ✨ What it does

1. **Home** → a search box (3 to 120 characters), an "I'm feeling like Norris" button that opens a random fact, and one button per category loaded from the API.
2. **Fact list** (`/fact-list/:term`) → full-text search results with a "N Facts Found" headline and one card per fact: id linking to the source page, category badges, icon, and created/updated dates formatted in the visitor's locale and time zone. Zero results show a disappointed Chuck instead of an empty list.
3. **Fact details** (`/fact-details`, optional `?category=`) → a single random fact in a detailed card. When no category filter is applied the heading is set "on fire" with an animated background.

Everything comes from the public [chucknorris.io](https://api.chucknorris.io) API (`/jokes/categories`, `/jokes/random`, `/jokes/random?category=`, `/jokes/search?query=`). A failed fact request sends the user back to the home screen.

---

## 🧠 Design decisions

**Class components with decorators.** Every component and view is a class extending `Vue`, declared with `@Component` from `vue-property-decorator` and `@Prop` for inputs. Store bindings go through `vuex-class`: `const DataModule = namespace('DataModule')` and then `@DataModule.State` / `@DataModule.Action` with explicit signatures such as `requestFactByQuery!: (query: string) => Promise<void>`, so views call store actions as typed methods instead of untyped `this.$store.dispatch` strings.

**One namespaced Vuex module, written as a class.** `DataModule` extends `VuexModule` from `vuex-module-decorators` and holds the whole state (`categories`, `facts`), its `@Mutation`s and its `@Action`s in a single file. Actions return promises on purpose (see the commit history: "adjusting actions to return promises") so a view can chain `.catch` and decide what to do on failure. The root store is empty apart from the module.

**Fetching lives in the store, not in components.** A ten-line `get` helper wraps native `fetch` and rejects on any non-2xx response (`response.ok`); no HTTP library. Random-fact responses are normalised into the same `IList<IFact>` shape as search results (`{ total: 1, result: [fact] }`), so both views read `facts.result` and the card components receive the same `IFact` interface.

**Cheap caching and explicit clearing.** `requestCategories` resolves immediately when the categories are already in the store, so the category buttons hit the API once per session. `Home` dispatches `clearFacts` on `created`, which keeps stale results from flashing on the next view: `FactList` shows `<Loading>` while `facts.total` is `undefined` and `FactDetails` while the fact has no `id`.

**Failure handling by redirect.** Each view awaits its action and does `.catch(() => this.$router.push({ name: 'home' }))`; `FactList` also redirects when the `:term` param is missing. A view that cannot render its data sends you back to the search, which is the only state that is always valid.

**Routing.** History mode, with `fact-list` and `fact-details` loaded as lazy `import()` chunks and `Home` eager. Each route declares `meta.title` and a `$route` watcher in `main.ts` writes it to `document.title`. The category filter travels as a query string (`/fact-details?category=dev`) rather than a path param, and that same query is what toggles the "on fire" heading.

**Validation in two layers.** The search input carries `minlength`/`maxlength` attributes and a `checkErrors` method runs on every input and on submit, so the error message appears while typing and the form cannot navigate with an invalid term.

**PWA.** `@vue/cli-plugin-pwa` generates the service worker and manifest from `vue.config.js` (app name, theme colour `#EE5A24`, status bar style, icon paths under `public/config/`). `registerServiceWorker.ts` registers it only in production builds and logs each lifecycle event (cached, update found, offline).

**Styling.** No UI library. Global SCSS is organised in ITCSS layers (`settings → tools → generic → base`): CSS custom properties for colour, radius and transition, keyframes, `normalize.css` plus the custom "chucknorris" font face, then element defaults. Component styles are `scoped` SCSS with BEM class names, which double as stable selectors for the Cypress specs.

---

## 🧪 Quality

- **Unit tests** with Jest (`@vue/cli-plugin-unit-jest`, TypeScript and Babel preset) and `@vue/test-utils`: `App`, all six components, all three views and the store module (11 spec files). Store actions run against a mocked `global.fetch`, including the rejection path and the "categories already loaded" short-circuit. Views are shallow-mounted with a real Vuex store and `$route`/`$router` mocks. Fixtures are generated with `faker`.
- **End-to-end tests** with Cypress 6 (`home`, `fact-list`, `fact-details`). The API is stubbed with `cy.intercept` (`experimentalNetworkStubbing`), so the suite never touches chucknorris.io. Covered: search validation on short and long terms, navigation by Enter and by button, feeling-lucky and category redirects, list rendering for one, many and zero results, details with and without a category filter.
- **CI** (`.github/workflows/tests.yml`) on every push to `main`: Node 14, unit tests single-threaded with coverage, headless Cypress, Coveralls upload.
- **Local gates:** a `pre-commit` hook running `lint-staged` with `vue-cli-service lint` (ESLint with `@vue/typescript` and Prettier), EditorConfig, Commitizen (`npm run commit`) with `cz-conventional-changelog`.
- **Honest notes:** coverage is collected from `.vue` files and store modules only; the fourth `fact-list` e2e spec ("while facts is loading") repeats the empty-state assertions rather than asserting the loading screen; dependencies date from late 2020 (Vue CLI 4, TypeScript 3.9, Cypress 6).

```bash
npm run lint          # ESLint + Prettier
npm run test:unit     # Jest in watch mode
npm run test:e2e      # opens the Cypress runner
npm run ci:test-unit  # Jest, single-threaded, with coverage
npm run ci:test-e2e   # Cypress headless
```

---

## 🚀 Getting started

Requires **Node.js 14**, the version the CI workflow uses; the project depends on `node-sass` 4, which does not build on newer Node releases. There is no `.nvmrc`, so switch manually.

```bash
git clone https://github.com/hebertpaziam/chuck-norris-facts-vue.git
cd chuck-norris-facts-vue
npm install
npm start           # http://localhost:8080
```

Production build (outputs `dist/` with the service worker and manifest):

```bash
npm run build
```

The API base URL is hard-coded in `src/store/modules/data.module.ts`; there is no environment configuration.

---

## 🗂️ Project structure

```
src/
├── components/   # Search, FeelingLucky, Categories, CardBasic, CardDetailed, Loading
├── views/        # Home, FactList, FactDetails (routed)
├── store/        # index + modules/data.module (namespaced, vuex-module-decorators)
├── router/       # history mode, lazy views, meta titles
├── interfaces/   # IFact, IList<T>
├── styles/       # ITCSS: 1-settings, 2-tools, 3-generic, 4-base, main
└── registerServiceWorker.ts
tests/
├── unit/         # Jest specs mirroring src/
└── e2e/          # Cypress specs: home, fact-list, fact-details
public/           # index.html, fonts, images, PWA icons under config/
```

---

## 📋 Origin

This project started as a technical challenge in late 2020, originally published under the name `chuck-norris-app`. The written brief was not preserved in the repository, so there is no `CHALLENGE.md`; the app, test suites and CI were built on top of the public chucknorris.io API.

## 📄 License

[MIT](LICENSE)
