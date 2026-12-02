---
name: fwts-review
description: "Review fwts (Firmware Test Suite) changes: GitHub PRs on github.com/fwts/fwts, fwts-devel mailing-list patches on lists.ubuntu.com/archives/fwts-devel, or a local fwts commit range. Covers coding style, format and typos; patch code and logic against the ACPI/UEFI/SMBIOS/Arm/TCG specs and the Linux kernel source; and the build and tests of the final tree. Shows a review report and a draft reply, then asks whether to save and/or post them. Activate whenever the user asks to review, check or ack an fwts PR, patch or commit, or pastes a github.com/fwts/fwts/pull URL or an fwts-devel archive URL, even without the word \"skill\"."
---

# fwts-review

Review an fwts change in three steps, after a setup fetch:

1. **Style, format, typos**: coding style, patch/commit format, spelling.
2. **Patch, code and logic**: every patch checked against the specs and, where the kernel handles the same thing, the Linux source.
3. **Build and test**: the final tree with all patches applied: gcc/clang build, cppcheck, `make check`, fixtures, regression checks.

Step 3 runs in the background (started in Setup) while you do Steps 1 and 2. The report and the draft reply are shown on screen; the user then chooses to save them to `~/work/fwts-reviews/<ID>/`, post the reply, both, or neither.

Rules:
- **Never** post to GitHub or send mail unless the user picks "Reply" or "Both" in the final prompt, and only via `post_review.py` for GitHub PRs. Mailing-list replies are never sent; they are only shown.
- **Never** touch the `~/work/fwts` working tree (no checkout, reset, am, commit there). The scripts only add worktrees and `refs/fwts-review/*` refs; all work happens in `/tmp/fwts-review-<ID>/` (`$WORK`; root overridable with `FWTS_REVIEW_ROOT`). Read-only `git -C ~/work/fwts grep/show/log` is fine. The same applies to the Linux tree (`${LINUX_REPO:-~/work/linux}`): read-only `git grep/show/log` only.
- **Always** run the cleanup step, even after an error, but only after `build_test.sh` has finished.
- Shell state doesn't persist between bash calls: start each command with `S=~/.copilot/skills/fwts-review/scripts; . /tmp/fwts-review-<ID>/fetch.env` (sets `ID KIND BASE HEAD WORK WT`).

References (in `~/.copilot/skills/fwts-review/references/`):
- `review-checklist.md`: the checklist, grouped by step; walk every item
- `coding-style.md`: the style rules and their rationale
- `spec-map.md`: subject → spec source and the exact lookup command; subject → Linux source paths

Specs: use **only** the local library `~/CloudStation/Document/`. Never search or fetch specs online (no `web_fetch`/`curl`).

## Setup: fetch

```bash
S=~/.copilot/skills/fwts-review/scripts
$S/fetch.sh '<PR number | PR URL | PR commit URL | fwts-devel URL | A..B>'
```

It prints `ID= KIND= BASE= HEAD= WORK= WT=` (also saved to `$WORK/fetch.env`). IDs: `pr54`, `pr54-<sha8>` (PR commit URL `…/pull/N/changes/<sha>` or `…/pull/N/commits/<sha>`: reviews only that commit, `BASE=HEAD^`), `ml-<hash>`, `local-<base8>-<head8>`. KIND is `pr`, `ml` or `local`. The default base is upstream master, fetched into `refs/fwts-review/origin-master`.

Exit codes: 0 ok, 2 usage (bad input; tell the user the accepted forms), 3 fetch/apply failure. On 3:
- ml patch didn't apply (`git am failed`): retry on the tree as of the patch date:
  ```bash
  D=$(sed -n 's/^Date: //p' /tmp/fwts-review-<ID>/series.mbox | head -1)
  $S/fetch.sh --base "$(git -C ~/work/fwts rev-list -1 --before="$D" refs/fwts-review/origin-master)" '<url>'
  ```
  Note the older base in the report.
- ml "has no diff (a reply?)" / "not a [PATCH] message": the URL is a reply. Ask the user for the `[PATCH]` message URL and stop.
- anything else: report the error and stop, after running the `--cleanup` command fetch printed (if any).

