# minimatch compatibility patch

The root resolution pins all minimatch consumers to a patched 11.x release that
addresses [glob expansion amplification](https://github.com/advisories/GHSA-g3hv-75wg-m249),
[quadratic wildcard compilation](https://github.com/advisories/GHSA-cf2h-pxjq-68xw),
and [repeated key computation in `mergeRows`](https://github.com/advisories/GHSA-p9q2-3w37-w9wr).

ESLint 9's configuration packages still use a default ESM import, and several
eslint-plugin-react 7 rules call the CommonJS export as a function. The patch
routes `import` and `require` through separate wrappers around the upstream
bundles. It removes the root `module-sync` condition so Node does not route
`require` to the ESM bundle. Both wrappers preserve the named exports and
leave matching and preprocessing unchanged.

Keep the patch until these consumers support the modern exports. When updating
minimatch, regenerate it with `yarn patch` and `yarn patch-commit`, point the
root resolution at the new patch, and run `yarn test:security`, `yarn lint`, and
`yarn build`.
