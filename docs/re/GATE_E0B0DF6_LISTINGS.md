# Gate e0b0df6: `SC13_MICRO_START` (the standing start) against the image

Image: `image_mem.bin` (base 0x400000), capstone, read-only, idle priority. No process access.
Repo read at HEAD e0b0df6: `micro_step.rs`, `docs/re/SPEC_MICRO_START.md`, `SPEC_MICRO_STEP.md`, `phase0_notes.md` §36.42–§36.44, `GATE_929DB5E_LISTINGS.md`.
Tags: [V] = read in the listing (or the repo source); [I] = inferred.

## Verdicts

| # | Question | Verdict |
|---|---|---|
| Q1 | Is `+0x1d2` the lane of the slot the leader search uses? | **Yes for the BYTE `+0x1d2` [V]. The build reads 16 bits (`+0x1d2` and `+0x1d3`), and `+0x1d3` is a separate field, the target lane. See CONTRADICTION C1.** |
| Q2 | Does a standing car's walk leave `+0x188 = FLT_MAX`? | **Yes [V].** The walk stores FLT_MAX on entry (`0x72fbf5`) and again at its exit when `v == ±0` (`0x7302ac`). It has two exits and both pass the `v` test. The only way to get a line value with `v == 0` is `v = NaN`. |
| Q3 | Does a car that stays standing reach R2 `0x73452c`? | **Yes**, unless one of bits 10/17/22/5/6/7 is set at the C tests `0x733d64..0x734144` [V]. Path: `0x733af8` (snap) → `0x733b14` (bit 4 clear) → `0x733daf` (bit 18) → `0x733cda` → `0x733d05` → `0x733d5c` → `0x733d89` → `0x734038` → `0x73413f` → `0x734144 je 0x734516` (bit 7 clear). This is the only jump into `0x734516`. **"leader not stepped" is expected** behind a standing car that has a wait bit (5/6/7, e.g. a head waiting at a signal), bit 10/17/22, a wait bit set this step by `0x71dc10` (bit-4 path), or that is being released this step (bit 7 → `0x7343e6` → bit 9 at `0x734131` → exit). |
| Q4a | Between R1 and R2, is anything read from `+0x174`, `+0x1c0` or flag bits 0/2? | **On a started car's path, only bit 0 at `0x733adf`** [V]. It reads the written bit 0, and both outcomes go to `0x733cda`: when bit 0 is set, the snap at `0x733af8` is not taken because `v_move > 0.5`. That path calls no function. Off the path (gated off): `+0x174` at `0x733b1d` (bit 4, after a snap) and `+0x1c0` at `0x733eca` (bit 5). Bit 2 has no reader in the span, nor in any callee to depth 2. |
| Q4b | Does the next car-following pass treat a car left free (bits 0/2 clear) like any free car? | **Yes [V].** The readers are the bit-2 hold (`0x71f1a2` in `0x71f170`, `0x730fe6` in `0x730fb0`), A's bit-0 test `0x735aac` and the `+0x1c0 == −1` test `0x735281`. The bit-0 test reads the carried bit 0 only on A's leader-plus-lane-change paths `0x73579d` / `0x735823`, which clear only bits 4/18–20 and **keep the written bits 0 and 2**. Other cars read bit 0 in the destination-link scan `0x72c167`. Each of these sees exactly the state the game's free branch `0x735a6b` leaves: bits 0, 2, 4 and 18–20 clear, `+0x1c0 = −1`, `+0x174` kept. |
| Q5 | Does the pre-pass call #6 `0x7360b7` run once per car sub-step, before A and C, never inside C? | **Yes [V].** `0x7360b7` is straight-line prologue code of `0x736080`: no jump in the function targets `≤ 0x7360bc`, and it has a single `ret`. A is called at `0x736135` / `0x7361c8` and C at `0x736381` / `0x736406`, all later. `0x735d90` has one call site (`0x7360b7`). `0x736080` has one call site, `0x736942` in the sub-step loop `0x7368e0` (one call per `h` slice). Neither address appears as a pointer anywhere in the image. |

---

## CONTRADICTIONS

**C1 (real; fail-safe; costs starts). The build compares 16 bits `+0x1d2..+0x1d3` as "the lane". The game's lane is the byte `+0x1d2`, and `+0x1d3` is the car's *target* lane, which depends on its route.**

