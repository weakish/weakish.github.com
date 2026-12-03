# An Opinionated Guide to TypeScript Linting

[ESLint] is a powerful and versatile tool.
I used to keep my ESLint rule list short, focusing on problems coming from JavaScript design.

```jsonc
{
  "rules": {
    "no-multi-assign": "error", // no `a = b = c = 1`
    "no-var": "error", // use `const` and `let` instead of `var`
    "prefer-const": "error", // use `const` when there is no reassignment
    "no-param-reassign": "error", // use nonreassignable function parameters
    "prefer-arrow-callback": "error" // avoid the evil `this`
  }
}
```

For agent-written code, I now prefer starting with a recommended correctness baseline instead.

[ESLint]: https://eslint.org/

## No Formatting Rule

[Oxfmt], [Biome], [deno fmt] (dprint), or [prettier] can be used without any configuration for code formatting.
No need to specify lint rules for code formatting.

[Oxfmt]: https://oxc.rs/docs/guide/usage/formatter.html
[Biome]: https://biomejs.dev/
[deno fmt]: https://deno.land/manual/tools/formatter
[prettier]: https://prettier.io/

Oxfmt, Biome, and dprint are faster, while prettier supports more formats.

Formatters can also help on some non-formatting lint rules.
For example, eslint's `curly` rule helps to avoid misleading code:

```js
if (condition)
    do_something();
    do_something_else();
```

However, prettier will format the above code as below to avoid the above issue:

```js
if (condition) do_something();
do_something_else();
```

In the code sample above, I use `snake_case` for function names.
The Python community favors `snake_case`:

> Function names should be lowercase,
> with words separated by underscores as necessary to improve readability.
>
> Variable names follow the same convention as function names.
>
> mixedCase is allowed only in contexts where that’s already the prevailing style
> (e.g. threading.py), to retain backwards compatibility.
>
> -- [PEP 8](https://peps.python.org/pep-0008/#function-and-variable-names)

However, mixedCase is prevailing in the JavaScript/TypeScript community.
Thus, I use mixedCase for exported names.

## TypeScript Can Detect Lots of Errors

TypeScript can detect a lot of problems, for example,
it can catch a missing return in an array callback when the expected return type makes it an error.
It also rejects some comparisons between incompatible types,
making the eslint rule `eqeqeq` unnecessary in a lot of cases.

TypeScript also has helpful checks like `noFallthroughCasesInSwitch` which can be enabled via `tsconfig.json`.

## Start with a Baseline

The table below compares the selected rules for TypeScript files, not every rule in each baseline.
`On` means enabled by the baseline below; `add` means available but not enabled there.
Rules with similar names or purposes can differ in options and edge cases.

| Check | ESLint + typescript-eslint recommended | Oxlint default | Deno lint recommended | Biome recommended |
| --- | --- | --- | --- | --- |
| Chained assignments | Add `no-multi-assign` | Add `no-multi-assign` | No built-in equivalent | Add `noMultiAssign` |
| `var` declarations | On `no-var` | Add `no-var` | On `no-var` | Add `noVar` |
| Variables that can be `const` | On `prefer-const` | Add `prefer-const` | On `prefer-const` | On `useConst` |
| Reassigning parameters | Add `no-param-reassign` | Add `no-param-reassign` | No built-in equivalent | Add `noParameterAssign` |
| Arrow function callbacks | Add `prefer-arrow-callback` | Add `prefer-arrow-callback` | No built-in equivalent | On related `useArrowFunction` |
| Explicit `any` | On `@typescript-eslint/no-explicit-any` | Add `typescript/no-explicit-any` | On `no-explicit-any` | On `noExplicitAny` |
| Floating promises | Add type-aware `@typescript-eslint/no-floating-promises` | Type-aware opt-in `typescript/no-floating-promises` | No built-in equivalent | Opt-in `noFloatingPromises` (nursery) |

These seven selected rules include the five rules mentioned above, plus two rules that are particularly helpful for agents.
`no-explicit-any` helps prevent an agent from bypassing type checking to make code compile.
And `no-floating-promises` can be helpful for agent-written async code.

## Example Configurations

### ESLint with typescript-eslint

Install `eslint`, `@eslint/js`, `typescript`, and `typescript-eslint`.
The recommended configurations provide the baseline, including `no-explicit-any`; the four entries in `rules` are additions.
This example applies to TypeScript files included in a `tsconfig.json` found by the project service.
See [typed linting][typescript-eslint typed] for setup and the [shared configurations][typescript-eslint configs] for other file types.

```js
// eslint.config.mjs
import js from "@eslint/js";
import { defineConfig } from "eslint/config";
import tseslint from "typescript-eslint";

export default defineConfig({
  files: ["**/*.{ts,tsx,mts,cts}"],
  extends: [js.configs.recommended, tseslint.configs.recommended],
  languageOptions: { parserOptions: { projectService: true } },
  rules: {
    "no-multi-assign": "error",
    "no-param-reassign": "error",
    "prefer-arrow-callback": "error",
    "@typescript-eslint/no-floating-promises": "error",
  },
});
```

[typescript-eslint configs]: https://typescript-eslint.io/users/configs/
[typescript-eslint typed]: https://typescript-eslint.io/getting-started/typed-linting/

### Oxlint

The [default correctness rules][oxlint rules] remain enabled, including `no-floating-promises` when type-aware linting is on.
The rules below add the original five checks and `no-explicit-any`.
Install a [type-aware backend][oxlint typed] such as `oxlint-tsgolint` alongside Oxlint; type-aware linting enables other applicable correctness rules too.
Oxlint supports TypeScript without a separate parser configuration.

```jsonc
// .oxlintrc.json
{
  "options": { "typeAware": true },
  "rules": {
    "no-multi-assign": "error", // no `a = b = c = 1`
    "no-var": "error", // use `const` and `let` instead of `var`
    "prefer-const": "error", // use `const` when there is no reassignment
    "no-param-reassign": "error", // do not reassign function parameters
    "prefer-arrow-callback": "error", // prefer arrow functions for callbacks
    "typescript/no-explicit-any": "error"
  }
}
```

Oxlint supports `prefer-arrow-callback` since version 1.65.0; it is not part of the default correctness category.
Oxlint's JSON configuration is inspired by ESLint's legacy format, which I prefer to the flat configuration used by current ESLint.

[oxlint rules]: https://oxc.rs/docs/guide/usage/linter/rules.html
[oxlint typed]: https://oxc.rs/docs/guide/usage/linter/type-aware.html

### Deno lint

Deno enables the [recommended rules][deno rules] by default.
The explicit tag below documents the baseline; it already includes `no-var`, `prefer-const`, and `no-explicit-any`.
The other four checks need a custom lint plugin or another tool.

```jsonc
// deno.json
{
  "lint": {
    "rules": {
      "tags": ["recommended"]
    }
  }
}
```

[deno rules]: https://docs.deno.com/lint/

### Biome

Biome enables [recommended rules][biome rules] by default, including `useConst`, `noExplicitAny`, and the related `useArrowFunction`.
The following adds three of the original checks and [noFloatingPromises][biome promises]; `noMultiAssign` requires Biome 2.3.11 or later.
`noFloatingPromises` is an experimental nursery rule and activates Biome’s own type inference, which can differ from TypeScript-based analysis.
`useArrowFunction` also checks function expressions outside callbacks, so it is related to `prefer-arrow-callback` rather than an exact equivalent.

```jsonc
// biome.jsonc
{
  "linter": {
    "rules": {
      "recommended": true,
      "nursery": {
        "noFloatingPromises": "error"
      },
      "style": {
        "noMultiAssign": "error",
        "noParameterAssign": "error"
      },
      "suspicious": {
        "noVar": "error"
      }
    }
  }
}
```

[biome rules]: https://biomejs.dev/linter/javascript/rules/
[biome promises]: https://biomejs.dev/linter/rules/no-floating-promises/
