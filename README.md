# `@angular/build:unit-test` incorrectly resolves `styleIncludePaths` from `ng-package.json`

## Setup

- `ui-kit` library with shared SCSS partials in `projects/ui-kit/styles/`
- `lib1` library with a component that uses `@use 'typography'` and `@use 'colors'` from ui-kit
- `lib1/ng-package.json` configures `styleIncludePaths: ["../ui-kit/styles"]` to resolve those imports

## Reproduce

```bash
pnpm install

# Build succeeds — ng-packagr reads styleIncludePaths correctly
ng build lib1

# Test fails — unit-test builder resolves styleIncludePaths relative to the wrong base
ng test lib1
# Error: Can't find stylesheet to import.
#   @use 'typography';
```

## Root cause

ng-packagr resolves `styleIncludePaths` relative to the `ng-package.json` directory ([source](https://github.com/angular/angular-cli/blob/main/packages/ng-packagr/src/lib/ng-package/entry-point/entry-point.ts)):

```js
// ng-packagr/src/lib/ng-package/entry-point/entry-point.js
get styleIncludePaths() {
    const includePaths = this.$get('lib.styleIncludePaths') || [];
    return includePaths.map(includePath =>
        path.isAbsolute(includePath) ? includePath : path.resolve(this.basePath, includePath)
    );
}
```

The `unit-test` builder's `transformNgPackagrOptions` reads the same paths but passes them through **without resolving** ([source](https://github.com/angular/angular-cli/blob/main/packages/angular/build/src/builders/unit-test/builder.ts)):

```js
// @angular/build/src/builders/unit-test/builder.js
const styleIncludePaths = lib['styleIncludePaths'] || [];
return {
  stylePreprocessorOptions: styleIncludePaths.length
    ? { includePaths: styleIncludePaths } // raw, unresolved paths
    : undefined,
};
```

Downstream, `createStylesheetBundleOptions` resolves them relative to the **workspace root**:

```js
// @angular/build/src/tools/esbuild/stylesheets/bundle-options.js
const includePaths = options.includePaths?.map((includePath) =>
  path.resolve(options.workspaceRoot, includePath),
);
```

### Example

Given `styleIncludePaths: ["../ui-kit/styles"]` in `projects/lib1/ng-package.json`, with workspace root `/workspace`:

| Builder            | Resolves relative to                               | Result                                           |
| ------------------ | -------------------------------------------------- | ------------------------------------------------ |
| ng-packagr (build) | `ng-package.json` dir (`/workspace/projects/lib1`) | `/workspace/projects/ui-kit/styles`              |
| unit-test          | workspace root (`/workspace`)                      | `/workspace/../ui-kit/styles` = `/ui-kit/styles` |

### Fix

`transformNgPackagrOptions` should resolve paths relative to the `ng-package.json` directory before returning them, matching ng-packagr's behavior:

```js
const ngPackageDir = path.dirname(ngPackagePath);
const styleIncludePaths = (lib['styleIncludePaths'] || []).map((p) =>
  path.isAbsolute(p) ? p : path.resolve(ngPackageDir, p),
);
```

See the [`fix/patch-style-include-paths`](../../tree/fix/patch-style-include-paths) branch for a pnpm patch that applies this fix with diagnostic logging.
