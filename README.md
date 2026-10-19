# 8-bit Carry-Skip Multiplier — Electric VLSI, DRC/LVS-clean

An 8×8-bit unsigned **Carry-Skip Multiplier (CSM)**, built bottom-up from hand-sized transistors to a
Manhattan, 0.5λ-grid layout, in **Electric VLSI 9.08.1**, MOSIS SUBM design rules (`mocmos` technology,
λ = 11 nm). Every cell — inverter, NAND2, AND2, carry adder, sum adder, full adder, and the CSM array
itself — is **DRC-clean and LVS(NCC)-clean**.

This repository is the non-pipelined half of the project. The pipelined version (same CSM core plus a
custom D flip-flop and a cut-row pipeline register) is a separate repository:
**[csm-pipelined-vlsi-design](../csm-pipelined-vlsi-design)**.

## Why this exists, and how it was built: LLM-driven circuit design automation

This project is also an experiment in using an LLM (Claude, via Claude Code) as the designer of a real
transistor-level layout, not just as a code-writing assistant. Everything here — netlists, schematics,
transistor sizing, and hand-routed Manhattan layout — was produced by directing Claude against Electric's
own headless DRC and LVS (NCC) engines, run from the shell, with no manual layout editing.

**The loop that was used, end to end:**

1. **Give Claude the design rules up front.** Electric's MOSIS SUBM `mocmos` rule deck (minimum width,
   spacing, notch, enclosure, well rules) was the ground truth. Claude was pointed at Electric's own
   `Quick.checkDesignRules` and `Ncc.compare` APIs, invoked headlessly:
   ```
   java -cp electric.jar:bsh.jar com.sun.electric.Main -batch -s drc_script.bsh
   ```
   (see `tools/run_electric_drc.sh` and `tools/run_electric_ncc.sh`). This means every layout claim below
   is checked by the real tool Electric uses internally, not by a hand-written approximation of the rules.

2. **Generate a candidate layout programmatically.** Rather than clicking cells into place, Claude wrote
   Python generators (`tools/gen_csm_lay.py`, `tools/gen_csm_lay3.py`) that read the JELIB netlist
   (schematic cell), place instances on a 0.5λ grid, and route every net with Metal-1/2/3 contact stacks —
   the same approach as placing standard cells and routing channels by hand, just scripted.

3. **Run DRC, read the error log, fix the generator, repeat.** The first full-array layouts were far from
   clean — single runs logged **thousands of DRC violations** (one early attempt on the un-pipelined CSM
   array alone reported **6,404 errors**; cumulative violations across early full-adder/NAND/inverter
   placement experiments ran well past that before the rules below were nailed down). Each run's error log
   was fed back to Claude, which inspected the *specific* violated rule (not just the count), formed a
   hypothesis, changed the generator, and re-ran DRC. This is the "~9,000 errors" the project went through
   before convergence — almost all of them collapsed into a handful of root causes once identified:

   - **Phantom notch errors from unrotated adjacency.** Electric's DRC flagged hundreds of spurious
     `Notch` errors whenever two `full_adder` (or `sum_adder`/`carry_adder`) instances overlapped in x
     while unrotated. Rotating every full adder **90° (`RRR`)** and placing them side by side, instead of
     end to end, made the same geometry DRC-clean. This single rule eliminated the majority of the error
     count.
   - **Row-order sensitivity.** A NAND row placed *above* the full-adder row (or a NAND+inverter row on
     the same side) re-triggered phantom notches; NAND below the FA row and the inverter row above it did
     not. The floorplan order (NAND row → full-adder row, rotated → inverter row) was learned this way,
     not assumed.
   - **Contact-to-contact spacing on the signal risers.** A Metal-1→Metal-2 contact and a Metal-2→Metal-3
     contact stacked 5–9λ apart produced `Notch` violations — Electric's spacing rule needs stacked pads to
     either touch (gap 0) or clear by ≥10λ, nothing in between. Metal-4 lane arcs needed an explicit width
     field, or their contact pads left a 0.5λ notch.
   - **Do not touch the library cells.** Re-sizing arc widths inside the primitive cells to "normalize"
     them did not fix anything and silently broke the sum adder's internal wiring; the fix always had to be
     in how cells were *placed and routed*, never in editing a verified cell.
   - **JELIB format gotchas** that caused the library to fail to *load* at all (and thus to DRC as if the
     cell were empty, a false "0 errors"): arc names like `net@4b` are invalid (`net@<integer>` only),
     `Off-Page` nodes need exactly four empty fields after their y-coordinate, and a cell header line must
     not end in `||`.

4. **Turn the surviving rules into a reusable floorplan policy**, not a one-off fix. Once the above was
   understood, the generator encoded it directly: full adders always `RRR`-rotated and placed in one row;
   NAND row below, inverter row above; every signal escapes its port with a DRC-safe contact stack found by
   exhaustive local search (`tools/escape_search.py`) before being routed on Metal-3/Metal-4 lanes; power
   rails are chained port-to-port along each row and strapped vertically. The same policy is what makes the
   CSM array (56 full adders, 64 NAND2 partial-product gates, 44 inverters) come out DRC-clean on the first
   DRC run of the *final* generator, even though no single piece of the geometry was placed by hand.