For KIND=pr, read `$WORK/pr.json` (number, title, body, author, baseRefName, headRefName, commits, files, url). Note issues referenced in the body (`#N`, `Fixes #N`).

## Setup: review scope and starting Step 3

For a PR, review every patch in `BASE..HEAD` in all three steps. Read the patches in order and inspect the combined diff at HEAD for interactions between them. An explicitly requested single-commit review remains limited to that commit.

Fetch/apply the complete selected series before starting builds or tests. Step 3 builds and tests only the final HEAD with all selected patches applied; do not build or test intermediate commits, and do not require each intermediate patch to build independently. The optional base build is only a fixture-comparison baseline, not a per-patch build.

Step 3 takes ~2–3 minutes, so start it in the background as soon as fetch/apply completes, then do Steps 1 and 2 while it runs. Use bash `mode: "async"`:

```bash
S=~/.copilot/skills/fwts-review/scripts; . /tmp/fwts-review-<ID>/fetch.env
$S/build_test.sh "$WORK" "$BASE" "$HEAD" > "$WORK/logs/build_test.out" 2>&1
```

Exit 2 = usage or "no commits in range" (wrong input; stop), 3 = no merge base.

## Step 1: style, format, typos

```bash
$S/style_check.py --repo "$WT" --json "$WORK/logs/style.json" "$BASE" "$HEAD" > "$WORK/logs/style.txt"
awk '{print $3}' "$WORK/logs/style.txt" | sort | uniq -c
```

Lines are `<sha8> <path>:<line> <rule> <message>` (`COMMIT_MSG:<n>` for commit-message rules). It checks only added lines and the commit messages, per non-merge commit. Exit 2 = git error or empty range. The `typo` rule uses the kernel's `${LINUX_REPO:-~/work/linux}/scripts/spelling.txt` (override with `--spelling` or `FWTS_REVIEW_SPELLING`); if stderr says `typo check skipped`, note it in the report and rely on reading.

ACPICA imports (subject `ACPICA: Update to version …`, wholesale `src/acpica/` changes) produce one `acpica-modified` finding per file: collapse them into a single "ACPICA import" note and don't count them. `acpica-modified` is Should-fix only in non-import commits.

Triage every finding against the code. Drop false positives, for example:
- `printf-in-test` / `exit-in-test` in non-test code such as `src/main.c`
- `nonstd-int` where ACPICA APIs require `UINT32`/`BOOLEAN` etc.
- `pct-l` on a genuine `long`
- `call-space` / `func-brace-same-line` / `empty-params` on macros or casts
- `decl-blank` on a misread declaration
- `typo` on text that quotes the misspelling being fixed (e.g. "fix typo 'occurance'"), on a spelling the spec itself uses, or on names from external APIs (ACPICA, kernel)

Group the rest (real rule IDs only):
- **Should fix**: `acpica-modified` (non-import), `no-signoff`, `signoff-author`, `label-dup`, `printf-in-test`, `exit-in-test`, `unsafe-string`, and `typo` in a new `fwts_failed()` label or option name (tools match these; fixing later breaks them)
- **Nit**: everything else (`typo`, `trailing-ws`, `cr`, `ws-after-backslash`, `control-char`, `non-ascii`, `bom`, `no-final-newline`, `blank-line-eof`, `indented-preproc`, `space-indent`, `space-before-tab`, `pri-space`, `space-before-nl`, `log-newline`, `pct-l`, `label-camel`, `header-guard`, `comment-space`, `comment-open-text`, `cpp-comment`, `kw-space`, `brace-space`, `sizeof-space`, `paren-space`, `comma-space`, `incdec-space`, `return-paren`, `star-with-type`, `bare-unsigned`, `unused-attr`, `void-cast-unused`, `empty-params`, `func-brace-same-line`, `nonstd-int`, `call-space`, `else-newline`, `decl-blank`, `subject-format`, `subject-length`, `empty-body`, `msg-trailing-ws`)

Also read the diff (`git -C "$WT" log -p --reverse "$BASE..$HEAD"`) for style, format and typos the script can't see:
- braces on single-statement bodies
- `bool` compared with `== true`
- `const` on read-only args
- spec section cited in comments
- library functions prefixed `fwts_` and documented with a header comment
- test layout as in `src/example/blank/blank.c`
- `FWTS_REGISTER` flags
- typos not in the spelling list: read every added comment, log message, failure label, `fwts_advice()` text, man-page line and commit message; spec names (tables, fields, flags) must be spelled as in the spec
- patch format: one logical change per commit, commit body explains why, mailing-list `[PATCH vN m/n]` numbering and changelog below `---` for a resend

