---
type: Decision
title: Format staleness by stamps
description: Each format build writes a stamp (engine size and mtime, fmttriggers revisions, hyphenation hash); after every transaction mtx deletes formats whose stamp differs or is missing, and mtx doctor reports them.
tags: [decision, formats, fmtutil, staleness]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-10T15:30:00Z }
verified:
  - { by: process:cargo-test, at: 2026-12-10T15:20:00Z }
---

# Context

PLAN.md §5.7 asks for a stamp next to each format: engine build, revisions of its
`fmttriggers=` packages, hash of the hyphenation set; when any changes, delete the format
and let it rebuild lazily. Until now mtx deleted formats when a transaction changed one
of their trigger packages, and *all* formats whenever the hyphenation files were
rewritten, which `mtx repair` and `mtx regen` always do (every repair rebuilt every
format). A format left over from a crash between install and deletion stayed stale.

# Decision

- `formats::mkfmt` writes `<format>.stamp` next to the format it builds (for example
  `texmf-var/web2c/pdftex/pdflatex.fmt.stamp`):
  `engine pdftex <size> <mtime ns>`, one `trigger <pkg> r<rev>` line per `fmttriggers`
  package (`-` if not installed), `hyphenation <sha256 of language.dat, .def, .dat.lua>`.
- After every transaction (`install::apply_regen`, used by installs, removals, repair,
  regen and bootstrap; an install or removal with nothing to regenerate calls
  `install::invalidate_installed_formats` itself) `formats::stale` compares each built
  format of the installed `AddFormat` packages with its current stamp; a missing or
  different stamp deletes the format with its log and stamp. kpathsea's `mktexfmt`
  rebuilds it on next use.
- `mtx doctor` warns about out-of-date formats; `install-binaries` still deletes all
  formats (custom ones too), now with their stamps.

# Consequences

- Rewriting identical hyphenation files keeps the formats: `mtx repair` no longer
  rebuilds every format (checked 2026-10-08 in a scratch root).
- Formats built before stamps count as stale once: the first repair or install after
  updating mtx deletes them, and they rebuild on next use (a few seconds each).
- A trigger package with a CTAN overlay gets ` ctan@<install time>` on its line
  ([decision 0019](/decisions/0019-ctan-overlay.md)), so installing or dropping an
  overlay rebuilds the formats that read it; stamps without overlays are unchanged.
- Until 2026-12-10 installs checked stamps only inside `apply_regen`, which runs when a
  package of the transaction writes configuration (`AddFormat`, maps, hyphenation). A
  trigger package such as `l3kernel` writes none, so a deferred upgrade of it alone
  ([decision 0018](/decisions/0018-upgrades-around-compiles.md)) kept `pdflatex.fmt` built
  against the old revision, and every pdfLaTeX run then stopped in `expl3.sty` with
  "Mismatched LaTeX support files detected … The L3 programming layer in the LaTeX format
  is dated 2026-09-09, but in your TeX tree the files require at least 2026-12-02" (seen
  in the real installation). Test `upgrading_only_a_trigger_invalidates_its_format`
  (package `fmt-x` in the test repository, triggered by `baz`) covers it; checked end to
  end in a scratch root, where mtx `85487e7df` kept a stale stamped format after an
  install and the fixed build deleted it.
