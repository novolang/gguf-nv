# Changelog

Every published version, newest first.  This file is on the publish
allow-list, so it travels with the package: it is the only thing a
consumer deciding whether to upgrade can read.

## 0.1.1 — 2026-11-29

### Changed

- The 32-bit floats of the metadata are read and written with `float.from_bits32` and `float.to_bits32`, and the signed integers are read with `bits.sign_extend`.  The private `wide32`, `f32_bits` and `sign_extend` are gone, 60 lines.  No signature of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.0 — 2026-10-12

The bodies.  All one hundred and sixty-seven `todo()`s are gone, across
the nine modules, and the release is the first one that reads a GGUF
rather than describing one.

- **The reader is exact-ask.**  `ggufread.need` names the bytes the
  reader is short of — never a round number, never the whole index —
  and `offer` refuses an answer that is not what was asked for, so a
  host that answered with more or less is stopped at the boundary
  rather than at the offset it has already mis-read.  The three
  truncation pins in `tests/gguf_edge_tests.nv` measure the asking:
  a file that stops mid-header, mid-metadata and mid-tensor-directory
  is refused at the offset the item's own length fields made knowable.
- **Every length is refused on the NUMBER, before the bytes are asked
  for.**  A key length of 2^62 or a string length of 2^63 is a fault
  that names the count; a reader that believed one would ask its host
  for a buffer no machine has, and the test that says so is the one a
  happy-path suite never reaches.
- **The alignment is three-valued and is what moves the tensors.**  A
  file that says nothing uses 32, a file that says a power of two is
  read at it, and anything else is refused.  The pin in the edge suite
  reads one fixture twice — as 64 and as 32 — and asserts the
  absolute ranges that differ because of it: the offsets in the
  tensor-info table are relative to the padded end of the header, and
  a reader that answered the directory's number instead would put
  this file's first tensor 64 bytes early.
- **The four commonest block arithmetic is pinned end to end**: F32 4
  bytes, F16 2, Q4_0 18 over 32 weights, Q8_0 34 over 32 — as the
  field sums they are, for a rank-1 and a ragged rank-2 tensor, and
  read back out of a file by `tensor_range`.  The other twenty-seven
  types carry their `ggml-common.h` field sums from the interface
  release.

### Added

- `GgufReader.pending: Bytes` — the bytes of the item being walked that
  have already been offered.  The format records no table length, so an
  item's size is known only once its length fields have been read; a
  reader that could not hold part of one would have to ask for a whole
  item at a time, which is an ask a sequential source cannot take back.
  The field is public, like the rest of the state, and empty between
  items.
- `tests/gguf_edge_tests.nv` — seven cases the three API suites have no
  natural place for: the truncations, the two enormous length claims,
  a value type outside the thirteen, the three readings of the
  alignment, the layout check against a short file, and the block
  arithmetic read out of a fixture assembled field by field.  The
  fixture is assembled in the suite and never through `ggufwrite`: a
  fixture the writer produced would agree with the reader by
  construction, and every case here is about bytes from somewhere else.
- `tests/ggufgrid_tests.nv` — nine cases over the far side of the three
  closed sets the API suites only sample: every one of the thirty-one
  GGML types through its code and through its name, every one of the
  thirteen value types through `value_kind`, every one of the fifteen
  faults through its stage, and the miss arm of each getter.  Every
  count in the file is one of the format's own — thirty-one types, five
  withdrawn codes, six K-quants, nine IQ types, thirteen value types of
  which eight are integers and two are never written — so a table that
  lost a row is a failed assertion rather than a smaller grid.
- `tests/ggufwire_tests.nv` — fifteen cases on the three things no other
  suite reaches: the widths only version 1 and only the narrow value
  types use (read and written), the counts a file declares but a writer
  cannot produce, and the answers `ggufread` gives when its own state
  value is spelled by hand.  Its fixtures are laid out field by field
  and never through `ggufwrite`, so a defect the reader and the writer
  share cannot hide behind a round trip.
- **The hostile counts are the package's security property**, and they
  are pinned in that suite: a tensor name of 2^40 bytes, a dimension and
  an offset with their top bits set, a UINT64 that does not fit, an
  array of 2^63 items and an array of 2^40 four-byte ones.  Each is
  refused out of a fixture a few dozen bytes long, and the evidence is
  the size — the ask one of these would produce wants a gigabyte out of
  a 64-byte image, so a test that passes has proved the refusal came
  before the ask rather than after an allocation.

### Changed