- `micro_step.rs:2129` `lane_of = dword[+0x1d0] >> 16`, i.e. `+0x1d2 | +0x1d3 << 8`. It is stored in `T_LANE` bits 0–15 (`micro_step.rs:1621`) and compared at `micro_step.rs:1758` (`lw & 0xFFFF != lane_of(m, agent)` → `StartWhy::Foreign`).
- The comments `micro_step.rs:137` and `:2127` and §36.44's Windows gate item 2 ("read as the high half of the word at `+0x1d0`") say the same thing, and so contradict the image.
- **The game reads `+0x1d2` only as a byte** [V]. The `.text` sweep `ge0_sweep_1d0.txt` finds **no** word or dword access to `+0x1d0` or `+0x1d2` in the car code. A uses `movsx ebp, byte ptr [esi+0x1d2]` (`0x735400`) and `mov dl, byte ptr [esi+0x1d2]` (`0x735ce1`).
- **`+0x1d3` is the target lane** [V]:
  - written by the pre-pass lane pass `0x734b80` (`0x734d64`, `0x734d92`, `0x734d9a`), and by `0x7227d0` from the route legs at 18 sites (`0x722986..0x722cc8`; its only caller is `0x734ed8`);
  - compared with the current lane at `0x734da8` and `0x734ee5..0x734eee` to start a lane change.
  - `car_sleep.rs:162` already documents `+0x1d0..+0x1d3` as "old, old, lane, target".
- **Effect [I].** A follower and its leader in the same lane whose routes want different lanes (or where one has target 0 by default, `0x734d9a`) are refused as `foreign row`, although the game binds them through `slot[byte +0x1d2]`.
  - It never starts a wrong car: the 16-bit test is stricter than the byte test, so the error is fail-safe.
  - It does lower `started` and raise `foreign row` in the counters. Read a high `foreign row` in the first count run with this in mind.
  - Within pass C `+0x1d3` is stable (writers: pre-pass only, plus constructors), so the refusal is deterministic.
- **Fix:** `lane_of = (dword[+0x1d0] >> 16) & 0xFF`, or read the byte `+0x1d2`. Update the comments at `:137`, `:1412` and `:2127`, and §36.44 gate item 2.

**C2 (wording only).** §36.44.1 and SPEC_MICRO_START §2 give `v_move ≥ a·h'²/h = 1.85 > 0.5` as the reason the game never snaps a started car. That bound holds for `k = 6`.
- In general `v_move ≥ a·h/k²`. At `h = 1/15`, `k = 12` that is `≈ 0.46`, which can fall below 0.5.
- The build already refuses that case (`handoff`: `!clear_bit0 && v_move <= 0.5` → `GameSnaps` → `StartWhy::Snap`, `micro_step.rs:939`). It matches the game's snap test exactly: `0x733ae9 comiss 0.5, [v]; jb` skips the snap iff `0.5 < v`.
- No code change is needed. Note in §36.44 that `game would snap` is not purely defensive at small targets.

No other contradiction with `micro_step.rs` or §36.44 was found.

---

## Q1. `+0x1d2` and the leader search's slot

A keeps four lane slots on its stack, 16 bytes each, at frame `P+0x48+16·L` (`P` = `esp` after `push esi / push edi`). Init [V]:

```
0x735380: mov [esp+0x48], edx(0)     ; slot0.agent = 0
0x735384: mov [esp+0x4c], esi(-1)    ; slot0.id    = -1
0x735388: mov [esp+0x58], edx        ; slot1.agent ... 0x73539c slot3.id = -1
0x73532b: movss [esp+0x50], 0 ...    ; slotL.pos = 0 ; 0x735346.. slotL+0xc = link floats
```

**Read for the current car**, inside the loop (`esp = P−8` after `push ebx / push ebp`) [V]:

```
0x7353f0: lea ecx, [edi+0x1d0] ; 0x7353f6 call 0x728e30   ; esi = agent of entry
0x735400: movsx ebp, byte ptr [esi+0x1d2]                  ; L = BYTE +0x1d2
0x73540b: lea ebx, [esi+0x1c0] ; 0x735411 mov [ebx], -1     ; +0x1c0 = -1 (pOut)
0x73552f: push ebx ; push edx                              ; esp = P-16
0x73554e: mov eax, ebp ; 0x735550 shl eax, 4               ; 16*L
0x735553: mov ecx, [esp+eax+0x5c]                          ; slot[L].id   (P+0x4c+16L)
0x735557: cmp ecx, -1 ; je 0x735536                        ; empty -> box search 0x730fb0 (lane ebp passed, 0x735542)
0x735563: fld [esp+eax+0x60]                               ; slot[L].pos  (P+0x50+16L)
0x735567: mov eax, [esp+eax+0x58]                          ; slot[L].agent (P+0x48+16L)
0x73556b..0x735578: push dir / pos / id / agent / esi / entry
0x73557a: call 0x71f170                                    ; leader search (ret 0x20)
```

