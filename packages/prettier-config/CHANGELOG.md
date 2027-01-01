# Change Log

## 7.2.0

### Minor Changes

- [#470](https://github.com/1stG/configs/pull/470) [`c7f0216`](https://github.com/1stG/configs/commit/c7f021646903eb6b73dbb161d1c4488e82b0cf5d) Thanks [@renovate](https://github.com/apps/renovate)! - feat: bump `prettier-plugin-sh` to v0.21.0

## 7.1.0

### Minor Changes

- [#461](https://github.com/1stG/configs/pull/461) [`a163514`](https://github.com/1stG/configs/commit/a16351401f596e40e65f2c2b7081efbcbbcd2bc8) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump parser and plugin dependencies

  - `eslint-plugin-unicorn` to `^81.0.0`
  - `cssnano` to `^10.0.0`, using its new preset API
  - `prettier-plugin-properties` to `^0.4.0`
  - `postcss-less` to `^9.0.0`

## 7.0.0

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

### Minor Changes

- [#424](https://github.com/1stG/configs/pull/424) [`eb69306`](https://github.com/1stG/configs/commit/eb693066eb454809eca76aa1c112a7af038f969c) Thanks [@JounQin](https://github.com/JounQin)! - Align the shared `printWidth` default with Oxfmt's own `100` instead of
  Prettier's `80`.

### Patch Changes

- Updated dependencies [[`a0276d4`](https://github.com/1stG/configs/commit/a0276d4bc5f6cbac18c01ee90945631375e0f851)]:
  - @1stg/config@1.2.2

## 6.1.0

### Minor Changes

- [#412](https://github.com/1stG/configs/pull/412) [`a16fe7a`](https://github.com/1stG/configs/commit/a16fe7aa85d979ab85d728da328044c66f7238b8) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump `prettier-plugin-toml` to v4

  `prettier-plugin-toml@4` loads tombi through its prebuilt native Node.js binding
  instead of the WebAssembly build, so the ~6.6 MB `tombi_wasm_bg.wasm` is no
  longer resolved and read on the first format, and
  `@dual-bundle/import-meta-resolve` is gone. The plugin now requires Node.js
  `>=20`, which this config's `^22.18.0 || >=24.11.0` already covers.

  With 4.1, Prettier's core options (including its defaults) take precedence over a
  discovered `tombi.toml`, and the plugin no longer ships `smol-toml` or a
  JavaScript configuration cache. The exposed options and the formatting itself
  are otherwise unchanged.

## 6.0.0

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

## 5.4.0

### Minor Changes

- [#393](https://github.com/1stG/configs/pull/393) [`3f70b26`](https://github.com/1stG/configs/commit/3f70b26ff7ee5a4373f430e589de713977cd93d3) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump dependencies

## 5.3.1

### Patch Changes

- [#386](https://github.com/1stG/configs/pull/386) [`97cedcc`](https://github.com/1stG/configs/commit/97cedcc8d57f2d4bf69fd3c4ebc8896c834cd960) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump `prettier-plugin-sh` v0.18

- Updated dependencies [[`97cedcc`](https://github.com/1stG/configs/commit/97cedcc8d57f2d4bf69fd3c4ebc8896c834cd960)]:
  - @1stg/config@1.2.1

## 5.3.0

### Minor Changes

- [#381](https://github.com/1stG/configs/pull/381) [`4c2cbd7`](https://github.com/1stG/configs/commit/4c2cbd7ee4b5ef548d6ad9a265a1c42c68300e09) Thanks [@renovate](https://github.com/apps/renovate)! - chore(deps): bump prettier-plugin-pkg

### Patch Changes

- Updated dependencies [[`a7ee3ee`](https://github.com/1stG/configs/commit/a7ee3ee619abbd070a2c9f5e29346af6fab1b3a8)]:
  - @1stg/config@1.2.0

## 5.2.3

### Patch Changes

- [#382](https://github.com/1stG/configs/pull/382) [`34f8575`](https://github.com/1stG/configs/commit/34f8575e5531fcdd3266f8043ed335bb8eef4f43) Thanks [@JounQin](https://github.com/JounQin)! - fix: disable jsdoc plugin for prettier 3.6+

## 5.2.2

### Patch Changes

- [#379](https://github.com/1stG/configs/pull/379) [`8b20282`](https://github.com/1stG/configs/commit/8b20282649441e5c79d028bfbb846b754905ea88) Thanks [@JounQin](https://github.com/JounQin)! - fix: workaround for xml plugin issue

## 5.2.1

### Patch Changes

- [#377](https://github.com/1stG/configs/pull/377) [`ed8b7e5`](https://github.com/1stG/configs/commit/ed8b7e56fedf3c99b99b64631d675f67a7265825) Thanks [@JounQin](https://github.com/JounQin)! - fix: declare node engines range correctly

- Updated dependencies [[`ed8b7e5`](https://github.com/1stG/configs/commit/ed8b7e56fedf3c99b99b64631d675f67a7265825)]:
  - @1stg/config@1.1.0

## 5.2.0

### Minor Changes

- [#362](https://github.com/1stG/configs/pull/362) [`508fe3e`](https://github.com/1stG/configs/commit/508fe3e6054050b157b3280d99d3c1cfc3ec6309) Thanks [@JounQin](https://github.com/JounQin)! - feat: use `require(ESM)` first and fallback to top level `await`

## 5.1.5

### Patch Changes

- [#360](https://github.com/1stG/configs/pull/360) [`7a31315`](https://github.com/1stG/configs/commit/7a313150807ad96fc73495a01b96762ddfe3c68d) Thanks [@JounQin](https://github.com/JounQin)! - fix: filter out non `prettier` related packages

## 5.1.4

### Patch Changes

- [#353](https://github.com/1stG/configs/pull/353) [`b8bc5fa`](https://github.com/1stG/configs/commit/b8bc5fac446202ac0f7f9b85b3bf4fa12c97d08d) Thanks [@JounQin](https://github.com/JounQin)! - fix: should use `declare` in `.d.ts`

## 5.1.3

### Patch Changes

- [#347](https://github.com/1stG/configs/pull/347) [`fac96c2`](https://github.com/1stG/configs/commit/fac96c21f6335f369c86f1ac74b59881dd35c5cb) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump `prettier-plugin-jsdoc-type`

## 5.1.2

### Patch Changes

- [#345](https://github.com/1stG/configs/pull/345) [`191c9ef`](https://github.com/1stG/configs/commit/191c9ef302f9a4f21cd8010b1d138c6976b9fbc1) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier-config): add `prettier-plugin-jsdoc-type`

## 5.1.1

### Patch Changes

- [#343](https://github.com/1stG/configs/pull/343) [`ad28a13`](https://github.com/1stG/configs/commit/ad28a1398b427b4e5253ab65b1136a3b5d997f7e) Thanks [@JounQin](https://github.com/JounQin)! - fix: add missing `homepage` field

- Updated dependencies [[`ad28a13`](https://github.com/1stG/configs/commit/ad28a1398b427b4e5253ab65b1136a3b5d997f7e)]:
  - @1stg/config@1.0.5

## 5.1.0

### Minor Changes

- [#340](https://github.com/1stG/configs/pull/340) [`4a1925b`](https://github.com/1stG/configs/commit/4a1925be85ab232216d5f83a0f85a8227e2f6b80) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier-config): add `go-template` and `jsdoc` plugins

## 5.0.1

### Patch Changes

- [#336](https://github.com/1stG/configs/pull/336) [`fa39ecf`](https://github.com/1stG/configs/commit/fa39ecf3bc7982e7e4172952721f8745991f4739) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev) deps

- Updated dependencies [[`fa39ecf`](https://github.com/1stG/configs/commit/fa39ecf3bc7982e7e4172952721f8745991f4739)]:
  - @1stg/config@1.0.4

## 5.0.0

### Major Changes

- [#329](https://github.com/1stG/configs/pull/329) [`c08b298`](https://github.com/1stG/configs/commit/c08b2989d7e3765dd3853fe5461d9662e5b3a05e) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump `prettier-plugin-pkg` with different orders for `types` related entries

### Patch Changes

- [#329](https://github.com/1stG/configs/pull/329) [`c08b298`](https://github.com/1stG/configs/commit/c08b2989d7e3765dd3853fe5461d9662e5b3a05e) Thanks [@JounQin](https://github.com/JounQin)! - chore: housekeeping, bump all (dev) deps

- Updated dependencies [[`c08b298`](https://github.com/1stG/configs/commit/c08b2989d7e3765dd3853fe5461d9662e5b3a05e)]:
  - @1stg/config@1.0.3

## 4.0.7

### Patch Changes

- [#325](https://github.com/1stG/configs/pull/325) [`cf9c358`](https://github.com/1stG/configs/commit/cf9c358e875667944a35be9dcb9a99d70df8de32) Thanks [@JounQin](https://github.com/JounQin)! - fix(eslint-config): enable `curly` correctly due to `config-prettier`

- Updated dependencies [[`cf9c358`](https://github.com/1stG/configs/commit/cf9c358e875667944a35be9dcb9a99d70df8de32)]:
  - @1stg/config@1.0.2

## 4.0.6

### Patch Changes

- [#322](https://github.com/1stG/configs/pull/322) [`8fc446d`](https://github.com/1stG/configs/commit/8fc446db24900ec3333794fc4e9cd2179b8793f5) Thanks [@JounQin](https://github.com/JounQin)! - chore(prettier-config): bump `sh` plugin

## 4.0.5

### Patch Changes

- [#309](https://github.com/1stG/configs/pull/309) [`5dbb419`](https://github.com/1stG/configs/commit/5dbb41960ecca8d1000b006914d37424797e4946) Thanks [@JounQin](https://github.com/JounQin)! - chore(eslint-config): enable `destructuring: all` for `prefer-const`

  chore: bump all deps

- Updated dependencies [[`5dbb419`](https://github.com/1stG/configs/commit/5dbb41960ecca8d1000b006914d37424797e4946)]:
  - @1stg/config@1.0.1

## 4.0.4

### Patch Changes

- [`c44bd19`](https://github.com/1stG/configs/commit/c44bd197af3f932f43639fddb506f68d52f0f7c7) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier-config): remove unused svelte option

## 4.0.3

### Patch Changes

- [#287](https://github.com/1stG/configs/pull/287) [`2e8cd60`](https://github.com/1stG/configs/commit/2e8cd6022280ae171c6811809eb52ede18056270) Thanks [@JounQin](https://github.com/JounQin)! - chore: add back angular related configs

## 4.0.2

### Patch Changes

- Updated dependencies [[`db3b78b`](https://github.com/1stG/configs/commit/db3b78b29159200362727141931016fcd6a85846)]:
  - @1stg/config@1.0.0

## 4.0.1

### Patch Changes

- [#236](https://github.com/1stG/configs/pull/236) [`ab4d554`](https://github.com/1stG/configs/commit/ab4d55408edbfdc6d7a4587e28152c915f0ec00d) Thanks [@JounQin](https://github.com/JounQin)! - fix: load prettier plugin correctly

## 4.0.0

### Major Changes

- [#229](https://github.com/1stG/configs/pull/229) [`6561a5e`](https://github.com/1stG/configs/commit/6561a5e7f0274753e5e447a17439a7ed54b7b7c4) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all upgradable (dev)Dependencies

## 3.9.2

### Patch Changes

- [#172](https://github.com/1stG/configs/pull/172) [`02236f3`](https://github.com/1stG/configs/commit/02236f35c72d92ec1c4165b32ad71cba7e3b96d3) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev)Dependencies, update node engine

## 3.9.1

### Patch Changes

- [#164](https://github.com/1stG/configs/pull/164) [`990677b`](https://github.com/1stG/configs/commit/990677ba11d36dcbd1725b395f27384b1746c9f4) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump all (dev)Dependencies

- Updated dependencies [[`990677b`](https://github.com/1stG/configs/commit/990677ba11d36dcbd1725b395f27384b1746c9f4)]:
  - @1stg/config@0.2.1

## 3.9.0

### Minor Changes

- [#160](https://github.com/1stG/configs/pull/160) [`41b4e33`](https://github.com/1stG/configs/commit/41b4e3377d117e9b0e47e29ee217a614e9ed8fca) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump `prettier-plugin-pkg@v0.17`

## 3.8.0

### Minor Changes

- [#153](https://github.com/1stG/configs/pull/153) [`ac25180`](https://github.com/1stG/configs/commit/ac25180a53911722d587cc752d70fc05d26b06d4) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump all (dev)Dependencies, fix related usage

## 3.7.0

### Minor Changes

- [#128](https://github.com/1stG/configs/pull/128) [`7228ebb`](https://github.com/1stG/configs/commit/7228ebb1d2a31b5a305258dff24b0d0ca357ad4f) Thanks [@JounQin](https://github.com/JounQin)! - feat: add `prettier-plugin-properties`

### Patch Changes

- Updated dependencies [[`7228ebb`](https://github.com/1stG/configs/commit/7228ebb1d2a31b5a305258dff24b0d0ca357ad4f)]:
  - @1stg/config@0.2.0

## 3.6.0

### Minor Changes

- [#124](https://github.com/1stG/configs/pull/124) [`8aa8066`](https://github.com/1stG/configs/commit/8aa8066a926a3fd972a051bbbce11fab4cd35896) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier): add `prettier-plugin-ini` support

- [#121](https://github.com/1stG/configs/pull/121) [`e23439a`](https://github.com/1stG/configs/commit/e23439a4691c6a49f6413ccfcda281c5f77dc85c) Thanks [@JounQin](https://github.com/JounQin)! - feat: add @1stg/config for sharing configs

### Patch Changes

- [#121](https://github.com/1stG/configs/pull/121) [`e23439a`](https://github.com/1stG/configs/commit/e23439a4691c6a49f6413ccfcda281c5f77dc85c) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier): .vscode/\*.json should be considered as jsonc

- [#123](https://github.com/1stG/configs/pull/123) [`4f70fd3`](https://github.com/1stG/configs/commit/4f70fd3aeff6b1b66ccb607fcb61f59977d773c1) Thanks [@JounQin](https://github.com/JounQin)! - docs: add README files

- Updated dependencies [[`8aa8066`](https://github.com/1stG/configs/commit/8aa8066a926a3fd972a051bbbce11fab4cd35896), [`4f70fd3`](https://github.com/1stG/configs/commit/4f70fd3aeff6b1b66ccb607fcb61f59977d773c1), [`e23439a`](https://github.com/1stG/configs/commit/e23439a4691c6a49f6413ccfcda281c5f77dc85c)]:
  - @1stg/config@0.1.0

## 3.5.1

### Patch Changes

- [#117](https://github.com/1stG/configs/pull/117) [`5b9ae0a`](https://github.com/1stG/configs/commit/5b9ae0aa2df2fabf119bc79c1d735be1894830c7) Thanks [@JounQin](https://github.com/JounQin)! - chore: upgrade @pkgr/utils

## 3.5.0

### Minor Changes

- [#115](https://github.com/1stG/configs/pull/115) [`c750c5d`](https://github.com/1stG/configs/commit/c750c5dc7525aaa868ec8d1f6f90b110f7bdd208) Thanks [@JounQin](https://github.com/JounQin)! - feat: upgrade prettier-plugin-pkg

## 3.4.2

### Patch Changes

- [#111](https://github.com/1stG/configs/pull/111) [`eb18aaa`](https://github.com/1stG/configs/commit/eb18aaa48903fcc5eb7bf04b34a5b06858936aa7) Thanks [@JounQin](https://github.com/JounQin)! - chore: add donate and funding fields

## 3.4.1

### Patch Changes

- [#107](https://github.com/1stG/configs/pull/107) [`720e694`](https://github.com/1stG/configs/commit/720e694b2f7d9173738a4338b94fa455f70dabe3) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier): upgrade prettier-plugin-stylus

- [#107](https://github.com/1stG/configs/pull/107) [`720e694`](https://github.com/1stG/configs/commit/720e694b2f7d9173738a4338b94fa455f70dabe3) Thanks [@JounQin](https://github.com/JounQin)! - chore: add website info in author field

## 3.4.0

### Minor Changes

- [#105](https://github.com/1stG/configs/pull/105) [`bfa71ef`](https://github.com/1stG/configs/commit/bfa71ef014de17f99d1cd613027be8797e5d11f4) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier): add prettier-plugin-stylus

## 3.3.0

### Minor Changes

- [`62a9421`](https://github.com/1stG/configs/commit/62a9421e6a2b0fb206b6292a070c8b3b04fe384e) Thanks [@JounQin](https://github.com/JounQin)! - feat: use upgrade prettier-plugin-sh

## 3.2.0

### Minor Changes

- [`af649e7`](https://github.com/1stG/configs/commit/af649e731f49166389a6ec4b177a5497c4477028) Thanks [@JounQin](https://github.com/JounQin)! - feat: bump deps, update node engine setting

## 3.1.3

### Patch Changes

- [`27662c4`](https://github.com/1stG/configs/commit/27662c45623a5f4607c9a1397de77975c30255a2) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier): ignore `.nvmrc`, use sh for `.*shrc`

## 3.1.2

### Patch Changes

- [`69c1da7`](https://github.com/1stG/configs/commit/69c1da7a60987d23561542710e43c919de11bdf2) Thanks [@JounQin](https://github.com/JounQin)! - fix(deps): upgrade eslint-plugin-mdx and prettier-plugin-pkg

## 3.1.1

### Patch Changes

- [`04a4d10`](https://github.com/1stG/configs/commit/04a4d10ed356e7e01ded23d99661a93fc0b76e5c) Thanks [@JounQin](https://github.com/JounQin)! - chore: upgrade (dev)Dependencies and related usages

## 3.1.0

### Minor Changes

- [`8b6765c`](https://github.com/1stG/configs/commit/8b6765c128a427258d53682fffae0c5ac46a5f95) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump all (dev)Dependencies

## 3.0.0

### Major Changes

- [#86](https://github.com/1stG/configs/pull/86) [`e5a780c`](https://github.com/1stG/configs/commit/e5a780c39c7fc49a3009dbac4bc6bfa18beb3365) Thanks [@JounQin](https://github.com/JounQin)! - feat!: bump deps, drop node 12

## 2.2.0

### Minor Changes

- [`c51d532`](https://github.com/1stG/configs/commit/c51d5329263b980b02a261ce2328d625be16d996) Thanks [@JounQin](https://github.com/JounQin)! - feat(prettier): enable singleAttributePerLine option

### Patch Changes

- [`991ed9d`](https://github.com/1stG/configs/commit/991ed9d9b948211cd19dae8c93f9c310552b8a33) Thanks [@JounQin](https://github.com/JounQin)! - fix(prettier): upgrade pkg and sh plugins

## 2.1.0

### Minor Changes

- [#80](https://github.com/1stG/configs/pull/80) [`0cb1e8d`](https://github.com/1stG/configs/commit/0cb1e8da0758d096da8678acab61c847657233cd) Thanks [@JounQin](https://github.com/JounQin)! - fix(deps): upgrade prettier plugins

## 2.0.0

### Major Changes

- [#73](https://github.com/1stG/configs/pull/73) [`fe9be5d`](https://github.com/1stG/configs/commit/fe9be5db15d6db0dec7c8f6cd25f54e29fb10e5f) Thanks [@JounQin](https://github.com/JounQin)! - fix(deps): bump all (dev)Dependencies

## 1.10.1

### Patch Changes

- [#69](https://github.com/1stG/configs/pull/69) [`65d9e3f`](https://github.com/1stG/configs/commit/65d9e3fb654f3a8704405a1061ddc10e21a5f420) Thanks [@JounQin](https://github.com/JounQin)! - fix(stylelint): support JavaScript/TypeScript/Markdown files

## 1.10.0

### Minor Changes

- [#64](https://github.com/1stG/configs/pull/64) [`c9743ef`](https://github.com/1stG/configs/commit/c9743efe61c8724bbdcfa33394776f27a6a851d4) Thanks [@JounQin](https://github.com/JounQin)! - feat!: bump all upgradable dependencies, update related usages

## 1.9.0

### Minor Changes

- [#60](https://github.com/1stG/configs/pull/60) [`3e43adc`](https://github.com/1stG/configs/commit/3e43adc3690da6a44d0ebd1784eea09f238d2edc) Thanks [@JounQin](https://github.com/JounQin)! - feat: workaround for supporting pnpm out of box

## 1.8.1

### Patch Changes

- [#56](https://github.com/1stG/configs/pull/56) [`e680550`](https://github.com/1stG/configs/commit/e680550d60eec2baa03d9801c4199217ca3bdf5b) Thanks [@JounQin](https://github.com/JounQin)! - chore: bump (dev)Dependencies

## 1.8.0

### Minor Changes

- [#51](https://github.com/1stG/configs/pull/51) [`626afaa`](https://github.com/1stG/configs/commit/626afaad80e57fa7779a7a0ff332cd4dc4836062) Thanks [@JounQin](https://github.com/JounQin)! - feat: upgrade (dev)Dependencies

## 1.7.4

### Patch Changes

- [`875f6d5`](https://github.com/1stG/configs/commit/875f6d5dd8e07454f76abaa7ccdd5344b5caf37a) Thanks [@JounQin](https://github.com/JounQin)! - chore(deps): bump prettier plugins

## 1.7.3

### Patch Changes

- [#18](https://github.com/1stG/configs/pull/18) [`397cba1`](https://github.com/1stG/configs/commit/397cba1c6abc657ac4f7d54868d113e3012a05e0) Thanks [@JounQin](https://github.com/JounQin)! - feat!: bump deps, require node 12, use changesets

## [1.7.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.7.1...@1stg/prettier-config@1.7.2) (2021-04-30)

### Bug Fixes

- **eslint-config:** bump (dev)Dependencies except babel, disbale few rules ([12d125f](https://github.com/1stG/configs/commit/12d125f63075997e393c8f958189db8556c99b6f))

## [1.7.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.7.0...@1stg/prettier-config@1.7.1) (2021-04-20)

### Bug Fixes

- upgrade [@pkgr](https://github.com/pkgr) packages ([044f5fc](https://github.com/1stG/configs/commit/044f5fc19e149b4ea756f026a92176aa44f417be))

# [1.7.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.6.0...@1stg/prettier-config@1.7.0) (2021-04-02)

### Features

- enable eslint-plugin-jsdoc, disable ivy for ng-lib ([988f810](https://github.com/1stG/configs/commit/988f8102eb43a932528561948eab61b97f270551))

# [1.6.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.5.0...@1stg/prettier-config@1.6.0) (2021-03-23)

### Features

- use @rxts/eslint-plugin-prettier temporarily ([46dde2e](https://github.com/1stG/configs/commit/46dde2eb75ae2594d2351f8ad11ec9a25506db4a))

# [1.5.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.4.0...@1stg/prettier-config@1.5.0) (2021-03-14)

### Features

- enable plugin:sonar/recommended, refactor tsconfig/tslint files ([70c8a99](https://github.com/1stG/configs/commit/70c8a99f89f3ef276be45c6a02cf10854a00b20a))

# [1.4.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.3.1...@1stg/prettier-config@1.4.0) (2021-03-02)

### Features

- **eslint-config:** enable sonar/deprecation to replace tslint's ([0679fcf](https://github.com/1stG/configs/commit/0679fcfc677d9e01f237e5ed76df80cc739d3d98))

## [1.3.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.3.0...@1stg/prettier-config@1.3.1) (2021-02-28)

### Bug Fixes

- **stylelint-config:** use official stylelint-prettier ([39599d8](https://github.com/1stG/configs/commit/39599d84cc4121d2a6c81272dabf718a1df9c628))

# [1.3.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.2.0...@1stg/prettier-config@1.3.0) (2021-02-22)

### Features

- better support for svelte ([9dcd408](https://github.com/1stG/configs/commit/9dcd4082e7af1848277c19e59fb1cc575e37b16b))

# [1.2.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.1.0...@1stg/prettier-config@1.2.0) (2021-02-20)

### Features

- **eslint-config:** enable eslint-comments, enforce function style ([5bb2286](https://github.com/1stG/configs/commit/5bb2286d5ccf6e1dc9dbd05d8e0aa8d36b43f147))

# [1.1.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@1.0.0...@1stg/prettier-config@1.1.0) (2021-02-16)

### Features

- **eslint-config:** disable unicorn/prefer-spread for loose config ([7d42c93](https://github.com/1stG/configs/commit/7d42c936003b63ee7296201f0f692c886933c6fc))

# [1.0.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.11.1...@1stg/prettier-config@1.0.0) (2021-01-26)

**Note:** Version bump only for package @1stg/prettier-config

## [0.11.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.11.0...@1stg/prettier-config@0.11.1) (2021-01-26)

**Note:** Version bump only for package @1stg/prettier-config

# [0.11.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.5...@1stg/prettier-config@0.11.0) (2020-11-27)

### Features

- upgrade all deps ([b615c2d](https://github.com/1stG/configs/commit/b615c2d6806898fcfeffda3048523a6e5286085c))

## [0.10.5](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.4...@1stg/prettier-config@0.10.5) (2020-07-07)

**Note:** Version bump only for package @1stg/prettier-config

## [0.10.4](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.3...@1stg/prettier-config@0.10.4) (2020-06-18)

### Bug Fixes

- htmlWhitespaceSensitivity is not safe to use ([b94fcfb](https://github.com/1stG/configs/commit/b94fcfb1f67679d5d800ce752be71a24cb875459))

## [0.10.3](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.2...@1stg/prettier-config@0.10.3) (2020-06-02)

### Bug Fixes

- **eslint-config:** disable some too strict rules in loose mode ([078eda1](https://github.com/1stG/configs/commit/078eda1ba61fd66d802f58f2e6a0fb3f86d75fe7))

## [0.10.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.1...@1stg/prettier-config@0.10.2) (2020-05-24)

**Note:** Version bump only for package @1stg/prettier-config

## [0.10.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.10.0...@1stg/prettier-config@0.10.1) (2020-04-23)

### Bug Fixes

- **tslint-config:** bump tslint-plugin-prettier ([3559406](https://github.com/1stG/configs/commit/3559406d5e24eabdba2bfe2c305344592126f583))

# [0.10.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.9.5...@1stg/prettier-config@0.10.0) (2020-04-21)

### Features

- bump versions, change schedule to monthly ([ae34961](https://github.com/1stG/configs/commit/ae349611e3a3ae07a3f276d3d5ca4f90c8fdae37))

## [0.9.5](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.9.4...@1stg/prettier-config@0.9.5) (2020-04-07)

### Bug Fixes

- **eslint-config:** disable prefer-number-properties for loose config ([d5caba9](https://github.com/1stG/configs/commit/d5caba9f78a79e6d39d9650780082ab052aefb16))

## [0.9.4](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.9.3...@1stg/prettier-config@0.9.4) (2020-04-02)

### Bug Fixes

- **deps:** bump all (dev)Dependencies ([31f5f14](https://github.com/1stG/configs/commit/31f5f14ccdd79d1bd95977891b0f0a3eb5e33540))

## [0.9.3](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.9.2...@1stg/prettier-config@0.9.3) (2020-02-22)

**Note:** Version bump only for package @1stg/prettier-config

## 0.9.2 (2020-02-12)

### Bug Fixes

- **dpes:** upgrade husky ([abc4f63](https://github.com/1stG/configs/commit/abc4f6394e7866d954fc25162fff404fcbbe14ad))

## 0.9.1 (2020-02-11)

### Bug Fixes

- **eslint-config:** set sortCharacterClasses false for regex-shorthand ([a60f2e2](https://github.com/1stG/configs/commit/a60f2e2bf9f0925aa19b917254ec180501b579ca))

# 0.9.0 (2020-02-11)

### Features

- **eslint-config:** disable some too strict unicorn rules ([337ee1c](https://github.com/1stG/configs/commit/337ee1cf8253b861773a41898572c5e4584ee05b))

## 0.8.2 (2020-02-07)

### Bug Fixes

- **lint-staged:** remove `git add` commands ([6595d7f](https://github.com/1stG/configs/commit/6595d7f9c745fa70c60136e26a459da83b686600))

## 0.8.1 (2020-02-07)

### Bug Fixes

- downgrade husky temporarily, remove `git add` in lint-staged config ([50c4532](https://github.com/1stG/configs/commit/50c453214ffab7459e3b7b977a9cb6219941b012))

# 0.8.0 (2020-02-01)

### Features

- **prettier-config:** add next config for babel-ts parser ([0804cc8](https://github.com/1stG/configs/commit/0804cc8a71e1f0c7de2dab0b5f26bf9d3ff2b7a4))

## 0.7.1 (2020-02-01)

### Bug Fixes

- **prettier-config:** add arrowParens avoid to prevent regression via prettier 2.0 ([1336067](https://github.com/1stG/configs/commit/1336067722a0f86c3040a185b01ba1b9aaee112d))

# 0.7.0 (2020-01-31)

### Features

- **tslint-config:** migrate rxjs-tslint to @rxts/rxjs-tslint ([a46a510](https://github.com/1stG/configs/commit/a46a510829a8eacbdda062223e2fd7749a899779))

## 0.6.8 (2020-01-28)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, migrate to GitHub Actions ([8b3b84c](https://github.com/1stG/configs/commit/8b3b84cdba15439891bb5650d11dbac51ceb8eca))

## [0.6.7](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.6...@1stg/prettier-config@0.6.7) (2020-01-26)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, ignore UPPER_CASE markdown filenames ([a679e88](https://github.com/1stG/configs/commit/a679e88b31383b94d889a9a7de9aff1b14d2e91c))

## [0.6.6](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.5...@1stg/prettier-config@0.6.6) (2020-01-17)

### Bug Fixes

- **deps:** bump all (dev)Dependencies ([2faaabd](https://github.com/1stG/configs/commit/2faaabd1de4072bbad92a891457c714aec468f99))

## [0.6.5](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.4...@1stg/prettier-config@0.6.5) (2020-01-12)

**Note:** Version bump only for package @1stg/prettier-config

## [0.6.4](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.3...@1stg/prettier-config@0.6.4) (2019-12-11)

### Bug Fixes

- **deps:** bump all (dev)Dependencies, support prettier .\*shrc files ([cab346c](https://github.com/1stG/configs/commit/cab346c8d6b41197bfddc2ff408e92e58816661d))

## [0.6.3](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.2...@1stg/prettier-config@0.6.3) (2019-11-18)

### Bug Fixes

- **deps:** bump (dev)Dependencies ([1a02a42](https://github.com/1stG/configs/commit/1a02a42ea2b786a8f59c46214fc05e82291febd4))

## [0.6.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.1...@1stg/prettier-config@0.6.2) (2019-11-09)

### Bug Fixes

- **babel-preset:** support fast/generator/promises or exclude async transformer ([99a9666](https://github.com/1stG/configs/commit/99a9666a2228ea66de3b81d4bad4707ecba7232e)), closes [#8](https://github.com/1stG/configs/issues/8)

## [0.6.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.6.0...@1stg/prettier-config@0.6.1) (2019-11-08)

### Bug Fixes

- **prettier-config:** add quote config for ruby files ([94cec5e](https://github.com/1stG/configs/commit/94cec5e08e5eec488feaaa6d1aaa8e0c61099f30))

# [0.6.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.5.2...@1stg/prettier-config@0.6.0) (2019-11-08)

### Features

- **prettier-config:** support format ruby files ([df7fdd1](https://github.com/1stG/configs/commit/df7fdd10b29bde9610f81f61efdf44cd69e82902))

## [0.5.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.5.1...@1stg/prettier-config@0.5.2) (2019-11-01)

### Bug Fixes

- refactor nested configurations, add scss/loose config ([71f27d9](https://github.com/1stG/configs/commit/71f27d9a7cebec9135f2f6ffc5e4a10f121097df))

## [0.5.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.5.0...@1stg/prettier-config@0.5.1) (2019-10-31)

### Bug Fixes

- **prettier-config:** add semi angular/vue configs ([db79637](https://github.com/1stG/configs/commit/db79637d66aa1fff62d0f63c203f62e2e1daf0f0))

# [0.5.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.4.3...@1stg/prettier-config@0.5.0) (2019-10-31)

### Features

- enable sonar for eslint/tslint, refactor dependencies declaration ([a27422f](https://github.com/1stG/configs/commit/a27422fa05e87f5d3800ca63a4c7ef3ba052b715))

## [0.4.3](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.4.2...@1stg/prettier-config@0.4.3) (2019-10-20)

### Bug Fixes

- a lot of tiny improvements ([06fb545](https://github.com/1stG/configs/commit/06fb545d9687e6da47b3e367bdb1b89553fc3c86))

## [0.4.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.4.1...@1stg/prettier-config@0.4.2) (2019-10-05)

### Bug Fixes

- **deps:** upgrade buggy/outdated (dev)Dependencies ([7dceac0](https://github.com/1stG/configs/commit/7dceac0))

## [0.4.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.4.0...@1stg/prettier-config@0.4.1) (2019-10-02)

### Bug Fixes

- **lint-staged:** enabled prettier-plugin-sh for a lot of files :tada: ([7f74c65](https://github.com/1stG/configs/commit/7f74c65))

# [0.4.0](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.3.4...@1stg/prettier-config@0.4.0) (2019-10-02)

### Features

- **prettier-config:** add prettier-plugin-sh support! ([e443ffb](https://github.com/1stG/configs/commit/e443ffb))

## [0.3.4](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.3.3...@1stg/prettier-config@0.3.4) (2019-10-01)

### Bug Fixes

- **eslint-config:** disable some no so useful rules, add stories and config ([74d1a69](https://github.com/1stG/configs/commit/74d1a69))

## [0.3.3](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.3.2...@1stg/prettier-config@0.3.3) (2019-09-29)

### Bug Fixes

- disable node/no-extraneous-import for .d.ts ([dcaf6b4](https://github.com/1stG/configs/commit/dcaf6b4))

## [0.3.2](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.3.1...@1stg/prettier-config@0.3.2) (2019-09-26)

### Bug Fixes

- **deps:** bump dependencies, add tslint-config/eslint, disable no-namespace for .d.ts ([8b340e8](https://github.com/1stG/configs/commit/8b340e8))

## [0.3.1](https://github.com/1stG/configs/compare/@1stg/prettier-config@0.3.0...@1stg/prettier-config@0.3.1) (2019-09-24)

### Bug Fixes

- **prettier-config:** upgrade prettier-plugin-pkg which works better like offical prettier json fomatter ([ba4b64d](https://github.com/1stG/configs/commit/ba4b64d))

# 0.3.0 (2019-09-24)

### Features

- enable @pkgr/named-exports and prettier-plugin-pkg ([f7b1bc6](https://github.com/1stG/configs/commit/f7b1bc6))

# 0.2.0 (2019-09-01)

### Features

- first blood, should just work ([f925e8e](https://github.com/1stG/configs/commit/f925e8e))
