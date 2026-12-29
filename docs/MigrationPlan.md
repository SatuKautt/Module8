# Dependency Migration Plan

Written from the project files and general knowledge of the libraries, without consulting live documentation. Verify target versions before starting.

## 1. Current state

| Check | Result |
|---|---|
| `build` | Passes |
| `test:e2e` | 1 of 18 fails (cart not persisted) until `useLocalStorage` is fixed |
| `test:unit` | 17 of 17 fail: `renderHook` does not exist in Testing Library 12 |
| `lint` | Fails: package `typescript-eslint` is not installed |
| `typecheck` | Fails: TypeScript 4.9 does not support the settings in `tsconfig` |

## 2. Outdated or mismatched dependencies

| Package | Current | Target | Breaking changes that affect this code |
|---|---|---|---|
| react, react-dom, types | 17 | 18.3, then 19 | `createRoot`; string refs removed in 19; legacy lifecycles renamed or removed |
| react-bootstrap | 1.6 | 2.x | `Badge` uses `bg` (the code already does), prop and class changes |
| bootstrap | 4.6 | 5.3 | The code already uses v5 class names, so some styling is ignored today |
| @supabase/supabase-js | 1 | 2 | `signUp`, `signInWithPassword`, `signOut`; results are returned as `{ data, error }` |
| typescript | 4.9 | 5.x | Required for `moduleResolution: bundler` |
| eslint and plugins | 8 | 9 | Flat config; add `typescript-eslint` and `@eslint/js` of a matching version |
| @testing-library/react | 12 | 16 | Needs `@testing-library/dom`; requires React 18 or later |
| @testing-library/jest-dom | 5 | 6 | Import path for Vitest |
| tailwindcss, postcss, autoprefixer | 3 / 8 / 10 | Remove if unused | No Tailwind configuration was found |

`vite` and `vitest` are already recent.

## 3. Code problems to fix during the migration

- `PetCard`, `PetCategoryFilter` and `AuthForm` use string refs.
- `PetCard`, `PetCategoryFilter` and `AuthForm` use `componentWillMount` or `componentWillReceiveProps`.
- `AuthForm` calls `auth.signup`, `auth.login` and `auth.logout`, which do not match the installed Supabase client.
- `supabaseClient.ts` reads `process.env.REACT_APP_*`; Vite uses `import.meta.env.VITE_*`.
- `AuthForm` and `PetCategoryFilter` appear unused. Consider deleting them.

## 4. Order

1. Fix tooling: TypeScript 5, ESLint, `typescript-eslint`.
2. On React 17: remove string refs and legacy lifecycles, delete unused code.
3. React 18.3 with Testing Library 16, switch to `createRoot`.
4. Bootstrap 5 and react-bootstrap 2, then check the layout visually.
5. React 19.
6. Supabase 2, or remove it if authentication is not used.
7. Remove unused packages.

After each step run `build`, `test:unit` and `test:e2e`, and commit.

## 5. Risks

- Bootstrap changes are mostly visual, so the e2e tests may not catch them.
- React 19 depends on react-bootstrap support; check this before step 5.
