# rusty_lines — archived, moved to Rusty Mill

**This repository is archived.** `rusty_lines` now lives in the
[Rusty Mill monorepo](https://github.com/Rusty-Mill/rusty_mill) as
[`crates/rusty_lines`](https://github.com/Rusty-Mill/rusty_mill/tree/main/crates/rusty_lines),
with full commit history preserved via `git subtree`. Please file issues
and pull requests against the new location — this repo is read-only.

If you depend on this crate via a `git` dependency, repoint it at
`https://github.com/Rusty-Mill/rusty_mill.git` (the crate name is
unchanged, so Cargo's git dependency resolution still finds it).

---

*The README below is preserved as it was at the time of the merge, for
historical reference.*

# rusty_lines

A hand-rolled line editor for Rust — a readline alternative with no
dependency on readline, ncurses, or any editing crate. The only library
dependency is `unicode-width` (display columns); the terminal syscalls
come from the hand-rolled [`rusty_libc`] backend on Linux (no
third-party code at all) or the `libc` crate on other Unix. Grown
inside the [rush shell](https://github.com/baileyrd/rush) as its
`rustyline` replacement, then extracted.

[`rusty_libc`]: https://github.com/baileyrd/rusty_libc

```rust
use rusty_lines::{Editor, NoHooks, ReadResult};

let mut ed = Editor::new();
match ed.read_line("prompt> ", "right-prompt", &NoHooks)? {
    ReadResult::Line(line) => { /* … */ }
    ReadResult::Interrupted => { /* Ctrl-C */ }
    ReadResult::Eof => { /* Ctrl-D on an empty line */ }
}
```

Full raw-mode editing — key decoding, the render engine, keymaps,
history — runs on both Unix and Windows 10+ (1809 or later, for
`ENABLE_VIRTUAL_TERMINAL_INPUT` support). The terminal surface is backed
by `rusty_libc`/`libc` on Unix and by
[`rusty_win32`](https://github.com/baileyrd/rusty_win32) on Windows.

Feature set audited against readline, libedit, zsh ZLE, fish, ksh93,
linenoise, replxx, rustyline, reedline, and prompt_toolkit/PSReadLine —
see `docs/survey.md` in the crate's new location for the full per-editor
comparison and feature matrix that used to live here.

## Benchmarks

`bench/` is a standalone (non-workspace, non-published) harness that
drives rusty_lines, rustyline, and reedline side by side under a real
pseudo-terminal:

```sh
cd bench && cargo run --release
```

## License

MIT.
