# CHANGES — this update

Four files changed - **`app.py`**, **`modelswap.py`**, **`convert.py`**,
**`cur.xlsx`** - and one is new: **`ahri.py`**. `hyb.xlsx` and everything else is
byte-identical to what is deployed.

`kcc_logo.png` and `tolerance_notes.pdf` are **not in this zip** — they were not in
the bundle I was working from. Leave the copies already in the repo alone.

---

## 1. `app.py` — four modes become three

| Before | After |
|---|---|
| Submittal | Submittal — unchanged, still has the model-number checkbox |
| Drawing | Drawing — unchanged |
| Model numbers only (PDF in, PDF out) | **Model numbers only — text in, text out, no PDF** |
| Hybrid 69 to Rev5 lookup | folded into the above |

The new mode has a **Direction** radio in the sidebar:

- `39 to 69 (rev5 / rev6 to hybrid)` → `convert.convert_model()`, shows the
  converted number, any ERROR/CHECK flags, and the per-digit audit
- `69 to 39 (hybrid to rev5)` → `reverse.reverse()`, shows the rev5 number, the
  pre-approved ETOs, changed logic and flags — same output as the old lookup tab

Multiple numbers, one per line, work in both directions.

Because the direction is manual, wrong-direction input is caught rather than
misparsed: feeding a 63-digit OABG/OAKG to `39 to 69` says "already a hybrid,
switch the direction", and a 37-digit number to `69 to 39` says the converse. A
digit count that is neither 37 nor 63 is rejected with the count.

`rebrand.convert_models_pdf()` is left in `rebrand.py` — it still works as a CLI,
it is just no longer reachable from the UI.

### Known gap in the new mode
In the PDF path, a rev5 `X` at d31 is resolved by reading the `ERV/HRV:`
description off the same page (see handoff §9). Pasting a bare number gives the
converter nothing to read, so **every `X` unit will hard-ERROR at d34** with
"set d34 by hand". Correct behaviour — it refuses to guess — but unavoidable in
this mode rather than occasional. Not addressed here.

---

## 2. `modelswap.py` — hand-edited (ETO) submittals

Signature unchanged: `swap_models(doc, report)`. No change needed in `rebrand.py`.

Symptom on `Mt_Horeb_Primary_Center_ETO_EDITED.pdf`: of three model numbers, two
were silently skipped and the third was drawn through its own table rule.

Cause: the ETO edits patch characters by white-boxing and retyping them.

1. **`_runs()` rebuilds each visual line before matching.** One number arrived as
   twelve spans on one line with 0.32pt of baseline jitter. Spans are clustered
   on the baseline (`BASELINE_TOL = 1.5`, anchored per line so a drifting
   sequence cannot chain), split into runs on x-gaps, joined, then matched;
   matches map back to the covering spans. `MODEL_RE` cannot match a trailing
   hyphen, so a line ending on a real d40 hyphen has it re-attached before the
   continuation below is looked for.

2. **Near misses warn instead of vanishing.** A `MODEL_RE` hit whose printed
   length is not 37 or 63 now lands in `report["warnings"]`. Scoped to 20–70
   digits (`NEAR_MISS`) to stay quiet on unrelated codes. This is what hid the
   failure: a 30-character fragment matched, failed validation, and was dropped
   with no output at all.

3. **`_visible()` rejects white-on-white drawings** in `_cell_right()` and
   `_rules()`. The retype patches are white-filled and white-stroked, and were
   being read as table geometry — putting the cell's right edge at 515.0 instead
   of 526.6 and the row rule at 98.5 instead of 103.45. The narrow cell is why a
   converted number broke at d30 instead of the d40 hyphen the native rev6 pages
   use: the d40 prefix needs 212.08pt, which fits 217.50 but not 205.90.

4. **Row growth is column-aware and rule-aware.** `_has_room()` compares each
   moving span against what stays put *in the same x-range*, and measures from
   the baseline plus `DESCENDER` rather than the span bbox (a 24pt ETO stamp
   reports 33pt of height, which made the old whole-page minimum refuse every
   move). The tag line and the ETO stamp now move down with the row. If the row
   still cannot grow, the closing rule is a hard clearance limit, so nothing is
   drawn across it. `GROW_SLACK = 1.0` stops a 0.58pt nudge on rows that are
   already tall enough — native two-line rows sit 3.04pt below the last
   baseline, slightly tighter than `RULE_GAP`.