**The leader search `0x71f170`** takes the slot's agent, id and position as arguments and does not read `+0x1d2` itself. When the leader is found it writes the slot id to `+0x1c0`:

```
0x71f3ef: mov ecx, [esp+0x30]   ; arg4 = slot id
0x71f3f3: mov edx, [esp+0x40]   ; arg8 = &+0x1c0
0x71f3fb: mov [edx], ecx        ; (also 0x71f4af, 0x71f4fe)
```

**Written after each car**, so the car behind finds it [V]:

```
0x735ccb: test bit 22 -> jne 0x735d68                ; bit-22 cars are not entered
0x735ce1: mov dl, byte ptr [esi+0x1d2]                ; L = BYTE +0x1d2
0x735ceb: mov ecx, [ebx+0x10]                         ; entry.transIdx
0x735cf2: movsx eax, dl ; shl eax, 4
0x735d06: mov [esp+eax+0x50], esi                     ; slot[L].agent = agent
0x735d0a: mov [esp+eax+0x54], ecx                     ; slot[L].id = transIdx   -> the follower's +0x1c0
0x735d1a / 0x735d22: movss [esp+eax+0x58], min/max(pos, slot+0xc)
0x735d28: mov al, byte ptr [esi+0x1d0]                ; old lane (byte)
0x735d2e: cmp dl, al ; je 0x735d68
0x735d32..0x735d62: the same for slot[byte +0x1d0]    ; a lane-changing car fills two slots
```

Notes:
- **`+0x1c0` = the leader's `transIdx`** [V], the key of the build's row.
- **A leader that holds the slot through its `+0x1d0`.** `+0x1d0` differs from `+0x1d2` only after `0x720ff0` / `0x721050`, which set `+0x1d0 = +0x1d1 = old`, `+0x1d2 = old ∓ 1`, and bit 12 or 13 in the same branch (`0x72101a`, `0x72107a`). The lane is clamped to 0..3 without the bit (`0x721030`, `0x72103a`) [V]. Such a leader's `+0x1d2` differs from the follower's, but the build refuses it first as `leader in a lane change` (`lane_lc` is tested before `Foreign`) [V repo]. Other single-byte writers (`0x72efd7`, `0x730e6c` for `+0x1d2`; `0x72f49b`, `0x71f12b` for `+0x1d0`) were not followed [I].
- **`+0x1d3`:** the pre-pass lane pass writes the target lane [V]:

```
0x734d45..0x734d64: target from the next leg (byte +2); == link: +0x1d3 = lanes-1
0x734d6c..0x734d92: leg flag 8 and no lane byte: +0x1d3 = lanes-1
0x734d9a: mov byte ptr [esi+0x1d3], 0                ; default
0x734da1: movsx eax, byte ptr [esi+0x1d3] ; 0x734da8 cmp edi(lane), eax ; jne -> lane change 0x734ab0/0x731dc0
0x734ed8: call 0x7227d0                              ; route-based target, writes +0x1d3 (0x722986 .. 0x722cc8)
0x734ee5: movsx ecx, byte ptr [esi+0x1d3] ; 0x734eec cmp edi, ecx
```

## Q2. `+0x188` for a standing car

`+0x188` writers in the car module `0x71d000..0x740000` (`ge0_w188.txt`) [V]:

| Site | Function | Value |
|---|---|---|
| `0x72fbf5` | walk `0x72fbc0`, entry | FLT_MAX |
| `0x7302ac` | walk, exit | FLT_MAX, when `v == ±0` |
| `0x7302c2` | walk, exit | the line distance `[esp+0x10]`, when `v ≠ 0` or NaN |
| `0x725816` | agent constructor `0x725790` | FLT_MAX |
| `0x7260ab` | default constructor `0x725fa0` (only from `operator[]` `0x728e30` on a miss, `0x728e83`) | FLT_MAX |

The walk's exits [V]:

```
0x72fbdc: movss xmm0, [0xd26ab0]              ; 3.40282e+38 = 0x7f7fffff
0x72fbf5: movss [ebp+0x188], xmm0             ; FLT_MAX at entry (also +0x18c, +0x190)
0x72fc1a: movss [esp+0x10], -(+0x16c)          ; line accumulator
   ... loop; the only loop exit is 0x730282 cmp byte [esp+0x44], 0 / je 0x72fd63
0x73028d: movss xmm0, [ebp+0x15c]             ; v
0x730295: ucomiss xmm0, [0xcf7eec] (0.0) ; lahf ; test ah, 0x44
0x7302a0: jp 0x7302bc                         ; taken iff v != 0 or NaN (ZF=0, or PF=1)
0x7302a2: movss xmm0, [0xd26ab0]
0x7302ac: movss [ebp+0x188], xmm0             ; v == +-0 -> FLT_MAX
0x7302b9: ret 0xc
0x7302bc: movss xmm0, [esp+0x10]
0x7302c2: movss [ebp+0x188], xmm0             ; moving -> line distance
0x7302d1: ret 0xc
```

Only two `ret`s exist in `0x72fbc0` (`grep ret`), and both are reached after `0x73028d`.

**Called for every car, every sub-step** [V], in the pre-pass `0x735d90`:
- links: `0x736020 cmp [edi+0x10], -1 ; je skip`, then `0x73602b call 0x72fbc0`, each entry and both directions;
- boxes: `0x735f56` / `0x735f61`.

**Paths that do not leave FLT_MAX:**
- `v` is NaN [V].
- `v ≠ 0` at the walk but `0` at R1. In `0x71d000..0x740000` no write to `+0x15c` lies between the pre-pass and a car's R1 [V store sweep]. The writers are:
  - `0x71db6f` / `0x71db97`: R1's own callee;
  - `0x733b09`: this car's snap, after R1;
  - `0x720a33` (in `0x720920`, reached from `0x72d3d0` at `0x7364df`), `0x72d4e2` / `0x72d4fc` (`0x72d3d0`) and `0x72ea4d` (`0x72e970` at `0x7364f7`): all after C in the driver;
  - `0x72583d` / `0x7260f2`: constructors.

  Writes from outside that range or through copies were not checked [I].

The build's `line < f32::MAX` exclusion (`micro_step.rs`, `standing`) is therefore never true for a real standing car. As §36.44 says, it is defensive.

## Q3. Does a standing car reach R2?

The pass-C body `0x7339e0`, from R1 [V, `ge0_7339e0.txt`]:

```
0x733ada: call 0x71db30                     ; R1
0x733adf: test byte ptr [esi+0x40], 1 ; je 0x733cda          ; bit 0 (A set it: |= 5 at 0x73583d)
0x733ae9: movss xmm0, 0.5 ; comiss xmm0, [esi+0x15c]
0x733af8: jb 0x733cda                                          ; 0.5 < v: no snap. v == 0: falls through
0x733afe: mov eax, [esi+0x40] ; 0x733b09 movss [esi+0x15c], 0  ; snap v = 0
0x733b11: test dl(bit 4), 1 ; 0x733b14 je 0x733daf             ; bit 4 clear (the leader binding clears it, 0x735841)
0x733daf: shr eax, 0x12 ; test al, 1 ; je 0x733cda             ; bit 18 clear -> 0x733cda
          (bit 18 set: 0x733dce vcall, 0x733dd5 clear 18 / 0x733df0 0x722130; every exit jumps to 0x733cda)
0x733cda: bit 8 -> 0x72f9c0 (may clear 8 at 0x733cfe) ; 0x733d05
0x733d08..0x733d1d: ds = h * v (= 0)        ; 0x733d23/0x733d2b bits 12/13 -> 0x71ef60
0x733d5c: mov eax, [esi+0x40]
0x733d64: bit 10 -> jne 0x734830 ; 0x733d75: bit 17 -> 0x734830 ; 0x733d83: bit 22 -> 0x734830
0x733d89: mov ecx, eax ; shr ecx, 5 ; 0x733d91 je 0x734038     ; bit 5 clear
0x734038: mov ecx, eax ; shr ecx, 6 ; 0x734040 je 0x73413f     ; bit 6 clear
0x73413f: shr eax, 7 ; test al, 1 ; 0x734144 je 0x734516       ; bit 7 clear
0x734516: ... 0x73452c call 0x6c6810                           ; R2
```