5. **Verify, not just "did DRC pass".** Besides Electric's own DRC, every layout is checked against the
   schematic with Electric's NCC (`Ncc.compare`, flat network comparison) so a 0-error DRC run can't hide a
   wiring mistake that happens to be geometrically legal. `tools/verify_csm_lay.py` is a second,
   independent LVS-lite + spacing checker written from scratch (not using Electric) as a cross-check.

The practical result: the design rules Claude converged on (rotation policy, floorplan order, contact
spacing, routing-layer discipline) are recorded as a standing "Manhattan ruleset" and reused as-is for
every new cell, including the compact pipelined flip-flop and the pipelined CSM in the companion repo —
no DRC rule had to be relearned there.

## Results

All numbers below are from Electric's own `Quick.checkDesignRules` (DRC) and `Ncc.compare` (LVS/NCC, flat
network comparison) run headlessly against `layout/DICD_csm.jelib`.

| Cell | Transistor sizing (L = 2λ) | Layout bounding box (λ × λ) | DRC errors | NCC (schematic ↔ layout) |
|---|---|---|---|---|
| `inverter` | Wn = 4λ, Wp = 8λ | 39.5 × 65 | 0 | match |
| `nand` (NAND2) | Wn = 4λ, Wp = 8λ | 54 × 65 | 0 | match |
| `AND2` (NAND2 + inverter stage) | as above | 126.5 × 66 | 0 | match |
| `carry_adder` | Wn = 8λ, Wp = 16λ | 253 × 64.5 | 0 | match |
| `sum_adder` | Wn = 24λ (6λ on the small internal devices), Wp = 48λ (12λ) | 362 × 65.5 | 0 | match |
| `full_adder` (sum + carry + inverter) | as above | 762.5 × 66 | 0 | match |
| `CSM` (8×8 unsigned array) | 56 full adders, 64 NAND2 partial-product gates, 44 inverters | **7081.5 × 1493.5** | **0** | **match** |
| `CSM_1layer` (single-level reference variant) | — | 1464.5 × 1367.5 | 0 | match |

λ = 11 nm, so the full CSM array is about 77.9 µm × 16.4 µm.

Functional simulation (SPICE export from Electric, verified with ngspice; see `sim/`) exercises the full
256-row truth table (A, B = 0…255) plus 16 corner-case vectors, a worst-case critical-path deck, and an
A=0x10,B=0x10 sanity case. `sim/csm_table.txt` / `sim/csm_table_*.csv` are the extracted truth-table
results, generated by `tools/csm_truth_table.py` from the simulation logs.

A full third-party independent check (grid/Manhattan legality, LVS-lite net matching, routing-layer
spacing) is in `docs/verify_csm_lay.txt` (`ERRORS: 0`, "schematic and layout nets MATCH").

## Repository layout

```
layout/DICD_csm.jelib     Electric library: icon/schematic/layout views for every cell above
                            (split from the project's full library; the pipelined dff/csm_pipelined
                             cells live only in the companion repo)
docs/csm_layout.png        Rendered CSM layout
docs/verify_csm_lay.txt    Independent LVS-lite + spacing verification report
sim/*.ctl                  LTspice-format simulation decks (truth table, corner cases, critical path,
                            toggle tests on A/B/Cin of the full adder)
sim/csm_table*.{txt,csv}   Extracted truth-table results
tools/                     The generators and checkers described above
  gen_csm_lay.py             CSM array layout generator (netlist -> placed, routed JELIB)
  gen_csm_lay3.py            Compact / lane-packed variant of the same generator
  escape_search.py           Exhaustive DRC-safe port-escape search (contact stack placement)
  check_cell_clearance.py    Pre-DRC clearance estimate between added routing and cell geometry
  verify_csm_lay.py          Independent LVS-lite + Manhattan/spacing checker (no Electric dependency)
  make_layout.py             Driver: regenerate -> self-check -> Electric DRC -> Electric NCC
  run_electric_drc.sh        Headless Electric DRC runner (Quick.checkDesignRules)
  run_electric_ncc.sh        Headless Electric NCC runner (Ncc.compare)
  analyze_drc.py             DRC-log summarizer used while iterating on the generator
  render_csm_lay.py          PNG rendering of a generated layout
  csm_table.py / csm_truth_table.py   Build the truth-table report from simulation logs
```

## Reproducing the results

Requires Electric VLSI 9.08.1 (`electric-9.08.1.jar`) and a BeanShell 2.0b6 jar (`tools/bsh-2.0b6.jar`,
fetched automatically by the scripts below if missing). Set `J=/path/to/electric-9.08.1.jar` or edit the
path at the top of the two shell scripts.

```bash
# Design-rule check (Electric's own checker)
tools/run_electric_drc.sh layout/DICD_csm.jelib 'CSM{lay}' /tmp/drc.txt

# Layout-vs-schematic (Electric's own NCC)
tools/run_electric_ncc.sh layout/DICD_csm.jelib CSM /tmp/ncc.txt

# Independent cross-check (no Electric needed)
python3 tools/verify_csm_lay.py layout/DICD_csm.jelib
```

Simulation decks under `sim/` are LTspice-format `.ctl`/`.spi`; they were also verified with `ngspice`
during development (`brew install ngspice`) since LTspice's CLI does not run headlessly on this machine.
