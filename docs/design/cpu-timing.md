# CPU timing and area log -- PA-7100LC core on the DE10-Nano

Target: **64 MHz** (15.625 ns), the real 715/64's clock, on the Cyclone V
5CSEBA6U23I7 with Quartus 17.0.2 Lite. Every fit below is a standalone
project in `scratch/cpu_fmax/` (gitignored; `run.sh <revision>` runs
map + fit + STA and writes `output_files/<rev>.fmax.txt`,
`<rev>.paths.txt`, `<rev>.paths_full.txt`): the CPU alone, every port
registered in a wrapper (`top_seq.sv`, `top_pipe.sv`), virtual pins, the
real device, the same optimisation settings as `HP9K715.qsf`, seed 1, one
clock at 64 MHz, slow 1100 mV 100 C corner. Fmax figures swing by 2-3 MHz
between fits of near-identical RTL (the PowerPC core's experience on the
same device); the paths are what to judge by.

## Fits

| # | Date | Commit / RTL | Top | Fmax | Worst slack | ALMs | Regs | M10K | DSP | Notes |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|
| 1 | 2026-10-07 | 2950b41 `pa_core_seq` (sequential bring-up core) | `top_seq` | **51.6 MHz** | -3.77 ns | 7,314 | 7,511 | 0 | 0 | baseline, section 1 |
| 2 | 2026-10-07 | pipelined `pa_cpu` (uncached fetch and data, no caches/TLB/FPU) | `top_pipe` | **72.5 MHz** | +1.83 ns | 4,849 | 6,179 | 0 | 0 | 64 MHz met; section 2.2 |
| 3 | 2026-10-07 | + 128 KB L2-I, 1 KB L1-I, 128 KB L2-D with diagnose access, fills/write-backs on the line port | `top_pipe` | **71.0 MHz** | +1.53 ns | 6,507 | 7,862 | 291 | 0 | 64 MHz met; section 3.2 |
| 4 | 2026-10-07 | + UTLB (64 page + 8 block entries, DR8), virtual mode in both caches (space hash), protection checks, PROBE/LPA, the hardware walker, the I-LAB | `top_pipe` | **56.3 MHz** | -2.13 ns | 10,385 | 11,723 | 291 | 0 | 64 MHz **missed**; section 4.2 |
| 4b | 2026-10-07 | fit 4's RTL with register retiming off (diagnostic) | `top_pipe` (`cpu_fmax_pipe_nort`) | 51.5 MHz | -3.79 ns | 9,107 | 9,828 | 291 | 0 | per-stage slacks; section 4.3 |
| 5 | 2026-10-07 | + cuts F, A, M1, M2, M3 of section 4.3; CPU revision 2 | `top_pipe` | **62.8 MHz** | -0.31 ns | 12,070 | 14,923 | 291 | 0 | 1.2 MHz short; section 4.3 |
| 6 | 2026-10-07 | + the W-stage TLB operations share the lookup CAM (4.4) | `top_pipe` | **59.0 MHz** | -1.34 ns | 10,635 | 14,162 | 291 | 0 | -1.4k ALMs, but the tag select hurts; section 4.4 |
| 7 | 2026-10-07 | + the operation's CAM cycle as a registered state (S_CAM), tag select from state only | `top_pipe` | **53.6 MHz** | -3.04 ns | 11,106 | 14,436 | 291 | 0 | worse: the operation's tag path; section 4.4 |
| 8 | 2026-10-07 | + the operation's tag registered in the TLB at acceptance | `top_pipe` | **63.1 MHz** | -0.23 ns | 11,443 | 14,989 | 291 | 0 | best so far, 0.9 MHz short; section 4.4 |
| 9 | 2026-10-07 | fit 8's RTL, fitter seed 2 | `top_pipe` | **65.1 MHz** | +0.25 ns | 11,373 | 14,764 | 291 | 0 | **64 MHz met**; section 4.4 |
| 10 | 2026-10-07 | 1365246 + the FPU (`pa_fpunit` + `pa_fpu`, seed 2) | `top_pipe` | **55.8 MHz** | -2.28 ns | 17,545 | 21,254 | 293 | 4 | 64 MHz **missed**: +6.2k ALMs, the TLB path spread out; section 4.5 |
| 11 | 2026-10-07 | + fpedge fixes, FR file as MLAB copies, registered operand read (`S_RD`) | `top_pipe` | **57.3 MHz** | -1.82 ns | 14,276 | 17,131 | 291 | 4 | FPU 3.2k ALMs; the TLB -> `wd0` -> ALU chain is back as the worst; section 4.6 |
| 12 | 2026-10-07 | + the `w_wd0_val` cut (loads take `w_ld` regardless of cached), FCNVXF through the normalise shifter, one shared right shifter | `top_pipe` | **59.0 MHz** | -1.33 ns | 14,041 | 16,734 | 291 | 4 | the `wd0` chain is gone; next: TLB -> PID check -> PROBE result -> W forward -> shift amount; section 4.7 |
| 12b | 2026-10-08 | fit 12's RTL, retiming off (diagnostic) | `top_pipe` (`cpu_fmax_pipe_nort`) | 51.9 MHz | -3.58 ns | 11,876 | 14,504 | 291 | 4 | per-stage slacks; section 4.8 |
| 12c | 2026-10-08 | fit 12's RTL, seed 3 | `top_pipe` (`cpu_fmax_pipe_s3`) | **60.9 MHz** | -0.80 ns | 14,119 | 16,709 | 291 | 4 | the seed alone: +1.9 MHz; worst: W sysop -> TLB op CAM, D decode -> ALU |
| 13 | 2026-10-08 | + cuts T (lookup tag register) and F (E forwards from M only, D bypasses M/W, load-word bypass with refetch) | `top_pipe` | **53.9 MHz** | -2.92 ns | 12,326 | 15,824 | 291 | 4 | -1.7k ALMs; E/D stages now -0.46/-0.04, the M-stage lookup + checks chain is 17.8 ns on its own; section 4.9 |
| 13b | 2026-10-08 | fit 13's RTL, retiming off (diagnostic) | `top_pipe` (`cpu_fmax_pipe_nort`) | 48.0 MHz | -4.00 ns | 11,672 | -- | 291 | 4 | stages: M -4.00 (the lookup chain), F2 -1.47 and D -0.84 (M forward -> ALU -> branch), E -1.31 (M forward -> shifter -> nullify), TLB ops -1.29 |
| 14 | 2026-10-08 | + the CAM in E: `match`/`bmatch` registered at E -> M | `top_pipe` | **55.7 MHz** | -2.34 ns | 12,071 | 15,329 | 291 | 4 | M chain -2.19 (now `sel` -> AND-OR -> PID -> trap, 17 ns), FPU FCNVFX -2.34, W hold in front of the CAM -1.16; section 4.10 |
| 15 | 2026-10-08 | + PID match as a payload bit, `sel`/hits registered, the tag mux on E's need, FCNVFX in two cycles | `top_pipe` | **70.2 MHz** | +1.37 ns | 14,720 | 17,130 | 291 | 4 | **64 MHz met with the FPU**; every stage positive; section 4.11 |
| 15c | 2026-10-08 | fit 15's RTL, seed 3 | `top_pipe` (`cpu_fmax_pipe_s3`) | **69.3 MHz** | +1.19 ns | 14,704 | 17,063 | 291 | 4 | the margin holds across seeds (worst: `w_trap` -> the fetch unit's `nb`) |

## 1. Baseline: the sequential core (fit 1)

51.6 MHz, 7.3k ALMs, 7.5k registers. The worst path is the whole
single-cycle structure of the sequential core: GR flip-flop -> 32:1 read
mux (3.7 ns) -> ALU operand select, 33-bit add, condition -> branch/nullify
-> GR write enable, 18.7 ns of data delay for 15.6 available (the clock
network adds 4.6 ns on both ends, so the skew is small). Per unit:

| Unit | ALMs | Note |
|---|---:|---|
| `pa_core_seq` own logic | 5,898 | 32 GR flops + 7 shadows + CRs/DRs (~2.4k flops) and their muxes, the FSM, commit muxes |
| `pa_shift` | 441 | barrel shifter, extract/deposit masks |
| `pa_max1` | 259 | |
| `pa_alu` | 199 | the 33-bit adder with digit carries, conditions |
| `pa_decode` | 173 | |
| `pa_ldst` | 95 | |

The units themselves are not the problem: the ALU is 199 ALMs and the ALU
part of the worst path is ~5 ns. The 32:1 GR mux, the result-to-GR write
path and the sequential core's "everything in one cycle" are. None of this
carries over: the pipelined core keeps GRs in MLABs (2R2W, 7 flip-flop GRs
for the shadows) and splits the path over D/E/W.

## 2. The pipelined core (fit 2)

### 2.1 Structure chosen for 15.6 ns

Six stages, F1-F2-D-E-M-W (cpu.md 6.1 planned five; the fetch is split in
two so the I-cache RAMs can keep their output registers -- an M10K's
clock-to-out is 2.5 ns against 0.6 ns for a flop, and the 16K-deep arrays
add an 8:1 output mux on top -- and so the tag compare / L1-over-L2 select
has its own cycle). Decisions and what they cost, against the real
PA-7100LC (ERS s.5.3):