5. **A number that converts to itself leaves its page untouched** and is
   reported as-is, instead of redrawing identical text.

### Verification
- `Mt_Horeb_Primary_Center_ETO_EDITED.pdf`: 1 of 3 found → 3 of 3. Pages 17 and
  27 rewritten, page 7 (identity conversion) untouched, 40 other pages
  pixel-identical.
- `lido_model_number_page.pdf` (cover + 6 product-data pages): old and new both
  find all 6 and every page renders **pixel-identical**. No warnings raised.
- Streamlit `AppTest` over all three modes, both directions, and the four
  rejection paths.
- `Virtua_Mt__Holly.pdf` — **not tested**, file wasn't available.

---

## 3. `cur.xlsx` + `convert.py` — the OAB d31 fault

`'OAB rev 5'!E85` held the integer `0` as the UNIT CONTROLS code. The field is
two positions wide and `OAN rev5` keys the same option `00`, so `desc()` missed
on OAB → `ctl` was the empty string → no keyword test could fire → `d31` fell
through to `X`. Because `X` is a **legal** hybrid code (Special Controls), every
Non-DDC OAB unit shipped a plausible but wrong number, flagged only by a CHECK
with no message in it.

- **`cur.xlsx`**: `E85` is now the text `"00"`, formatted `@` so Excel cannot eat
  the leading zero again. Verified surgical — re-parsing all four codebooks
  before and after shows exactly one key changed and nothing else moved.
- **`convert.py`**: new `desc_miss()` returns a plain-language reason a lookup
  came back empty, naming the code, the book, the block and the codes that book
  does carry. The d31 site now separates the two ways of reaching `X`:
  a description that is present but unmatched stays a **CHECK** (a judgement
  call), while a code missing from the book is an **ERROR** (a workbook fault).
  No more blank flags.

Mt Horeb p17 now converts to `OABG006C3-DAB8G0000-C1ADC1AD3-00B20A010-...`
with only the known d54 CHECK. All six Lido conversions are unchanged.

---

## 4. `ahri.py` + a fourth mode - AHRI model numbers

An AHRI certification number is a pattern, not a unit: `*` is a digit AHRI does
not rate, `[3,8]` is a digit certified either way. AHRI prints the same 37 rev5
digits as Trane, chunked **9-9-10-9** instead of 9-8-20, so an ordinal maps onto
a rev5 digit number by stepping over the d10 and d19 hyphen slots. Any
hyphenation is accepted on input; only the slot count is enforced.

    in    OABE108**-D1B[3,8]G****-**********-[A,B]1*******
    AHRI  OABG009**-DAB[8,7]G****-*********-***[1,2]*A***-******
    full  OABG009**-DAB[8,7]G****-*********-***[1,2]0A0**-***00****-A**00**00-1*A*00000

**AHRI prints only the rated digits** - d1-d7, d11-d15, d34, d36 - and asterisks
everything else whether or not the model number determines it, then stops at d46
(groups of 9-9-9-9-6). That is AHRI policy rather than anything derivable from
the nomenclature, so it lives in `MASK`, derived from five published 69-digit
numbers that agree exactly. The full 63-digit conversion is shown underneath,
since it is what the tool actually worked out.

The mask also decides splitting: a bracket that only moves digits AHRI asterisks
needs no split, because no reader can mis-combine digits that are not printed. In
practice this means splitting is rare - the condenser bracket that forced a split
before now emits one number, since of d14/d44/d61 only d14 is printed.

**No AHRI mapping table**, deliberately - that would be a second thing to keep in
step with the workbooks. The pattern is expanded into concrete rev5 numbers, each
goes through the ordinary `convert_model()`, and the results are collapsed back
into asterisks and brackets by comparing them digit by digit. Two options landing
on the same hybrid digit collapse to one digit for free.

