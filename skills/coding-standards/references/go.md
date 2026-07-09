# Go standards

Distilled from Effective Go, Go Code Review Comments (go.dev/wiki/CodeReviewComments), and the Google Go Style Guide. MUST/NEVER are hard rules; PREFER is the default that needs a reason to break.

## Formatting & naming
- `gofmt`/`goimports` output is non-negotiable. If the repo has `.golangci.yml`, lint with it.
- MixedCaps everywhere, never underscores: unexported constant is `maxLength`, not `MAX_LENGTH`.
- Initialisms keep consistent case: `ServeHTTP`, `appID`, `xmlHTTPRequest` — never `Url`, `Id`.
- Variable name length scales with distance from declaration: `i`, `r`, `c` in tight scopes; descriptive names for globals and wide scopes. Method receivers: one or two letters, consistent across all methods of the type; never `this`/`self`/`me`.
- No line-length limit, but break lines on semantics, not length; if lines feel too long, shorten names or restructure.

## Packages
- Names: short, lowercase, no underscores. NEVER `util`, `common`, `helpers`, `misc`, `types`, `interfaces` grab-bags.
- Don't stutter: package `chubby` exports `File`, not `ChubbyFile`.
- `internal/` for code that must not be imported outside the module.
- Imports grouped: stdlib first, then external, blank-line separated (goimports does this). Rename imports only on collision. `import _` side-effect imports only in `main` or tests; `import .` only for circular-dependency test files.

## Errors
- Handle every error: return it, act on it, or (rarely) panic. NEVER discard with `_` without a justifying comment. NEVER use panic for normal error handling.
- Wrap with context and `%w`: `fmt.Errorf("opening config: %w", err)`. Match with `errors.Is`/`errors.As` at boundaries; never string-match error text.
- Error strings: lowercase, no trailing punctuation (`fmt.Errorf("something bad")`) — they get embedded in other messages.
- Indent the error path, not the happy path: handle the error and `return` early; normal flow stays at minimal indentation. Split `if x, err := f(); err != nil { } else { use x }` into two statements.
- No in-band errors (returning `-1`/`""`/`nil` to mean failure). Return an extra `(value, ok bool)` or `(value, error)` — final position.

## Interfaces
- Define interfaces in the CONSUMING package, not the implementing one. Implementations return concrete types (pointer or struct) — new methods then don't force refactors.
- NEVER define an interface "for mocking" on the producer side, and never before it has a real consumer. Test via the real implementation's public API; the consumer defines the fake.
- Keep interfaces small (1–3 methods); accept interfaces, return concrete types.

## Receivers & values
- When in doubt, pointer receiver. Value receiver only for small, immutable, naturally-value types (like `time.Time`) or basic types — and don't choose it "for performance" without a profile.
- MUST use pointer receiver when: the method mutates; the struct contains a `sync.Mutex` or similar; the struct is large.
- Never mix receiver kinds on one type.
- Don't pass pointers just to save bytes (`*string`, `*io.Reader` args are wrong); don't copy a value of type `T` if its methods have `*T` receivers (aliasing bugs — e.g. copying `bytes.Buffer`).

## Contexts
- `ctx context.Context` is the first parameter of any function on a request path or doing I/O; pass it down the whole chain. Honor cancellation.
- NEVER store a Context in a struct field; never invent custom Context types. `context.Background()` only with a reason the alternative is wrong.
- App data goes in parameters/receivers, not Context values, unless it truly is request-scoped metadata.

## Concurrency
- Prefer SYNCHRONOUS functions. Callers can add concurrency easily; they can't remove yours.
- Every goroutine must have an obvious answer to "when does it exit, and who's waiting?" Goroutines leak by blocking on channels the GC can't collect. If lifetimes aren't obvious, document when/why they end.
- Channels transfer ownership; mutexes guard shared state. Don't mix both for the same data.
- Run `go test -race ./...` before declaring concurrent code done.
- Crypto: NEVER `math/rand` for keys or tokens — `crypto/rand` only.

## Declarations & zero values
- Make zero values useful (`var buf bytes.Buffer` just works). Constructors (`NewX`) only when real initialization is required.
- Empty slice: `var t []string` (nil slice), not `t := []string{}` — except where JSON `[]` vs `null` matters. APIs must not distinguish nil from empty slices.
- No getters/setters mirroring a field — export the field or keep it private. No `Get` prefix on getters (`owner.Owner()`, not `owner.GetOwner()`).
- Named result parameters only when they clarify docs (same-typed returns) or are mutated in a deferred closure; naked returns only in very short functions.

## Comments
- Doc comments on all exported names (and non-trivial unexported ones). Full sentences starting with the name: `// Request represents…`, ending with a period.
- Package comment adjacent to the `package` clause, starting `// Package foo …`.

## Testing
- Table-driven tests with subtests (`t.Run`); `t.Helper()` in helpers; `testdata/` for fixtures.
- Failures must state what was wrong, with what input, got vs want — in that order: `t.Errorf("Foo(%q) = %d; want %d", in, got, want)`.
- Test the public API surface from `package foo_test` where the internal view isn't needed. Add a runnable `Example` for new packages.

## Done criteria
- `go build ./...`, `go vet ./...`, `go test ./...` (add `-race` for concurrent code) all clean, plus the repo's linter.