| Item | Ours | Real PCX-L | Cost |
|---|---|---|---|
| Static prediction (backward conditional branches, BL, GATE taken; forward not; disabled in a branch's delay slot; a nullified backward branch still predicted taken) | decided in **D** from the registered instruction word, redirect at the end of D | decided in the stage the word arrives (its I stage), 0 bubbles | **1 bubble per predicted-taken branch**. Moving the decision into F2 (predecode on the F2 select-mux output + target adder into the next-PC mux, ~12 ns) would remove it; to measure once the caches are in |
| Branch resolve / GR-based branches (BV, BE, BLE, BLR) | in E, redirect at the end of E, unregistered | 1 extra state | **2 bubbles** (1 for the resolve, 1 for the second fetch stage) |
| Load-use | interlock in D on instruction fields 6:10 / 11:15 against the load's target (the real chip's rule, decode-independent so the compare is 2 x 5 bits from registers) | 1 | 1 bubble; LDSID is a late producer too (space read in M) |
| MTCTL (not CR11), MTSP | D stalls until the writer commits | 1-state interlock | up to 3 bubbles (rare; CR11 and PSW C/B/V are forwarded) |
| RFI/RFIR, SSM/RSM/MTSM, DIAG, TLB/cache ops | commit in W, flush, refetch at IAOQ back | freeze 1-3 states | 5 bubbles |
| Interruptions | priority select and entry in W, one cycle | | pipeline flush (5 bubbles to the handler's first instruction) |
| Forwarding | E takes operands from E/M and M/W registers (4 sources + the D-read value); the **selects are decided in D** and registered, so E's operand mux is a plain 5:1 with registered selects; W-to-D write-through bypass for the register file | | 0 bubbles for ALU chains |
| Effective address | taken from the AGU adder's sum, not from the result mux; unaligned check on its two low bits in E | | |
| Uncached loads | issued from W, non-speculative; W holds the whole pipeline until the data is in a register, commits the next cycle | stall | 3-4 cycles each until the caches exist |
| Uncached stores | one-entry store buffer; a bus error on a posted store becomes an HPMC at the next instruction boundary (IIAOQ = the next instruction, not the store) -- STUBS S-006 | | 0-1 cycles |
| Fetch misses | non-speculative: the burst goes out only once D/E/M/W are empty and the store buffer drained (BOOT s.4.5) | | wrong-path fetches never reach the bus |

### 2.2 Result

**72.5 MHz, 4,849 ALMs, 6,179 registers, no block RAM** (the GRs are 4
MLABs). Every integer suite passes on it (`tests/run-cputest.sh`, 10,567
vectors) and the lockstep co-simulation against `pa_core_seq` is identical
on every suite (`tests/run-cosim.sh`).

| Module | ALMs | Note |
|---|---:|---|
| `pa_core` own logic | 2,524 | pipeline registers, forwarding muxes, CRs/DRs, W commit, interruption select |
| `pa_fetch` | 621 | UIB (4 x 64 flops), fetch state, delay-slot patch logic |
| `pa_shift` | 416 | |
| `pa_regfile` | 303 | 4 MLABs (80) + 7 flop GRs + 7 shadows + read/bypass muxes |
| `pa_alu` | 182 | |
| `pa_max1` | 157 | |
| `pa_decode` | 121 | |
| `pa_cr16` | 63 | |
| `pa_ldst` | 58 | |
| `pa_biu` | 49 | |

The 40 slowest paths (1.8-2.1 ns slack, 12.9-13.1 ns of data delay) are
all the **next-PC path** of cpu.md 6.9: E's forwarded operand -> `pa_alu`
operand select and adder -> condition -> branch taken -> `redir_target`
mux -> the fetch unit's `nb` register, and the D-stage variant `d_valid`
-> prediction -> the same mux. Cell by cell: 6 LUT levels + the register
file MLAB read on the way (the D path) and ~1 ns of routing per hop. This
is the ceiling of the E stage; the caches must not lengthen it (their hit
logic lands in F2 and M, and misses act in W).

## 3. The caches (fit 3)

### 3.1 Structure

| Item | Ours |
|---|---|
| Arrays | L2-I and L2-D each: data 16K x 66 (two words + two even-parity bits), tag 4K x 23 ({RPN, dirty, odd dirty parity, even tag parity}); L1-I 128 x 96 ({parities, STEER, RPN, QPAGE, doubleword}). `pa_cache_ram`: the read address register loads on an enable and holds, the output is unregistered |
| I side | the lookup is issued with the address of the instruction entering F1; during F1 the RAMs read, the tags compare (real mode: PA = VA), L1 wins over L2, parity is checked, and the word is registered into F2. An L1 miss with an L2 hit copies the doubleword into L1 when DR0.L1ICACHE_EN. Fills are non-speculative (pipeline drained) through the engine; `lk_valid` makes the fetch unit re-issue a lookup the engine disturbed |
| D side | the RAM address register loads from the AGU sum at the E -> M move and holds while W stalls, so the outputs stay the M instruction's; hit/dirty/parity and the doubleword (with forwarding from the store in W and the one before it) are registered into W; a store hit writes the merged doubleword and the dirty tag in W (one cycle); a miss runs the engine from W (re-read the tag, write back the victim if dirty, fill, then **replay** the instruction: flush and refetch it) |
| W engine ops | FDC/FDCE/PDC, FIC/FICE (+ the four L1 entries), LDCW without a hint (re-check: in the cache if dirty, else invalidate and read-and-clear memory), RDD/RDT/WDD/WDT, RI2D/RI2T/WI2D/WI2T, RI1/WI1 with DR27-29, SET_TAG latch; every younger instruction is flushed afterwards |
| Costs | D-miss: tag re-read 2 + write-back (4 reads + 4 beats) + fill (4 beats) + replay 6 bubbles; I-miss: drain + fill + re-lookup; LDCW (no hint) 3 cycles + flush |

### 3.2 Result

**71.0 MHz, 6,507 ALMs, 7,862 registers, 291 M10K.** Every suite passes
(`tests/run-cputest.sh`, now including the `cache` suite: 137 vectors of
diagnose walks, planted lines, L1-over-L2, dirty/FDC, SMC) and the lockstep
co-simulation against the uncached sequential core is identical.

| Module | ALMs | Note |
|---|---:|---|
| `pa_core` own logic | 2,954 | + the cache engine control, store merge, replay |
| `pa_fetch` | 757 | + I-fill control |
| `pa_icache` | 503 | engine, L1 fill, parity (RAMs: 132 + 12 + 3 M10K) |
| `pa_dcache` | 424 | engine, forwarding, parity (RAMs: 132 + 12 M10K) |
| `pa_shift` | 437 | |
| `pa_regfile` | 314 | |
| `pa_alu` / `pa_max1` / `pa_decode` / `pa_ldst` / `pa_cr16` / `pa_biu` | 183 / 164 / 131 / 79 / 64 / 67 | |

The 16K x 66 data arrays were packed by Quartus as 4K x 2 slices (132
M10K each) rather than the 2K x 5 packing the spec assumed (112): 291 M10K
in all against the ~247 estimate. A `max_depth = 2048` attribute on the
arrays is the next thing to try (-40 M10K; the output mux grows from 4:1
to 8:1).

Slowest paths (1.5-1.8 ns slack): the W-stage decision whether the
instruction in W commits (`hpmc_req`, the trap select) feeding the
store-to-load forwarding select of the D-cache and from there the M-stage
load word into the forwarded operand of E -- i.e. W's commit gate is now
in series with M's data path through `dc_st_we` -> `fwd1`. Registering
the forwarding decision (deciding `fwd1` from W's registered state, not
from the commit gate) is the cut to make when the TLB lookup lands in the
same stage.

## 4. The TLB (fit 4)

### 4.1 Structure

| Item | Ours |
|---|---|
| `pa_tlb` | 64 page entries: tag {space, vpn} + lock-out/lock-in/E/used in flip-flops compared every cycle, the 46-bit payload in an MLAB at the encoded hit; 8 block entries in flip-flops with the mask compare and the assembled RPN; a page hit wins. One combinational lookup port; the W-stage operations (inserts, purges, the walker's inserts) walk their target set one entry per cycle |
| Lookup port | shared: the instruction in M when it translates (loads/stores with PSW.D, PROBE/LPA always, FDC/PDC/FIC with PSW.D, RDTLB) else the fetch unit's I-LAB refill. The space register is read in E (the s/sr rule or IIASQ / ISR for the fast inserts) and registered with the VA, so the M cycle starts at the CAM |
| M stage | CAM -> encode -> payload MLAB -> RPN -> D-cache tag compare (the cpu.md 6.9 path), with the access-rights, PID, B/D/T checks on the payload in parallel; trap 15/17/26/27/19/20/21 flags merged with E's; the U bit and the PA decide cached vs uncached; PROBE's result and LPA's PA are late results (load-use interlock) |
| Hashed index | the space hash of the cache index (DR0 DHASH_EN / IHASH_EN with PSW.D / PSW.C) is applied in E on the way to the RAM address register (5 XORs); every cache operation carries its hash and its RPN |
| Walker | in the W state machine: the hashed PDIR address, one 16-byte read through the D-cache engine (filling on a miss, as the ROM's planted lines need), the V/tag/R checks, IxTLBA + IxTLBP through the TLB port, then replay; failures take 15/17/6 with CR28 per the ERS table (U/N), never when the walker is off |
| I-LAB | one entry in the fetch unit {space, vpn, rpn, execute-ok per PL, AR type}; a miss asks the TLB through the core (M first), an absent page tags the instruction ITLB-miss (it travels as a NOP); IMP and the GATE's page type travel with the instruction |
| Costs | I-LAB refill 1-2 bubbles; walk: ~10 cycles + the PDIR read + 2 TLB ops + replay; TLB ops: 2-3 cycles + flush |

### 4.2 Result

56.3 MHz, -2.13 ns: the TLB in M costs 14.7 MHz against fit 3 and misses
64 MHz by 2.1 ns. Area 10,385 ALMs / 11,723 registers, of which `pa_tlb`
alone is 3,869 ALMs / 4,140 registers (`pa_core` 4,322 incl. the walker
and the hash, `pa_fetch` 734 with the I-LAB, both caches ~950 together).
The M10K count is unchanged (291); the TLB payload is two MLABs.

The 40 worst paths are all the same chain, launched from the registered
M-stage lookup operands (`tlb_lk_space`, `tlb_lk_vpn`) and landing on a
register Quartus retimed into the ALU operand (`opa_sh`), 17.0 ns of data
delay against the 15.6 ns budget:

| ns | segment |
|---|---|
| 4.6 -> 10.2 | the 64-entry CAM compare and its hit encode into the payload MLAB address (`comb~113/122` -> `prot_mem.raddr_a`) |
| 10.2 -> 13.5 | MLAB read (1.6 ns of routing to it, 0.65 ns in it) and the page/block RPN select (`lk_rpn`) |
| 13.5 -> 17.5 | the RPN into the core (`dc_m_rpn`) and the cached/uncached decision from the PA for the load in M (`w_ld`, `w_cached`) |
| 17.5 -> 21.7 | that decision selects the W-stage load data (`wd0`) that is forwarded into E's operand mux and the ALU (`Mux30` -> `opa` -> `opa_sh`) |

So the lookup itself (CAM + encode + payload) takes 9 ns of the cycle and
the load-data forwarding path that consumes its result takes another 8:
the two are in series because the cached/uncached decision for the load in
M is made from the translated PA in the same cycle, and the forwarding
select for E depends on it. The entity report also shows why the TLB is
3.9k ALMs: the W-stage operations (IxTLBA/IxTLBP, the purges, the walker's
inserts, DR8 access) have their own 36-bit comparators over the same 64 page entries
(`op_match`), duplicating the lookup CAM (`match`).

Cuts, cheapest first (none applied yet; the lockstep co-simulation and all
ten suites pass on this RTL):

1. **Register the cached/uncached decision and the forwarding select**:
   decide `w_cached` from the registered PA at the start of W (one more
   bubble only for an uncached load followed by a dependent use, the case
   that already waits for the bus), and take the E forwarding select from
   W's registered state rather than from M's translation. This is the
   fit-3 cut of section 3.2 restated; it removes the 13.5 -> 21.7 tail,
   worth up to 8 ns, i.e. it alone should recover 64 MHz.
2. **Share the comparators**: one CAM, time-multiplexed -- the W-stage
   operations walk entries one per cycle anyway, so they can use the
   lookup port's compare while the pipeline is held. Area only (-1.5k
   ALMs expected), no timing gain, but it is what makes the next cut cheap.
3. **Space compare in E**: the space half of the tag compare (16 bits of
   the 36-bit tag) can be done in E on the registered space and ANDed in M, taking
   ~1.5 ns out of the CAM. Costs one 72-bit register.
4. **One-hot payload**: read the payload from flip-flops through an AND-OR
   over the one-hot hit vector instead of encoding the hit into an MLAB
   address (removes the encode and the 1.6 ns of routing to the MLAB,
   ~2.5 ns; the payload moves from the two MLABs into 64 x 46 flip-flops, so only if 2 and 3 are not enough).
5. **A registered translation** (translate in E for the common case, M
   only checks): the real PCX-L way, but it moves the address generation
   earlier and costs a bubble on every base-register forward; last resort.

### 4.3 Diagnosis without retiming, and the cuts (fit 5)

Fit 4's report is a retimed netlist: Quartus had moved the M/W registers
(`w_ld`, `w_cached`) forward into E's operand path and the E/M lookup
operands forward through the port mux, so its worst chain crossed two RTL
stages and said little about which stage is long. A diagnostic fit of the
same RTL with `PHYSICAL_SYNTHESIS_REGISTER_RETIMING OFF` (revision
`cpu_fmax_pipe_nort`, 51.5 MHz, 9,107 ALMs) gives the stages themselves,
worst setup slack per destination:

| Stage (destination registers) | Slack | Worst path |
|---|---:|---|
| fetch F1 (`f1_iaoq_b`), F2 (`f2_iaoq_b`) | **-3.79 / -3.10** | W result forwarded into E (`wd0` -> `fa` -> ALU operand) -> adder -> `result == 0` -> condition -> `e_taken` -> `redir_slot` mux -> **32-bit compare `n_f1_iaoq_f == redir_slot`** -> the IAOQ-back select -> `f1_iaoq_b` (sload). 18.7 ns, of which ~8 ns is routing |
| M -> W (`w_ld`) | **-2.92** | `m_valid` -> `m_need` -> TLB port mux -> CAM -> hit encode -> payload MLAB -> RPN -> `m_io` -> `m_cached_c` as the **enable of `w_ld`** |
| M -> W from the TLB entries (`w_result`, `w_ld`) | -1.52 | the lookup itself plus one mux (LPA's PA, the enable) |
| D -> E (`e_iaoq_b`) | -0.89 | the same E branch decision into D's slot handling |
| TLB operations (`targets`) | -0.97 | `w_trap` -> the walker's insert request |
| I-cache RAM address | -0.54 | `w_trap` (ITLB) -> redirect -> fetch -> RAM address |
| E -> M (`m_result`), D-cache RAM | +0.05, +0.03 | fine |

So two stages miss, by 3.8 and 2.9 ns, and they are independent of each
other. The TLB lookup (CAM + encode + MLAB) is ~9 ns from its own
flip-flops; the branch path has grown from fit 2 mostly in routing (the
3.9k-ALM TLB sits between the core and the fetch unit).

Cuts applied for fit 5 (all suites and the lockstep co-simulation pass):

| Cut | What | Where | Saves |
|---|---|---|---|
| **F** | the delay-slot compares run from registers, in parallel with the branch decision: `f2_iaoq_f`, `f1_iaoq_f` and `nf` are each compared with both candidate slots (E's `e_iaoq_b`, D's `d_iaoq_b`), and `e_redir` / `adv_f2` / `issue` only select among the six results; the core passes `redir_slot_e`, `redir_slot_d`, `redir_from_e` instead of the muxed `redir_slot` | `pa_fetch.sv`, `pa_core.sv`, `pa_cpu.sv` | the 32-bit compare after `e_taken`: ~2 ns + routing |
| **A** | the ALU's zero flag from the operands, not the sum: a + b + cin == 0 iff (a ^ b) == ((a \| b) << 1 \| cin), two LUT levels in parallel with the carry chain (the logical class keeps `lres == 0`) | `pa_alu.sv` | the adder + result mux + 32-bit zero reduce on every `=`/`<>` branch: ~2.5 ns; `<` and `<<` still wait for the chain |
| **M1** | `w_ld` captures the aligned cache word unconditionally (an uncached load overwrites it at its ack), so the translated PA is no longer the enable of 32 flip-flops | `pa_core.sv` | the TLB out of the data path; `m_cached_c` now only feeds `w_cached` |
| **M2** | `m_need` (the instruction in M translates) is a register set at E -> M, so the TLB port mux is one LUT from flip-flops instead of `m_valid` (high fanout) -> decode -> mux | `pa_core.sv` | ~1.4 ns at the head of the lookup |
| **M3** | the payload (RPN + protection, 46 bits) in flip-flops, read by an AND-OR over the one-hot `match & valid` instead of a hit encoder addressing two MLABs; the used-bit update is `used \| sel` | `pa_tlb.sv` | the encoder, the routing to the MLAB and the MLAB read: ~2.5 ns; costs 64 x 46 flip-flops and ~1k LUTs |

Not applied: sharing the W-stage operations' 64 comparators with the
lookup CAM (area only, -1.5k ALMs, see 4.2 cut 2); registering the E
redirect (one more bubble per mispredicted branch, ~2 % of cycles) if F + A
are not enough; the D-cache tag compare in W if M3 is not enough.

#### Result

**62.8 MHz, -0.31 ns; 12,070 ALMs / 14,923 registers** (`pa_tlb` 5,377 ALMs /
7,108 registers: cut M3's 64 x 46 payload flip-flops and their AND-OR cost
+1.5k ALMs; `pa_core` 4,429, `pa_fetch` 764). From 56.3 to 62.8 MHz, and
the fetch unit's PC registers are no longer in the 40 worst paths.

The remaining chain is again retimed across stages: Quartus moved the
lookup operand register forward through the CAM to the one-hot `sel`, and
the W result register forward through the forwarding muxes into the
shifter. From `sel`: the payload AND-OR (3 levels, 4.6 ns with routing)
-> `lk_aid` -> the PID compare (`pid_rd_ok`) -> PROBE's result
(`m_result2`) -> `w_result` -> MTSAR's value forwarded into the shift
amount (`sar_in` -> `sh_amount`) -> the shifter's first mux. 15.2 ns of
data delay against the 15.6 ns budget, lost to the clock skew (-0.5 ns)
and setup. In RTL terms the two halves (M: lookup + PID check + result
mux; W -> E: result forward + shift-amount select) are each inside a cycle;
their sum is 0.3 ns over two.

Next: the area cut (share the lookup CAM with the W-stage operations, 4.2
cut 2) -- it also relieves the placement around the TLB -- then a second
seed; failing that, make PROBE's result a registered late result (it has
the load-use interlock already, so a forward from M is never used).


### 4.4 Sharing the CAM (fit 6)

The W-stage TLB operations (IxTLBA/IxTLBP, the walker's inserts, PxTLB)
had their own 64 x 36-bit comparators (`op_match`) to find their targets.
Now the lookup CAM compares the operation's tag instead in the one cycle
the operation is accepted (`op_cam`, state S_IDLE with `op_req`): W holds
the pipeline for the whole operation, so the instruction in M consumes
nothing that cycle, and the core withholds the I-LAB refill's `it_ack`.
The tag select is a 3:1 mux (operation / M / I-LAB) that still fits one
LUT per bit. `pa_tlb.sv`, `pa_core.sv` (`it_ack`), `pa_cpu.sv`. All ten
suites pass.

#### Result

**59.0 MHz, -1.34 ns; 10,635 ALMs** (`pa_tlb` 3,996: the second comparator
set is gone, -1.4k ALMs as expected) -- but 3.8 MHz slower than fit 5. The
worst 40 paths all end on the CAM's `match` (retimed into registers) and
start on `lk_tag`: the tag select `op_cam = (st == S_IDLE) && op_req &&
!op_done` hangs off `tlb_op_req`, which is combinational W-stage control,
and the retimer had also moved `w_trap` forward, so the chain M trap check
(`pid_wr_ok` -> `m_trap_xd`) -> W control -> `op_cam` -> the 36-bit tag
mux -> the CAM sat in one cycle (16.3 ns).

**Fix (fit 7):** the operation is accepted into a registered state `S_CAM`
first; `op_cam = (st == S_CAM)` is a state decode, so nothing from W or M
is in front of the CAM. One cycle more per TLB operation (they take 4+).

**Fit 7: 53.6 MHz, -3.04 ns, 11,106 ALMs.** Worse. The 40 worst paths now
end on the CAM compare of the *operation's* tag (`Equal17..63`, retimed
into registers) and start on `lk_tag`; the chain is the lookup (`match` ->
`sel` -> hit) -> the M trap decision (`m_trap_xd`) -> `w_trap` (retimed
forward again) -> the walker's offset select (`wk_off`: I- or D-side
address) -> `tlb_op_off` -> `op_tag` -> the CAM in the S_CAM cycle. The
operation's tag was a combinational function of W's state and the walker's
muxes, 36 bits fanned out to 64 comparators.

**Fix (fit 8):** `op_tag` is a register in the TLB, captured with the
acceptance (S_IDLE -> S_CAM); the CAM cycle and the target walk start from
flip-flops. If this does not get back above fit 5's 62.8 MHz, the shared
CAM is reverted (commits 7fc0551, 9bb4514) and the 1.4k ALMs stay.

**Fit 8: 63.1 MHz, -0.23 ns, 11,443 ALMs / 14,989 registers** (`pa_tlb`
4,770 ALMs). Better than fit 5 on both counts, so the shared CAM stays. The
worst path is the fit-5 shape again, retimed across M and W: lookup
(`match` -> `sel` -> hit) -> page/block RPN select -> `dc_m_rpn` ->
`w_cached` (moved forward) -> the W write-data select `wd0` -> E's operand
mux -> the shifter's first mux (`ext_raw`), 15.2 ns. Within fitter noise of
the target: fit 9 is the same RTL with seed 2. If the seeds scatter around
63, the RTL cut is to make the `wd0` select a flag registered at M -> W
(`w_ld_sel`) instead of `wst`/`w_is_cmem`/`w_is_load` decode, which takes
`w_cached` out of the write-data path entirely.

**Fit 9 (seed 2): 65.1 MHz, +0.25 ns, 11,373 ALMs / 14,764 registers --
64 MHz met.** Same RTL as fit 8; the seed alone moved it by 2 MHz, so the
margin is placement, not logic. `scratch/cpu_fmax/cpu_fmax_pipe.qsf` keeps
`SEED 2`. The worst path is the same shape (lookup -> RPN -> `w_cached`,
retimed, -> `wd0` -> E's operand -> the ALU pre-shift), +0.25 ns. For real
margin the `w_ld_sel` cut above is still the one to make, and the fetch
redirect path (4.3) is the other candidate that retiming currently hides.

Area summary at fit 9, against the ~8-10k ALM budget: 11.4k ALMs without
the FPU -- `pa_tlb` 4.8k (64 x 36-bit CAM + 64 x 46-bit payload in
flip-flops), `pa_core` 4.4k, `pa_fetch` 0.8k, the two caches 0.9k, the
rest 0.5k. The TLB's flip-flop payload is the obvious place to buy area
back (an MLAB payload costs ~2.5 ns on the lookup; a 2-cycle registered
translation would allow it) once the FPU's cost is known.


### 4.5 The FPU (fit 10)

The committed tree (1365246: the fit-9 core plus `pa_fpunit` + `pa_fpu`,
nothing else), seed 2. **55.8 MHz, -2.28 ns; 17,545 ALMs / 21,254 registers,
293 M10K, 4 DSP blocks** (the 53x53 multiplier: four 27x27, one output adder
chain). The FPU costs **6,174 ALMs and 6,490 registers**, far above anything
budgeted, and 9 MHz:

| Entity | ALMs | Registers | What |
|---|---:|---:|---|
| `pa_fpunit` (own logic) | 2,909 | 3,168 | the FR file is **flip-flops**: `frl`/`frr` have three asynchronous read ports each (two operands, the store source), which Quartus will not put in MLABs -- 28 x 64 FFs plus three 64-bit 32:1 read muxes; the `hold_*` operand registers and their select; the FPSR / exception registers; the decode |
| `pa_fpu` (engine) | 3,581 | 2,950 | the datapath: unpack x 2, the early-decision result muxes, the 58-bit align shifter + sticky mask, the 58-bit normalise shifter + `lzc58`, the 64-bit `lzc64` + shifter of FCNVXF, the 55-bit shifter + mask of FCNVFX, the divide/sqrt recurrences, rounding; ~1,000 of the registers are the RTL's (`prod` 106, `sq_rad` 110, `na`/`nb`, `rsig`, ...), the rest retiming duplicates |

The 40 worst paths: 39 are the **TLB lookup chain** of fits 8/9 (`lk_tag` ->
CAM `match` -> `sel` -> payload AND-OR `pl_all` -> `lk_aid` -> PID compare ->
`pid_wr_ok` -> `m_trap_xd` -> `w_trap`, retimed), now 17.2 ns of which
**11.6 ns is routing** (68 %): the same logic as fit 9 (+0.25 ns) with the
TLB placed at X11-X28 and the core's W control at X45. The 6k extra ALMs
pushed the placement apart. The one FPU path (-2.04 ns) is the issue:
W's commit decision (`w_commit`, `hpmc_req`, the nullify) -> `fp_issue` ->
`eng_start` -> the operand select (`rd_a`/`rd_b` from the flip-flop FR file
through `opnd` and the `nx_a`/`hold_a` mux) -> the engine's `unpack` -> `na`
(retimed into `rsig`); the FR read addresses (`rd_a_n`) alone are -1.2 ns
into the same registers.

Cuts for fit 11, in order:

1. **FR file in MLABs**: one bank copy per read port (six 32 x 32 MLAB
   arrays, every write goes to all copies), as `pa_regfile` does. Removes
   ~1.8k flip-flops and the three 32:1 muxes: about -1.3k ALMs.
2. **Operands from registers**: the operation is accepted at W commit into a
   read state (`S_RD`): the register numbers come from the captured
   instruction, the FR file is read during that cycle into `hold_a`/`hold_b`,
   and the engine starts the cycle after from flip-flops. One more cycle
   per operation (FADD 3 -> 4, P-016); the W commit decision leaves the
   engine's input cone.
3. Then the area items of the engine if still needed: FCNVXF normalised
   through the `S_NORM` shifter (drops `lzc64` and a 64-bit shifter), one
   right shifter shared by align and FCNVFX, the special results encoded
   as {kind, sign} and packed once.
4. If the TLB chain is still the worst at the smaller area, it is placement:
   seeds 1 and 3 before any RTL change there (fit 8 -> 9 moved 2 MHz on
   the seed alone).

### 4.6 Fit 11: the FPU at 3.2k ALMs, the TLB chain again

Cuts 1 and 2 of 4.5 (plus the five fpedge fixes, commit 360e1d0): **57.3 MHz,
-1.82 ns; 14,276 ALMs / 17,131 registers** (-3.3k ALMs, -4.1k registers).
`pa_fpunit` is now 3,223 ALMs / 2,110 registers: 680 / 606 in the wrapper
(six 32 x 32 MLABs for the FR file, the hold registers, FPSR and exception
registers, decode) and 2,422 / 1,494 in the engine. The FPU's own worst
path is -0.47 ns (the operation select `hold_op` into the engine's first
state), so it is nearly in budget on its own.

The 40 worst paths are **all** the fit-8/9 chain, 16.7 ns: `lk_tag` -> CAM
`match` -> `sel` -> the payload AND-OR -> `lk_rpn` -> `dc_m_rpn` ->
`m_cached_c` -> `w_cached` (retimed forward) -> the W write-data select
`w_wd0_val` -> `wd0` -> E's operand mux -> the ALU. At fit 9 this chain had
+0.25 ns at 11.4k ALMs; at 14.3k the routing is longer. It is the chain the
fit-9 note said to cut for real margin:

- **Cut (fit 12)**: the write-data select no longer looks at `w_cached`. A
  load in W takes `w_ld` whenever it is a load (`wst == W_DONE || w_is_load`)
  instead of only when cached or done: an uncached load in W_RUN is held
  (`w_hold`) until its data arrives, so nothing consumes `wd0` while it is
  stale (the GR write and the E/D forwards all advance with `adv`), and the
  cached-load case is unchanged. The TLB's RPN then reaches only control
  (`w_hold`, the cache operations) and the D-cache tag compare.
- Also in fit 12: the engine cuts of 4.5 item 3 (FCNVXF normalised through
  `S_NORM`'s shifter, one right shifter shared by the alignment and FCNVFX;
  FCNVXF 4 -> 5 cycles) and the `dbg_fp_stall` output.

### 4.7 Fit 12: the write-data select cut

**59.0 MHz, -1.33 ns; 14,041 ALMs / 16,734 registers.** All suites and the
co-simulation pass. The `wd0` chain is gone from the report; the 40 worst
paths are now the fit-5 chain, 16.2 ns: `lk_tag` -> CAM `match` -> `sel` ->
payload AND-OR -> `lk_aid` -> the PID compare (`Equal85`) -> `pid_rd_ok` ->
PROBE's result (`m_result2`, retimed forward through `w_result`) ->
`sar_in` (an MTSAR in W forwarded into the shift amount) -> the shifter's
first mux (`Mux97`). Two stages again in series because the retimer moved
`w_result` forward: `w_result` is loaded from `m_result2`, which carries
the M-stage late results (PROBE from the PID check, LPA from the RPN,
LDSID), so the TLB logic sits in its input cone.

Fit 12b (`cpu_fmax_pipe_nort`: the same RTL, retiming off, seed 2) gives
the per-stage slacks before the next cut; the candidate is to take the TLB
out of `w_result`'s cone: PROBE and LPA become W_DONE late results (one W
hold cycle; their result is computed from registered copies into `w_ld`,
which `wd0` already selects for late results), leaving `w_result <=
m_result`, a plain register-to-register copy.

### 4.8 Diagnosis of fit 12 without retiming, and the two cuts (fit 13)

Fit 12b (`cpu_fmax_pipe_nort`: fit 12's RTL, retiming off, seed 2 -- 51.9
MHz, -3.58 ns) gives the stages as the RTL has them, worst setup slack per
destination (`paths_stage.tcl`, full paths with `paths_diag.tcl`):

| Stage (destination registers) | Slack | Worst path |
|---|---:|---|
| M -> W (`w_trap`) | **-3.58** | `m_need` -> the port mux (`tlb_lk_space`, 1.4 ns of routing) -> the TLB's tag mux (`lk_tag`, 1.7 ns) -> CAM `match` -> `sel` -> payload AND-OR -> `lk_aid` -> PID compare -> `pid_wr_ok` -> the trap priority -> `w_trap`: 20.0 ns, of which 3.3 ns are spent before the CAM starts |
| TLB ops (`targets`) | -1.50 | the same head into the operation's target select |
| D -> E (`e_nul`) | **-1.68** | `w_result` (an MTSAR in W) -> `sar_in` (2.8 ns of routing) -> `sh_amount` -> the shifter (`ShiftRight2`, `ext_raw`, `Mux0`, `Selector`) -> the result zero-detect (`Equal2`, 4 levels) -> the shift condition -> `e_nullify` -> the next instruction's `e_nul`: 20.3 ns |
| E -> M (`m_nullify`) | -1.35 | the same chain into E's own nullify register |
| F2 (`f2_iasq_b`) | -1.41 | `w_c.fu` -> `wd0` select -> E's operand mux (`Mux28`) -> ALU carry chain -> compare -> branch condition -> `redir_from_e` -> the fetch unit's slot select -> the F2 enables: 20.3 ns |
| D-cache RAM, I-cache RAM | -0.44, +0.03 | fine |

So with retiming the fitter was balancing an M stage that is 3.6 ns over
against E stages that are 1.4-1.7 ns over on their own -- a sum no
balancing can meet -- and the reported chain is wherever it left the
boundary. Two cuts, one per stage:

| Cut | What | Where | Saves |
|---|---|---|---|
| **T** | the lookup tag is a register in the core, loaded at the E -> M edge with E's virtual address when the instruction entering M translates, held while W holds, else with the I-LAB's request; the I-LAB is acked only while its request still equals the registered tag (a redirect may move F1 after the edge) | `pa_core.sv` (`tlb_lk_space/vpn`, `lk_is_it`, `it_ack`) | the 3.3 ns of port mux + routing in front of the CAM, on every TLB path (trap, PROBE/LPA, the operations' target select) |
| **F** | E forwards from M only. D bypasses from M (the ALU result, the base update, or the cache word `m_ld` of a load) ahead of W's write-through; E's operand muxes are 3:1, the shift amount comes from a SAR copy registered at D -> E (`e_sar_r`, bypassed from an MTSAR in M or W). A load's word from M is right for a hit; a miss replays from the load; a load that completes later in W (`W_DONE`: uncached, LDCW through memory, DIAG) **refetches** the consumer that took its word (`e_bp_ld` -> `w_refetch`, the existing commit-then-redirect to `w_iaoq_b`). The other late results (PROBE, LPA, LDSID, LCI, DIAG reads) hold the consumer in D while they are in E or M | `pa_core.sv` (`gra_d`/`grb_d`, `fsel`, `late_rt`, `ld_use`, `d_sar`, `w_refetch`) | one mux level and the `w_result`/`wd0` routing (2.8-4 ns) at the head of every E path: the shifter/nullify chain, the ALU/branch chain into F2 |

Costs: cut T none in cycles (the I-LAB refill already waits for M);
cut F an extra refetch (~5 cycles) after an uncached load whose consumer
follows within a cycle, and one more bubble after PROBE/LPA/LDSID/LCI/DIAG
read before a dependent use. All 12 suites and the co-simulation pass.

### 4.9 Fit 13: the E stage fixed, the M-stage lookup exposed

**53.9 MHz, -2.92 ns; 12,326 ALMs / 15,824 registers** (-1.7k ALMs: the
W forward muxes and their duplicates). All 12 suites, the co-simulation
(the pipelined core now takes ~2 % more cycles on the suites: the serial
polling loops refetch after each uncached status load) and HP's ROM to
`BOOT_ADMIN>` (215.2 M cycles, 80.9 M instructions) pass.

Per stage on this retimed fit (`paths_stage13.tcl`): E -0.46 (`e_sar_sel`
-> shifter -> `m_nullify`), D -0.04, F2 +1.00, F1 +1.32, TLB +0.46, FPU
-0.92 (`na.e` -> the shared shifter -> `int_result`), from `w_trap` -0.69,
and **M -2.92**: `tlb_lk_space` (the new register) -> `lk_tag` mux (1.2 ns)
-> CAM `match` (3.9) -> `sel` (0.8) -> payload AND-OR (3.9, incl. 2.1 of
routing) -> `lk_aid` (1.4) -> PID compare (1.2) -> `pid_wr_ok` (2.1) ->
`m_trap_xd` (0.9) -> 1.5 of routing -> `w_trap`: **17.8 ns, register to
register, no retiming in it**. Cut F did its job (E and D are within 0.5
ns); cut T saved 2.2 of the 3.3 ns it aimed at; the fit-12 figure was the
retimer lending M time from the E stage, which it can no longer do because
E has none to spare either.

The lookup alone (tag mux, CAM, select, AND-OR, output select) is 11 ns, so
no consumer can follow it in the same cycle: the PID check (3.3 ns), the
B/D/T flag traps, the cached/uncached decision, LPA's result and the
D-cache tag compare all sit at 15-18 ns. Moving one check to W does not
save the others. The cut that does is **the CAM in E** (fit 14): the
virtual address is known mid-E (the EA adder), so the 64 page compares and
the 8 block compares run in E against E's address (or the I-LAB's request,
or an operation's tag at its acceptance) and `match`/`bmatch` become
registers loaded at the E -> M edge; M starts at `sel`, ~5 ns earlier.
The tag can change under a registered match only by a TLB operation, which
holds the pipeline; every TLB operation therefore ends in a replay
(inserts and walks already do; purges will) so the instruction in M looks
up again. E's new path (operand forward -> adder -> 36-bit compare ->
register) is ~10 ns.

### 4.10 Fit 14: the CAM in E

**55.7 MHz, -2.34 ns; 12,071 ALMs / 15,329 registers.** All 12 suites, the
co-simulation and the ROM boot (the same 215,232,637 cycles as fit 13: no
cycle is lost) pass. Per stage (`paths_stage13.tcl`): E +0.03, F2 +1.44,
F1 +0.57, D -0.54 (M forward -> shifter -> zero detect -> condition ->
`e_nul`), TLB -1.16, M -2.19, FPU -2.34; D-cache paths +0.66, the RPN into
`w_hit` +0.28, the W trap redirect into the fetch unit +0.44.

| Path | Slack | What it is | Cut (fit 15) |
|---|---:|---|---|
| FPU `na.e` -> `sh_amt` -> shared shifter -> rounding add -> negate -> `int_result` | -2.34 | the fit-12 area cut put FCNVFX's shift, round and negate in one cycle | S_CVT registers the shifted value, S_CVT2 rounds and negates (FCNVFX 4 -> 5 cycles) |
| `match` -> `sel` (1.7 ns of routing + 1 level) -> payload AND-OR (4 levels, 7.6 ns) -> `lk_aid` -> PID compare (3 levels) -> `pid_wr_ok` -> 2.7 ns of routing -> trap encode -> `w_trap` | -2.19 | the payload select and the PID check in series | **PID match as a payload bit**: every entry carries `pid_rd/wr_ok` computed from its AID and the four PID registers (64 x 4 15-bit compares + the AID = 0 rule, from registers only, in parallel with everything else, ~600 ALMs); the lookup returns them with the payload. The TLB registers `sel` (= match & valid), `pg_hit` and the block hit/index at the E -> M edge instead of the raw match, so M starts at the AND-OR |
| `w_hold` -> the next-tag mux -> `n_tag` -> CAM compare -> `match` | -1.16 (and `w_trap` -> `match` -0.77) | the W hold decision (`adv`) selects the CAM's input | the tag mux selects on E's own need (`e_need`), `adv` only gates the register load; the I-LAB is not served during a hold while E would translate (a refill waits a few cycles) |
| M forward -> shifter -> result zero-detect -> shift condition -> `e_nullify` -> `e_nul` | -0.54 | conditional shift/extract/deposit nullify | left for after fit 15 (a one-cycle D stall after a conditional shift, with the condition from the registered result) |

### 4.11 Fit 15: 64 MHz with the FPU

The four cuts of 4.10: **70.2 MHz, +1.37 ns; 14,720 ALMs / 17,130
registers**. All 12 suites, the co-simulation and the ROM boot (again
215,232,637 cycles) pass. Per stage: M +1.87, E +2.88, D +2.41, F2 +2.72,
F1 +2.29, TLB +1.69, FPU +1.97, from `w_trap` +1.65. The worst path of the
whole design is now a W-stage one (`w_dperr_eff` -> the fetch unit's
IAOQ-back register `nb`), +1.37 ns.

Area by entity: `pa_tlb` 5,176 ALMs / 7,062 registers (the PID-match
bits: 64 x 4 + 8 x 4 fifteen-bit comparators plus their OR trees, all
combinational, ~+0.8k over fit 11), `pa_core` 4,341, `pa_fpunit` 2,907
(engine 2,101), `pa_fetch` 741, the caches ~1,030, `pa_biu` 107; the rest of
the +2.6k over fit 14 is the fitter's own duplication for the slack it now
has. If area matters later, the same bits can be
kept in registers and recomputed by a sweep (one comparator set, 64
cycles while W holds) on each PID write and at each insert; nothing else
in the design depends on how they are produced.

What the 64 MHz core now looks like, in pipeline terms (cpu.md 6.8 has
the stage definitions): the TLB CAM compares in E against E's address
(or the I-LAB's request) and registers the valid-qualified hit vector; M
selects the payload (RPN, rights, flags, PID match) and decides the
translation traps; E's operands come from D (register file, or the D
bypass from M and W) or the M forward only -- never from W; a load's word
is bypassed from M into D, a load that completes late in W refetches a
consumer that took it. Cycle costs against fit 9: the refetch after an
uncached load with a consumer right behind it (~5 cycles), one more
bubble after PROBE/LPA/LDSID/LCI/DIAG read before a dependent use, two
more FPU cycles per operation (the registered operand read and start),
one more for FCNVXF and FCNVFX.

### 4.12 Whole-machine build 36 (2026-10-11): the BLR/BV reserved-bit check removed

Not a CPU-only fit: the whole design (`system.md` 10, build 36) with `1d17078`
(cpu-requests #9, two 12-bit comparators gone from `pa_decode`). `pa_cpu`
13,771 ALMs in the entity report; the design 36,454 (87 %), 127 fewer than
build 35 (the same seed 2; most of that is fitter noise, the decoder change
itself is a few ALMs). Every clock met: core +0.389 ns, HDMI +0.221 ns.

## 5. Fit 16 (2026-10-14): misses complete in W; the `perf` suite

The D-cache miss path replayed the instruction (flush, refetch, 6 bubbles
on top of the fill). Now the cache captures the missed doubleword during the
fill (`pa_dcache` `op_dw`) and re-reads the line of the instruction in M in
the operation's last cycle (`m_hash` input), and `pa_core` completes the
access in W (`w_stfill`: a load's word from `op_dw`, a store's lanes merged
into it and written at W_DONE); a consumer in E that took the load's word
from M has its operand register patched (`e_bp_ld_a/b`) instead of being
refetched -- the uncached load's consumer too. cpu.md 6.6.

Measured with the new `tests/cpu` `perf` suite (kernels copied into RAM,
cached code and data, CR16 ticks per iteration; `perf_report.py`), old
(replay) -> new, run 1 (cold) / run 2 (warm):

| kernel | old | new | what it measures |
|---|---|---|---|
| ld-stride32 | 33.0 / 6.0 | 25.0 / 6.0 | one load miss per iteration (clean victims): the miss penalty 27 -> 19 cycles over the hit's 6 |
| ld-use-chain | 5.0 / 5.0 | 5.0 / 5.0 | load -> dependent load in one line: 3 instructions, 1 load-use bubble, 2 taken-branch bubbles (see fit 17) |
| alu-loop | 8.0 / 8.0 | 8.0 / 8.0 | 6 instructions: 2 taken-branch bubbles |
| ld-stride-use | 29.0 / 8.0 | 22.0 / 8.0 | the missed load's word used by the next instruction: no refetch any more |
| memcpy-32k | 12.3 / 7.0 | 10.5 / 7.0 | ldw,ma / stw,ma per word, a miss every 8th of each |
| st-stride32 | 30.0 / 6.0 | 22.0 / 6.0 | one store miss per iteration (a quarter of the victims dirty) |

The suite: 985,301 -> 864,899 cycles (-12 %). cputest 13/13, cosim 8/8,
run-rom.sh pass (section 10 of system.md will have the fit).

## 6. Fit 17 (2026-10-14): a D-predicted target looked up in the redirect cycle

The fetch unit issued the next sequential address into F1 in the same cycle
D predicted a branch, then killed it and only recorded the target in `nf`,
so the target's I-cache read started a cycle later: 2 bubbles per predicted
taken branch (`+ftrace` in `cputest_top`, the ALU loop: addib in D at c, the
slot in D at c + 1, the target in D at c + 4). Now the redirect block issues
the target into F1 at once when F1 is free (`redir_issue`; the cache's
lookup address takes `redir_target` from D's adder -- the timing of that
path is what the next Quartus fit measures). E's redirects (BV/BE/BLE/BLR,
mispredicts) are left alone: their target comes out of the ALU.

perf, fit 16 -> fit 17 (run 1 / run 2 per iteration):

| kernel | fit 16 | fit 17 |
|---|---|---|
| ld-stride32 | 25.0 / 6.0 | 25.0 / 5.0 |
| ld-use-chain | 5.0 / 5.0 | 4.0 / 4.0 |
| alu-loop | 8.0 / 8.0 | 7.0 / 7.0 |
| ld-stride-use | 22.0 / 8.0 | 21.0 / 7.0 |
| memcpy-32k | 10.5 / 7.0 | 9.5 / 6.0 |
| st-stride32 | 22.0 / 6.0 | 22.0 / 5.0 |

The suite: 864,899 -> 815,673 cycles (-6 %; -17 % over fit 15). Every
loop's taken branch is one cycle cheaper; the branch suite (every form,
nullification, delay-slot branches) passes unchanged.

