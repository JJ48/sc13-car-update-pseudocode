# Gate bfbe346: items 3 (`flags`) and 4 (`lower`) of §36.45.7, checked in the image

ITEM 3: PASS — for a helped leader-bound car, the only read of bits 0/2/4, `+0x174` or `+0x1c0` from `0x733ada` to the end of `0x7339e0` is bit 0 at `0x733adf`, and the `flags` rule does not change bit 0. The Mac's list of LATER readers is incomplete: the next pre-pass's lane pass `0x734b80` also reads them, before A (see 3.3).
ITEM 4: FAIL — (a) `+0x38` is the decel of the cap at `0x735cbb` [V]. (b) The lane step `0x71ef60` replaces `ds` at `0x71f0ba` with the longitudinal chord of the lane-change curve. A leader that starts a lane change in this sub-step, braking at the cap, therefore moves 0.1–1 % (up to about 0.10 m) less than `h·(v0 − D·h)`. A second path: a bit-20 leader that enters its lot this sub-step does not move its link position at all.

Source: `image_mem.bin` only (base `0x400000`), capstone 5.0.7, the helpers `fn.py` and `ge0_reads.py` / `ge0_callees.py` (depth 3), and the cached sweep `substep_map/region_71d_740.txt`. Repo at `bfbe346`, read only. [V] = read in the listing at the address given. [I] = inference.

---

## Item 3: the `flags` rule (`RULE_FLAGS`, `micro_step.rs` `r1_at` → `handoff_hold`)

### 3.0 What R1 writes, and for which cars [V repo]

- **Which cars.** `bind == Leader` (bit 2 at R1) and kind `Moving` / `Released` / `Stopped`. Selection needs bit 0 and no bit of `SEL_MASK 0x005E05E2` (bits 1, 5–8, 10, 17–20, 22). Bits 12/13 return `LaneChange` before the binding is looked at.
- **`WIN_LEADER`.** Bit 2 is set and `+0x174` = `g174_last`. `+0x1c0` is kept.
- **`WIN_NONE` with bit 0 already clear (a release).** Bit 2 is cleared, `+0x174` = `g174_last`, and `+0x1c0` = −1.
- **Bit 0 is never changed by this rule.** It is A's bit, or the release's `clear_bit0`. Bit 4 is not written.
- **Bit 4 is clear at R1 for every selected leader-bound car** [V]. A's leader branch clears it: mask `0xffe3ffef` at `0x735841`, `0x73579d` and `0x735823`. The line branch, which is the only branch that sets bit 4, clears bit 2 (`0x735888`).
- **One edge case** [V]: `0x721050` clamps the lane at 0 or 3 without setting bit 13 (`0x72106f` → `0x721090` / `0x72109a`). The car is then selected with bit 4 cleared by `0x735823`. Nothing changes for this item.

### 3.1 Every read from `0x733ada` to the end of the per-car body (`ge0_reads.py 0x7339e0 0x733ada 0x734b80` → `g34_body_reads.txt`)