**Correlated brackets are split, not flattened.** One rev5 choice can move
several hybrid digits at once - a condenser bracket spanning air-cooled and
water-cooled moves the outdoor coil, the condenser fan option *and* the coil
fluid type together. Three independent brackets would describe eight machines
when only two exist, so the pattern is emitted as two complete numbers instead,
with a note naming the digit that forced it. Brackets driving a single digit stay
brackets, so the split is surgical.

**Wildcards** are found by a deterministic single-digit sweep (guarantees every
one-digit dependency) plus 250 random full assignments (catches digits that only
move when two wildcards move together). A conversion costs 0.07ms, so the whole
thing runs in well under a second. `SEED` is fixed, so a pattern always gives the
same answer.

**Flags** are filtered to those that hold for every value of every wildcard - a
flag raised by a placeholder digit says nothing about the pattern.

### Verification
Every real rev5 number to hand, regrouped into AHRI 9-9-10-9 form, converts to
**exactly** what `convert_model()` produces directly - 7 of 7, across both
cabinets and both Mt Horeb and Lido. Error paths covered: wrong slot count,
unsupported cabinet, rev6 input, single-option bracket.

### Known limitation
A pattern carrying a literal `X` at rev5 d31 cannot resolve hybrid d34 - the ERV
type normally comes from the submittal page text (handoff §9) and there is no
page here. Three of the Lido units are like this. It raises an ERROR rather than
guessing, same as the text-only mode.

---

## Open items, deliberately not changed

1. **`cur.xlsx`, OAB rev 5, the capacity block (`A16:A22`).** Same class of
   fault as the controls cell: `DIGIT 5, 6, 7 - NORMAL GROSS COOLING CAPACITY
   (MBh)` stores its codes as numbers, so the sub-100 sizes lose their leading
   zero — `0, 36, 48, 60, 72, 84, 96` where `OAN rev5` and the hybrid both pad
   to `000, 036, 048, 060, 072, 084, 096`. The `108`+ rows are fine because
   `str(108)` is already three characters. **Inert today**: both directions do
   arithmetic on those digits rather than a description lookup
   (`convert.py` `tons = round(mbh/12)`, `reverse.py` `tons*12`). It becomes a
   live fault for every 3–8 ton OAB the moment anything reads the description.
   Seven cells, text-formatted, would close it.
2. **`use_container_width`** is deprecated; Streamlit's warning says it was
   slated for removal after 2025-12-31. Two `st.dataframe` and two `st.image`
   calls. The replacement, `width='stretch'`, needs a higher floor than the
   current `streamlit>=1.30` in `requirements.txt`.
3. **`clean=True` on save** rewrites third-party content streams — on the Mt
   Horeb file it changes how two GreenTrol cut-sheet pages render, with no edits
   made. Pre-existing, unrelated to this change, but it contradicts
   `convert_models_pdf`'s docstring claim that untouched pages stay
   byte-for-byte identical.
4. **rev6 `d32` 1 → 4** fires on Lido RTU-6: the page says
   `Building Interface: BACnet`, and the converted number claims BACnet &
   MODBUS. Handoff §16 question 4 is live on real jobs.
5. `PROJECT_HANDOFF_v2.md` is now stale in its mode list (§1) and its
   `modelswap` notes (§3, §13). Not updated here.

---

## `_dev/` — not for the repo

`check_modelswap.py` runs the old and new `modelswap` side by side on a PDF and
reports which pages disagree; `modelswap_old.py` is the currently deployed copy
it compares against. Handy for the next `modelswap` change. Do **not** upload
these to the repo root — a stale `modelswap_old.py` next to `modelswap.py` is
exactly the sort of thing that gets imported by accident.

    python check_modelswap.py Virtua_Mt__Holly.pdf

---

## 5. `d27 = C` — Direct Drive w/VFD (NO PE Damper)   [added after the above]

New rev5 option, in neither `cur.xlsx` codebook. Only offered on an **indoor
WSHP (d4 = F)**, where the exhaust is ducted and so takes no damper.

- **`mapping.py`**: `D27_LATE` — the description plus its two hybrid targets.
- **`convert.py`**: resolved *before* the OAB exhaust-HP column is chosen. That
  ordering matters: `desc()` returns None for `C`, so the old code fell to the
  BELT column and read `E` as 10 HP instead of 1 HP. Now gives hybrid
  **d26 = 1** and **d39 = 0**, and CHECKs if d4 is not F.