## 7. Fit 18 (2026-10-15): closing the timing of fits 16-17

The whole-core fit of fits 16-17 (build 54, seed 4) missed the core clock by
0.440 ns (TNS -2.263, 62.25 MHz; 36,233 ALMs). The twelve worst paths were
two families (`quartus_sta` `report_timing -npaths 12`):

1. `w_valid` -> `w_walking_tlb` -> `tlb_op_space` mux -> `pa_tlb` `n_tag` ->
   the 64-entry compare chain -> `n_sel` -> the OR tree -> `pg_hit` (-0.44 ..
   -0.23 ns, 12 LUT levels, 15.4 ns of data delay). Not new: the path of
   builds 37 and 48, placement-dependent. The CAM compares an operation's
   tag in the cycle the W stage requests it (`op_accept`), so the request and
   the tag mux -- both decoded from `w_valid`/`wst` -- sit in front of the
   compare. **Cut**: `tlb_op_req`, `tlb_op_space` and `tlb_op_off` go to the
   TLB from registers (`*_r`, one cycle late); an operation (a walker insert,
   a TLB instruction) starts one cycle later while W holds. `op_accept` and
   `n_tag`'s select are then registers in, compare out.
2. D's target select -> `pa_icache`'s data RAM address (-0.24 .. -0.20 ns):
   fit 17's immediate issue took `redir_target` from D's adder
   (`d_iaoq_f + 8 + disp`). **Cut**: the PC-relative target is added from
   F2's registers (`f2_target`, the displacement from the opcode: 17-bit for
   major 3A, 12-bit otherwise) and registered into D (`d_target_r`); D's
   prediction and `e_target` use the register. Identical cycle counts.

