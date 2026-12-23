# @nejcm/configs

Shared TypeScript, Oxlint and Oxfmt configs. Peer tools are installed by the consumer.

```sh
bun add -d @nejcm/configs
```

## TypeScript

`tsconfig.json`:

```json
{ "extends": "@nejcm/configs/tsconfig/base.json", "include": ["src"] }
```

| Preset | Use |
| --- | --- |
| `tsconfig/base.json` | Strict, `noEmit`, Bundler resolution |
| `tsconfig/lib.json` | `base` + declarations and source maps |
| `tsconfig/react.json` | `base` + DOM libs, `react-jsx` |
| `tsconfig/nodenext.json` | `base` + `NodeNext` modules (Node ESM packages and CLIs) |

TypeScript 6 and later load no `@types` packages by default. Node projects install `@types/node` and add it, or `process` and `node:` imports don't type-check:

```json
{ "extends": "@nejcm/configs/tsconfig/nodenext.json", "compilerOptions": { "types": ["node"] }, "include": ["src"] }
```

## Oxlint

`.oxlintrc.json` (Oxlint resolves `extends` relative to the file):

```json
{ "extends": ["./node_modules/@nejcm/configs/configs/oxlint.json"] }
```

For React projects use `oxlint.react.json` in the same folder (adds `react` and `jsx-a11y`).

Upgrading to 2.2.0: `typescript/ban-ts-comment` is now an error, so `@ts-ignore`, `@ts-nocheck` and a `@ts-expect-error` without a description fail lint.

## Oxfmt

Oxfmt has no `extends`; spread the preset in `oxfmt.config.mts`:

```ts
import base from '@nejcm/configs/oxfmt';

export default { ...base };
```

## Other configs

Carried over from v1.

| Export | Use |
| --- | --- |
| `@nejcm/configs/prettier` | Prettier config (CJS); `module.exports = { ...require('@nejcm/configs/prettier') }` |
| `@nejcm/configs/jest` | Jest config (CJS), same spread pattern |
| `@nejcm/configs/release` | semantic-release config (CJS), same spread pattern |
| `@nejcm/configs/global.d.ts` | Global utility types (`Dict`, `Maybe`, `DeepPartial`, ...); add to `include` or `types` |

## Release

Bump `version` in the root `package.json` and merge to `main`. The workflow publishes it if that version isn't on npm yet, using npm trusted publishing (OIDC). Register this repo and `release-configs.yml` as the trusted publisher on npmjs.com first.