- **`reverse.py`**: hybrid d26 = 1 with d39 = 0 on an indoor WSHP → rev5 d27 = C.

`OABF108D3-D1B3G1KM-D3D00AFCKE6B22C0C500` converts to
`OABG009F1-DAB8GJD00-H1ADA1AD3-24B20B030-A01000000-BA1000000-10AM00000`
(d25=A, d26=1, d27,28=AD, d39=0) and round-trips back byte-identical.

### Separately: `Updated_Model_Number_Conversion_2026.xlsx` (the 39→rev6 sheet)

Its only rule for `C` is `MID($A2,3,2)="NF"`, which matches characters 3-4
literally and so fires on **cabinet N only**. A cabinet-B indoor WSHP fails on
four digits at once (25, 26, 27, 39 → `X`); D/K fail on digit 39. A corrected
copy was produced: the B/G gate `OR(27="1","A","B")` gains `,="C"` (88,256
occurrences) and the `"NF"` test becomes cabinet-independent (6,304).

Unfixed in that sheet, flagged not changed: its B/G wheel branch maps `K → AE`,
but OAB d28 `K` is a 140.6 wheel = 14" 60% width = **`AD`**; `AE` is 16".
Neighbouring `J → AB` and `L → AS` are both correct.

---

## 6. rev5 `d11 = F` and `d27` "NO PFM" — from the BOM-tool comparison (2026-12-02)

The Model Number Verification Tracker ran 97 rev5 numbers through this tool and
through the Kinetic BOM tool. On two rev5 digits the BOM tool was right.

### rev5 `d11 = F` (Glycol/Chilled Water Coil) → hybrid `d11 = J`

Was `F` (4-row) with a CHECK, because the hybrid book splits glycol coils four
ways. Every rev5 glycol/CHW coil KCC built is 6-row with Cooney Freeze Block, so
there is one target: **`J`**, no CHECK.

- **`mapping.py`**: `COIL["F"]` is `("J", "ok")`.
- **`convert.py`**: the note on d11 says why it is J.
- **`reverse.py`**: hybrid `J` → rev5 `F`, so the number still round-trips.

`OAND420E4-F000G0LW-J5A00000006000B00000` →
`OAKG035A3-J000GGA00-…` (was `…-F000GGA00-…`).

### rev5 `d27` "Barometric Relief Dampers (NO PFM)" → hybrid `d26 = 0`

OAN `d27 = 8` and OAB `d27 = 9` are dampers with no powered-exhaust motor. No
entry in `MOTOR_TYPE` matched that description, so d26 fell through to `X`
(Special Motor Option) with a CHECK. It is now **`0`** (No Powered Exhaust);
d39 was already `C` (Barometric Relief Dampers).

- **`mapping.py`**: `MOTOR_TYPE` gains `("no pfm", "0", "ok")`.
- **`convert.py`**: if d27 says no motor but rev5 d28 / d29 still name a wheel
  or motor HP, d26 is `0` with a CHECK that says so.
- **`reverse.py`**: hybrid d25 = 0 with d39 = C → rev5 d27 = 8 (OAN) / 9 (OAB).
  It used to come back as `0` (No Powered Exhaust) and lose the dampers.

`OAND420A4-D1B4G0JR-C3E00008006000B00002` →
`OAKG035C3-DAB1GHG00-L1AJ00000-00A00001C-…` (d26 was `X`).

Checked on the tracker's 171 rev5 numbers plus three edge cases, before and
after: only the two d11 = F numbers and the one d27 = 8 number change.

### 69-to-39: hybrid `d31 = 0` → rev5 `d25-26 = 00`

A hybrid number with no controls (d31 = 0) came back with `XX` (Control Special)
at rev5 d25-26 and a "could not rebuild rev5 controls" flag. The reverse lookup
only knew d31 = 1 to 8. **`reverse.py`** now returns `00` (Non DDC -
Electromechanical), which is what the forward conversion turns into d31 = 0.
The 39-to-69 direction was never affected.