Fit 55 = fit 17 + cut 2; the TLB cut (1) is in the tree for the fit after it
if 55 still misses on that family. perf unchanged; tlbx +0.4 % cycles.

## 8. Fits 19+ (2026-10-15): the last tenth of a nanosecond

Fit 55 (= 17 + the F2 adder): core -0.036 ns, 36,612 ALMs; the TLB family
gone from the top twelve, the worst now `w_vec`/`w_walk_go` -> `adv` ->
the E operand select -> the ALU (physical synthesis retimes `e_fb_sel`
forward). Fit 56 (+ the registered TLB operation): -0.105 ns on one path
with the next at +0.012: `w_insn[29]` -> the FPU's store-data select
(`insn[31:26] == 0B`, FSTD or FSTW) -> `dc_st_data` -> the store-to-load
forward into M's `m_rdata` -> the M -> D bypass `m_fw_rt` -> `e_gra`
(retimed into the ALU's operand mux) -> `opa_sh`, 15.07 ns of data delay,
2.2 ns of it one route. **Cut**: the FPU takes the store's size from the
core's decoded control word (`st_dbl` = `w_c.size == 3`) instead of
decoding the opcode on the store-data path; the FR index is still
`insn[4:0]`. fp/fpedge/mem pass. Fit 57 = 56 + this cut (seed 4), then
seeds 1-3 if it still misses (builds 58-60).

## 9. Open items

- Seed 1 of fit 15's RTL, if one more point of the spread is wanted (seed 3
  gave 69.3 MHz, +1.19 ns).
