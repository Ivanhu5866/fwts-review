## fwts patch / PR review checklist

Grouped by review step. Walk every item; mark ✅, ❌ (with `file:line`) or N/A.

### Step 1: style, format, typos

**Commit**
- [ ] Subject line: `component: subcomponent: summary`, at most 80 characters
- [ ] `Signed-off-by:` on every commit
- [ ] Commit body explains why; the reasoning isn't only in the PR description
- [ ] `BugLink:` line for related issues
- [ ] One logical change per commit; fix-ups squashed; unrelated changes split out
- [ ] Correct copyright and GPL header on new or changed files

**Style and format**
- [ ] K&R style with tabs, no trailing whitespace, continuation lines aligned
- [ ] `/* */` comments only, no `//`
- [ ] No unused variables or includes, no extra blank lines, no stray `"\n"` in log messages
- [ ] `fwts_` prefix for library APIs; test code and unexported code `static`
- [ ] Structs `typedef`'d, no `typedef` of `void *`, fixed-width integer types
- [ ] No clever macros; comments where the logic isn't obvious

**Typos**
- [ ] No misspellings in code, comments, log messages, failure labels, advice text, docs or commit messages
- [ ] Spec names (tables, fields, flags, methods) spelled exactly as in the spec

### Step 2: patch, code and logic (spec and Linux)

**Spec and Linux**
- [ ] Every patch reviewed in order, and the combined diff at HEAD checked for interactions
- [ ] Offsets, widths, revisions, reserved fields, enums and flag bits match the spec (and ACPICA `actbl*.h`)
- [ ] Spec section or rule cited where useful; revision gating correct
- [ ] Behaviour consistent with how Linux parses or uses the same table, field, method or interface; any disagreement explained

**Correctness**
- [ ] Format specifiers match the types (`PRIx8`, `PRIu32`, `PRIx64`, ...)
- [ ] Bounds and lengths checked before reading; no off-by-ones; firmware lengths not trusted
- [ ] The field logged is the field checked
- [ ] Return values of system calls, library calls and ACPICA calls checked
- [ ] Null checks before dereferences; no unaligned access to mapped tables
- [ ] No leaks of memory, file descriptors or `DIR`s on any path

**Test results**
- [ ] No false PASS from error paths, failed lookups or "nothing found"
- [ ] Severity fits; no CRITICAL or HIGH for guesses
- [ ] No pass or fail on values that come from emulated hardware regions
- [ ] Generic tests' behaviour unchanged; profile checks (SBBR, BRS-I, ...) in their own tests
- [ ] Unique CamelCase failure labels with helpful `fwts_advice()`
- [ ] Existing `fwts_acpi_*` helpers reused; shared code moved into the library

**Framework**
- [ ] No `exit()` or `printf()` in tests; `fwts_log_*` used instead
- [ ] No logging from option handlers
- [ ] `FWTS_ERROR` means the test couldn't run; failures reported with `fwts_failed()`
- [ ] Root privilege declared correctly
- [ ] ACPICA sources not modified

### Step 3: build and test

**Build**
- [ ] The final tree builds with all patches applied (no intermediate-commit builds)
- [ ] Builds with `-Wall -Wextra -Werror`, with no new GCC or Clang warnings
- [ ] No new cppcheck warnings
- [ ] Parsing code run under ASan or valgrind

**Tests and docs**
- [ ] `make check` passes
- [ ] Fixture outputs under `fwts-test/` unchanged, or the change explained and expected logs updated
- [ ] Regression test in `fwts-test/` for fixes and new parsing code, added to `TESTS` in `Makefile.am`
- [ ] New options documented in `doc/fwts.1` and the `arg-help` expected logs
