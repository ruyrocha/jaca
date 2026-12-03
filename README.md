# jaca

A JavaScript engine that runs real programs, not just demos :)

## What?

`jaca` is a dependency-free JavaScript engine in Rust: its own parser, bytecode
compiler, interpreter, garbage collector and standard library, embeddable as a
crate and shipped as a single binary (`jaca script.js`). It targets ES2023
without `Intl`.

## Why?

`weebsd` runs someone else's kernel on a CPU you wrote. `jaca` is the next step
up: a language runtime where you write every layer, from the parser to the
collector.

## Hardcore feature

The parts that make an engine fast and correct at the same time:

- Hidden classes (shapes) with inline caches on property access and calls
- A generational, moving garbage collector with a write barrier
- Generators, async/await, Proxy and Reflect, WeakRef and FinalizationRegistry,
  and full RegExp, with its own backtracking regex engine
- Tail of the iceberg done right: property enumeration order, `ToPrimitive`, and
  the spec's abstract operations followed step by step

## Verifiable

- At least 90% of test262 language and built-ins tests pass (excluding `Intl`
  and proposals still below stage 4), with the run published per commit.
- `jaca` runs the TypeScript compiler (`tsc.js`) on a real project and produces
  the same diagnostics and output files as Node.
- On the classic V8 benchmark suite (Richards, DeltaBlue, Crypto, RayTrace,
  NavierStokes), `jaca` runs within 2x of QuickJS.
- 48 hours of differential fuzzing against QuickJS finds no difference in output
  that `jaca`'s spec reading can't justify.

## Scope

About 6 weeks: parser and bytecode; interpreter and objects; garbage collector;
built-ins and RegExp; shapes and inline caches; test262 and tsc.