- The conditional shift/extract/deposit nullify path (D +2.41 now; was
  the next item when the budget was tight) needs nothing unless the system
  integration eats the margin.
- The TLB's PID-match area (above) if the whole machine runs short of
  ALMs.

- Prediction in F2 instead of D (see 2.1) once the real F2 (tag compare +
  select) exists and its slack is known.
- The caches' M10K output registers: the plan is registered outputs with the
  compare in F2 (I side) and M (D side); if the D-side compare + load align
  does not fit M, the fallback is the compare in W with a second load-use
  bubble (the PowerPC core measured that at 9-14 % cycles).

### 2026-10-18: D's early I-cache lookup off E's paths (build 64 -> 65)

Build 64 (the area-plan trims elsewhere, no CPU change) placed the CPU's
E-redirect paths worse: core setup -1.479 ns, every failing path from
`e_fa_sel`/`e_fb_sel` through the BV/BE/BLR target adder (`br_target`) and
`redir_target` into the I-cache tag RAM's read address (13 levels, 16.4 ns,
the last hop 2.37 ns). The RAM never used E's target -- the early lookup
(`redir_issue`, 2026-10-14) is D's only -- but `ic_lk_addr` muxed
`redir_target` (E's or D's) and its select and `lk_en` depended on `redir`
and `redir_from_e`. Now `pa_core` exports `redir_d`/`redir_d_target` and
`pa_fetch` decides the lookup from D's side alone (`d_issue`: the D-redirect
branch's "F1 left free" rule with D's slot compares); if E or W overrides D
in that cycle the lookup was for nothing and `ic_lk_drop` keeps the I-cache
from marking it valid (it trusts a valid lookup to be F1's: RPN compare
only), so `reissue` looks F1 up again. No cycle cost except one in that rare
overlap. cputest 13/13, cosim 8/8, run-rom PASS.

## 10. The FPU beside the pipeline, and what an OS does (2026-11-19/20)

The user's request of 2026-11-19: the CPU and the FPU "as fast as possible",
every clock still met; "the core seems kind of slow when the OS is running".
Branch `cpu-fpu-speed`.

### 10.1 The baseline: build 65 on the board

UnixBench (the portable harness, `../byte-unixbench` `portable-hpux1020-r1`,
HP C A.10.32.30, `+O2 +DA1.1`) on HP-UX 10.20, build 65, the .92 board, full
runs (10 passes; index against the SPARCstation 20-61 = 10):

| Test | Result | Index |
|---|---|---|
| Dhrystone 2 (`ubench`, static) | 81,344 lps | 7.0 |
| Whetstone double (`ubench`) | 15.1 MWIPS | 2.7 |
| Arithoh / short / int / long / float / double | 2,987,471 / 4,440 / 4,670 / 4,671 / 5,361 / 5,356 lps | |
| Tower of Hanoi | 1,426 lps | |
| Dhrystone 2 / Whetstone (`ubrun`, shared libc) | 79,097 lps / 15.1 MWIPS | 6.8 / 2.7 |
| Execl | 37.0 lps | 8.6 |
| File copy 1024 / 256 / 4096 | 240 / 210 / 840 KBps | 0.6 / 1.3 / 1.4 |
| Pipe throughput | 11,055 lps | 8.9 |
| Context switching | 3,785 lps | 9.5 |
| Process creation | 81.8 lps | 6.5 |
| Shell scripts 1 / 8 | 63.9 / 8.4 lpm | 15.1 / 14.0 |
| System call overhead | 19,585 lps | 13.1 |
| Index (`ubrun`) | | 5.0 |

Whetstone's ten-second pass by section (`ubench -v`):

| Section | Rate | Time | Share |
|---|---|---|---|
| N1, N2, N6 floating point (array, `pa()`, `p3()`) | 5.0 / 3.8 / 2.5 MFLOPS | 0.05 + 0.53 + 3.27 s | 39 % |
| N5 sin, cos, atan | 0.372 MOPS | 3.35 s | 33 % |
| N8 exp, log, sqrt | 0.320 MOPS | 1.74 s | 17 % |
| N3, N4, N7 integer (if-then-else, fixed point, assignments) | 24.5 / 6.9 / 10.5 MOPS | 0.06 + 0.68 + 0.26 s | 10 % |

Nine tenths of it is FP: operations in line and inside libm. The static
binary linked **`/usr/lib/pa1.1/libm.a`** (its `sin` is `b,l __math_dsin`, a
symbol only that archive has; `fmpyadd` 174 times in the binary), so the
library is not the reason. A real 715/64 is SPECint92 80.6 / SPECfp92 109.4
(OpenPA) against the index machine's roughly 89 / 103: about 9 on integer and
10-11 on FP would be parity. No period Whetstone figure for a 715 was found
(the archives that have them could not be reached); a HP data sheet quotes
77.5 "Dhrystone" for the 715/64 without the version.

The file-copy rows (0.6-1.4) are the SCSI target / `hps_io` path, the same
finding as the 11i install (section 9, `RESUME-20261015`): reported to the
user as the system stream's item, not touched here.

### 10.2 The perf suite's new kernels, on build 65's core

`tests/cpu` `gen_perf` got FP kernels and the things an OS does
(`tests/cpu/README.md` has the list). Cycles per iteration, warm:

| Kernel | Build 65 | What it showed |
|---|---:|---|
| `fadd-dep`, `fmpy-dep`, `fadd-indep`, `fmpy-indep` (8 operations) | 96.0 | 12 cycles an operation whether or not it needs the one before: W, the operand read, the registered start, six engine states, done -- and the next FP instruction waiting in D all the while (S-012) |
| `fdiv-dbl`, `fsqrt-dbl` (2 operations) | 131.9, 129.9 | 66 / 65 cycles each |
| `fcmp-ftest` (2 compare / test / nullified) | 25.0 | 12.5 a pair |
| `daxpy-1k` (5 instructions) | 30.1 | |
| `poly-horner` (16 operations), `poly-fmpyadd` (8 pairs) | 200.0, 168.0 | 12.5 an operation, 21 a pair instruction |
| `whet-pa` (15 operations and a divide) | 260.4 | |
| `call-ret` (bl, slot, bv, slot) | 8.75 | 4.75 bubbles a call and return |
| `rfi-loop` (rsm, 5 mtctl, rfi, branch) | 37.0 | every MTCTL holds D for three cycles; RSM and RFI flush |
| `tlb-walk` (a walked load, 3 more instructions) | 35.2 | a walk is 31 cycles: the PDIR read 6, two TLB inserts of 8 each, the replay 7 |
| `code-64k` (cold) | 3.13 per instruction | 17 cycles an I-cache line miss |

### 10.3 The FPU

**The design** (cpu.md 6.11): operations run beside the pipeline -- operands
read in D, add / multiply in E, normalise in M, round in W -- and commit in
W, in program order. D waits only for a source register that an operation or
load ahead has not written. The unimplemented exception still traps the next
FP instruction: by E's check, or by the same check as the instruction enters
W when the operation that sets T committed while it was already past E.
FDIV does 3 quotient bits a cycle, FSQRT 2 root bits. The pair instructions
are two operations: the multiply goes ahead while the instruction waits a
cycle in D. FTEST takes the compare bit of an FCMP still in M or W.

**How it got its shape: five fits.** The first version read the operands in E
and did classify + align / add + count + normalise / round in three stages.
It passed every suite and missed 64 MHz by 5.6 ns: in this device (85 %
full) a level of logic is 1.0-1.5 ns with its route, about twice what the
plain LUT delay suggests, so a stage holds ten levels, not fifteen.

| Fit | What | Core setup | ALMs | Worst FPU stage |
|---|---|---:|---:|---|
| build 65 | the release (sequential FPU) | +0.312 | 35,527 | |
| 1 | operands read in E, three stages | -5.565 (TNS -6,973) | 35,711 | E: read + classify + compare + align + sticky, 20.5 ns |
| 2 | four stages: read / classify / compare in D, add in E, count + shift in M, round in W; the pair instructions as two operations (three register-file copies again); the walker's single insert | -2.053 | 35,791 | W: round -> the write's select -> 6 MLAB arrays and the fr0-fr3 flip-flops, 17.5 ns; D -1.06; the T check in W in front of the trap vector -1.4 |
| 3 | the result straight to the MLABs (singles in both halves, fr0-fr3 targets a cycle late, S-030); the sticky bit made in M; both distances beside the compare; the recurrence started on the opcode; the T check a flip-flop (`w_tl`); MTCTL / SSM / RSM (10.4) | -2.885 | 35,597 | D -1.88 (the decode in front of the read address: 4.5 ns), M -0.90 (a 58-bit priority chain synthesised as a chain) |
| 4 | the decode in F2, registered into D; the zero counts as trees; FTEST's forward | -2.229 | 36,060 | D -1.07 (the distance clamp, four levels behind the subtract) |
| 5 | the distance saturated in one level | -1.849 | 36,032 | D -0.96, M -0.53; every other FPU stage positive |

From fit 3 on the worst paths are not the FPU's: the D-cache RAM's output
mux -> `m_rdata` -> the M -> D bypass -> the ALU (a 3.6 ns hop from the RAM
columns at X23-35 to the core at X60), F2 -> the I-cache address, `m_result`
-> the TLB's `pg_hit`, `(eirr & eiem) != 0` -> `w_vec` -> `w_hold` -> the
register file (4.3 ns across). The same paths that had +0.3 ns in build 65
with seed 4 and -0.36 / -0.36 / -0.98 with seeds 1-3 (section 8): placement.
The FPU's stage registers now move with `adv`, which ties another 900
flip-flops to W's control.