If the PR or patch references an issue, the commit should carry `BugLink:` or `Fixes:`.

Walk the **Step 1** items of `references/review-checklist.md`.

## Step 2: patch, code and logic (spec and Linux)

Review each patch in order, then the combined diff at HEAD.

### 2a. Spec

1. Identify the subjects in the diff:
   - table signatures and `src/acpi/<sig>/`
   - `_XXX` methods
   - SMBIOS types, UEFI variables, TPM structures
   - spec URLs in comments or the commit message
2. Resolve each subject through `references/spec-map.md` (it gives the subdir and name glob per subject):
   - `$S/spec_lookup.sh pdf <SUBDIR> '<regex>' '<name glob>'`. **Always** pass the glob from spec-map (e.g. `'*IORT*'`); without one every document in the subdir gets converted. Use `list <SUBDIR>` (newest first) to choose a version. ACPI: `pdf ACPI '<regex>' '*ACPI_Spec_6.6*'` (the newest `ACPI_Spec_*`). Hits are `file p.N: text` (N = physical PDF page; read it with `pdftotext -layout -f N -l N '<file>' -`) or `file l.N: text` for `.docx`/`.odt`.
   - layout cross-check: `$S/spec_lookup.sh actbl <SIG|NAME>` (`APIC` or `MADT`, `FACP` or `FADT`, `TCPA`); exit 1 = no ACPICA struct.
   - Regex: POSIX ERE, case-insensitive (input is lowercased; write the regex in lowercase, `[a-z]` not `[A-Z]`). `\S`, `\w`, bracket classes work. Output is capped at 40 lines (`MAX=` env to change); narrow the regex rather than raising it.
3. Verify:
   - offsets and widths in fwts structs (`src/lib/include/fwts_acpi.h`) against the spec and ACPICA
   - length and revision checks
   - reserved-must-be-zero fields
   - allowed values and enums
   - flag bit positions
   - version gating (which revision added a field)
   - must vs should, and so the severity: CRITICAL/HIGH only for "must" violations
   - section numbers cited
4. Missing or outdated spec. This applies when:
   - `spec_lookup.sh` prints `UPDATE-SPEC:` (no directory, no document or no match), or
   - spec-map says **not in library**, or
   - the diff or commit cites a newer revision than the newest local copy (for example "ACPI 6.7" or "PFP 1.07").

   Do **not** go online. Mark the claim **unverified**. Use `ask_user` to tell the user which document and revision is needed and where to put it: `~/CloudStation/Document/<SUBDIR>/`. Rerun the lookup once they confirm. If they skip, keep the claim unverified and list it under "Specs to update" in the report.

Every claim gets a row in the report: `claim | source (file + heading/line, or pdf + page) | ✅ / ❌ / unverified`.

### 2b. Linux cross-check

Do this when the patch parses or relies on something the kernel also handles: an ACPI table or method, UEFI variable or runtime service, SMBIOS type, TPM log, or a sysfs/procfs/ioctl interface fwts reads. Otherwise mark it N/A.

```bash
L=${LINUX_REPO:-~/work/linux}; git -C "$L" log -1 --format='%h %s'
git -C "$L" grep -n '<term>' -- <paths from spec-map.md "Linux cross-reference">
```

Compare:
- struct layouts and field names (`include/acpi/actbl*.h` is the same ACPICA code as fwts)
- which revisions, lengths and flags Linux accepts or rejects, and what it does with the field
- the exact sysfs/procfs path, format and units fwts reads (`Documentation/ABI/`)
- recent kernel fixes or quirks for the same issue (`git -C "$L" log --oneline -S'<term>' -- <path>`); use `~/work/linux-next` if the patch cites newer code

The spec is authoritative; Linux shows real-world handling. Linux-only evidence can't make a "must" violation, but a check that fails firmware Linux accepts (or passes firmware Linux rejects) needs a justification in the patch. Add rows to the claims table with source `linux:<path>:<line> @ <sha8>`.

