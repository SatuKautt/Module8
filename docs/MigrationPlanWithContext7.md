# Dependency migration plan (with Context7)

Written 2026-12-29, using current library docs from Context7, version and peer-dependency data from npm, and a partial trial in a throwaway copy of the project. `docs/MigrationPlan.md` was not read.

**How sure each point is**

- **[Tested]**: seen in this project or in the trial copy
- **[Docs]**: stated in documentation fetched through Context7
- **[npm]**: from the package's published metadata
- **[Not verified]**: reasoning or general knowledge that still needs checking

## Summary

- Upgrade everything to the latest version except TypeScript, which should stop at **6.0.3**. `typescript-eslint` 8.79.0 supports only `>=4.8.4 <6.1.0`. [Docs, npm]
- Move CI from Node 20 to Node 22 first. [npm]
- Fix the legacy React code before upgrading React.
- **A passing build does not prove the migration works.** With React 19 and no code changes, `vite build` and all 17 unit tests passed, although `main.tsx` still called the removed `ReactDOM.render`. Typecheck did catch it. [Tested]
- Remove Tailwind, PostCSS and Autoprefixer instead of upgrading them. Nothing in the project refers to them outside `package.json` and the lockfile. [Tested]

## Current state

| Check | Result today [Tested] |
|---|---|
| `npm run build` | Passes |
| `npm run typecheck` | Fails: TypeScript 4.9.5 does not know `moduleResolution: bundler` or `allowImportingTsExtensions` |
| `npm run lint` | Fails: `eslint.config.js` imports `typescript-eslint`, which is not installed |
| `npm run test:unit` | 17 of 17 fail: `renderHook` does not exist in Testing Library 12.1.5 |
| `npm run test:e2e` | 18 of 18 pass with the dev server already warm |

The e2e suite is slow: 11 to 29 seconds per test, against a 30-second limit. In an earlier run from a cold start, all six cart tests failed at about 30 seconds. The cause is **[Not verified]**. Slow loading of the external pet images is one possibility, and other work was running on the computer during both runs.

`src/hooks/useLocalStorage.ts` had an uncommitted fix when this was written. The results above include it.

## Target versions

| Package | Now | Target | Notes |
|---|---|---|---|
| react, react-dom | 17.0.2 | 19.3.1 | Upgrade together |
| @types/react | 17.0.71 | 19.3.4 | |
| @types/react-dom | 17.0.20 | 19.3.0 | |
| bootstrap | 4.6.2 | 5.3.9 | |
| react-bootstrap | 1.6.8 | 2.10.10 | v2 is the Bootstrap 5 line [Docs] |
| @supabase/supabase-js | 1.35.4 | 2.121.0 | Needs Node 22 or later |
| lucide-react | 0.344.0 | 1.96.0 | |
| typescript | 4.9.5 | **6.0.3** | Not 7.1.2, see above |
| eslint | 8.54.0 | 10.17.0 | |
| @eslint/js | 8.50.0 | 10.0.1 | |
| typescript-eslint | missing | 8.79.0 | Replaces the two `@typescript-eslint/*` packages |
| eslint-plugin-react-hooks | 4.6.0 | 7.1.1 | |
| eslint-plugin-react-refresh | 0.4.5 | 0.5.8 | |
| globals | 13.24.0 | 17.15.1 | |
| @testing-library/react | 12.1.5 | 16.3.3 | |
| @testing-library/dom | missing | 10.4.2 | Now a required peer dependency [Docs] |
| @testing-library/jest-dom | 5.16.5 | 8.0.0 | Needs Vitest 5 and Node 22 [Docs, npm] |
| @testing-library/user-event | 14.5.1 | 14.6.15 | |
| jsdom | 22.1.0 | 29.1.1 | |
| vite | 8.3.1 | 8.4.6 | |
| @vitejs/plugin-react | 6.1.1 | 6.4.0 | |
| vitest, @vitest/coverage-v8 | 5.0.2 | 5.1.2 | Versions must match [npm] |
| @playwright/test | 1.64.1 | 1.66.1 | |
| tailwindcss, postcss, autoprefixer | 3.3.6, 8.5.28, 10.4.16 | remove | Not used |

This full set installed together without peer-dependency errors. [Tested] The intermediate combinations in the phases below were **[Not verified]**.

