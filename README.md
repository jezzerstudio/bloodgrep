# bloodgrep

A tiny [ripgrep](https://github.com/BurntSushi/ripgrep) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**, released
the same day. Blood is early pre-alpha with no backward compatibility, so
expect this code to need changes as the language moves.

## Usage

```
bloodgrep [OPTIONS] PATTERN [PATH...]

  -i            ignore case
  -n            show line numbers (default)
  -c            count matching lines per file
  -l            list files with matches only
  --help        this help
  --version     version
```

Paths default to the current directory. Search is recursive, `.git`
directories and binary files (NUL byte in the first 8 KiB) are skipped,
matches print as `path:line:content` with the match highlighted in color
when stdout is a TTY. Exit code is 0 on a match, 1 on no match, 2 on a
usage error — same convention as grep.

```sh
bloodgrep needle src/
bloodgrep -i 'err[0-9]+:' logs/
bloodgrep -l TODO .
```

## Pattern syntax — honest subset

Blood's standard library has **no regex module** as of 0.0.28, so the
matcher here is hand-rolled. Supported:

- literal text (fast path: SIMD `u8x32` first-byte scan, whole-file)
- `.` any byte, `*` `+` `?` quantifiers (greedy, backtracking)
- `[a-z]`, `[^a-z]` character classes
- `\d` `\w` `\s` and negations `\D` `\W` `\S`
- `^` and `$` anchors, `\.` style escapes for literal metacharacters

Not supported: alternation `|`, groups `(...)`, `{m,n}`, backreferences,
Unicode classes. Matching is byte-oriented.

## Blood features actually used

- **SIMD**: `std.simd.u8x32` load/compare/bitmask for the literal scan —
  the same safe-SIMD style Blood's homepage demos, no `unsafe` anywhere
  (Blood doesn't have any).
- **Typed effects**: the walker declares `needs { std.sys.Fs }`; the
  matcher is pure and testable without touching a disk.
- **Property test**: a `std.Tape` random test asserts the matcher agrees
  with a naive scan on random input; `blood test` runs it with shrinking
  and replay seeds.
- **Color detection**: `std.sys.ColorMode` decides TTY highlighting.

## Build

```sh
# install Blood first: https://blood-lang.org/
blood test
blood build   # produces ./bloodgrep (197 KB on Linux x86-64)
```

## Benchmark — honest numbers

Corpus: 200 synthetic log files, 40 MB total, 1,200 matching lines.
Same VM, 5 runs each, median wall time, output to /dev/null.
bloodgrep output verified byte-identical to `rg -n` for the literal case.

| case | bloodgrep | ripgrep 14.1.0 |
|---|---|---|
| literal `needleXYZ` | 76 ms | 9 ms (17 ms single-thread `-j1`) |
| ignore-case `-i needlexyz` | 74 ms | 13 ms |
| regex `err[0-9]+` | 595 ms | 23 ms |

So no, this does not beat ripgrep — it's roughly **4–8× slower on literals
(single-threaded, whole-file reads, no mmap, no parallelism yet)** and far
slower on regex, where rg's engine is in a different league than a
backtracking toy. Blood's own site claims 2.37× faster than ripgrep for
their internal search implementation; reproducing that clearly takes more
than an afternoon clone — parallel directory walking and memory mapping
are the obvious next steps.

What it does prove: a useful CLI with SIMD search, effects, and property
tests compiles to a **197 KB** binary with zero unsafe code, in a language
that was eight days old when this was written.

## License

MIT