- **The only jump into `0x734516`** is `0x734144` (`ge0_7339e0.txt`, every `j*` target in `0x734038..0x73452c`). The instruction before it, `0x734511`, is a `jmp`.
- `0x734038` is entered only from `0x733d91` (`0x734033` is a `jmp`), and `0x73413f` only from `0x734040` (`0x73413a` is a `jmp`).
- `0x734830` lies after `0x73452c` and does not jump back.

**Flag setters between R1 and R2** (gate 929db5e §2c, re-scanned by `ge0_reads.py`):
- the only setter of bits 5–8 is `0x71dc10`, called only at `0x733ca0` in the bit-4 wait block;
- `0x733c5c` sets bit 8 (also bit-4 block);
- `0x734131` sets bit 9 (bit-5 / release path, which exits at `0x734987`).

So a car that stays standing, with bit 4 clear and bits 5/6/7/10/17/22 clear, **reaches R2** [V]. On `on`, the build's R2 then writes `v̄ = [esi+0x15c] = 0` into its row, and the car behind gets `leader did not move` (`micro_step.rs` `leader_path`: `vbar == 0` with no record gives `NoMove`) [V repo].

**Standing cars that do NOT reach R2.** Their followers get `leader not stepped` (row `v̄ = VBAR_NONE` from R1's `record`); this is expected [V]:
- a head waiting with bit 5, 6 or 7 (signal or stop sign);
- a car with bit 10, 17 or 22;
- a car whose wait bit `0x71dc10` sets in this step: snap → bit 4 → `+0x174 < 0.5` → `0x720d90 ≠ −1` → `fr ≠ to` → bits 9/10 clear;
- a head released in this step. The release runs on the bit-7 path: `0x7343bf` → `0x7343e6` clears bit 7 → `jmp 0x733f34` → `0x734131 or edx, 0x200` → `0x73413a jmp 0x734987`. The head first reaches R2 in the next sub-step, when it moves with bit 9, which is not tested on this path.

So the counter shows `leader not stepped` for the second car of a queue at a red light, and for it again in the head's release sub-step. Neither case is a fault.

## Q4. Readers of the hand-off fields

### a. From R1 to R2, same car

`ge0_reads.py 0x7339e0 0x733adf 0x73452c` lists every access to `[reg+0x40]` with the bits tested, `+0x174` and `+0x1c0` [V]:

| Site | Read | On a started car's path? | Reads the written value? |
|---|---|---|---|
| `0x733adf` | `test byte [esi+0x40], 1` (**bit 0**) | yes | **yes**. Set: `0x733af8` jumps to `0x733cda` because `v_move > 0.5` (the build refuses `v_move ≤ 0.5` as `game would snap`). Clear: `je 0x733cda`. Same destination either way |
| `0x733afe` | dword, bit 4 | no (snap only) | — |
| `0x733b1d` | **`+0x174`** (`0.5 > +0x174`) | no: snap and bit 4 | — |
| `0x733b40`, `0x733c49` | dword, bits 17 / 9 / 10 | no (bit-4 block) | — |
| `0x733cda` | dword, bit 8 | yes | the word includes bits 0/2, but only bit 8 is tested |
| `0x733d05` | dword, bits 12 / 13 | yes | only 12 / 13 are tested |
| `0x733d5c` (+ `0x733d89`, `0x734038`, `0x73413f`) | dword, bits 10 / 17 / 22 / 5 / 6 / 7 | yes | none of 0 / 2 |
| `0x733eca` | **`+0x1c0`** (`cmp −1`) | no (bit-5 path) | — |
| `0x733f43`, `0x73434a`, `0x7343bf` | dword (bit-5 / bit-7 paths: bit 9 set, bit 7) | no | — |

- **Callees in the span** (all of them to depth 2, `ge0_callees.py`): `0x71dc10`, `0x71e1e0`, `0x71ef60`, `0x71f7f0`, `0x720a60`, `0x720d90`, `0x720e00`, `0x722130`, `0x722cf0`, `0x72bd10`, `0x72c3a0`, `0x72e6d0`, `0x72f9c0`, `0x731ec0`, the `0x6c....` geometry calls, and their callees.
  - None reads `+0x174` or `+0x1c0`, and none tests bit 2.
  - The only bit-0 read is `0x72c167` in `0x72bd10`, and it reads **another car**: `ebp` = each car on the destination link (`0x72c120..0x72c1a8`, walking `−0x14`).
  - On a started car's path **no call is executed** at all between `0x733adf` and `0x73452c`:
    - `0x72f9c0` only with bit 8 (excluded);
    - `0x71ef60` only with 12/13 (excluded);
    - `0x720d90` / `0x71dc10` / `0x72bd10` only on the bit-4/5/6/7 paths.
- **Not followed** [I]: the indirect calls `0x733abe` (before R1) and `0x733dce` (bit-18 path), and depth 3 and below.

**Readers outside the span that see the written bit 0 later in the same pass C** [V]: `0x72bd10` (`0x72c151..0x72c16b`: `v ≤ 10 and bit 0` marks the car as "stopped in the queue" for the room-on-the-next-link check). It is called from other cars' bit-5 paths (`0x733f0a`, `0x733f9b`), from `0x72f9c0` (bit 8, also from A at `0x7355bf`) and from the walk (`0x730051`). A started car with the written bit 0 and `v_final` reads there as fine would leave it. This is intended, not a defect.

### b. The next sub-step's car following, for a car left free (bits 0 and 2 clear, `+0x1c0 = −1`, `+0x174` kept)

What the game's own free branch leaves [V]:

```
0x735a68: xorps xmm0, xmm0
0x735a6b: and dword ptr [esi+0x40], 0xffe3ffea      ; clears bits 0, 2, 4, 18, 19, 20
0x735a72: movss [esi+0x168], 0                      ; +0x174 not written; +0x1c0 stays -1 from 0x735411
```

The build's free hand-off writes the same values for these fields: bits 0/2 clear, `+0x1c0 = −1`, `+0x174` kept. Bit 4 and bits 18–20 are already clear by the exclusion mask. `+0x160` / `+0x168` are not written; A rewrites them before any read (SPEC_MICRO_START §1.4).

**Every reader of bits 0/2 of a car's own flags, or of its `+0x1c0`, in the next pre-pass and A** [V, `ge0_reads.py` on `0x735d90`, `0x72fbc0`, `0x734b80`, `0x72e2c0`, `0x72b690`, `0x7227d0`, `0x735300`, plus their callees to depth 2]:

| Site | Test | Free car (game or build) |
|---|---|---|
| `0x71f17b..0x71f1b5` (leader search; called from A `0x73557a`, lane pass `0x734fa3` / `0x735101`, lane try `0x731e45`) | `shr ecx, 2 ; test cl, 1` (**bit 2**): if set, `R = max(+0x164, +0x174 + G + L)` | bit 2 clear: `R = H`, no hold |
| `0x730fbe..0x731001` (box search; A `0x735547`, `0x734f75`, `0x7350d3`, `0x731e20`) | the same bit-2 hold with `+0x174` | no hold |
| `0x735281..0x7352bb` (lane pass, when target == lane or `v ≤ 0`) | `cmp [esi+0x1c0], −1 ; je 0x7352af` (bit 14 set); else the leader's bits 1 / 18 | `−1`: bit 14 set, as for any free car |
| `0x72fc20..0x72fc24` (walk) | bit 4, then `+0x174` | bit 4 clear: `H − G` |
| `0x735aac` (A, brake block) | `test byte [esi+0x40], 1` (**bit 0**) → `0x735ab0 je 0x735b78` (free target) | see below |
| `0x735c29` (A) | bit 0, A's fresh value | — |
| `0x72c167` (other cars' `0x72bd10`) | bit 0 and `v ≤ 10` | clear: counted as a moving car |

`0x734c64`'s mask `0x14237ea` (bits 1, 3, 5–10, 12, 13, 17, 22, 24) contains neither 0 nor 2. `0x735708` reads the slot leader's bit 1 only.

**Bit 0 at `0x735aac` is fresh on every A path except the leader binding with a lane change,** where it is carried from the previous step [V]:

```
0x7356f8..0x73577e: the leader wins; lane try 0x731dc0 (+0x1d4 bit 6 set at 0x735775)
0x735792: call 0x720ff0                          ; lane change left
0x73579d: and dword ptr [esi+0x40], 0xffe3ffef    ; clears 4, 18, 19, 20 only: KEEPS bits 0 and 2
0x7357a4: movss [esi+0x174], xmm3 ; jmp 0x735a85
0x735805: call 0x731dc0 ; 0x735818 call 0x721050  ; lane change right
0x735823: and dword ptr [esi+0x40], 0xffe3ffef    ; KEEPS bits 0 and 2
0x73582a: movss [esi+0x174], xmm3 ; jmp 0x735a85
0x73583d: or dword ptr [esi+0x40], 5              ; no lane change: bits 0, 2 set
0x735841: and dword ptr [esi+0x40], 0xffe3ffef
```

The other paths into `0x735a85` all write bit 0 fresh:
- free: `0x735a6b`, and `0x735a62` (free branch with a lane change, which clears bit 0 only);
- wait bits: `0x735a7c` (`or 1`);
- stop line, block gap, reservations: `0x735882`, `0x7358bd`, `0x73594d`, `0x735991`, `0x73599a`;
- the bit-1 lot path `0x7354ec` / `0x7354f0` (excluded);
- in the `0x735a85` block, bit 15 or 16 (with bit 10 clear) forces bit 0 at `0x735aa6` (`or 1`). Bit 10 jumps straight to `0x735aac`, and a bit-10 car has gone through the box search `0x735536` and then the binding branches above [I: not traced per branch]. Bit 10 is excluded from the start in any case.

So on `0x73579d` / `0x735823` a car left free (bit 0 clear) takes the free target at `0x735b78`, and a car left bound (bit 0 set) takes the brake block at `0x735ab6`. This is exactly what the game does with its own free or bound car from the previous step. The written bits 0 and 2 must therefore be the last small step's values, which they are (`micro_step.rs`, `standing`: `bound → bit 0`, `hold → bit 2`) [V repo].

**Verdict:** a car the build leaves free is indistinguishable, in every test the next pass makes on bits 0/2, `+0x174` and `+0x1c0`, from a car the game's free branch left free [V].

## Q5. The sub-step serial site `0x7360b7`

```
0x7368e0 (vtable slot 0xd26c18; the only reference to it):
  0x736920: comiss rest, 0.1 ; jbe 0x73692f ; 0x736925 h = 0.1        ; [veh+0x29c] = h
  0x73692f: comiss rest, 2^-16 ; jbe 0x736955 ; 0x736938 h = rest
  0x736942: call 0x736080                                             ; ONE car sub-step
  0x736955..0x736972: rest -= h ; ja 0x736920
0x736080:
  0x73608f call 0x71e920 ; 0x736096 call 0x7235a0 ; 0x7360a5 vcall [+0x98]
  0x7360a9 call 0x726a10 ; 0x7360b0 call 0x726a90
  0x7360b7: call 0x735d90          ; pre-pass: horizon 0x735ecc, walks 0x735f61/0x73602b, lane pass 0x73604c
  0x736135 / 0x7361c8: call 0x735300   ; pass A
  0x736381 / 0x736406: call 0x7339e0   ; pass C
  0x7364df: call 0x72d3d0 ; 0x7364f7: call 0x72e970   ; after C
  0x7368b8: ret                    ; the only ret
```

- **No jump in `0x736080` targets an address `≤ 0x7360bc`** (`ge0_736080.txt`, script check), so `0x7360b7` runs exactly once per call.
- `call 0x735d90`: the only site is `0x7360b7`. `call 0x736080`: the only site is `0x736942`.
- Neither address appears as a 4-byte pointer in the image, so there is no vtable or callback route to them.
- Re-entry from inside C would need a call of the vtable method `0x7368e0` from within pass C [I; not seen in C's direct callees].

---

## Files (all in `re_junction\`)

- `GATE_E0B0DF6_LISTINGS.md`: this report.
- `ge0_735300.txt` (A), `ge0_71f170.txt` (leader search), `ge0_7339e0.txt` (C), `ge0_72fbc0.txt` (walk), `ge0_735d90.txt` (pre-pass), `ge0_734b80.txt` (lane pass), `ge0_7227d0.txt` (target lane), `ge0_72bd10.txt`, `ge0_736080.txt` (driver), `ge0_71db30.txt`: fresh listings from the image (`fn.py fn`).
- `ge0_sweep.py`: `.text` regex sweep. `ge0_sweep_1d0.txt`: every `+0x1d0..+0x1d3` access. `ge0_w188.txt`: every `+0x188` store.
- `ge0_reads.py`: per-function reads of `+0x40` (bits tested), `+0x174` and `+0x1c0`. `ge0_callees.py`: the same over callees to depth N. `ge0_owner.py`: which function contains an address.