| Site | Read | Condition that reaches it | For a helped leader-bound car |
|---|---|---|---|
| `0x733adf` | `test byte [esi+0x40],1` (**bit 0**) | always | read. The flags rule does not change bit 0. With bit 0 set, the snap `0x733af1/0x733af8` needs `v_move ≤ 0.5`; the `GameSnaps` kind (the only kind with `v_move ≤ 0.5`) is excluded from the rule. Both outcomes go to `0x733cda` |
| `0x733afe..0x733b14` | dword, **bit 4** | snap taken (`bit 0` and `0.5 ≥ v`) | not reached. If it were, bit 4 is clear → `0x733daf` |
| `0x733b1d` | **`+0x174`** (`0.5 > +0x174`) | snap **and** bit 4 | not reached (Mac's (a): confirmed) |
| `0x733b40`, `0x733c49` | bits 17 / 9 / 10 | inside the bit-4 wait block | not reached |
| `0x733cda` | bit 8 | always | only bit 8 is tested (excluded) |
| `0x733d05` | bits 12 / 13 | always | only 12/13 are tested (excluded) → `0x71ef60` not called |
| `0x733d5c`, `0x733d89`, `0x734038`, `0x73413f` | bits 10/17/22, 5, 6, 7 | always | none of 0/2/4. All clear → `0x734516` / R2 `0x73452c` |
| `0x733eca` | **`+0x1c0`** (`cmp −1`) | bit 5 (ALLWAY) | not reached |
| `0x733f43`, `0x73434a` | the whole word kept in `edx` across calls, stored back with bit 9 (`0x734137`, `0x7343aa`) | bit 5 / bit 7 release | not reached |
| `0x734554` | bits 20 / 19 → `0x7221d0` | after R2 | excluded. `0x7221d0` reads `+0x174` at `0x722213` / `0x722240`, only under bit 19/20 |
| `0x734598`, `0x7345e9` | bit 22; bits 3, 9 | after R2 | only 22 / 3 / 9 are tested |
| `0x734659`, `0x734711` | read-modify-write (clear 24; clear 9) | bit 24 path / `nextLeg == link` | the word is written back with bits 0/2/4 unchanged |
| `0x73486e..0x734919` | bits 10, 19/20, 22 | box mover `0x734830` | not reached (bit 10/17/22 excluded) |
| `0x734a51` | bit 10 (then 17/22 at `0x734a7c..0x734a89`) | position store | none of 0/2/4 |

**Callees on the path after R2, to depth 3** (`g34_callees_r2.txt`). The callees are `0x6c6810`, `0x6c6860`, `0x6cb190`, `0x71f7f0`, `0x720a60`, `0x722cf0`, `0x6c68e0`, `0x720e00`, `0x731ec0` (box entry), `0x6c5060`, `0x72ac60`, `0xc27a70`, `0x72acd0`, `0x71da90` and `0x71e1e0`, with their callees.
- No test of bits 0/2/4 and no read of an agent's `+0x174` / `+0x1c0`.
- The single `+0x174` hit, `0x684a4b` (`0x7270f0` → `0x684a30`), is `this` = the result of `0x6382a0` (`0x72719c`/`0x7271ce`), an array pointer, not an agent [V].
- The box entry `0x731ec0` does only flag read-modify-writes: clear 9/24 at `0x731eca`, set 10 at `0x731fc2`, clear 12/13 and set 11 at `0x7321fd..0x73220a`. **It does not clear bits 0/2/4.**
- Indirect calls in the span: `0x7345d0`, `0x7348f8` and `0x73492f` are on the lot / box paths, which are excluded. `0x7349fb` is the trip-timeout path in TAIL. They were not followed [I].

From e0b0df6 (`GATE_E0B0DF6_LISTINGS.md` Q4a), re-checked here: between `0x733adf` and `0x73452c` **no call is executed** on this path.

**So in the body, the claim holds** [V]. Both the link path to `0x73452c` and its exits (CHECK / TAIL / REMOVE, enterLinkNext `0x72acd0`, box entry `0x731ec0`) read none of bit 2, `+0x174` or `+0x1c0`. The other exits (wait blocks `0x733d97..0x734511`, box / lot mover `0x734830..`, `0x7221d0`) hold the only readers (`0x733b1d`, `0x733eca`, `0x722213`/`0x722240`), and they are behind bits that the selection excludes.

### 3.2 Later in the same sub-step (passes #12 for the other cars, #13 C', #14–#24) (`g34_callees_post.txt`)

- **Other cars' exitClear** `0x72bd10` reads **bit 0** of each car on the exit link at `0x72c167`, with `v ≤ 10`. It is called from the walk `0x730051`, from `0x72f9c0` and from the bit-5 path. This is bit 0, not changed by the rule.
- **Lot passes #14 `0x72d3d0` and #15 `0x72e970`** read bit 0 (`0x72d4b9`, `0x72ea23`) and bit 4 (`0x72ea4a`). Each is the lot integrator's own snap after its `0x71db30` call (`0x72ea1e`), on lot-vector cars [V for the code; I that a lot vector never holds a link car].
- **E #17/#21 `0x72ae80`, F `0x7290f0`, G `0x730810`, `0x699e70`, and the next prologue** (`0x71e920`, `0x7235a0`, `0x83eda0`, `0x726a10`, `0x726a90`): no hits.
- `0x725370` / `0x725fa0`, reached through `0x728e30`, copy or initialise whole agent records, `+0x174` / `+0x1c0` included. These are moves, not decisions [I].

### 3.3 The next pre-pass (#6 `0x735d90`), before A: **the Mac's list misses the lane pass**

- **The walk `0x72fbc0`** (`0x73602b` for links; `0x735f61` for boxes): `0x72fc20 test al,1` (bit 4) → `0x72fc24` `+0x174`, else `H − G` (`0x72fc32`) [V]. Bit 4 is clear, so it reads `H − G` (Mac's (b): confirmed).
- **The lane pass `0x734b80` (`0x73604c`, per link) is also a reader, and it changes behaviour** [V, `g34_734b80.txt`]. For a link car with `flags & 0x14237ea == 0` (`0x734c64`) and `0x7227d0(A)` true (`0x734ed8`):
  - **Target lane `+0x1d3` ≠ lane and `v > 0`** (`0x734ee5..0x734f03`). It searches the adjacent lane with **our car's bit-2 hold**:
    - `0x71f170` at `0x734fa3` / `0x735101`: bit 2 at `0x71f1ab`, `+0x174` at `0x71f17e`;
    - or `0x730fb0` at `0x734f75` / `0x7350d3`: bit 2 at `0x730ff7`, `+0x174` at `0x730fc1`.

    On the result it starts a lane change (`0x73502b` → `0x720ff0`, `0x735277` → `0x721050`), or sets bit 15 on the adjacent car (`0x735058`, `0x7351a9`), or sets bit 16 (forced brake) and bit 14 on our car (`0x73524a`, `0x735251`, `0x7351b0`).
  - **Target == lane, or `v ≤ 0`:** `0x735281` reads **`+0x1c0`**. With −1 it sets bit 14 (`0x7352af`). Otherwise the leader's bits 1/18 decide: either one clears bit 14 (`0x7352bb`). Bit 14 is read by A's lane try at `0x731ddb`.
- **Behaviour.** These reads see the rule's values, so with `flags` on, the lane pass acts differently from `flags` off. The values are those that the fine step's last small step's A would leave. This is the effect the rule is meant to have, **not a defect**, but it is a consumer other than "the next car following's bit-2 hold" and the walk. It belongs in the rule's justification.
- The other readers are A itself (`0x71f17b`/`0x730fbe` hold, `0x735aac` bit 0), as listed in e0b0df6 Q4b.

### 3.4 Box (bit 10) and lot (bit 22) cars

- **Box cars reach R1** [V, SPEC_MICRO_BOX §2.1]. C' #13 `0x736406` → `0x7339e0`, with the same register contract at `0x733ada`. They can have bit 2: A' leader binding through `0x730fb0` → `0x72ba90`.
- **Lot-drive cars (bit 22, in link vectors) also reach `0x733ada`.** A sends them to WAITCHAIN (`0x7354fa`). They leave it with bit 2 cleared by the free branch `0x735a6b`, unless bit 1 is set [I from PSEUDO].
- **Neither can take the rule's path** [V repo]. `SEL_MASK` contains bits 10 and 22, so `select` returns `No` and R1 calls the original. The standing start's `start_exclusion` group `(1<<10)|(1<<17)|(1<<22)` excludes them too. R1 writes no flags, `+0x174` or `+0x1c0` for them. Their later reads are the game's own: box mover `0x734830`, `0x7221d0` under bit 19/20, `0x733b1d` only after a snap with bit 4.
- **The one way a rule-written state reaches the box.** A helped link car crosses in this body: `0x731fc2` sets bit 10 and keeps bits 0/2 and `+0x174`/`+0x1c0`.
  - It is skipped by #13 in this sub-step (the marker `0x7323c2`) [I, SPEC_MICRO_BOX].
  - Its next readers are the box walk (bit 4 clear → `H − G`) and A' through `0x730fb0`'s hold (`0x730fbe`/`0x730ff7`). These are the same kinds of read as for a link car. The lane pass does not see it (`0x14237ea` contains bit 10).
  - The written hold is the link binding's, not the box A' state that fine would leave. That is the "binding held for the step" (36.45.4 #3), and it is no different without the rule [I].

---

## Item 4: the `lower` rule (`leader_motion`, `rg == stamp − 1`: `j·h'·(v0 − D·h)`, wall if `lo ≤ 0.5`)

### 4(a) `+0x38` is the decel of the brake cap [V]

```
0x735ca6: movss xmm1, [esi+0x168]        ; brake so far
0x735cb6: movss xmm0, [esi+0x38]         ; D
0x735cbb: mulss xmm0, [edi+0x29c]        ; D·h
0x735cc3: comiss xmm1, xmm0 ; jbe 0x735ccb ; movaps xmm1, xmm0   ; min(brake, D·h)
0x735cd1: movss [esi+0x168], xmm1
```

`0x71db30` then gives `v1 = max(tgt, v − [+0x168])` (`0x71db5f..0x71db6f`) or `min(tgt, v + a·h)` (`0x71db7e..0x71db97`). So `v1 ≥ v0 − D·h` whenever `v` at C equals the row's `v0` and `D` is unchanged. Checks:
- Writers of `+0x168` in `0x71d000–0x740000`: A (`0x735a72..0x735cd1`), record copy/init (`0x725855`, `0x72610a`), and pass B `0x72f5f0` (`0x72f924`/`0x72f950`, lot nodes [I]).
- Writers of `+0x15c`: `0x71db30`, the snap `0x733b09`, spawn `0x720a33` (v = 0), lots `0x72d4e2`/`0x72d4fc`/`0x72ea4d`, and copies.

No writer was found for a link car between its R2 and its next C [I: the search covered that region only].

### 4(b) Paths in C that move a not-yet-stepped leader less than `h·(v0 − D·h)`

**F1 [V]: the lane step `0x71ef60`, for a leader that starts a lane change in this sub-step. Item 4 FAILS on this path.**

1. **The lane change starts in this sub-step.** It starts in the pre-pass lane pass (`0x73502b`/`0x735277`) or in A (`0x735792`/`0x735818`/`0x735a5d`).
   - `0x720ff0` / `0x721050` set bit 12/13 (`0x72101a` / `0x72107a`).
   - `0x71f860` builds the curve at `A+0xdc` and resets `+0x198 = 0` (`0x71f8d9`). The curve is a Bezier in a local frame: x `(0, 0.2·Lc, 0.6·Lc, Lc)`, y `(0, 0, ±w, ±w)`, `Lc = 7.5 + (v/vmax)·72.5` (150 / 250 for city type `0x6afe622f`), `w` = the lane width, default 5 [V, the unit vectors at `0xfe5e58..0xfe5e8c` read from the image].
   - The leader's row is from its R1 of the previous sub-step, with no lane-change mark, so `leader_motion` takes the lower bound, not the `lane change` wall.
2. **In C, `0x733d23..0x733d48` calls `0x71ef60` with `&ds` = `[esp+0x28]`.** With `v ≠ 0` (`0x71ef91`) the step goes as follows:
   - `s1 = +0x198 + ds`, stored back (`0x71f015`);
   - `p1 = toParamC(s1)` (`0x71f026`);
   - **if the curve is not finished** (`left1 == 0`, test `0x71f09a..0x71f0a9`): **`ds = P(p1).x − P(p0).x`** (`0x71f0ab..0x71f0ba`), the longitudinal chord;
   - only when the curve ends inside the step (`left1 > 0`) is `ds` kept, and bits 12/13 cleared (`0x71f145`).
3. **The link move then adds that `ds`.** `0x734531 fadd [esp+0x28]` → `toParam` → `e.next` (`0x734a93`). The follower's gap, `0x71f170` on `e.pos`, sees the leader move by `x(s1) < s1` whenever the curve has a lateral slope on `[0, s1]`.
4. **When it falls below the bound.** A leader braking at the cap (`v1 = v0 − D·h`) moves `x(h·v1) < h·v1 = h·(v0 − D·h)`. This is reachable: a lane change from A's leader branch keeps the old bit 0 (`0x73579d`/`0x735823`, e0b0df6 Q4b) and brakes at `v²/(2·gLead)`, capped at `D·h`. That is the usual reason to change lane.
5. **How short** (`g34_lane_ds.py` → `g34_lane_ds_out.txt`; `h` = 1/15, `D` = 1800, vmax 605, exact arc-length parametrisation):

   | v0 | bound | game ds | short (w = 3.5 / 5) |
   |---|---|---|---|
   | 150 | 2.000 m | 1.995 / 1.989 m | 0.28 / 0.56 % |
   | 200 | 5.333 m | 5.308 / 5.282 m | 0.48 / 0.96 % |
   | 300 | 12.000 m | 11.953 / 11.906 m | 0.39 / 0.78 % |
   | 400 | 18.667 m | 18.616 / 18.564 m | 0.27 / 0.55 % |
   | 605 | 32.333 m | 32.287 / 32.239 m | 0.14 / 0.29 % |

   The game's table parametrisation (`0x6c68e0` / `0x6c5060`) is approximated here by the exact one [I].
6. **When the leader is not braking at the cap**, `v1 > v0 − D·h` adds slack `h·(v1 − lo)`, and the bound holds unless the slack is below the deficit.

The effect is small: at most about 10 cm of follower creep into the standstill gap. It is still a reachable violation, so item 4 fails. Two fixes would close it:
- (i) wall a leader whose flags at the follower's R1 already have bit 12/13. A's bits of this sub-step are readable then, because pass A, and the lane pass before it, run before C.
- (ii) or scale the bound by `min_s x(s)/s` of the curve.

**F2 [V code; I reach / effect]: a bit-20 leader entering its lot in this sub-step (`0x7221d0`, called from `0x734588`, or `0x7348ac` for a box leader).**
- It is called under bit 19|20 (`0x73455c..0x734566`).
- With bit 20 and `+0x174 − ds ≤ 10` m (50 m for the city type), it goes on: `0x722213..0x722227`, clear bit 20 at `0x72222d`.
- If `0x83cac0` accepts (`0x7222fd`), it sets **bit 22** (`0x72230a`) and puts the lot-curve param into `newPos` (`0x7227af..0x7227bd`).
- The position store then writes only `+0x178` for bit 22 (`0x734a7c..0x734aa3`). **`e.next` stays at `e.pos`**: the committed link position does not move in this sub-step, which is 0 against a bound that is greater than 0.
- Bit 20 does not stop R2, so the previous sub-step's row is known and the lower bound applies when `v0 − D·h > 0.5`.
- **Effect [I].** From the next A the car is out of the slots (`0x735cdb`: no slot write for bit 22). Only this sub-step's helper assumption and the counters see the gap. Probably harmless, but it is a second violated premise.

**F3 [I]: the path-end clamp in `0x72acd0`.** When the next leg is −1 (`0x72ad47` → `0x72ad7c`, `left = 0`), the leftover past the link end is dropped and the car stops at the link end. This needs a leader that overruns both its path-end stop point (walk bit 24, `walkSpeed` 0) and the link end in one step. Not traced further.

**Checked and NOT a path [V unless marked]:**
- **The wait-bit releases** (`newPos = e.pos`, no move). Bits 5/6/7 are set only in `0x71dc10` (`0x71dc25`/`0x71dc37`/`0x71dc60`). Its callers are `0x733ca0`, after the snap (v = 0 at `0x733b09`), and `0x733e7c`/`0x7340d7`/`0x7341ed`, inside the wait blocks (car already waiting). A waiting car keeps `v = 0` and never reaches R2, so its row is a wall.
  - [I] Only the `or [reg+0x40],imm` form was searched in `0x71d000–0x740000`.
- **The snap.** `v1 ≥ lo > 0.5`.
- **Zone and walk brakes.** They enter through `+0x168` and are capped at `0x735cbb`.
- **Targets.** `0x71db30` takes `max(tgt, v − b)`.
- **Link end.** The leftover is carried by `0x72acd0` (to the next link or `0x731ec0`), apart from F3.
- **The crossing.** The leftover becomes `u₀` on the box curve (`0x732309..0x732368`, SPEC_MICRO_BOX).
- **Box leaders** (always "not stepped yet" for a #12 follower). They cannot lane-change: `0x731dd0` and the lane pass `0x734c64` mask bit 10. They move the full `ds` along the curve, apart from F2 through `0x7348ac`.
- **Bit 17.** It is set only for lot-exit cars in pass #15 (`0x72efe1`), never on a link car with a known row from the previous sub-step [I].

---

## Files (`re_junction\`)

- `g34_body_reads.txt`: every read in the body after R1.
- `g34_callees_r2.txt`: callees after R2, to depth 3.
- `g34_callees_post.txt`: passes #13–#24 and the next prologue / pre-pass, to depth 3.
- `g34_734b80.txt`: the lane pass.
- `g34_71ef60.txt`: the lane step.
- `g34_71f860.txt`: the lane-change curve build.
- `g34_7221d0.txt`: arrive.
- `g34_72acd0.txt`: enterLinkNext.
- `g34_lane_ds.py` → `g34_lane_ds_out.txt`: the F1 numbers.

No process was accessed, nothing was injected, nothing was built, and nothing in the repo or git was changed.
