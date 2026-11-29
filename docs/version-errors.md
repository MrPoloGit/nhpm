# nhpm: Version-specific build/runtime errors

A running note of errors seen building or running specific NetHack versions through nhpm
that come from the NetHack source itself (or the user's toolchain), not from nhpm's own code
-- so there's nothing to fix in nhpm, but it's worth writing down what the error means and
whether it's safe to ignore. See [features.md](features.md) section 10.6 for the build
recipes these errors show up under, and [nhpm-plan.md](nhpm-plan.md) for the overall plan.

Each entry: which versions it affects, the exact error text, the root cause, and whether it
actually breaks the build or is just noise.

---

## `troff:tmac.n:762: error: cannot load font 'S' for emboldening`

**Affects:** every vanilla version checked so far (3.4.3, 3.6.7, 5.0.0 all carry the same
`doc/tmac.n` line at the same line number) when built with a modern GNU groff (seen with
1.23.0). Comes from the `Guidebook` build step (`nethack-*` recipes' `make all`/`make
install`, or a manual `make Guidebook` / the raw pipeline in `doc/Makefile`'s `GUIDECMD`).

**Root cause:** `doc/tmac.n:762` has `.bd S 3 3`, a classic-troff request to embolden
NetHack's "Special" (symbol) font by widening strokes -- a simulated-bold trick for devices
with no real bold variant. Modern groff dropped the `S` font entirely from its plain-text
output devices (`ascii`, `latin1`, `utf8` all ship only `R`/`I`/`B`/`BI`; `S` only still
exists for `devps`, where it maps to the real PostScript Symbol font). `-Tascii` is what
every built-in recipe's `GUIDECMD` uses, so `.bd S 3 3` has no font to act on and troff
reports it.

**Impact: harmless.** `doc/Makefile`'s `Guidebook` rule already runs this with a leading
`-` (`-$(GUIDECMD) > Guidebook`), so `make` ignores the exit status and the build keeps
going. troff itself treats it as a non-fatal request error and finishes the document anyway
-- a built `Guidebook` was checked end to end (7854 lines, correct trailing page footer) with
this error still printing to stderr. Nothing in the plain-ASCII Guidebook text actually uses
the Special font, so no content is lost either way.

**Optional fix** if the stderr noise is unwanted, in the instance's own source copy (not
nhpm's repo): comment out the line in `src/doc/tmac.n`:

```
.\" .bd S 3 3				\" embolden special font chars if B
```

This is a one-off edit to that instance's working copy; nhpm's own `capture`/`mkpatch` flow
(features.md section 12) can turn it into a small patch if it should survive a rebuild or
carry over to other instances.

---

## `error: conflicting types for 'srandom'`

**Affects:** 3.2.0-3.2.3 (all four checked), with `nethack-3.4-unix`'s exact recipe commands
(`sh sys/unix/setup.sh`, then `make all CC='cc -std=gnu89 -DLINUX' WINTTYLIB=-lncurses
CHOWN=true CHGRP=true`).

**Root cause:** `include/system.h` declares `int srandom(unsigned int)`; glibc's
`<stdlib.h>` declares it `void srandom(unsigned int)`. A genuine return-type mismatch, not a
C-standard-strictness one, so `-std=gnu89` (which fixes the *empty-parameter* externs
elsewhere in the same header, 10.6) does nothing for it -- `monst.c` fails to compile.

**Impact: the build never completes.** No workaround via recipe flags; fixing it for real
means patching `system.h`'s own declaration, which a *build recipe* (shell commands only,
10.6) isn't the right layer for. `suggest_recipe()` (scr_instances.c) defaults these to
`custom` rather than claiming a recipe that doesn't work.

---

## `error: conflicting types for 'tparm'` (3.3.0 only)

**Affects:** exactly 3.3.0 -- not 3.3.1, with the same `nethack-3.4-unix` recipe commands.

**Root cause:** `win/tty/termcap.c`'s `extern char *tparm();` (an empty-parameter-list
declaration that conflicts with `curses.h`'s real variadic one) is guarded by `#ifndef LINUX`
in 3.3.1 onward -- the same guard 10.6 already describes `-DLINUX` satisfying for
3.3.1-3.4.3 -- but 3.3.0's `termcap.c` has no guard at all, so `-DLINUX` has nothing to
suppress and the conflict fires unconditionally.

**Impact: the build never completes**, same as the `srandom` entry above: `custom` is
`suggest_recipe()`'s default for 3.3.0, unlike 3.3.1.

---

## 3.1.x's `setup.sh` needs a different working directory

**Affects:** 3.1.0-3.1.3. `nethack-3.4-unix`'s `sh sys/unix/setup.sh` (run with `src/` as the
working directory, i.e. invoked as a path from the top) fails immediately: `cp: cannot stat
'Makefile.top': No such file or directory`, then `make: *** No rule to make target 'all'`.

**Root cause:** these releases' `setup.sh` assumes it's *run from inside* `sys/unix/` (plain
`cp Makefile.top ../../Makefile`, no path prefix) -- the `if [ -f sys/unix/Makefile.top ];
then cd sys/unix; fi` compatibility shim that lets it be invoked as `sh sys/unix/setup.sh`
from the top level, the way every nhpm recipe does it, was only added starting in 3.2.0.

**Impact: no built-in recipe can run as-is.** `run_unix_recipe()` (build.c) always invokes
`setup.sh` with `src/` as the cwd; supporting 3.1.x would need a different invocation this
version actually uses, not just a flag -- `custom` (`cd sys/unix && sh setup.sh && cd ../..
&& make all ...`) covers it today.

---

## 3.0.x has no `setup.sh` at all

**Affects:** 3.0.0-3.0.10. There's no `sys/unix/` directory in this era; the top level has
`Install.unix` (a shell script) and `Makefile.top` instead, a different and older build
convention than every later version covered above.

**Impact: genuinely unexplored.** `include/patchlevel.h` also predates `VERSION_MAJOR`/
`VERSION_MINOR` (file-formats.md's `ver_read_patchlevel()` falls back to the known-version
catalog's own hint for these, 9.3) -- consistent with 3.0.x being old enough that build and
even version-reporting conventions used later don't apply yet. No recipe has been attempted;
`custom` is the only option in `suggest_recipe()`.

---
