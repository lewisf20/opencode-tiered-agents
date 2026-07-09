# TypeScript standards

Distilled from the Google TypeScript Style Guide (ts.dev/style) plus current strict-mode practice. MUST/NEVER are hard rules; PREFER is the default that needs a reason to break.

## Compiler baseline
- `strict: true` is assumed, plus `noUncheckedIndexedAccess` and `noImplicitOverride` where the repo allows.
- New code MUST NOT depend on non-erasable TS features (`namespace`, parameter properties, `enum` — see Enums) so it stays compatible with `erasableSyntaxOnly` / native type stripping.

## Naming
- `UpperCamelCase`: classes, interfaces, types, enums, type parameters, decorators.
- `lowerCamelCase`: variables, functions, methods, properties, module aliases.
- `CONSTANT_CASE`: only module-level constants whose value is truly fixed.
- NEVER prefix interfaces with `I` or private members with `_`. Treat acronyms as words: `HttpClient`, `userId`, `xmlHttpRequest`.
- Descriptiveness scales with distance from declaration; single letters only in tiny scopes and type params.

## Types
- Rely on inference for locals; annotate exported/public API signatures explicitly.
- Give object literals an explicit type at declaration (`const foo: Foo = {...}`) so errors surface at the definition, not the call site.
- PREFER `interface` over `type` for object shapes (better errors/perf per the TS team); `type` for unions, tuples, function types, mapped/conditional types.
- Model state with discriminated unions, not optional-field bags: `{status:'ok', data} | {status:'error', error}`. `switch` on the discriminant with a `never` exhaustiveness check in `default`.
- `T[]` for simple element types; `Array<...>` when the element type is a union/object literal. Same for `readonly T[]` / `ReadonlyArray`.
- PREFER `Map`/`Record<K,V>` over raw index signatures; if you write one, name the key: `{[fileName: string]: number}`.
- NEVER `any`. Use `unknown` + narrowing, a generic, or a precise union. `any` only in test scaffolding, with a comment.
- Return-type-only generics are forbidden — they're `as`-casts in disguise.
- NEVER use wrapper types `String`/`Number`/`Boolean` or type coercion via `new`.

## Null & undefined
- Either is acceptable; be consistent with the surrounding API (JS APIs lean `undefined`, DOM leans `null`).
- Type aliases MUST NOT bake in `|null`/`|undefined` — add nullability at the use site so the source of absence stays visible.
- PREFER optional fields/params (`milk?: Milk`) over `milk: Milk|undefined`.
- No non-null assertions (`!`); restructure, narrow, or assert with a message.
- `===`/`!==` always; `== null` is the single permitted loose comparison if the repo already uses that idiom.

## Assertions & casts
- Every `x as Foo` is a last resort and MUST carry a comment explaining why it's safe.
- At I/O boundaries (HTTP, queues, JSON, env) don't cast — parse with the schema validator already in the repo (zod etc.). Validate once at the edge, typed everywhere inside.
- Use `as const` for literal narrowing and `satisfies` to check against a type without widening.

## Functions
- PREFER `function` declarations for named top-level functions; arrow functions for callbacks. NEVER `const f = function() {}`.
- Don't use `this` outside class methods; use arrow functions to capture lexical `this`.
- Default parameter values over manual `undefined` checks; rest params over `arguments`.
- No floating promises: every promise is `await`ed, returned, or explicitly `void`ed with a comment. `async` only if the body `await`s.

## Classes
- Don't export a class just to hold statics — use module-level functions and constants.
- `readonly` on every property never reassigned after construction; initialize at declaration where possible.
- Omit `public` (it's the default); use `private`/`protected` keywords, not `#private` fields.
- No getter/setter pairs that mirror a field — expose the field.
- Outside tests, define structural types with interfaces, not classes.

## Modules
- ES modules only. NEVER `namespace`, NEVER `require`.
- Named exports only — no default exports (except where a framework requires them).
- Import order: node builtins → external → internal packages → relative, blank line between groups; use path aliases over deep `../../..` if the repo has them.
- `import type` / `export type` for type-only bindings.
- Barrel `index.ts` files re-export only; zero logic.
- Organize by feature, not by kind (no grab-bag `utils/`, `types/` buckets).

## Control flow & misc
- Braces on all control statements, even single-line bodies.
- `for...of` for arrays/iterables; `Object.keys/values/entries` over `for...in`.
- Spread only same-kind values (arrays onto arrays, objects onto objects).
- `switch` MUST have `default`; no fallthrough between non-empty cases.
- Always `throw new Error(...)` (never bare values); `catch (e: unknown)` and narrow. No exceptions as control flow. NEVER `catch {}` (swallowing).
- No `eval`, no `debugger` in committed code, no reliance on ASI — semicolons everywhere.

## Enums
- PREFER union types (`type Level = 'debug'|'info'|'error'`) or `as const` objects over `enum`. Match the repo if it already uses enums; NEVER `const enum`.

## Async at boundaries
- `Promise.all` for independent work; no sequential `await` in loops unless order matters.
- Errors at boundaries are values: typed error results or rethrow with context.

## Done criteria
- Match the repo's test runner and file convention before creating test files; test through public APIs; table-driven tests for pure logic.
- Done = repo's typecheck (`tsc --noEmit` or script), lint, and tests pass with zero new warnings.
