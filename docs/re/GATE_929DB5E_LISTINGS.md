# Gate 929db5e: `SC13_MICRO_STEP` (R1 `0x733ada`, R2 `0x73452c`, R3 `0x735ecc`) and `SC13_LATE_ADMISSION` against the image

Image: `image_mem.bin` (base 0x400000), capstone 5.0.7, read-only. Repo read at HEAD 929db5e: `micro_step.rs`, `micro_step/live.rs`, `late_admission.rs`, `delay_count.rs` (`leave`, `lane_post`), `profiles.rs` (`FAST_FIND_BYTES`).
Tags: [V] = read in the listing (or the repo source); [I] = inferred.

**VERDICT: no blocking mismatch.** All site bytes and the 96 find bytes match. R2's and R3's register use is sufficient. One small contradiction with a build comment (C1 below) and one clarified assumption (C2).

---

## CONTRADICTIONS

**C1 (low impact). R2's `v̄ = [A+0x15c]` is not `ds/h` for a car in a lane change (bits 12/13).**

`micro_step.rs` (header, R2 doc) says R2 records "every moving car's step speed `v̄ = ds / h`". It reads `[esi+0x15c]` (= `v_move`). That equals `ds/h` only when nothing rewrites `ds` between `0x733d1d` and `0x73452c`. With bit 12 or 13 set, the lane step `0x71ef60` gets `&ds` and can overwrite it:

```
0x733d08: movss xmm0, [edi+0x29c]        ; h
0x733d10: mulss xmm0, [esi+0x15c]        ; h*v
0x733d1d: movss [esp+0x28], xmm0         ; ds (frame slot E0-0x3c)
0x733d23..0x733d2d: bit 12 / bit 13 test -> 0x733d2f
0x733d3e: lea eax, [esp+0x2c]            ; after one push: &ds
0x733d48: call 0x71ef60                  ; ret 0x14
--- in 0x71ef60 ---
0x71efe7: mov ecx, [ebp+0x14]            ; &ds
0x71efea: movss xmm0, [esi+0x198]
0x71eff2: addss xmm0, [ecx]              ; +0x198 += ds
0x71f09a..0x71f0a9: if [esp+0x10] == 0.0 (lane change not finished)
0x71f0ab: movss xmm2, [esp+0x28]
0x71f0b1: mov eax, [ebp+0x14]
0x71f0b4: subss xmm2, [esp+0x34]
0x71f0ba: movss [eax], xmm2              ; ds rewritten
0x71f145: and [esi+0x40], 0xffffcfff     ; bits 12/13 cleared when [esp+0x10] > 0
```