## Phase 0: Prepare

1. Commit the `useLocalStorage.ts` fix and work on a new branch.
2. Change `node-version` in `.github/workflows/1-step.yml` from 20 to 22. Supabase dropped Node 20 in 2.110.0 [Docs], and Vitest 5.1.2 and jest-dom 8 require Node 22 [npm].
3. Use Node 22.18 or later locally. Two indirect dependencies, `hookified` and `hashery`, gave a warning on 22.17.0, but the install succeeded. [Tested]
4. Take screenshots of the home page, cart and checkout to compare after the Bootstrap upgrade.

If CI must stay on Node 20, 2.109.0 is the last Supabase version that supports it [Docs]. The testing tools would then need older versions too.

## Phase 1: Fix legacy React code, still on React 17

String refs stop working in React 19, because `this.refs` was removed. [Docs]

| File | Change |
|---|---|
| `src/components/PetCard.tsx` | Remove the unused string refs `cardRef` and `buttonRef`. Remove `componentWillMount` and `componentWillReceiveProps`, and calculate `inCart` in `render()` |
| `src/components/PetCategoryFilter.tsx` | Remove the string ref. Move the `componentWillReceiveProps` logic to `componentDidUpdate(prevProps)` |
| `src/components/AuthForm.tsx` | Replace the string refs with `React.createRef<HTMLInputElement>()` and read `.current`. Remove `componentWillReceiveProps`, which only logs |
| `src/components/CartSidebar.tsx`, `src/components/Header.tsx` | Remove the unused `React` import |

The old lifecycle names are deprecated, not yet removed: the docs say only the `UNSAFE_` names will work "in a future major version". [Docs] Replacing them now is cleaner than running the rename codemod.

Two existing bugs get fixed along the way. Both come from reading the code and are **[Not verified]** in the browser:

- `PetCard` works out `inCart` only on mount or when the pet changes, so "Add More" does not appear straight after adding a pet. This is a visible behaviour change.
- `AuthForm` sets string refs but reads `this.emailInput`, which is never assigned, so submitting should fail. The form is not rendered anywhere in the app today.

**Check:** build and e2e pass.

## Phase 2: Tooling

1. Remove Tailwind, PostCSS, Autoprefixer and the two `@typescript-eslint/*` packages.
2. Upgrade TypeScript, ESLint and its plugins, Vite, Vitest and Playwright to the target versions, and add `typescript-eslint`.
3. In `eslint.config.js`, replace the deprecated `tseslint.config(...)` with `defineConfig` from `eslint/config`. [Docs] The old form still ran in the trial, so this is not urgent. [Tested]
4. Fix the lint errors. With the target versions there were 16 errors and 1 warning: 14 `no-explicit-any` and 2 unused variables in `e2e/cart.test.ts`. [Tested]

Notes:

- The project already uses flat config, so ESLint 10 dropping `.eslintrc` does not affect it. [Docs]
- `eslint-plugin-react-hooks` 7 turns on the React Compiler rules by default. [Docs] They reported nothing here before the code changes. [Tested]
- TypeScript 6 changes the default for `types` to `[]`. [Docs] The existing `tsconfig.app.json` options worked unchanged, but `process` is no longer recognised, which Phase 5 fixes. [Tested]

**Check:** lint, build and e2e pass. Unit tests still fail until Phase 4, and some type errors remain until Phase 5.

## Phase 3: Bootstrap 5 and React-Bootstrap 2

Do this before React 19. React-Bootstrap 2.10.10 accepts React 16.14 and later, so it works with both versions. [npm] Whether 1.6.8 works on React 19 is **[Not verified]**.

1. Upgrade both packages together.
2. Expect few code changes. The code already uses Bootstrap 5 names such as `me-auto`, `ms-2` and `fw-bold`, and `Badge` already uses `bg`, which v2 renamed from `variant`. [Tested, Docs]
3. Compare against the Phase 0 screenshots. Many of these classes do nothing under Bootstrap 4, so spacing, font weights and badges should visibly change, probably for the better. **[Not verified]**
4. Look closely at the cart modal on a narrow screen, the cart badge position, `fw-medium`, `fw-semibold` and `object-fit-cover`. **[Not verified]**

