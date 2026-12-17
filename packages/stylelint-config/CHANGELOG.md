# Change Log

## 8.2.0

### Minor Changes

- [#461](https://github.com/1stG/configs/pull/461) [`a163514`](https://github.com/1stG/configs/commit/a16351401f596e40e65f2c2b7081efbcbbcd2bc8) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump parser and plugin dependencies
  
  - `eslint-plugin-unicorn` to `^81.0.0`
  - `cssnano` to `^10.0.0`, using its new preset API
  - `prettier-plugin-properties` to `^0.4.0`
  - `postcss-less` to `^9.0.0`

## 8.1.0

### Minor Changes

- [#432](https://github.com/1stG/configs/pull/432) [`60efe32`](https://github.com/1stG/configs/commit/60efe32dfd4e032163462ce2ffa23e7f8b4bc09d) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump postcess-less

- [#435](https://github.com/1stG/configs/pull/435) [`7e9f602`](https://github.com/1stG/configs/commit/7e9f60229380659d865a235d51941fd4201360d3) Thanks [@JounQin](https://github.com/JounQin)! - Move language-specific syntax packages to optional peers: install `postcss-*`
  / `stylelint-scss` only for the file types you lint. Remove the unused
  `postcss-syntax` dependency.

## 8.0.0

### Major Changes

- [#415](https://github.com/1stG/configs/pull/415) [`a0276d4`](https://github.com/1stG/configs/commit/a0276d4bc5f6cbac18c01ee90945631375e0f851) Thanks [@JounQin](https://github.com/JounQin)! - feat!: defineConfig-based configs, Oxlint/Oxfmt and a thin ESLint

  Every remaining config package now exports a `defineConfig(options)` factory
  alongside the zero-config default. Options are explicit: the configs no longer
  rely on ambient `CI`, `NODE_ENV`, `cwd` or git state; defaults may detect the
  project structure or installed optional peers when `defineConfig()` is called.
  Options extend the native config types (`OxfmtConfig`, `OxlintConfig`,
  `prettier.Config`, `stylelint.Config`, `postcss.ProcessOptions`, ...), so
  tool-specific fields pass through without being re-declared.

  - `@1stg/eslint-config` now only covers the file types Oxlint cannot parse
    (Markdown/JSON/YAML/TOML) and uses `eslint-plugin-oxlint` to avoid duplicate
    reports; Markdown/JSON(C) and `eslint-plugin-oxlint` are installed by default,
    YAML/TOML are optional peers, and `eslint-plugin-markup` can lint HTML on
    Node >= 24 when installed.
    `@1stg/babel-preset` is removed and JS/TS/Vue parsing moves to
    [`@1stg/oxlint-config`](../packages/oxlint-config).
  - New [`@1stg/oxlint-config`](../packages/oxlint-config) (Oxlint) and
    [`@1stg/oxfmt-config`](../packages/oxfmt-config) (Oxfmt). Framework plugins are
    enabled when the framework is installed; formatting is no longer an ESLint
    rule by default.
  - `@1stg/prettier-config` is kept for the languages Oxfmt cannot format (Pug,
    Ruby, shell, INI, properties, Stylus, Sass). Its plugins are optional peer
    dependencies (discovered from this package's `dependencies` + optional
    `peerDependencies`), with `prettier-plugin-pkg` installed by default; the
    `/next` (`babel-ts`) variant is gone with Babel.
  - `@1stg/nano-staged` takes `formatter` (`'oxfmt' | 'prettier' | 'both'`),
    `linter` (`'oxlint' | 'eslint'`) and `typecheck` options instead of
    per-framework entry points (`/tsc`, `/ngc`, `/vue-tsc`). Linter, stylelint,
    type-coverage and imagemin are auto-detected from installed packages.
  - `@1stg/stylelint-config` takes `scss`, `scssLoose`, `modules` and `prettier`
    options; `stylelint-prettier` is an optional peer enabled when installed, and
    `vue` is enabled when `vue` is installed.
  - `@1stg/markuplint-config` takes `vue` instead of the `/angular` and `/vue`
    subpaths. Angular support is dropped, including the `@1stg/tsconfig/angular`
    and `ng-lib` presets.
  - `@1stg/commitlint-config` takes `monorepo` (defaulting to `isMonorepo()`);
    `@1stg/simple-git-hooks` takes `runner` and only emits hooks for installed
    `nano-staged`/`@commitlint/cli`.
  - `@1stg/postcss-config` is ESM only (use `postcss.config.js`), minifies based
    on its `env` option rather than a module-level `NODE_ENV` snapshot, and extends
    `postcss.ProcessOptions`; accepts `minify`, `map`, `cssnano`, `presetOptions`
    and extra `plugins`.
  - All packages are authored in TypeScript and built with `tsc -b` into `lib/`;
    declarations are generated, the hand-written `.d.ts` files are gone, and
    `yarn build` runs on install and release.
  - All packages publish explicit `exports.types`, a `files` allow-list, and
    consistent Node.js engines.
  - `@1stg/browserslist-config` is ESM only (browserslist >= 4.24.5) and drops
    the `alauda` and `alauda-legacy` presets.

## 7.0.0

### Major Changes

- [#399](https://github.com/1stG/configs/pull/399) [`15ea175`](https://github.com/1stG/configs/commit/15ea175c9ee05cf42db4c6c296c31f13207151c9) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump all dependencies, require Node.js `^22.18.0 || >=24.11.0`

  - Every configuration package now requires Node.js `^22.18.0 || >=24.11.0`,
    following Babel 8's own engines.
  - `@1stg/babel-preset` now requires `@babel/core@^8` and is ESM only, the
    removed `preset-env` `bugfixes`/`useBuiltIns`/`corejs` options are replaced by
    `babel-plugin-polyfill-corejs3`, and the decorators `legacy` /
    `decoratorsBeforeExport` options are replaced by Babel 8's `version`.
  - `babel-preset-proposal-typescript` v5 brings native Babel 8 support, so
    `@1stg/babel-preset` no longer needs the local `patch-package` patch nor the
    `resolutions` that forced its Babel 7 plugins onto Babel 8.
  - The `async` option was removed together with
    `babel-plugin-transform-async-to-promises` and `fast-async`, which are no
    longer maintained and do not work with Babel 8. async/await is now left to
    `@babel/preset-env`, so the configured targets keep native async/await
    instead of being rewritten to promise chains.
  - `typescript@7` (the native compiler) is installed as `@typescript/native`,
    while `typescript` aliases `@typescript/typescript6` for the JS API that the
    lint tool chain still requires.

### Minor Changes

- [#407](https://github.com/1stG/configs/pull/407) [`ad663dd`](https://github.com/1stG/configs/commit/ad663dd8c6044e61a2a501e159deef08b15fffda) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump all dependencies

  - `@1stg/markuplint-config` now requires `markuplint@^5` and ships
    `@markuplint/vue-parser`/`@markuplint/vue-spec` v5.
  - `@1stg/eslint-config`, `@1stg/postcss-config`, `@1stg/prettier-config` and
    `@1stg/stylelint-config` bump their parser/plugin majors:
    `eslint-plugin-simple-import-sort@14`, `cssnano@9` with `postcss-import@17`,
    `prettier-plugin-toml@3` with `prettier-plugin-sh@0.20`, and `postcss-html@2`
    with `postcss-markdown@2`.
  - `@1stg/nano-staged` now requires `prettier@^3.9.10`, which the workspace
    resolves through a single `resolutions`-free `prettier` entry.
  - Releases are published with [npm provenance][]: `changeset publish` shells out
    to `yarn npm publish`, which now runs with `npmPublishProvenance: true` and
    the `id-token: write` permission the release workflow already grants.

  [npm provenance]: https://docs.npmjs.com/generating-provenance-statements

## 6.2.0

### Minor Changes

- [#393](https://github.com/1stG/configs/pull/393) [`3f70b26`](https://github.com/1stG/configs/commit/3f70b26ff7ee5a4373f430e589de713977cd93d3) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump dependencies

## 6.1.0

### Minor Changes

- [#377](https://github.com/1stG/configs/pull/377) [`ed8b7e5`](https://github.com/1stG/configs/commit/ed8b7e56fedf3c99b99b64631d675f67a7265825) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump `@pkgr/core` and `@pkgr/utils`

### Patch Changes

- Updated dependencies [[`ed8b7e5`](https://github.com/1stG/configs/commit/ed8b7e56fedf3c99b99b64631d675f67a7265825)]:
  - @1stg/config@1.1.0

## 6.0.5

### Patch Changes

- [#343](https://github.com/1stG/configs/pull/343) [`ad28a13`](https://github.com/1stG/configs/commit/ad28a1398b427b4e5253ab65b1136a3b5d997f7e) Thanks [@JounQin](https://github.com/JounQin)! - fix: add missing `homepage` field

- Updated dependencies [[`ad28a13`](https://github.com/1stG/configs/commit/ad28a1398b427b4e5253ab65b1136a3b5d997f7e)]:
  - @1stg/config@1.0.5

## 6.0.4

### Patch Changes

- [#329](https://github.com/1stG/configs/pull/329) [`c08b298`](https://github.com/1stG/configs/commit/c08b2989d7e3765dd3853fe5461d9662e5b3a05e) Thanks [@JounQin](https://github.com/JounQin)! - chore: housekeeping, bump all (dev) deps

- Updated dependencies [[`c08b298`](https://github.com/1stG/configs/commit/c08b2989d7e3765dd3853fe5461d9662e5b3a05e)]:
  - @1stg/config@1.0.3

## 6.0.3

### Patch Changes

- [#312](https://github.com/1stG/configs/pull/312) [`9e288a5`](https://github.com/1stG/configs/commit/9e288a5c03738bbcfe9afd6801304e226c4838e5) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump `@pkgr/core` and `@pkgr/utils`

## 6.0.2

### Patch Changes

- [#309](https://github.com/1stG/configs/pull/309) [`5dbb419`](https://github.com/1stG/configs/commit/5dbb41960ecca8d1000b006914d37424797e4946) Thanks [@JounQin](https://github.com/JounQin)! - chore(eslint-config): enable `destructuring: all` for `prefer-const`

  chore: bump all deps

- Updated dependencies [[`5dbb419`](https://github.com/1stG/configs/commit/5dbb41960ecca8d1000b006914d37424797e4946)]:
  - @1stg/config@1.0.1

## 6.0.1

### Patch Changes

- Updated dependencies [[`db3b78b`](https://github.com/1stG/configs/commit/db3b78b29159200362727141931016fcd6a85846)]:
  - @1stg/config@1.0.0

## 6.0.0

### Major Changes

- [`17fe967`](https://github.com/1stG/configs/commit/17fe9671d7e6315c180a21ec3f6bd46bf6131663) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all upgradable (dev)Dependencies

## 5.1.0

### Minor Changes

- [#191](https://github.com/1stG/configs/pull/191) [`59681fb`](https://github.com/1stG/configs/commit/59681fbc997ea5f0a6f7e9a853f8eca4a5d650d9) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump stylelint-config-standard and stylelint-scss

## 5.0.0

### Major Changes

- [`d03df9f`](https://github.com/1stG/configs/commit/d03df9fd9c0e6441909a4aaa85e40730a0c99581) Thanks [@JounQin](https://github.com/JounQin)! - feat!: migrate to eslint-community packages, bump stylelint

### Minor Changes

- [#178](https://github.com/1stG/configs/pull/178) [`16bf6b4`](https://github.com/1stG/configs/commit/16bf6b4567843a27c52467c9fb18c08f15ac7638) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev)Dependencies

## 4.8.2

### Patch Changes

- [#172](https://github.com/1stG/configs/pull/172) [`02236f3`](https://github.com/1stG/configs/commit/02236f35c72d92ec1c4165b32ad71cba7e3b96d3) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev)Dependencies, update node engine

## 4.8.1

### Patch Changes

- [#164](https://github.com/1stG/configs/pull/164) [`990677b`](https://github.com/1stG/configs/commit/990677ba11d36dcbd1725b395f27384b1746c9f4) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev)Dependencies

- Updated dependencies [[`990677b`](https://github.com/1stG/configs/commit/990677ba11d36dcbd1725b395f27384b1746c9f4)]:
  - @1stg/config@0.2.1

## 4.8.0

### Minor Changes

- [#162](https://github.com/1stG/configs/pull/162) [`434e27e`](https://github.com/1stG/configs/commit/434e27e251534630728801bc7efd386d48d58ad1) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump `stylelint-stylus@0.17`

## 4.7.0

### Minor Changes

- [#153](https://github.com/1stG/configs/pull/153) [`ac25180`](https://github.com/1stG/configs/commit/ac25180a53911722d587cc752d70fc05d26b06d4) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump all (dev)Dependencies, fix related usage

### Patch Changes

- [#153](https://github.com/1stG/configs/pull/153) [`ac25180`](https://github.com/1stG/configs/commit/ac25180a53911722d587cc752d70fc05d26b06d4) Thanks [@JounQin](https://github.com/JounQin)! - fix: enable `ignoreAnnotations: ['default']` for `.scss` files

## 4.6.1

### Patch Changes

- [`3aad99a`](https://github.com/1stG/configs/commit/3aad99a66beb131813291f4b0c2f76c001495240) Thanks [@JounQin](https://github.com/JounQin)! - fix(stylelint): no need to disable prettier/prettier when it is unavailable

## 4.6.0

### Minor Changes

- [#128](https://github.com/1stG/configs/pull/128) [`7228ebb`](https://github.com/1stG/configs/commit/7228ebb1d2a31b5a305258dff24b0d0ca357ad4f) Thanks [@JounQin](https://github.com/JounQin)! - feat: support `CONFIG_PREFER_PRETTIER` env

### Patch Changes

- Updated dependencies [[`7228ebb`](https://github.com/1stG/configs/commit/7228ebb1d2a31b5a305258dff24b0d0ca357ad4f)]:
  - @1stg/config@0.2.0

## 4.5.0

### Minor Changes

- [#126](https://github.com/1stG/configs/pull/126) [`48d7542`](https://github.com/1stG/configs/commit/48d754293d6d68094792df71d56e8d7e8fc088a8) Thanks [@JounQin](https://github.com/JounQin)! - feat: disable `prettier/prettier` for files handled by `eslint` already

## 4.4.5

### Patch Changes

- [#123](https://github.com/1stG/configs/pull/123) [`4f70fd3`](https://github.com/1stG/configs/commit/4f70fd3aeff6b1b66ccb607fcb61f59977d773c1) Thanks [@JounQin](https://github.com/JounQin)! - docs: add README files

## 4.4.4

### Patch Changes

- [#117](https://github.com/1stG/configs/pull/117) [`5b9ae0a`](https://github.com/1stG/configs/commit/5b9ae0aa2df2fabf119bc79c1d735be1894830c7) Thanks [@JounQin](https://github.com/JounQin)! - chore: upgrade @pkgr/utils

## 4.4.3

### Patch Changes

- [#111](https://github.com/1stG/configs/pull/111) [`eb18aaa`](https://github.com/1stG/configs/commit/eb18aaa48903fcc5eb7bf04b34a5b06858936aa7) Thanks [@JounQin](https://github.com/JounQin)! - chore: add donate and funding fields

## 4.4.2

### Patch Changes

- [#107](https://github.com/1stG/configs/pull/107) [`720e694`](https://github.com/1stG/configs/commit/720e694b2f7d9173738a4338b94fa455f70dabe3) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier): upgrade prettier-plugin-stylus

- [#107](https://github.com/1stG/configs/pull/107) [`720e694`](https://github.com/1stG/configs/commit/720e694b2f7d9173738a4338b94fa455f70dabe3) Thanks [@JounQin](https://github.com/JounQin)! - chore: add website info in author field

## 4.4.1

### Patch Changes

- [#105](https://github.com/1stG/configs/pull/105) [`bfa71ef`](https://github.com/1stG/configs/commit/bfa71ef014de17f99d1cd613027be8797e5d11f4) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier): add prettier-plugin-stylus

## 4.4.0

### Minor Changes

- [#104](https://github.com/1stG/configs/pull/104) [`4f267cc`](https://github.com/1stG/configs/commit/4f267cc7d8d04ecd27c60ebdca880676d8706e05) Thanks [@JounQin](https://github.com/JounQin)! - feat(stylelint): enable stylelint-stylus

## 4.3.0

### Minor Changes

- [`af649e7`](https://github.com/1stG/configs/commit/af649e731f49166389a6ec4b177a5497c4477028) Thanks [@JounQin](https://github.com/JounQin)! - feat: bump deps, update node engine setting

## 4.2.0

### Minor Changes

- [`3420898`](https://github.com/1stG/configs/commit/3420898665cc8a6d49de1524c0f319fdac6e4e58) Thanks [@JounQin](https://github.com/JounQin)! - feat(stylelint): upgrade stylelint-config-standard

## 4.1.0

### Minor Changes

- [`8b6765c`](https://github.com/1stG/configs/commit/8b6765c128a427258d53682fffae0c5ac46a5f95) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump all (dev)Dependencies

## 4.0.0

### Major Changes

- [#86](https://github.com/1stG/configs/pull/86) [`e5a780c`](https://github.com/1stG/configs/commit/e5a780c39c7fc49a3009dbac4bc6bfa18beb3365) Thanks [@JounQin](https://github.com/JounQin)! - feat!: bump deps, drop node 12

## 3.1.3

### Patch Changes

- [#76](https://github.com/1stG/configs/pull/76) [`ce006e3`](https://github.com/1stG/configs/commit/ce006e33d6f870f769ee48e88db44a7a715f4dc7) Thanks [@JounQin](https://github.com/JounQin)! - fix(stylelint-config): allow BEM for selector-class-pattern

## 3.1.2

### Patch Changes

- [#71](https://github.com/1stG/configs/pull/71) [`ab20b23`](https://github.com/1stG/configs/commit/ab20b23985847386c90a37dc8713aa077bb0aeb4) Thanks [@JounQin](https://github.com/JounQin)! - fix: incorrect function-no-unknown config for scss

## 3.1.1

### Patch Changes

- [#69](https://github.com/1stG/configs/pull/69) [`65d9e3f`](https://github.com/1stG/configs/commit/65d9e3fb654f3a8704405a1061ddc10e21a5f420) Thanks [@JounQin](https://github.com/JounQin)! - fix(stylelint): support JavaScript/TypeScript/Markdown files

## 3.1.0

### Minor Changes

- [#67](https://github.com/1stG/configs/pull/67) [`a2ab1a9`](https://github.com/1stG/configs/commit/a2ab1a9b6a275d5c89c329f28780ada21f120b25) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump deps, upgrade markuplint usage

## 3.0.0

### Major Changes

- [#64](https://github.com/1stG/configs/pull/64) [`c9743ef`](https://github.com/1stG/configs/commit/c9743efe61c8724bbdcfa33394776f27a6a851d4) Thanks [@JounQin](https://github.com/JounQin)! - feat!: bump all upgradable dependencies, update related usages

## 2.2.1

### Patch Changes

- [#56](https://github.com/1stG/configs/pull/56) [`e680550`](https://github.com/1stG/configs/commit/e680550d60eec2baa03d9801c4199217ca3bdf5b) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump (dev)Dependencies

## 2.2.0

### Minor Changes

- [#51](https://github.com/1stG/configs/pull/51) [`626afaa`](https://github.com/1stG/configs/commit/626afaad80e57fa7779a7a0ff332cd4dc4836062) Thanks [@JounQin](https://github.com/JounQin)! - feat: upgrade (dev)Dependencies

## 2.1.0

### Minor Changes

- [#36](https://github.com/1stG/configs/pull/36) [`9ffe38a`](https://github.com/1stG/configs/commit/9ffe38a51906df9d3a5934dd0d514d1c8b917bd8) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump pkgr packages

- [#38](https://github.com/1stG/configs/pull/38) [`fd7f04b`](https://github.com/1stG/configs/commit/fd7f04bce8d62e77a43e2188cd72eda5eebb061f) Thanks [@JounQin](https://github.com/JounQin)! - fix: correct node engines field

## 2.0.0

### Major Changes

- [#26](https://github.com/1stG/configs/pull/26) [`4a07080`](https://github.com/1stG/configs/commit/4a070800e004177d09a801438c891def339a82a0) Thanks [@JounQin](https://github.com/JounQin)! - feat: enable stricter ts rules, bump `stylelint-no-unsupported-browser-features`

## [1.3.2](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.3.1...@1stg/stylelint-config@1.3.2) (2021-04-30)

### Bug Fixes

- **eslint-config:** bump (dev)Dependencies except babel, disbale few rules ([12d125f](https://github.com/1stG/configs/commit/12d125f63075997e393c8f958189db8556c99b6f))

## [1.3.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.3.0...@1stg/stylelint-config@1.3.1) (2021-04-20)

### Bug Fixes

- upgrade [@pkgr](https://github.com/pkgr) packages ([044f5fc](https://github.com/1stG/configs/commit/044f5fc19e149b4ea756f026a92176aa44f417be))

# [1.3.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.2.1...@1stg/stylelint-config@1.3.0) (2021-03-14)

### Features

- enable plugin:sonar/recommended, refactor tsconfig/tslint files ([70c8a99](https://github.com/1stG/configs/commit/70c8a99f89f3ef276be45c6a02cf10854a00b20a))

## [1.2.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.2.0...@1stg/stylelint-config@1.2.1) (2021-02-28)

### Bug Fixes

- **stylelint-config:** use official stylelint-prettier ([39599d8](https://github.com/1stG/configs/commit/39599d84cc4121d2a6c81272dabf718a1df9c628))

# [1.2.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.1.1...@1stg/stylelint-config@1.2.0) (2021-02-23)

### Features

- **stylelint-config:** use @rxts/stylelint-prettier to fix as workaround ([ccee42c](https://github.com/1stG/configs/commit/ccee42c8836a99989dd9c7a830c1094776dd499c))

## [1.1.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.1.0...@1stg/stylelint-config@1.1.1) (2021-02-20)

### Bug Fixes

- **eslint-config:** arrow-body-style conflict with prettier ([b738f32](https://github.com/1stG/configs/commit/b738f32af23adb2e518e7693e26fb62ad851ef2f))

# [1.1.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@1.0.0...@1stg/stylelint-config@1.1.0) (2021-02-16)

### Features

- **eslint-config:** disable unicorn/prefer-spread for loose config ([7d42c93](https://github.com/1stG/configs/commit/7d42c936003b63ee7296201f0f692c886933c6fc))

# [1.0.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.13.1...@1stg/stylelint-config@1.0.0) (2021-01-26)

**Note:** Version bump only for package @1stg/stylelint-config

## [0.13.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.13.0...@1stg/stylelint-config@0.13.1) (2021-01-26)

**Note:** Version bump only for package @1stg/stylelint-config

# [0.13.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.12.3...@1stg/stylelint-config@0.13.0) (2020-11-27)

### Features

- upgrade all deps ([b615c2d](https://github.com/1stG/configs/commit/b615c2d6806898fcfeffda3048523a6e5286085c))

## [0.12.3](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.12.2...@1stg/stylelint-config@0.12.3) (2020-07-07)

**Note:** Version bump only for package @1stg/stylelint-config

## [0.12.2](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.12.1...@1stg/stylelint-config@0.12.2) (2020-05-24)

**Note:** Version bump only for package @1stg/stylelint-config

## [0.12.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.12.0...@1stg/stylelint-config@0.12.1) (2020-04-23)

### Bug Fixes

- **tslint-config:** bump tslint-plugin-prettier ([3559406](https://github.com/1stG/configs/commit/3559406d5e24eabdba2bfe2c305344592126f583))

# [0.12.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.11.4...@1stg/stylelint-config@0.12.0) (2020-04-21)

### Features

- bump versions, change schedule to monthly ([ae34961](https://github.com/1stG/configs/commit/ae349611e3a3ae07a3f276d3d5ca4f90c8fdae37))

## [0.11.4](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.11.3...@1stg/stylelint-config@0.11.4) (2020-04-02)

### Bug Fixes

- **deps:** bump all (dev)Dependencies ([31f5f14](https://github.com/1stG/configs/commit/31f5f14ccdd79d1bd95977891b0f0a3eb5e33540))

## [0.11.3](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.11.2...@1stg/stylelint-config@0.11.3) (2020-02-22)

**Note:** Version bump only for package @1stg/stylelint-config

## 0.11.2 (2020-02-12)

### Bug Fixes

- **dpes:** upgrade husky ([abc4f63](https://github.com/1stG/configs/commit/abc4f6394e7866d954fc25162fff404fcbbe14ad))

## 0.11.1 (2020-02-11)

### Bug Fixes

- **eslint-config:** set sortCharacterClasses false for regex-shorthand ([a60f2e2](https://github.com/1stG/configs/commit/a60f2e2bf9f0925aa19b917254ec180501b579ca))

# 0.11.0 (2020-02-11)

### Features

- **eslint-config:** disable some too strict unicorn rules ([337ee1c](https://github.com/1stG/configs/commit/337ee1cf8253b861773a41898572c5e4584ee05b))

## 0.10.2 (2020-02-07)

### Bug Fixes

- **lint-staged:** remove `git add` commands ([6595d7f](https://github.com/1stG/configs/commit/6595d7f9c745fa70c60136e26a459da83b686600))

## 0.10.1 (2020-02-07)

### Bug Fixes

- downgrade husky temporarily, remove `git add` in lint-staged config ([50c4532](https://github.com/1stG/configs/commit/50c453214ffab7459e3b7b977a9cb6219941b012))

# 0.10.0 (2020-02-01)

### Features

- **prettier-config:** add next config for babel-ts parser ([0804cc8](https://github.com/1stG/configs/commit/0804cc8a71e1f0c7de2dab0b5f26bf9d3ff2b7a4))

## 0.9.1 (2020-02-01)

### Bug Fixes

- **prettier-config:** add arrowParens avoid to prevent regression via prettier 2.0 ([1336067](https://github.com/1stG/configs/commit/1336067722a0f86c3040a185b01ba1b9aaee112d))

# 0.9.0 (2020-01-31)

### Features

- **tslint-config:** migrate rxjs-tslint to @rxts/rxjs-tslint ([a46a510](https://github.com/1stG/configs/commit/a46a510829a8eacbdda062223e2fd7749a899779))

## 0.8.11 (2020-01-28)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, migrate to GitHub Actions ([8b3b84c](https://github.com/1stG/configs/commit/8b3b84cdba15439891bb5650d11dbac51ceb8eca))

## [0.8.10](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.9...@1stg/stylelint-config@0.8.10) (2020-01-26)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, ignore UPPER_CASE markdown filenames ([a679e88](https://github.com/1stG/configs/commit/a679e88b31383b94d889a9a7de9aff1b14d2e91c))

## [0.8.9](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.8...@1stg/stylelint-config@0.8.9) (2020-01-17)

### Bug Fixes

- **deps:** bump all (dev)Dependencies ([2faaabd](https://github.com/1stG/configs/commit/2faaabd1de4072bbad92a891457c714aec468f99))

## [0.8.8](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.7...@1stg/stylelint-config@0.8.8) (2020-01-12)

**Note:** Version bump only for package @1stg/stylelint-config

## [0.8.7](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.6...@1stg/stylelint-config@0.8.7) (2019-12-11)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, support prettier .\*shrc files ([cab346c](https://github.com/1stG/configs/commit/cab346c8d6b41197bfddc2ff408e92e58816661d))

## [0.8.6](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.5...@1stg/stylelint-config@0.8.6) (2019-11-18)

### Bug Fixes

- **deps:** bump (dev)Dependencies ([1a02a42](https://github.com/1stG/configs/commit/1a02a42ea2b786a8f59c46214fc05e82291febd4))

## [0.8.5](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.4...@1stg/stylelint-config@0.8.5) (2019-11-05)

### Bug Fixes

- **stylelint-config:** ignore cursor, resize and rem unsupported, warning by default ([4d05ec5](https://github.com/1stG/configs/commit/4d05ec5b1ba7187a229203c11ddcd20046c3e950))

## [0.8.4](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.3...@1stg/stylelint-config@0.8.4) (2019-11-05)

### Bug Fixes

- **stylelint-config:** disable dollar-variable-default and media-feature-value-dollar-variable for loose ([a825a76](https://github.com/1stG/configs/commit/a825a76ebe604f0e4bb67904bcf70eff9825b035))

## [0.8.3](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.2...@1stg/stylelint-config@0.8.3) (2019-11-03)

### Bug Fixes

- bump @pkgr/utils version, dTs config takes highest priority ([e980ddb](https://github.com/1stG/configs/commit/e980ddb9645e3e9a85fc439efe2c1ad6dfb1cd1e))

## [0.8.2](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.1...@1stg/stylelint-config@0.8.2) (2019-11-01)

### Bug Fixes

- **stylelint-config:** loose rules should inherit from base ([9809fbc](https://github.com/1stG/configs/commit/9809fbcdc67c76bc0007a4e76d15a66940b7f7c6))

## [0.8.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.8.0...@1stg/stylelint-config@0.8.1) (2019-11-01)

### Bug Fixes

- refactor nested configurations, add scss/loose config ([71f27d9](https://github.com/1stG/configs/commit/71f27d9a7cebec9135f2f6ffc5e4a10f121097df))

# [0.8.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.7.5...@1stg/stylelint-config@0.8.0) (2019-10-31)

### Features

- enable sonar for eslint/tslint, refactor dependencies declaration ([a27422f](https://github.com/1stG/configs/commit/a27422fa05e87f5d3800ca63a4c7ef3ba052b715))

## [0.7.5](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.7.4...@1stg/stylelint-config@0.7.5) (2019-10-28)

### Bug Fixes

- **stylelint-config:** support v-deep pseudo element ([c28c5aa](https://github.com/1stG/configs/commit/c28c5aa2024af8913ff7beafacf1cc6e0279662a))

## [0.7.4](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.7.3...@1stg/stylelint-config@0.7.4) (2019-10-20)

### Bug Fixes

- a lot of tiny improvements ([06fb545](https://github.com/1stG/configs/commit/06fb545d9687e6da47b3e367bdb1b89553fc3c86))

## [0.7.3](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.7.2...@1stg/stylelint-config@0.7.3) (2019-10-17)

### Bug Fixes

- **lint-staged:** enable stylelint cache to speed up ([08e4636](https://github.com/1stG/configs/commit/08e46362b9adbcf608afa81a6108dc665df73895))

## [0.7.2](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.7.1...@1stg/stylelint-config@0.7.2) (2019-10-06)

### Bug Fixes

- **stylelint-config:** add modules config, support :local and :global selector ([b68f83a](https://github.com/1stG/configs/commit/b68f83a))

## 0.7.1 (2019-10-05)

### Bug Fixes

- **deps:** upgrade buggy/outdated (dev)Dependencies ([7dceac0](https://github.com/1stG/configs/commit/7dceac0))
- **lint-staged:** add tsc --noEmit for tsx? files via function... ([6091744](https://github.com/1stG/configs/commit/6091744))

# [0.7.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.6.3...@1stg/stylelint-config@0.7.0) (2019-09-24)

### Features

- enable @pkgr/named-exports and prettier-plugin-pkg ([f7b1bc6](https://github.com/1stG/configs/commit/f7b1bc6))

## [0.6.3](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.6.2...@1stg/stylelint-config@0.6.3) (2019-09-18)

### Bug Fixes

- **eslint-config:** exports.angular is an array, use concat directly ([6d5f759](https://github.com/1stG/configs/commit/6d5f759))

## [0.6.2](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.6.1...@1stg/stylelint-config@0.6.2) (2019-09-17)

### Bug Fixes

- **stylelint:** bump (peer) dependencies ([f25d458](https://github.com/1stG/configs/commit/f25d458))

## [0.6.1](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.6.0...@1stg/stylelint-config@0.6.1) (2019-09-13)

### Bug Fixes

- **deps:** bump dep versions, support directory option of ts resolver ([0c6bcf1](https://github.com/1stG/configs/commit/0c6bcf1))

# [0.6.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.5.0...@1stg/stylelint-config@0.6.0) (2019-09-05)

### Features

- add stylelint-no-unsupported-browser-features plugin support ([7ce98a9](https://github.com/1stG/configs/commit/7ce98a9))

# [0.5.0](https://github.com/1stG/configs/compare/@1stg/stylelint-config@0.4.0...@1stg/stylelint-config@0.5.0) (2019-09-05)

### Features

- enable eslint-plugin-node, more plugins for rollup ([abfa39b](https://github.com/1stG/configs/commit/abfa39b))

# 0.4.0 (2019-09-01)

### Bug Fixes

- missing error binding in eslint config, bump dependencies ([3210985](https://github.com/1stG/configs/commit/3210985))

### Features

- add stylelint support ([d30e44e](https://github.com/1stG/configs/commit/d30e44e))
- refactor style related configs ([4e017ad](https://github.com/1stG/configs/commit/4e017ad))
- upgrade eslint/stylelint-scss, consider mdx content as jsx ([032e9bf](https://github.com/1stG/configs/commit/032e9bf))