- The write is [V]. That the new `ds` is the projection onto the lane is [I] (Q9 #12).
- `SEL_MASK = 0x005E05E2` does not exclude bits 12/13, so a selected car can be in a lane change.
- For R1 this changes nothing: the projection runs on `h·v_move = S` just as vanilla runs it on `h·v'` [I].
- The effect is on followers: a lane-changing leader's row holds `v_move`, not its projected `ds'/h`.
- Suggested fix: comment only, or record `[esp+0x28]/h` (the stub's `[esp+0x28+0xc+4]`) instead of `+0x15c`. Low impact.

**C2 (clarification, not a defect). "Every selected car reaches `0x73452c`" has exactly one exception: GameSnaps followed by the stop-line wait bit.**

See item 2c. On that path the build has no `v_final` to write (`handoff`: `GameSnaps` gives `v_final = None`). Followers of that car fall to `LeadWhy::NotStepped` (the wall). That matches the build's `C_LEAD_NOT_STEPPED` ("visited but did not reach `0x73452c`").

---

## 1. Bytes: MATCH

From `g929_bytes.py` [V]:

```
0x733ada e851a0feff OK target 0x71db30   (R1; ret 8)
0x73452c e8df22f9ff OK target 0x6c6810   (R2; ret 0xc at 0x6c6849 / 0x6c6850)
0x735ecc e8ef83ffff OK target 0x72e2c0   (R3; ret 0xc at 0x72e302 / 0x72e445)
0x7232d0 96 bytes vs profiles.rs FAST_FIND_BYTES: equal (0 differing bytes)
```

## 2. `0x73452c` (R2)

**a. `esi` = agent [V].**
- In `0x7339e0`, `esi` is written only once: `0x733a63 mov esi, eax`, the return of `operator[] 0x728e30` on `&e.transIdx` (`0x733a4f`).
- It is then passed as `A` to `0x71db30` (`0x733ad7 push esi`).
- No other write to `esi` occurs before the epilogue `0x734954 pop esi`. A grep of every `mov/lea/pop/xor/... esi,` in the listing finds only `0x733a63`.
- All callees are `__thiscall` and keep `esi` [I, ABI; prior gate 6c9e5b6 item 3 MATCH].

**b. `ds` is already stored, and the move reads it from the stack [V]:**

```
0x733d1d: movss [esp+0x28], xmm0          ; ds (E0-0x3c)
0x734516: mov ebp, [esp+0x70]              ; dir
0x73451a: fld dword ptr [ebx]              ; e.pos
0x73451c: mov ecx, [esp+0x6c]              ; link
0x734520: push ebp / push ecx / push ecx
0x734523: mov ecx, [edi+0xdc]              ; geometry (ecx is an INPUT of 0x6c6810)
0x734529: fstp [esp]
0x73452c: call 0x6c6810                    ; arc(pos, link, fromEnd=dir) -> st0
0x734531: fadd dword ptr [esp+0x28]        ; + ds from the frame (E0-0x3c), not from +0x15c
0x73454f: call 0x6c6860                    ; toParam
0x734568: fld dword ptr [esp+0x28]         ; ds again for arrive 0x7221d0
```

- After `0x73452c`, `[esi+0x15c]` is not read in the rest of `0x7339e0`, nor in `0x7221d0`, `0x731ec0`, `0x72e4e0` or `0x72acd0` (grep of the listings).
- Writing `v_final` there therefore does not change this step's travel [V].
- Later readers (other cars' exitClear) see `v_final`, as intended.

**c. Reached by every selected car, except one path [V].**
- The only jump into `0x734516` is `0x734144 je 0x734516` (bit 7 clear).
- The branches between `0x733adf` and `0x733d97` are the following (listed by `awk`):
  - `0x733ae3` / `0x733af8`: snap test, then `0x733cda`;
  - `0x733b14`: bit 4 clear, then RESSTOP `0x733daf`, which always returns to `0x733cda` (`0x733db4`, `0x733ddc`, `0x733df7`, `0x733e02`). `0x733dfd` only sets `removed`, and that flag is first tested at `0x734592`, after R2;
  - `0x733b27` / `0x733b3a` / `0x733c0b`: to `0x733cda` / `0x733cd6`;
  - `0x733d67` / `0x733d75` / `0x733d83`: bits 10/17/22, then `0x734830`;
  - `0x733d91`: bit 5, then `0x733d97`;
  - `0x734040`: bit 6, then `0x734046`;
  - `0x734144`: bit 7, then `0x73414a` (the release blocks all exit to `0x734987`).
- Flag writers reached in between (`g929_flagw.py`, callees to depth 2):
  - `0x71db30`, `0x720d90`, `0x722cf0`, `0x6c68e0`: none;
  - `0x722130`: clears 10/18/19 (`0x722194`);
  - `0x71ef60`: clears 12/13;
  - `0x72f9c0`: stack only;
  - `0x733b1a` clears bit 4, `0x733c42` clears bit 17, `0x733cfe` clears bit 8;
  - **the only setter is `0x71dc10`**: `or [eax+0x40]` with `0x40` / `0x20` / `0x100` / `0x80` at `0x71dc25` / `0x71dc37` / `0x71dc52` / `0x71dc60`. It is called only at `0x733ca0`, inside the wait-bit block.
- **Skipping path:**
  1. bit 0 still set and `v ≤ 0.5` after the call (`0x733ae3`, `0x733af8`; the game snaps);
  2. then bit 4 set (`0x733b14`);
  3. then `0.5 > [A+0x174]` (`0x733b1d`);
  4. then `0x720d90 ≠ −1` (`0x733b3a`);
  5. then `fr ≠ to` (`0x733c07` / `0x733c0b`);
  6. then bit 9 clear and bit 10 clear (`0x733c5a`, `0x733c6b`);
  7. then `0x71dc10` sets bit 5, 6 or 7. The car then goes to ALLWAY / YIELD / SIGNAL and never reaches `0x73452c`. If `0x71dc10` sets only bit 8, the car still reaches it.
- In `on` mode, step 1 happens only for `Kind::GameSnaps` (`v_move ≤ 0.5`, bit 0 kept). There `v_final = None`, so nothing is lost. In `count` mode the same vanilla path applies.
- Indirect calls in between (`0x733abe` before R1; `0x733dce` vcall `0x1f8`) are not followed [I: lookups].

**d. Registers live after the call** (`g929_fu.py` on `live3.analyze`, results in `g929_fu.txt`) [V]:

```
eax, ecx, edx : dead (ecx written 0x734535, edx 0x734539, eax 0x73453e before any read)
EFLAGS        : dead;  xmm0..7 : dead
st0           : LIVE  = 0x6c6810's result, read by 0x734531 fadd
ebx, esi, edi, ebp : live (callee-saved; esi read at 0x734554)
```

- `eax` / `al` after the call is **not read**.
- At the call the x87 stack is empty apart from the result: `0x73451a fld` / `0x734529 fstp` are balanced.
- The stub keeps every general register and does not touch x87 or xmm. Its pass-through and its write path both end in `jmp [ORIG_FINAL]` with `ecx` intact, and `ecx` is an input of `0x6c6810`. So `st0` is the original's result.
- Changing EFLAGS is harmless. **Sufficient.** Saving `eax` / `edx` is more than needed but harmless.

## 3. `0x735ecc` (R3)

Pre-pass `0x735d90`, link loop [V]:

```
0x735ec7: push ebx (dir) / push ebp (link) / push edi (entry) ; mov ecx, esi (veh)
0x735ecc: call 0x72e2c0
0x735ed1: push ebx / push ebp / push edi ; 0x735ed4: mov ecx, esi
0x735ed6: call 0x72b690
0x735edb: add edi, 0x14 ; cmp edi, [esp+0x1c] ; jne 0x735ec7
0x735ee4: mov eax, [esp+0x14] ; mov ecx, [esp+0x18]
```

- **Live after the call:** `ebx`, `ebp`, `edi`, `esi` (callee-saved) and `esp` only.
- **`ecx`** is written at `0x735ed4` before it is read.
- **`edx`, EFLAGS, `st0`, `xmm0..7`** are dead (`g929_fu.txt`).
- **`eax`:** the tool lists `call 0x72b690` because that callee returns `eax` unchanged on its early exits (`0x72b69d → 0x72b87c`, `0x72b6b4 → 0x72b87a`). `0x72b690` never reads `eax` before writing it: the first `eax` write is `0x72b6c7` after `call 0x728e30`. After `0x735ed6` the caller rewrites `eax` before any read, either at `0x72e2c0`'s `0x72e2d0 lea eax` on the next iteration or at `0x735ee4`. So `eax` is dead [V].
- **Return value of `0x72e2c0`: not used.**
  - It has no x87 instruction at all, so nothing comes back in `st0`.
  - `eax` / `xmm0` at its rets (`0x72e302`, `0x72e445`) are scratch.
- The R3 stub restores `eax` / `ecx` / `edx` and keeps the callee-saved registers. **Sufficient.**
- Side fact [V]: when the find misses, `0x72e2c0` writes `-1` to `entry+0x10` (`0x72e2f6`). `hz_body` skips `transIdx < 0` after the call, which is consistent.
- `rec` in `0x72e2c0` is `[[veh+0xc]+0x14] + transIdx·0x5c` (`0x72e305..0x72e30e`), the same formula as `hz_body`.

## 4. Pass C's visiting order

1. **Walk [V].** C walks `vec.begin` to the `end` cached at entry, by `+0x14`.
   - Begin: `0x7339ff mov ebx, [vec]`. End: `0x733a01` stored at `0x733a08` (`E0-0x1c`).
   - Step: `0x734943 add ebx, 0x14; 0x734946 mov [esp+0x74], ebx; 0x73494a cmp ebx, [esp+0x48]; jne 0x733a16`.
   - The iterator is the register `ebx`. Its frame slot `E0+0x10` is reused as scratch inside the body (`0x733e3d`, `0x7346fc`, `0x733fe8`, byte flags `0x73439d..`) and is rewritten from `ebx` each lap.
   - `ebx` is reloaded from the slot only at `0x733b7d` / `0x733bc6` / `0x733cd6`, before any clobber in that lap. It is not written between `0x733cd6` and `0x734943`. So the walk is contiguous, forward, one entry per lap, with no wrap.
2. **Not visited [V]:**
   - entries with `+0 ≠ +4` (`0x733a16..0x733a2f`), i.e. cars re-inserted unsorted by `0x7270f0` during this pass;
   - entries with `transIdx < 0` (`0x733a35..0x733a40`).

   Neither gets an R1 row.
3. **Vector [V].** It is the `(link, dir)` vector `linkRec+0x18+0x10·dir`, the same pointer that A gets:
   - C: driver `0x736360 lea ebx, [ebp+0x18]`, `0x73638b add ebx, 0x10`, `0x736381 call 0x7339e0`;
   - A: `0x736103 lea ebp, [eax+0x18]`, `0x73613b add ebp, 0x10`, `0x736135 call 0x735300`.
   - One vector holds every lane of the direction (§36.x notes), so a lane's cars are interleaved with the other lanes' cars, not contiguous by lane. The build's same-leg, lower-address, `%20` check allows for that.
4. **Order [V].** The link sort `0x83eda0` (slot 38, run at the start of each sub-step):
   - dir 0: `0x7264f0`, whose insertion pass `0x71dcb0` shifts while `key > prev`, so `+0` is **descending**;
   - dir 1: `0x726580`, whose insertion pass `0x71dda0` shifts while `prev > key`, so `+0` is **ascending**.
   - In the driver nothing re-sorts between A (`0x736135` / `0x7361c8`) and C (`0x736381`). Only `0x72f5f0` and two vcalls run in between [V; I that those vcalls do not reorder].
   - The move uses `arc(pos, link, fromEnd = dir)` (`0x734520..0x73452c`, `0x6c6810 → 0x6c4f50`). A dir 0 car's parameter therefore grows as it moves and a dir 1 car's shrinks [I from `fromEnd`; §28.5 / §3724 notes].
   - **So the leader is at the lower entry address on the 20-byte grid** (sort [V], travel sense [I]).
5. **No boxes in between [V].** Every link vector (link `i` dir 0, dir 1, then link `i+1`) is walked first (`0x736350..0x7363a5`). The boxes come after, in a separate loop (`0x7363d0..0x736406`).
6. **Residual [I]:**
   - `end` is cached. An append to the vector being walked would be missed, and a reallocation would leave `ebx` dangling. The game itself relies on that never happening. Appends during link C go to box vectors, lot vectors or other links.
   - The build's row has no generation check. A row from an earlier sub-step can only pass the address/leg test if A's leader was not visited earlier in this pass. With A and C on the same sorted vector, that needs the leader entry to be skipped (`transIdx < 0` or `+0 ≠ +4`), which A would not choose.

## 5. Field checks

| Claim | Verdict | Proof |
|---|---|---|
| agent `+0x3c` = `1/decel` | **[V]** (upgrade from the build's [I]) | Agent init `0x711405..0x71145a`: `+0x34 = rand(a-range)`; `+0x38 = rand(d-range)`, floored at `2^-16` (`[0xd2692c]`); `0x711445 xmm1 = 1.0f; 0x711451 [esi+0x38] = d; 0x711456 divss xmm1, xmm0; 0x71145a [esi+0x3c] = 1/d`. Re-roll `0x83c7ef..0x83c83d` does the same (`[0xd2b334] = 2^-16`, `[0xd84cdc] = 1.0`). Use: horizon `0x72e33e..0x72e36b`, `H = 0.5·v²·[A+0x3c] + h·min(v + [A+0x34]·h, rec+0x54) + [veh+0x2a4] + [A+0x16c]` (agent = node+4 after `0x72e32b add esi, 4`). That the init's `esi` is the agent is [I], from the same offsets. Note: `1/decel` is `1/max(D, 2^-16)`. |
| `rec+0x58` = trip clock | **[V]** | `0x71db34..0x71db41`: `rec+0x58 += [veh+0x29c]` (h), once per car step. `0x734992..0x73499a`: `rec+0x58 > rec+0` sends the car to `0xc27a70` (limit / kill / replan). `rec = [[veh+0xc]+0x14] + transIdx·0x5c` (`0x733a57..0x733a5d`). |
| Box loop `0x72bf2f` goes on after a non-matching lane | **[V]** | `0x72bf34 cmp eax, [esp+0x28]; 0x72bf38 jne 0x72bf8f`, and `0x72bf8f..0x72bf9e` steps `+0x14` to the next box car (then to the next box side, `0x72bfac..0x72bfb3`). A matching lane whose from leg differs and whose next leg is not our exit also continues (`0x72bf52 cmp eax, edi; jne 0x72bf8f`). The only early stop is the refusal `0x72bf56..0x72bf5f` (`xor al, al; ret 0x10`). transIdx < 0 also continues (`0x72bf17`). |
| `+0x9c` / `+0xa0` = a box car's from leg / next leg | **[V]** | `+0x9c` starts a 12-slot leg array with a stride of 4 (`0x720d90`: `add esi, 0x9c` … `add esi, 4`, `cmp edi, 0xc`). The legs advance only through `0x7295e0`, which finds `link*2\|dir` in slots 1..11 and shifts it to slot 0 (`0x72961d..0x72974d`). On box entry `0x731ec0` the box path (`0x7322a4..0x7323f8`: `push_back` into `[edi+0x22c]` at `0x7323d4`) calls no `0x7295e0`. `0x732295` is on the lot path (`0x6cb190` true), and the zero-time exit `0x732394` goes through `0x72e4e0`. So in the box, `+0x9c` is still the approach leg and `+0xa0` the next (exit) leg. The box exit `0x72e4e0` reads `+0xa0` (`0x72e50c`) as the link to enter. `0x720e00` (`0x734800`, before `0x731ec0`) copies `+0x9c` to `+0x1c8` and `+0xa0` to `+0x1ca`. The box loop uses them as such: `0x72bf3a..0x72bf4c` (`+0x9c >> 1` vs our from link), `0x72bf52` / `0x72bf62` (`+0xa0 >> 1` vs `edi`, the exit link). The build's `leave::LEG` / `NEXT_LEG` and `lane_post` (`>> 1`, `leg(LEG) != from`, `leg(NEXT_LEG) == exit_link`) match. Nested callees of `0x727b80` were not scanned for leg writes [I]. |

---

## Files (all in `re_junction\`)

- `GATE_929DB5E_LISTINGS.md`: this report.
- `g929_bytes.py`: site bytes and targets, `FAST_FIND_BYTES` against the image.
- `g929_flagw.py`: writes to `+0x40..+0x43` in the callees (to depth 2).
- `g929_fu.py` / `g929_fu.txt`: first reads after `0x73452c` and `0x735ecc` (uses `g6c/live3.py`).
- `g929_sort.py`: the comparators `0x71dcb0` / `0x71dda0`, the sort dispatch, `0x6c6810`.
- `g929_scan.py`, `g929_ctx.py`, `g929_lin.py`: linear sweep, context and range disassembly helpers.
- `g929_inv.py` / `g929_inv.txt`: `.text` sweep for `[R+0x3c] = 1/x` beside `[R+0x38]`.
- `g929_w3c.txt`, `g929_w3c_wide.txt`: raw `+0x3c` store scans.
