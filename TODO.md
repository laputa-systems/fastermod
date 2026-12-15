Prefix: FAST
Next: 15

### FAST-13 · P3 · C ident edits skip macro-braced test files

- **Area:** fastermod · C language coverage
- **Where:** src/syntax.rs
- **Problem:** fastermod 0.0.1 on macOS arm64 skips Asterinas regression C files such as test/initramfs/src/regression/process/sched/sched_attr_getset.c for --ident because FN_TEST/END_TEST macros supply the function braces and the unpreprocessed file parses with syntax errors; the requested rename of static sched_setattr wrappers therefore makes no edit, while fixed-string mode is a workable but less precise fallback.
- **Recommendation:** Support an evidenced-safe syntactic token path for C files whose parse errors are confined to macro-generated structure, or document and test the fixed-string fallback for macro-braced C; acceptance is a fixture shaped like the Asterinas FN_TEST file where --ident either performs only exact identifier-token edits with zero nonidentifier replacements or fails with a documented actionable diagnostic.
- **Fix with:** language-coverage
- **Effort:** M

### FAST-14 · P3 · Terminal version output omits the owned maintainer footer

- **Area:** Owned-tool CLI
- **Where:** `src/cli.rs`; `tests/cli.rs`; `438553f315a0`; https://github.com/joshuarli/usr/blob/d90ae42ca55055ff4a665b861168ac77ee87feb9/dotfiles/base/.agents/standards/design-cli.md#owned-tools
- **Problem:** The provenance-verified macOS installation returned success for `fastermod --version` with stdout on a pseudoterminal. Its version response lacked the exact owned maintainer line. The redirected response also had no footer. Terminal version output is a support discovery path.
- **Recommendation:** Implement both `--version` and the `version` subcommand. Show the same maintainer footer once in both terminal responses. Preserve the existing redirected and structured version formats. Keep `-V` as an alias only where it already means version, and preserve verbose or other meanings elsewhere. Test both required forms on a PTY and under capture.
- **Fix with:** none
- **Effort:** S