- `novo.toml`: version `0.0.2` → `0.1.0`, stability `draft` →
  `experimental`, and the toolchain floor `>= 0.8.9` → `>= 0.20.2`.  The
  old floor was the stub's and was never true of a body.  The new one is
  the toolchain the package was actually verified on, which is why it is
  not `>= 0.20.3`: that release's leak fix was seen on the development
  build, but the workarounds listed below are what this package ships,
  and raising a floor is a separate decision from implementing bodies.
- `README.md`: the "Status: NOT IMPLEMENTED — interface only" paragraph
  and the whole implementation-status table are gone, and the paragraph
  that promised a `gguf-py` comparison "with the bodies" now says the
  bytes in the suites are assembled from the field definitions and that
  no generated run is checked in.  The suite that compares this package
  against `gguf-py` over real checkpoints is still the comparison the
  package wants and does not have.
- `ggufwrite.write_into(w, var into: Bytes, room)` — the buffer is now
  `var`.  The writer fills the caller's buffer by writing through it,
  and without `var` the writes stayed in the callee, so the function
  answered the byte count of a buffer the caller never saw change.
  This is an interface change on a `0.0.x` release's signature, which
  is what `0.1.0` is for.
- `ggufread.table_stage`'s window is the reader's own `pending` rather
  than a second copy of it beside the reader in the answer.  Carrying
  the same cell twice leaked one object per metadata entry: every
  verdict green and `the run leaked`, exit 23.  The reduction for that
  shape is still outstanding, so there is **no filing** and nothing to
  revert — the comment at the site says so, and a minimal attempt
  outside the package (a struct field and a tuple element naming one
  `Bytes`, destructured in a loop) does not reproduce it.
- `ggufread.kv_taken` resolves `general.alignment` and refuses the file
  **before** it slices the rest of the item, rather than after.  The
  slice is a heap local the tail moves into the answer, and it was live
  at the `!` that answers the fault, so one object per refused file was
  stranded — every verdict green and `the run leaked`, exit 23.  That is
  the shape of the next bullet: with the two lines back in their old
  order the leak returns on 0.20.2 and is gone on the 0.20.3 build,
  which is that filing's signature.
- `ggufread.kv_at` reads the value before it allocates the key's `Str`,
  and `ggufread.tensor_at` builds the entry's name after its last check
  — the opposite of the order the file is laid out in.  Same cause:
  a heap local whose last use the tail moves into the answer is not
  released when an earlier branch leaves the function, so the hostile
  fixtures in `tests/ggufwire_tests.nv` leaked one `Str` per refusal
  with every verdict green and exit 23.  Filed as `memory-perceus/
  an-early-return-skips-the-release-of-a-call-bound-local-the-tail-moves`
  (fixed_in 0.20.3 — and the manifest floor is `>= 0.20.2`, so the
  ordering stays until that floor rises past the fix, which is what the
  comment at the head of `ggufread` says).  The name-length, dimension
  and offset cases in that suite are the pins that catch a regression.
- The three API suites' `test.assert(x == false)` sites are `not x` now:
  22 of them (`ggufindex_tests.nv` 13, `ggufquant_tests.nv` 7,
  `ggufsurface_tests.nv` 2), which was `novo.lint`'s one finding against
  this package.  All 22 are pre-existing — `git show HEAD:tests/<file> |
  grep -c '== false'` gives the same counts — so this is a sweep over
  the oracle's spelling and not a change to what any assertion means.
  The only other edits to those three suites are three head paragraphs
  the implementation made false — "RED ON PURPOSE: every body under
  `src/` is a `todo()`", and the two "… IS THE ORACLE, and it arrives
  beside this file as a generated run when the bodies land" — reworded
  to say what is now true.  No assertion in the oracle was touched.
- The three leak workarounds above are the measurements a later reader
  should re-test if the leaked-object count ever moves: they are the
  only verdicts this package took that a compiler fix can change.

### Fixed

- **A tensor size that does not fit an Int is a typed fault.** `ggufquant.tensor_bytes`, `row_bytes` and `block_range`, and `ggufinfo.validate`, `tensor_range`, `row_range` and `data_bytes`, multiplied and added file-supplied counts unchecked and trapped on overflow, although `validate` is documented to catch it. They now answer `GgufUnsignedOverflow`; `ggufhdr.align_up` does the same, and `element_count` and `row_count` answer the largest Int for a product that does not fit.

### Known