### 2c. Code and logic

Walk the **Step 2** items of `references/review-checklist.md`. Pay particular attention to:
- format specifiers against types
- bounds and length checks before every read
- the logged field being the field checked
- unchecked returns
- leaks on error paths
- false PASS from error paths
- `FWTS_ERROR` (could not run) vs `fwts_failed()` (firmware bug)
- pass/fail decided on emulated-region values (PCC/FFH/EC handlers in libfwtsacpica): the result must not depend on fake values
- generic-test behaviour changes affecting other platforms
- `FWTS_FLAG_ROOT_PRIV`

Before a correctness finding can change the verdict, show **who is affected, what happened at BASE, and what happens at HEAD**. Use the merge base if the branches diverged. A code trace or fixture output is sufficient; no intermediate builds are needed. Identify a supported use the patch breaks or worsens, or a new behavior it promises but does not deliver. An input may have been unsupported at BASE.

Put unchanged bugs, optional improvements, and compatibility concerns without an identified support commitment or affected supported caller under **Non-blocking follow-ups**. For example, recognizing a new target name does not make an unchanged diagnostic a merge objection; mapping that name to the wrong target does. A checklist ❌ records an observation, not an automatic reason to reject the patch.

## Step 3: build and test

Read `$WORK/logs/build_test.out` once the async `build_test.sh` job from Setup has finished (you get a completion notification; then `read_bash` its shellId). Lines:
- `MERGE_BASE=<sha>`: BASE isn't an ancestor of HEAD; diffs, cppcheck and fixtures used the merge base.
- `gcc <sha8>: PASS | FAIL: <first error>`: one result for the final HEAD with all patches applied; log `logs/build-<head8>.log`. Intermediate commits are reviewed but not built.
- `make check: PASS (TOTAL: …) | FAIL (…) <failing tests> | SKIP (head build failed)`: at HEAD; `logs/make-check.log`.
- `clang: …` and `cppcheck: N new | N/A (no .c changes)`: `SKIP (… not installed)` is **not** a failure; list the SKIPs in the report. New cppcheck warnings (changed non-ACPICA `.c` files, base vs head) are in `logs/cppcheck-new.txt`.
- `fixtures: N run, N changed vs base, N differ from expected`, then only the rows worth reading: `fwts-test/<t>/test-N.sh [not in TESTS] (<dump>): base[<summary>] head[<summary>] diff=<base-vs-head lines> exp=<head-vs-expected-.log lines | n/a>`, `no-summary`, or `dump file missing`; then a count line (tests without fixture coverage, klog-style ones covered by make check, unchanged). All rows: `logs/fixtures.txt`; outputs: `logs/fx-{base,head}-<tag>.log`.
- `regression checks:` then `none` or lines from `logs/regression.txt`: `NOT-IN-TESTS`, `OPTION-NO-MANPAGE`, `OPTION-NO-ARG-HELP`, `NO-FWTS-TEST-CHANGE (advisory)`.
- `matrix: …/logs/matrix.tsv` (commit, subject, gcc, clang, make_check, cppcheck_new, fixtures; exactly one row for the final HEAD, including when HEAD is a merge commit).

Interpret:
- any gcc FAIL or `make check` FAIL → **Blocking**
- cppcheck new warnings → triage each against the code
- `diff>0` → explain the output change; require the expected `.log` files to be updated in the series
- `exp>0` on a fixture in TESTS → the series must update its expected `.log`
- `exp>0` on a `[not in TESTS]` fixture with `diff=0` → pre-existing upstream issue, not the patch's fault (mention at most as info)
- `no-summary` → the test produced no result line on that dump: investigate
- `NOT-IN-TESTS`, `OPTION-NO-*` → **Should fix** (check the option heuristic really hit a new fwts option)
- `NO-FWTS-TEST-CHANGE (advisory)` → for a fix or new parser, identify what a feasible fixture would catch. Cite any applicable test requirement; otherwise suggest the fixture as a non-blocking follow-up. A missing optional test is not evidence that the code is wrong. N/A if there is no relevant fixture.

Walk the **Step 3** items of `references/review-checklist.md`.

## Verdict

