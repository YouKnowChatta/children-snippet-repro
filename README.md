# children-snippet-repro

Reproduction for a false positive in `svelte/no-useless-children-snippet` (eslint-plugin-svelte 3.24.1).

```sh
npm install
npm run lint
```

`App.svelte` declares a `children` snippet inside a `<div>` and inside a `<svelte:boundary>`. Neither one is passed to a component, but both are reported.

`Twice.svelte` renders a local snippet twice inside a `<ul>`. It is reported when the snippet is named `children` and not when the same snippet is named `item`.

```
App.svelte
  2:2  error  Found an unnecessary children snippet  svelte/no-useless-children-snippet
  9:2  error  Found an unnecessary children snippet  svelte/no-useless-children-snippet

Twice.svelte
  2:2  error  Found an unnecessary children snippet  svelte/no-useless-children-snippet
```