- **One API assertion is left red.**  `tests/ggufquant_tests.nv:286`
  asserts that a Q4_K tensor of `[11008, 4096]` is refused because
  "11008 is not a multiple of 256 at all".  It is: 11008 = 43 × 256,
  and 43 is a whole number of blocks, so both readings of the
  dimension order size this tensor — 11008 × 16 blocks × 144 bytes and
  4096 × 43 blocks × 144 bytes are both 25,362,432, which is the
  number the case above it asserts for `[4096, 11008]`.  The
  assertion cannot be satisfied by any implementation that computes
  what the format says, so it was left red rather than edited; the
  same situation `cluster-nv` documents.  Everything else in that
  suite passes.
- **The leak check is the compiler's, and the toolchain here is
  0.20.2.**  The four leak sites this package met are the postfix unwrap
  in *both* branches of one `if` expression (filed), the `pending`
  double carry (no reduction, unfiled), and the early-return shape twice
  — `kv_taken` and the two `let`s in `kv_at` and `tensor_at`, both
  worked around and named under **Changed**, with the filing they
  belong to.  The six suites run one at a time under `--isolate` — with
  the leak check on, which is how it was measured — report 60 passing,
  1 failing (the assertion above) and not one `the run leaked` line.
- **`tests/` is six suites and 61 cases**, not the two files of the
  interface release: `gguf_edge_tests.nv`, `ggufgrid_tests.nv` and
  `ggufwire_tests.nv` are additive, and the only edits to the three API
  suites — the release's oracle — are the 22 re-spellings and the three
  reworded head paragraphs recorded above.

This release requires novo 0.23.0 or later.

## 0.0.3 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**, before anyone implements it.  Every signature, every
type and every effect row is published; every body is `todo()`, and the
release is stamped `NOT IMPLEMENTED — interface only`.  Adding this
package works and calling it panics.

- Nine modules and no dependencies.  `ggufread` is the index and the
  reader, `ggufquant` the GGML block layouts, `ggufinfo` the tensor
  table, `ggufmeta` the metadata table, `ggufval` the thirteen value
  types, `ggufhdr` the header and the alignment, `ggufrange` the byte
  range, `ggufwrite` the writer and `gguferr` the fault.
- **The reader asks and the host performs.**  Nothing in GGUF records
  where the metadata table ends, so no caller can be told in advance
  how many bytes the index is.  `ggufread.need` answers a byte range
  and `ggufread.offer` takes it back, four functions and a six-line
  host loop — an mmap, a file descriptor, an HTTP range request or a
  device reading flash, all the same shape.  A 40 GB checkpoint goes
  through it in a few hundred kilobytes of asks.
- **The block layouts are the reason the package exists.**  Every GGML
  type gives its elements-per-block and its bytes-per-block: F32
  through Q8_1, the K-quants, the nine IQ types and the two ternary
  ones, thirty-one in all, with the five withdrawn codes named rather
  than reported as unknown.  A Q4_K tensor of 4096 by 4096 is
  9,437,184 bytes, and nothing else on the grid can tell a caller that.
- **Dequantisation is deliberately elsewhere.**  It lives in `ml`,
  which keeps the kernels and the device dispatch; this package owns
  the layout so both agree on one spelling.  ml's own Q4_K-style
  supergroup is 168 bytes over 256 weights and GGML's `block_q4_K` is
  144 over the same 256 — two different formats with similar names,
  and keeping the file format's numbers in the file format's package
  is what keeps that visible.
- **The byte order comes from the version field, not the magic.**  The
  four characters are `GGUF` in file order in both byte orders; a
  version whose low sixteen bits are zero was read backwards.  The
  reference implementation's own test, copied.
- **A tensor's offset is relative and its range is absolute**, and the
  package keeps both and names which is which — a reader that mixed
  them has a first tensor that is right and a last one that is
  megabytes wrong.
- **`general.file_type` is a hint**; the tensor-info table is the
  authority, and `ggufinfo.type_histogram` is what says a "Q4_K_M"
  file is four quantisations.
- The writer emits the **index only** — header, both tables, padding —
  and never a weight, so changing a chat template on a 40 GB
  checkpoint decodes nothing.
- No `@tier(embedded)` claim, and the README says why rather than
  leaving it as an omission.
- `tests/` holds twenty-three API tests across two files, every one
  red.  The block sizes are asserted as the field sums they are —
  `2 + 2 + 12 + 128 = 144` — so a wrong one is visible as a wrong
  addition; `gguf-py` over real checkpoints becomes a generated run
  beside them when the bodies land.