Combine the findings of all three steps:
- **Request changes**: any Blocking finding (including a failed gcc build or `make check`), or a correctness Should-fix with the patch impact shown (Step 2c)
- **Approve with nits**: only non-blocking findings about the patch remain
- **Approve**: no findings about the patch. Non-blocking follow-ups alone do not change the verdict or the finding counts.

## Outputs: draft, show, then ask

Draft both files in `$WORK/out/` (not in `~/work/fwts-reviews/`):

```bash
mkdir -p "$WORK/out"
```

`report.md`:

```
# fwts review: <ID> — <title/subject>
Input: <url or range> | Base: <sha8> | Head: <sha8> | Author: <name> | Date: <today>
## Verdict: <Approve | Approve with nits | Request changes>
## Summary            (2-4 sentences)
## Blocking           (- path:line — issue — why)
## Should fix         (for correctness: supported use | BASE → HEAD | consequence)
## Nits
## Non-blocking follow-ups  (separate from findings; omit if none)
## Step 1: style, format, typos  (style_check rule counts after triage; "typo check skipped" if it was)
## Step 2: patch, code and logic
### Spec & Linux verification  (| claim | source | result |; first line: the local spec files/versions and the Linux tree sha used)
### Specs to update   (missing/outdated documents for ~/CloudStation/Document/, or "none")
## Step 3: build and test  (matrix from logs/matrix.tsv; note SKIPs)
## Checklist          (every item from review-checklist.md, by step: ✅/❌/N/A)
```

`reply.md`:
- **GitHub** (KIND=pr): a review body (verdict and summary, then numbered points), then `### Inline comments` with lines of the form `path:line — comment`, ready to paste.
- **Mailing list** (KIND=ml, and KIND=local unless the user says it's for a PR): plain text, no markdown. Quote the relevant diff lines with `> ` and put each comment below its quote. End with `Acked-by: Ivan Hu <ivan.hu@canonical.com>` **only** for Approve or Approve with nits.

Tone: concise, specific, cite `file:line` and the spec section, and suggest the fix.

**Show** both files on screen: print `$WORK/out/report.md` and then `$WORK/out/reply.md` in full in your response (not only in tool output). Don't write anything to `~/work/fwts-reviews/` yet.

**Ask** with `ask_user`: one single-choice field, "What should I do with this review?", with these options (default "Save to md"):
- `Save to md`
- `Reply`: for KIND=pr, post the review on GitHub; for KIND=ml or local, nothing is sent, and the plain-text reply shown above is the one to paste
- `Both`
- `Neither`

The user may also ask for edits in free text: apply them to the drafts, show the changed parts, and ask again.

**Save** (Save to md or Both):

```bash
mkdir -p ~/work/fwts-reviews/$ID && cp "$WORK/out/report.md" "$WORK/out/reply.md" ~/work/fwts-reviews/$ID/ && cp -r "$WORK/logs" ~/work/fwts-reviews/$ID/
```

**Reply** (Reply or Both, KIND=pr only). First check the payload, then post:

```bash
PR=${ID%%-*}; PR=${PR#pr}
python3 $S/post_review.py --pr $PR --commit $HEAD --verdict "<verdict>" --dry-run "$WORK/out/reply.md"
python3 $S/post_review.py --pr $PR --commit $HEAD --verdict "<verdict>" "$WORK/out/reply.md"
```

The review event follows the verdict: Request changes → REQUEST_CHANGES, Approve or Approve with nits → APPROVE. Inline comments become line comments on the PR. If GitHub rejects them (the line is not in the diff), the script re-posts with them folded into the body; if it rejects APPROVE or REQUEST_CHANGES (for example on your own PR), it re-posts as COMMENT. Expect `POSTED=<url>`, and report any `NOTE:` line. Inline `path:line` must be the line number in the file at `$HEAD`.

## Cleanup (always, after build_test.sh has finished)

```bash
~/.copilot/skills/fwts-review/scripts/fetch.sh --cleanup <ID>
```

Run cleanup only after the save/reply step (it deletes `$WORK/out`). Expect `CLEANED=<ID>`. Tell the user the verdict, the counts (blocking, should-fix, nits) and what was done: the saved paths and/or the posted review URL. If "Specs to update" is not empty, end with: `Please update these specs in ~/CloudStation/Document/: …`.