**Verification.** `tb_fpu` (3,924 vectors, QEMU's and the PCX-L model's);
`fp`, `fpedge`; the new **`fpseq`** suite: 260 random streams of FP
instructions (dependent operations, pair instructions, loads and stores,
compare / test, divides, the unimplemented exception and its trap storm,
timer interrupts in the stream) on build 65's core and on this one: the same
6,330,600 instructions retired, the same 1,746 interruptions, every word
equal. One difference was found the other way: build 65 compared the other
half of the register too in `fcmp,sgl` (cpu-requests #11).

### 10.4 Three things for the OS

* **The walker inserts once.** `TLB_INS_AP` writes the address and the
  protection word in one operation with the state IxTLBA + IxTLBP leave
  (including the lock-out case); the TLB's engine reports done with its last
  target instead of two states later; the PDIR read reports done with its
  second doubleword. A walk: 31 -> 20 cycles.
* **MTCTL serialises only what must be.** A write of IVA, EIEM, EIRR,
  CR17-CR22 or a temporary (CR24-CR31) is used before W only by MFCTL and the
  fast TLB inserts, so only those (and the memory-management group and DIAG)
  wait in D for it; the PIDs, the CCR, the recovery counter, the timer and
  the space registers hold everything as before.
* **SSM / RSM / MTSM flush only for D or P.** The I, Q and R bits are used
  in W alone, so masking interrupts no longer refetches the pipeline; their
  GR result is now a late result (`late_rt`).

`rfi-loop`: 37.0 -> 16.0 cycles.

### 10.5 The perf suite, build 65 -> this branch

| Kernel | Build 65 | Now | x |
|---|---:|---:|---:|
| `fadd-dep`, `fmpy-dep`, `fadd-sgl-dep` | 96.0 | 32.0 | 3.00 |
| `fadd-indep`, `fmpy-indep` | 96.0 | 11.0 | 8.70 |
| `fdiv-dbl` / `fdiv-sgl` | 131.9 / 132.0 | 46.1 / 26.1 | 2.86 / 5.05 |
| `fsqrt-dbl` | 129.9 | 64.1 | 2.03 |
| `fcnv` | 41.0 | 20.0 | 2.05 |
| `fcmp-ftest` | 25.0 | 9.0 | 2.77 |
| `daxpy-1k` | 30.1 | 13.1 | 2.30 |
| `poly-horner` / `poly-fmpyadd` | 200.0 / 168.0 | 68.1 / 38.1 | 2.94 / 4.41 |
| `whet-pa` | 260.4 | 81.7 | 3.19 |
| `rfi-loop` | 37.0 | 16.0 | 2.31 |
| `tlb-walk` | 35.2 | 24.2 | 1.45 |
| `call-ret`, `code-64k`, the load / store / ALU kernels | | | 1.00 |

cputest 14/14 (with `fpseq`), cosim 8/8, run-rom PASS.

### 10.6 On the board

HP-UX 10.20 boots multi-user (.92, 64 MB); UnixBench as in 10.1, the same
binaries, full runs. (First measured on fit 5's build, which missed the
slow-corner timing by 1.8 ns: a functional check and a first number.)

| Test | Build 65 | This branch | x |
|---|---:|---:|---:|
| Dhrystone 2 (`ubench`) | 81,344 lps | 90,709 lps | 1.12 |
| Whetstone double (`ubench`) | 15.1 MWIPS | 36.0 MWIPS | 2.38 |
| -- N2 / N6 floating point | 3.8 / 2.5 MFLOPS | 12.3 / 5.1 MFLOPS | 3.2 / 2.1 |
| -- N5 sin, cos / N8 exp, sqrt | 0.372 / 0.320 MOPS | 1.170 / 0.850 MOPS | 3.1 / 2.7 |
| -- N4 fixed point | 6.9 MOPS | 13.7 MOPS | 2.0 |
| Arithmetic short / int / long | 4,440 / 4,670 / 4,671 lps | 10,771 / 10,413 / 10,417 lps | 2.3 |
| Arithmetic float / double | 5,361 / 5,356 lps | 26,175 / 19,059 lps | 4.9 / 3.6 |
| Execl | 37.0 lps | 38.4 lps | 1.04 |
| Pipe throughput | 11,055 lps | 11,682 lps | 1.06 |
| Context switching | 3,785 lps | 4,354 lps | 1.15 |
| Process creation | 81.8 lps | 83.1 lps | 1.02 |
| Shell scripts 1 / 8 | 63.9 / 8.4 lpm | 65.7 / 8.5 lpm | 1.03 |
| System call overhead | 19,585 lps | 21,150 lps | 1.08 |
| File copy 1024 / 256 / 4096 | 240 / 210 / 840 KBps | 246 / 204 / 844 KBps | 1.00 |
| Index (`ubrun`) | 5.0 | 5.6 | |

Whetstone's results are the same to the last digit. Integer code gains too:
PA-RISC 1.1 multiplies through the FPU (`xmpyu` between an FP store and a
load), hence Dhrystone's 12 % and
the arithmetic tests' 2.3x.

### 10.7 Seven more fits, and what they showed

Fits 6-12 took the unit apart from the core crossing by crossing, in this
order: W's redirect no longer in front of the unit's stage enables (the
kill is applied a cycle late to what the stages hold); the interlock
`d_wait` a flip-flop worked out a cycle ahead; the FP store's source read in
M and registered; the operands read while the instruction is in F2, with the
last two commits kept beside the file (`lw`, `lw2`) so that the file can be
written a cycle late; a front end that runs free (no enable from the core);
and, in the core, the pipeline's data registers on `w_hold_nt` and E's
translate flag registered (cpu.md 6.12).

| Fit | Core setup |
|---|---:|
| 6 | -2.056 |
| 7 | -2.277 |
| 8 | -1.834 |
| 9 | -2.836 |
| 10 | -2.504 |
| 11 | -2.023 |
| 12 | -2.391 |
| 5 with seed 1 | -1.838 |

Every FPU-internal stage and every FPU <-> core crossing is positive from
fit 10 on. The failing paths are
the core's own -- the D-cache output -> the M -> D bypass -> the ALU, F2 ->
the I-cache address, `m_result` -> the TLB's `pg_hit`, the interruption
select -> `w_hold` -> the register file -- each a level or two of *route*
longer than in the release. The calibration fits say why:

| Tree | Core setup | ALMs | |
|---|---:|---:|---|
| build 65's sources, refitted here | +0.271 | 35,016 | |
| build 65's FPU + the walker, MTCTL and SSM / RSM changes (`scratch/osonly`) | +0.018 | 35,510 | every clock met |
| the pipelined FPU (fits 2-12) | -1.8 ... -2.9 | 35,600-36,100 | |

The eight fits above were read wrongly at the time ("the pipelined unit is
pulled into the core"); section 11 has what it was.

## 11. What the fits did not survive: chained subtracters (2026-11-20)

Fits 2-12 of section 10 and five more seeds of a faster *sequential* unit
all missed 64 MHz by 2-3 ns, always in the integer core. Seeds moved the
result by half a nanosecond; the gap was five times that. The cause was
found by taking the tree apart one change at a time, each with one fit and
the path report of `scratch/paths.tcl` (the 600 worst endpoints, one per
endpoint, grouped into families).

### 11.1 The experiments

| Fit | Tree | Core setup | ALMs |
|---|---|---:|---:|
| b65 | build 65's sources, refitted here | +0.271 | 35,016 |
| osonly | build 65's FPU + the walker, MTCTL and SSM / RSM changes (10.4) | +0.018 | 35,510 |
| def14 | the sequential unit behind the new ports + every core-side change of cpu.md 6.12 | **+0.677** | 35,336 |
| def15 | def14 + a faster sequential unit: divide 3 bits a cycle, square root 2, operands read in the commit cycle | -2.505 | 35,617 |
| def15, seeds 1 / 2 / 3 / 5 | the same netlist | -2.980 / -2.501 / -2.155 / -3.261 | |
| def16 | def14 + **only** the engine's 3-bit divide and 2-bit square root (the unit's registered hook-up as in def14) | -2.536 | 35,671 |
| def17 | def16 + the redirect's + 4 beside the target (11.2) + the TLB's protection in LUT RAM (11.3) | -3.304 | 33,519 |
| def18 | def17 with def14's one-bit engine | **+0.603** | 33,295 |
| pipe13 | def18's core + the **pipelined** unit, its recurrence one bit a cycle | **+0.627** | 34,007 |
| pipe14 | pipe13 + the radix-4 divide of 11.4 | **+0.267** | 34,199 |

def14 -> def16 changes one file (`pa_fpu.sv`) and nothing between the FP
unit and the core; def17 -> def18 changes it back. 2,150 ALMs less (def17)
did not help: it is not area. Two of def15's 600 failing endpoints are in
the FP unit; the rest are the core's own families:

| Family | Endpoints | Worst |
|---|---:|---:|
| A: M / E bypass -> ALU -> branch condition -> `redir_target` -> + 4 -> the fetch unit's `nb`, `nf`, `f1/f2_iaoq_b`, D's `d_iaoq_b` | ~170 | -3.26 |
| B: `m_base` / `m_result` -> E's address -> the TLB's compare -> `pg_hit` / `sel` | ~30 | -2.93 |
| C: `d_iaoq_b` -> the I-cache RAM's address | several hundred | -1.47 |
| D: `d_insn` -> the ALU's operand select | 6 | -1.70 |

Family B has 4 ns of logic and 13-14 ns of wire, single hops of 2.0-2.4 ns:
with 407 of the device's 553 M10K blocks in the caches, the logic that
touches every RAM column only meets 64 MHz when the placer keeps it tight.
**A recurrence that chains three 57-bit subtracters (or two 60-bit
compare-subtracts) in one cycle** is, during placement, the longest thing in
the design; the placer spends itself on it and the core's cluster comes out
2-3 ns longer, whichever FP unit carries the recurrence. `pa_fpdp` had the
same recurrence from fit 1 of section 10 on, which is what its twelve fits
measured.

Rule: no carry chain behind another in one cycle in this device, even far
from the critical paths. Fitter settings and seeds are no answer (the
project's are at their maximum already).

### 11.2 The redirect's + 4 beside the target (family A)

The fetch unit's next IAOQ back after a branch redirect was `redir_target +
4`: an adder behind the E / D target select, behind the branch condition.
The core now gives `redir_tp4` (and D's `redir_d_tp4` / `_tp8`) from adders
of their own beside each target's: `e_target + 4`, `e_iaoq_b + 8`, `fb + (fa
<< 3) + 4`, `fb + disp + 4`, `e_iaoq_f + 12 + (fa << 3)`; the privilege bits
are the target's. No cycle changes; a simulation-only assertion in
`pa_fetch` checks them against `redir_target + 4` on every redirect.

### 11.3 The TLB's protection in LUT RAM

The TLB was 5,059 ALMs, more than the integer core (4,412): each of the 64
page entries had its 46 payload bits in flip-flops and its own four-way PID
compare, so that the lookup needed no index. The paths that leave the
payload have about 3 ns more room than the core's worst, so:

* the **RPN stays** in flip-flops behind the one-hot select (it is in front
  of the D-cache's tag compare);
* the **protection** (`ar`, `aid`, T, D, B, U: 26 bits) is in two 32-entry
  MLABs, read by the hit's index, which is encoded beside `pg_hit` in E and
  registered; **one** PID compare behind the read (the block entries' as
  before);
* entries with the same tag (DR8 force-pointer inserts make them) hold the
  same payload; `uniq` marks the lowest written by the last insert as the
  one that answers, so the select is one-hot and the index exact (STUBS
  S-031 for the one case that differs).

TLB 5,059 -> about 2,900 ALMs; the machine 35,671 -> 33,519 (85 % -> 80 %).

### 11.4 Two quotient bits a cycle without a chain

The pipelined unit's recurrence has its bits per cycle as settings
(`PA_FP_DIVB`, `PA_FP_SQB` in `pa_fpdp.sv`). `PA_FP_DIVB = 2`, the default,
is a radix-4 step: `4r - 2b`, `4r - 4b` and `4r - 6b` subtracted side by
side and the largest non-negative one taken -- the depth of the one-bit step
(one subtract and a select). The odd first bit (57 and 27 quotient bits) is
a one-bit step, during which 3b is added up. The double divide's recurrence
takes 29 cycles (19 with the chain, 57 at one bit), the single's 14. The square root is still one bit a
cycle (STUBS S-032).

### 11.5 The default build (fit pipe14)

`pa_cpu` now takes the **pipelined** FP unit by default; `PA_FPU_SEQ` selects
build 65's sequential one (`CORE=pipeseq`, `FPU=seq tests/run-rom.sh`).

Fit pipe14: **every clock met** -- core setup +0.267, HDMI +0.253, pixel
clock +1.048, worst hold +0.101, no negative slack -- 34,199 ALMs (82 %).

| Kernel (cycles per iteration, warm) | Build 65 | pipe14 | x |
|---|---:|---:|---:|
| `fadd-dep`, `fmpy-dep`, `fadd-sgl-dep` | 96.0 | 32.0 | 3.00 |
| `fadd-indep`, `fmpy-indep` | 96.0 | 11.0 | 8.70 |
| `fdiv-dbl` / `fdiv-sgl` | 131.9 / 132.0 | 66.1 / 36.1 | 2.00 / 3.65 |
| `fsqrt-dbl` | 129.9 | 120.1 | 1.08 |
| `fcnv` / `fcmp-ftest` | 41.0 / 25.0 | 20.0 / 9.0 | 2.05 / 2.77 |
| `daxpy-1k` | 30.1 | 13.1 | 2.30 |
| `poly-horner` / `poly-fmpyadd` | 200.0 / 168.0 | 68.1 / 38.1 | 2.94 / 4.41 |
| `whet-pa` | 260.4 | 91.7 | 2.84 |
| `rfi-loop` / `tlb-walk` | 37.0 / 35.2 | 16.0 / 24.2 | 2.31 / 1.45 |
| the load / store / ALU / call kernels | | | 1.00 |

On the board (.92, HP-UX 10.20, the binaries and runs of 10.1; the build
that meets timing, not fit 5's):

| Test | Build 65 | def18 (sequential FPU) | pipe14 |
|---|---:|---:|---:|
| Dhrystone 2 (`ubench`, steady passes) | 81,344 lps | 81,700 | **90,200** |
| Whetstone double (`ubench`) | 15.1 MWIPS | 15.1 | **33.2** |
| -- N2 / N6 floating point | 3.8 / 2.5 MFLOPS | | 11.0 / 4.5 |
| -- N5 sin, cos / N8 exp, sqrt | 0.372 / 0.320 MOPS | | 1.136 / 0.755 |
| Arithmetic short / int / long | 4,440 / 4,670 / 4,671 lps | | 9,188 / 8,921 / 8,923 |
| Arithmetic float / double | 5,361 / 5,356 lps | | 21,638 / 14,597 |
| Dhrystone 2 / Whetstone (`ubrun`) | 79,097 / 15.1 | 79,255 / 15.1 | 87,554 / 33.8 |
| Execl | 37.0 lps | 38.6 | 37.6 |
| File copy 1024 / 256 / 4096 | 240 / 210 / 840 KBps | 245 / 212.5 / 844 | 241 / 208 / 836.5 |
| Pipe throughput | 11,055 lps | 11,402 | 10,899 |
| Context switching | 3,785 lps | 4,272 | 4,218 |
| Process creation | 81.8 lps | 84.4 | 84.1 |
| Shell scripts 1 / 8 | 63.9 / 8.4 lpm | 64.7 / 8.4 | 65.4 / 8.5 |
| System call overhead | 19,585 lps | 20,777 | 20,928 |
| Index (`ubrun`) | 5.0 | 5.2 | **5.5** |

(The first Dhrystone passes of a run started right after boot are slow while
HP-UX finishes starting; `ubench`'s own average includes them.)

Gates on this tree: cputest 14/14 with either FP unit, run-rom PASS, HP-UX
multi-user and both benchmark runs on the board.

### 11.6 Open

* The square root at one bit a cycle (S-032); a radix-4 root step the same
  way as the divide's.
* Families A-C still close by a few tenths: the late branch condition as the
  last select in front of the fetch registers (A), a small first-level TLB
  in E with the 64-entry compare a cycle later on its miss (B).
* `verilator/tb` `tb_fpdp` (the datapath alone) crashes at start, with the
  original recurrence too; the suites and `fpseq` cover the unit meanwhile.

## 12. Branch prediction, and what 80 MHz would take (2026-11-20)

### 12.1 A return stack and a history table (fit bp1)

A branch that redirects from E costs 3 bubbles, one that D predicts costs 1
(`call-ret`: 17 of a loop's 35 cycles were bubbles). D predicted only BL,
GATE and backward conditional branches. Two predictors now feed the same D
redirect; neither changes what E does with a wrong prediction:

* **Return stack**: 8 entries. A link to `rp` (BL, BLR, GATE) pushes its link
  value as it leaves E, `bv %r0(%rp)` pops. A `bv %r0(%rp)` in F2 takes the
  top as its target (`d_target_r`), D predicts it, and E compares the register
  with it (`e_ret_target`: no adder, the index is GR0).
* **History table**: 128 two-bit counters in four 32-entry MLABs, indexed by
  IAOQ bits 2-8, read while the branch is in F2. A counter says how often the
  branch went *against* the static rule (backward taken, forward not): 2 or 3
  flips D's prediction. Updated from M's registers (the write is idempotent
  while M holds), so the ALU's condition is not in front of the RAM's write.

| Kernel (cycles per iteration) | pipe14 | bp1 | x |
|---|---:|---:|---:|
| `call-ret` | 8.75 | 6.75 | 1.30 |
| `br-fwd-taken` (new: a forward branch always taken) | 8.00 | 6.00 | 1.33 |
| `br-alternate` (new: taken, not taken, ...) | 7.00 | 7.50 | 0.93 |
| every other kernel | | | 1.00 |

Fit bp1: every clock met, core setup +0.270, HDMI +0.298, hold +0.254;
34,477 ALMs. cputest 14/14 (both FP units), cosim 8/8, run-rom PASS. On the
board (.92, HP-UX 10.20): **Dhrystone 96,900 lps** (build 65: 81,344; pipe14:
90,200), Whetstone 34.3 MWIPS, system call overhead 21,336 lps, index 5.6.

### 12.2 The clock: measured, not changed

The clock is one setting now (`scratch/setclk.py MHZ` writes the PLL's two
outputs, the SDRAM clock's 270-degree shift and the three `CLK_HZ`); the
machine stays at 64 MHz.

| Fit | Constraint | Core setup | Reached |
|---|---:|---:|---:|
| f80 (measurement only) | 12.500 ns | -2.218, TNS -1,900 | 14.72 ns = 67.9 MHz |
| f68 | 14.706 ns | -0.931 | 15.64 ns = 63.9 MHz |

The two do not agree: a fit lands between 14.7 and 15.6 ns whatever it is
asked for, so 64 MHz is met with little to spare and 68 MHz is not there
without shorter paths. At 12.5 ns the failures are not one family but all of
them at -1.2 ... -2.2 ns: the space register select -> the TLB's compare ->
the hit index; the D-cache RAM -> the bypass -> the ALU's operand registers;
D's decode -> the operand select; the L1 I-cache -> F2; D's decode -> the
I-cache RAM's address; and `nf` -> the I-cache RAM's address, a register to a
RAM with nothing but wire between. 80 MHz is another pipeline stage in the
fetch, the TLB lookup and the load path, not a cut.

## 13. The branch target buffer (2026-11-20, fit rc1)

### 13.1 What it does

D's prediction costs one bubble per taken branch. A 64-entry buffer in the
fetch unit ({valid, address bits 8-15, target} in LUT RAM, read with F1's
address) removes it: when F1's instruction has an entry and its delay slot
is issued, the slot gets the target as its IAOQ back and the next fetch is
the target -- branch, slot, target. PA-RISC's delay slot gives the lookup a
whole cycle. The core checks every use:

* a branch D predicts whose buffered target equals D's target (compared a
  stage early, `d_bt_ok`) needs no redirect (`d_follow`);
* a wrong or missing target redirects from D as before and writes the entry;
* an instruction that was steered and is not predicted taken (an address
  alias, a history-table flip, a branch behind a branch) is flagged
  (`e_bad`) and E redirects to its successor and clears the entry. D does
  not predict in the cycle E does that (E's redirect wins in the fetch unit).

Nothing read from the RAM goes unchecked: an entry read in the cycle it is
written is undefined in the device, so target + 4 is added behind the read
and not stored. The return stack's top is forwarded from a link still in E
(with no bubble a callee's first instruction is in F2 while its call is in
E).

### 13.2 What it found: a delay slot run twice (cpu-requests #12)

Every suite passed, and on the board HP-UX 10.20 came up with `inetd`
killed by "SIGSEGV for stack growth failure", `getkinfo` by SIGILL and no X
server -- at the same place every time. Found on the board, not in
simulation (no HP-UX image on the build machine):

* the buffer switched off (a macro): HP-UX boots; so not the other two
  changes of this fit (below);
* the buffer's behaviour selected from spare OSD status bits (one build,
  the config file rewritten and the core reloaded for each try): steering
  with D never trusting it still fails, so not the zero-bubble timing;
  entries for BL only: boots; for `bv` returns only: boots; for
  **conditional branches only: fails**.

A branch to itself with the work in its delay slot (`addib,>= -1,%r24,.`
with a `stbs,ma` behind it: HP-UX's memory-clear loops) is fetched branch,
slot, branch, slot once the buffer steers it. On a redirect the fetch unit
looks for "the slot" by address among what it will still hold, but not at
the instruction F2 hands to D in that cycle; it found the next iteration's
copy of the slot and kept it too: one store too many per redirect. The flaw
was in the fetch unit before (cpu-requests #10 was its E-side cousin); it
needs the slot's address fetched again within two instructions, which only
the buffer produces. Fixed in `pa_fetch` (`slot_found`, `d_issue`).

What stays in the tree for it: the perf kernel `br-self-slot`; the test
bench's **duplicate-retire check** (an address retired twice in a row with no
interruption between fails the suite); the macros `PA_BTB_OFF`,
`PA_BTB_NOTAG` (every entry matches: wrong steering all the time) and
`PA_BTB_NOTRUST` (D always redirects), with which `br-self-slot` showed
8,188 duplicate retires before the fix and none after; the suites pass 14/14
under both.

### 13.3 Two cuts that came with it

The buffer's first fit missed by 22 ps in one path, E's explicit space
register select -> the TLB's compare -> the hit index. So the s field's and
the sr field's space registers are read in D and registered (`e_sr_s2`,
`e_sr_i`; BLE now holds the memory-management group in D as MTSP holds
everything), and the hit index is encoded in M from the registered one-hot
select, where the protection's read has 2.5 ns to spare.

### 13.4 Results

| Kernel (cycles per iteration) | bp1 | rc1 | x |
|---|---:|---:|---:|
| `ld-stride32`, `st-stride32` | 5.0 | 4.0 | 1.25 |
| `ld-use-chain` | 4.0 | 3.0 | 1.33 |
| `alu-loop`, `ld-stride-use` | 7.0 | 6.0 | 1.17 |
| `memcpy-32k` | 6.0 | 5.0 | 1.20 |
| `call-ret` | 6.75 | 5.5 | 1.23 |
| `br-fwd-taken` / `br-alternate` | 6.0 / 7.5 | 4.0 / 6.0 | 1.50 / 1.25 |
| `fadd-indep`, `fcmp-ftest`, `daxpy-1k` | 11.0 / 9.0 / 13.1 | 10.0 / 8.0 / 12.1 | 1.10 / 1.12 / 1.08 |

Fit rc1: every clock met -- core setup +0.177, HDMI +0.252, hold +0.254;
34,419 ALMs. cputest 14/14 (both FP units), cosim 8/8, run-rom PASS.

On the board (.92, HP-UX 10.20, the binaries of 10.1; the fixed build with
the debug switch still in, 71 ps short; rc1 itself booted for the timings
below):

| Test | Build 65 | rc1 tree | |
|---|---:|---:|---:|
| Dhrystone 2 (`ubench`) | 81,344 lps | 101,076 | 1.24 |
| Whetstone double (`ubench`) | 15.1 MWIPS | 35.6 | 2.36 |
| Arithoh | 2,987,471 lps | 4,495,450 | 1.50 |
| Arithmetic short / int / long | 4,440 / 4,670 / 4,671 lps | 9,355 / 9,078 / 9,087 | 2.0 |
| Arithmetic float / double | 5,361 / 5,356 lps | 21,768 / 14,665 | 4.1 / 2.7 |
| Tower of Hanoi | 1,426 lps | 1,635 | 1.15 |
| Dhrystone 2 / Whetstone (`ubrun`) | 79,097 / 15.1 | 96,610 / 36.1 | 1.22 / 2.39 |
| Execl | 37.0 lps | 39.0 | 1.05 |
| File copy 1024 / 256 / 4096 | 240 / 210 / 840 KBps | 247.5 / 224 / 847.5 | 1.0 |
| Pipe throughput | 11,055 lps | 11,611 | 1.05 |
| Context switching | 3,785 lps | 4,387 | 1.16 |
| Process creation | 81.8 lps | 85.1 | 1.04 |
| Shell scripts 1 / 8 | 63.9 / 8.4 lpm | 68.4 / 8.9 | 1.07 |
| System call overhead | 19,585 lps | 22,380 | 1.14 |
| Index (`ubrun`) | 5.0 | **5.8** | |

Boot, core load to the login screen (a screenshot every 5 s with
`misterkvms-cli`, `scratch/boottime.py`): HP-UX 10.20 on .92 after a clean
shutdown, build 65 180 s and 215 s (the second with 35 s more before the
kernel's first output), rc1 165 s twice -- 60 s of ROM and kernel load
either way, then 120 s against 105 s of start-up scripts. HP-UX 11.11 on
the second board (.143): build 65 501 s and 481 s, rc1 526 s: disk-bound,
no gain (and no hang there with either).

## 14. Towards a faster clock: five cuts, and where the design sits (2026-11-20)

The user's aim: 80 MHz later, a step now. The clock is one setting
(`scratch/setclk.py`); `scratch/fitclk.sh MHZ TAG [EXTRA]` fits at a rate
with extra setup uncertainty during the fit only and analyses the result
again with the project's own constraints.

### 14.1 The cuts (none costs a cycle; the perf suite is identical)

| Cut | What |
|---|---|
| The decoder in F2 | `pa_decode` works on F2's word and its control word is registered into D with the instruction (`dc`): D starts from flip-flops. It was in front of the operand select and of the prediction decision that selects the I-cache's lookup address |
| The I-LAB's request registered | `it_space` / `it_vpn` pass a register in the core before the TLB's compare (the path from the fetch unit was the longest at 72 MHz); the refill comes a cycle later, `it_ack` still checks the request against the registered tag |
| MTSAR's value in registers of its own | `m_sar5` / `w_sar5` (the instruction's source register) forward the shift amount, not `m_result[4:0]`: the shifter's result into `m_result` and `m_result` into the shift amount were one loop for the retimer |
| D's data registers on `w_hold_nt` | the word, its control word, the front address and the prediction's inputs move on W's hold as it would be without an interruption, like E's, M's and W's (section 10); the valid bit, the IAOQ back and the buffer flag stay on `adv_d` |
| E's space selected in D | every case but the short pointer's (the s field, the sr field, IIASQ / ISR of the fast inserts) is selected in D into `e_sp_fix`; E picks between that and `sr[4 + base{0:1}]` |

### 14.2 Measurements

| Fit | Tree | Asked | Core setup | Reached |
|---|---|---:|---:|---:|
| f80 | bp1 (section 12) | 12.500 ns | -2.218, TNS -1,900 | 14.72 ns |
| f68 | bp1 | 14.706 | -0.931 | 15.64 |
| f72 | rc1 (section 13) | 13.889 | -1.144, TNS -192 | 15.03 |
| f72b | + the first two cuts | 13.889 | -0.367, TNS -3 | 14.26 |
| f70 | the same | 14.286 (+0.4 during the fit) | -0.349 | 14.64 |
| f70b | + MTSAR | 14.286 (+0.4) | -0.571 | 14.86 |
| f70c | + all five | 14.286 (+0.4) | -0.398 | 14.68 |
| f68b | all five | 14.706 (+0.4) | -0.589 | 15.30 |
| f68c | all five | 14.706 (+1.0) | -0.467 | 15.17 |
| rc2 | all five | 15.625 (64 MHz) | +0.105, every clock met (HDMI +0.386, hold +0.188; 34,292 ALMs) | |

The first two cuts are visible (TNS -192 -> -3 at the same request). After
that every fit is limited by a different path -- the shift amount's loop,
the stall into D's enables, the space select -> the TLB's compare, the
hazard compares -> `d_stall` -> E's operand registers, the D-cache -> the
bypass -> the ALU's operand select, the slot compare -> the I-cache's
address -- all within half a nanosecond of each other, and the reached
period moves between 14.3 and 15.3 ns from fit to fit with no relation to
what was asked. The stages are evenly loaded at about 14.8 ns (67.5 MHz):
there is no path left to cut, and **68 MHz cannot be promised**; the machine
stays at 64 MHz.

### 14.3 What 70 and 80 MHz take

Not cuts but logic moved between stages, each with its price:

* **The TLB out of E** (every fit has it near the top): a two-entry
  first-level data TLB compared in E, the 64-entry compare from a registered
  address a cycle later on its miss. A cycle on a small share of the loads
  and stores.
* **A load's result a cycle later** for the instruction right behind it
  (today it is used with no bubble: D-cache read, store forward, align and
  bypass in one M cycle into E's operand registers). About 2-3 % of the
  cycles of integer code.
* **The I-cache's lookup address** without D's slot compare and D's early
  lookup in front of it (the target buffer has made the early lookup rare):
  a bubble on the D redirects that are left.
* **D's stall** (`ld_use`, the serialising instructions, the FP interlock)
  worked out a cycle ahead from F2's control word, as the FP unit's already
  is.

With those four the stages should sit near 13 ns (75 MHz). 80 MHz
(12.5 ns) needs the fetch path as well: at 12.5 ns even `nf` -> the
I-cache RAM's address, a register and wire, missed by 1.5 ns (section 12),
so the I-cache's lookup would have to become a stage of its own -- one more
bubble on every redirect that the target buffer does not cover.

## 15. The TLB out of E, and the night of 2026-11-21

The first of section 14.3's four, tried in full, with the others measured
beside it. In short: **the first-level data TLB works and passes every
gate, but it is not in the default tree** -- at 64 MHz it costs cycles and
buys nothing, and at 72 MHz it did not move the reached period out of the
fit-to-fit spread. What stays is a **four-entry I-LAB** and three more cuts
without a cycle cost (tree rc3). The full D-LAB tree is kept in
`scratch/rtl-ia` for the day the clock is raised.

### 15.1 The D-LAB (`scratch/dlab.py`, `dlab_split.py`, `dl2.py`, `dl8.py`, `dlx.py`)

Eight entries {space, vpn} -> {rpn, the protection payload} compared in E
in place of the 64-entry TLB. On a miss the instruction waits two cycles in
M (`m_tw`, `m_tw2`): the TLB compares M's *registered* address, its answer
is written into the D-LAB, and M translates from the D-LAB only -- so a TLB
miss, a protection trap and the hardware walker are all taken from the
same place as before, two cycles later. What it took to get right:

| Version | What was wrong | Found by |
|---|---|---|
| v1: W held for the wait cycle | an uncached access behind the waiting instruction was made twice -- HP-UX's SCSI driver broke on the board, the suites passed | the board; then `PA_DLAB_STRESS` (every lookup misses): every suite failed |
| fixed: W drains while M waits | `adv = !w_hold && !m_tw && !m_tw2`; W's valid bit falls, its data registers freeze; the D-cache re-reads for M (`m_reread`) | |
| dl2: two wait cycles | `w_valid` lacked `!m_tw2`: instructions retired twice | the test bench's duplicate-retire check |
| dl8: eight entries, invalidated by tag | HP's ROM TLB self-tests 0x1094-0x1096 failed (an insert over a live entry with another tag left the old translation in the D-LAB) | `tests/run-rom.sh` |
| dlx: invalidated by the TLB entry's index | each D-LAB entry remembers which UTLB / block entry it came from (`dl_src`, `dl_blk`); `pa_tlb` reports every entry it writes or purges (`ev_we`, `ev_idx`, `ev_all`) and the second hit of a duplicate (`use2`); a write of a PID register clears all (`dl_inval`) | |

The rule the first row teaches is in the memory notes too: **never hold W
from outside its own state machine** -- W's hold is what makes an I/O
access happen once.

### 15.2 The other changes of the night

| Change | Script | What | Cycles |
|---|---|---|---|
| cut3 a | `cut3.py` | the delay slot of a D redirect identified by its position (the instruction behind the branch) instead of an address compare in front of the I-cache's address | none |
| cut3 b | `cut3.py` | E's data registers no longer gated by `d_stall` (the valid bit is) | none |
| cut4 | `cut4.py` | D's stall from class bits registered with the control word (`e_cls`, `m_cls`, `w_cls`, `d_rcr`, `d_isfp`, `d_fpmlo`); the fetch unit's advance and the D-cache's lookup enable on `w_hold_nt` | none |
| iaddr | `iaddr.py` | the I-cache's lookup address chosen by early conditions (`lk_tgt`, `f1_wait_lk`); only the read enable keeps F1's hit. A re-lookup of F1 waits a cycle when D redirects in that cycle | none measurable |
| ilab4 | `ilab4.py` | **the I-LAB with four entries** instead of one | fewer |
| ldw | `ldw.py` | macro `PA_LD_W`, off: a load's result is not forwarded out of M, the instruction behind it waits a cycle (section 14.3's second) | +2-3 % when on |

The I-LAB is the finding. Section 14's register in the I-LAB's request had
made every refill a cycle longer, and HP-UX's code calls across pages all
the time: rc2's Dhrystone on the board was 95.7k against rc1's 101k, while
the perf suite -- whose kernels each sit on one page -- showed nothing.
With four entries the refills all but disappear (the `tlb-walk` kernel is
the only one that moves: 27.25 -> 23.25 cycles).

### 15.3 Measurements at 72 MHz

`scratch/measure.sh TAG 72` (a full fit at 13.889 ns, the result in
`scratch/measure.log`, the failing paths by family in
`scratch/families-TAG.txt`). One fit each, so differences under half a
nanosecond mean nothing (section 11).

| Fit | Tree | Core setup | TNS | Reached | ALMs |
|---|---|---:|---:|---:|---:|
| f72 | rc1 (section 13) | -1.144 | -192 | 15.03 ns | |
| f72b | + the first two cuts of section 14 | -0.367 | -3 | 14.26 | |
| f72c | rc2 + D-LAB (4 entries, 1 wait cycle) | -1.003 | -77.5 | 14.89 | 35,301 |
| f72d | + cut3 | -0.810 | -8.9 | 14.70 | 35,121 |
| f72e | + cut4 | -1.204 | -19.0 | 15.09 | 35,248 |
| f72f | + W drains (the SCSI fix) | -0.452 | -9.7 | 14.34 | 35,239 |
| f72g | + two wait cycles | -1.169 | -36.5 | 15.06 | 34,883 |
| f72h | + 8 entries, exact invalidation | -1.023 | -16.2 | 14.91 | 35,230 |
| f72i | the same with `PA_LD_W` | -0.551 | -9.8 | 14.44 | 35,061 |
| f72j | + ilab4, iaddr (`scratch/rtl-ia`) | -0.678 | -16.5 | 14.57 | 35,648 |
| f72k | the same with `PA_LD_W` | -1.046 | -46.7 | 14.93 | 35,312 |

Eleven fits between 14.26 and 15.09 ns, and the best of them is still the
tree *before* the D-LAB. Each change does remove the family it aims at
from the list -- after the D-LAB the TLB compare behind E's adder is gone,
after iaddr D's slot compare in front of the I-cache -- and the next
family, a few tenths behind, takes its place. In f72j and f72k the top is
the fetch loop itself: F1's address -> the I-LAB's four compares -> ready
-> issue -> the I-cache's read enable and F1's next address. So section
14.2's conclusion stands a second time, now with two of 14.3's four moves
made: **the stages are level at about 14.5-15 ns and single moves do not
show**; 70 MHz would need all four together plus the fetch loop, and then a
board that is checked at the new SDRAM rate.

One more cut is known for that loop and not made: one *current* I-LAB entry
compared in F1 as before, the other three behind it, swapped in a cycle
later on a page change (a cycle per change instead of none, against two or
three for a refill).

### 15.4 On the board (HP-UX 10.20, 64 MHz, `ubench -v -i 3` / `ubrun -v -i 3`)

| Build | Tree | Dhrystone lps | Whetstone MWIPS | System calls lps | Index |
|---|---|---:|---:|---:|---:|
| 65 | the release | 81,344 | 15.1 | 19,585 | 5.0 |
| rc1 | section 13 | 101,000 | 35.6 | 22,395 | 5.8 |
| rc2 | + the five cuts of section 14 | 95,700 (one pass) | | | |
| sp64 | rc2 + D-LAB, 4 entries, 1 wait cycle | 94,915 | 35.1 | 19,888 | 5.7 |
| dx | D-LAB, 8 entries, exact, 2 wait cycles | 94,628 | 35.2 | 20,078 | 5.5 |
| il64 | dx + ilab4 | 106,798 | 36.3 | 21,250 (steady passes) | 5.5 (polled) |
| **rc3** | **rc2 + cut3 a/b, cut4, ilab4, iaddr; no D-LAB** | **110,365** | **36.4** | **22,214** | **5.9** |

(Dhrystone and Whetstone from `ubench`; system calls and the index from
`ubrun`, whose own Dhrystone line is lower as before: 97.6k for rc3.)

* The four-entry I-LAB is worth 12-15 % on Dhrystone under HP-UX (rc2 ->
  rc3, dx -> il64) and takes back what section 14's request register cost,
  with interest.
* The D-LAB costs 3 % on user code (il64 against rc3) and about 5 % on
  kernel-heavy code (system calls, pipes): HP-UX writes the PID registers
  on every system call and context switch, and each write empties it.
  Comparing the PIDs at use instead of clearing would take that back; it is
  not done, since the D-LAB has nothing to offer at 64 MHz.
* **A login during a run spoils it.** il64's system-call passes dipped from
  21k to 14-18k whenever the script polled by telnet;
  `scratch/boardbench.sh` now starts the run, stays away for 16 minutes and
  only then looks for the DONE file.

### 15.5 Fit rc3 (the tree in `rtl/cpu`)

64 MHz, the project's own constraints, no seed chosen: core setup
**+0.635 ns**, HDMI +0.076, the worst hold +0.240, no negative slack on any
clock; 34,569 ALMs (82 %). Gates: 14/14 suites (also with `PA_BTB_NOTAG`,
`PA_BTB_NOTRUST`, and `CORE=pipeseq`), cosim 8/8, HP's ROM to
`BOOT_ADMIN>`, HP-UX 10.20 multi-user on the board. Results in
`results-20261121/`.

### 15.6 Open

* 70 MHz and beyond: the D-LAB tree (`scratch/rtl-ia`, every gate passed)
  with the PID compare at use, `PA_LD_W`, the current-entry I-LAB of 15.3
  and D's stall a cycle ahead, all in one tree -- then the SDRAM and the
  board at the new rate. Not one at a time: 15.3 shows that single moves
  cannot be told from the fit's own spread.
* cpu-requests #13 (the ITLB-miss answer race) is still open.
* `tb_fpdp` crashes in Verilator with any settings; the FP unit is covered
  by the `fp`, `fpedge` and `fpseq` suites instead.
