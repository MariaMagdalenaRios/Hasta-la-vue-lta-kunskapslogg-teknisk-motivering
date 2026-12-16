# Week 40 – TypeScript Migration and Shared API Contract

**Course goals:** Fullstack 5 · Cloud 3

### What I have understood

**Fullstack 5:**

I learned why it is important to have one shared API contract instead of having the API and client rely on assumptions about the data structure. By creating `shared/` as an npm workspace (`@utpost/shared`), we established a common place for types such as `Guide`, `Tour`, `TourLog`, `User` and `ApiError`.

I also learned more about migrating an existing Vue application to TypeScript. The client API became generic, and the existing views and components were migrated to TypeScript using types from the shared package. This makes it easier to catch mistakes earlier and ensures that the client uses the same data contract as the API.

On the API side, we started the TypeScript migration by configuring `tsconfig.json` with strict settings, including `erasableSyntaxOnly` and `verbatimModuleSyntax`. The guides route was typed against the shared contract using `Response<Guide[]>`. I also learned that Node 22 can run TypeScript directly under the required conditions, without a separate build step.


**Cloud 3:**

I understood more about how type checking can become part of the automated quality process. Running `npm run typecheck` locally is useful, but including it in the CI workflow means that type errors can also be caught when a pull request is opened. This makes the pipeline an important part of maintaining code quality.

### Where it can be seen in my work

**Fullstack 5:**

- [Issue #22 – Create shared/ npm workspace](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/22), implemented in [PR #38](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/38).
- [Issue #23 – Client: generic api.ts and migrate views/components to TypeScript](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/23), implemented in [PR #39](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/39).
- [Issue #24 – API: start the TypeScript migration](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/issues/24), implemented in [PR #42](https://github.com/MariaMagdalenaRios/Hasta-la-vue-lta/pull/42).

I contributed by creating and organising tickets, helping divide the work and working on the TypeScript migration. In PR #39, I documented the client migration, including the generic API function and the conversion of existing views and components. In PR #42, I documented the API TypeScript configuration and the typed guides route. Both PRs were merged into `main`.

**Cloud 3:**

The type-checking setup can be seen in the root `package.json`, the client and API TypeScript configurations, and the GitHub Actions quality workflow.

### What I still need to understand

I want to understand more about how TypeScript checks are connected to GitHub branch protection and required status checks, and how these rules prevent code with type errors from being merged.


### Aiming for VG

No.
