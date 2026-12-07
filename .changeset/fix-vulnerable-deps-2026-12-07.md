---
'@ktam/lint-node': patch
'@ktam/lint-react': patch
---

Fix vulnerable dependencies: `typescript-eslint` and `@typescript-eslint/parser` 8.74.0 and `eslint-plugin-import-x` 4.19.0 now pull in a patched `minimatch` (11.0.10), clearing two moderate `minimatch` advisories (including GHSA-c859-jr93-m5j4) for projects that use these configs.