Stay on Bootstrap 5.3. Context7's default Bootstrap results include unreleased v6 guidance, such as removing `.display-5`, which `HomePage.tsx` uses. Ask for version 5.3 when looking things up.

**Check:** build and e2e pass, and the pages look right.

## Phase 4: React 19 and Testing Library

1. Upgrade `react`, `react-dom`, both `@types` packages, the Testing Library packages and jsdom. Add `@testing-library/dom`.
2. Update `src/main.tsx`, since `ReactDOM.render` was removed [Docs]:

   ```tsx
   import { createRoot } from 'react-dom/client';

   createRoot(document.getElementById('root')!).render(
     <StrictMode>
       <App />
     </StrictMode>
   );
   ```

3. In `test/setup.ts`, import `@testing-library/jest-dom/vitest`. [Docs]
4. Optional: `useLocalStorage` writes to localStorage inside a state updater. Strict Mode runs updaters twice in development, and they should be pure. [Docs] The repeated write is harmless here, but an effect would be cleaner.

**Check:** unit tests pass, as all 17 did with the target versions [Tested]. Then run e2e and open the app, because the unit tests never load `main.tsx`.

## Phase 5: Supabase 2 and Lucide 1

**Supabase**, in `AuthForm.tsx` [Docs]:

| Now | Change to |
|---|---|
| `auth.signup(...)` | `auth.signUp(...)` |
| `auth.login(...)` | `auth.signInWithPassword(...)` |
| `auth.logout()` | `auth.signOut()` |
| `const { user, error }` | `const { data, error }`, then `data.user` |

- Typecheck confirmed that the three current method names do not exist in v2. [Tested] They probably do not exist in 1.35.4 either. **[Not verified]**
- `signOut()` can now return an error and leave the user signed in, for example when offline. For a normal "Sign out" button the docs suggest `signOut({ scope: 'local' })`. [Docs]
- In `supabaseClient.ts`, replace `process.env.REACT_APP_*` with `import.meta.env.VITE_SUPABASE_URL` and `import.meta.env.VITE_SUPABASE_KEY`. Vite exposes only `VITE_` variables to browser code. [Docs] Rename them wherever they are set.
- `VITE_` values are visible to anyone using the site, so use only the public Supabase key, never a service key.

**Lucide:** no code changes expected. Version 1 removed brand icons, and the app uses none. [Docs] Typecheck found every icon the app imports. [Tested] Icons are now `aria-hidden` by default, which suits this app because its icon-only buttons already have labels.

**Check:** typecheck has no errors. Test sign-up, sign-in and sign-out against a real Supabase project, because no automated test covers them.

## Phase 6: Final check

1. Delete `node_modules`, run `npm ci`, then typecheck, lint, unit tests, build and e2e.
2. Run e2e against the production build as CI does. In PowerShell: `$env:CI = '1'; npm run build; npm run test:e2e`.
3. Go through browse, filter, add to cart, reload and checkout by hand, with the browser console open.
4. Revisit TypeScript 7 when `typescript-eslint` supports it.

Make one commit per phase, including the lockfile, so any phase can be reverted on its own.

## Main risks

| Risk | What to do |
|---|---|
| Build passes but the app is blank | Always run typecheck and e2e, not only the build |
| Layout changes with Bootstrap 5 | Compare screenshots, since the tests do not check appearance |
| Slow e2e tests fail at random | Find out why pages load slowly before relying on them in CI |
| Login code has no tests and is not used in the app | Test it by hand, or decide whether to keep it |

## What was not verified

- The code changes in Phases 1, 4 and 5. A trial that applied them was stopped before it gave any results.
- The app running in a browser on the target versions, including e2e tests and appearance.
- Each phase on its own. Only the full set of target versions was installed, with the source code unchanged.
- Anything against a real Supabase project.
- The CI workflow on Node 22.

## Context7 sources

`/reactjs/react.dev`, `/react/react`, `/supabase/supabase-js`, `/react-bootstrap/react-bootstrap`, `/twbs/bootstrap` (version 5.3.8), `/eslint/eslint`, `/typescript-eslint/typescript-eslint`, `/microsoft/typescript-website`, `/testing-library/testing-library-docs`, `/testing-library/jest-dom`, `/lucide-icons/lucide`, `/vitejs/vite`, `/tailwindlabs/tailwindcss.com`
