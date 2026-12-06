# Gate 6c9e5b6: `SC13_DELAY_COUNT` (§36.41) against the image listings

**VERDICT: ONE MISMATCH (items 2 and 6, site `0x733ada`).** `ecx` is live after the speed-update call `0x733ada`, and `move_stub` destroys it on its body path. Pass C relies on `0x71db30` leaving `ecx` = veh and calls the thiscall `0x720d90` at `0x733b2e` without reloading `ecx`. When `move_stub` takes its body path (`call move_body`), the game then runs `0x720d90` with a garbage `this`. That path is always taken when that call is reached, because it requires flag bit 0 and bit 0 is in `LEAN_MASK`. Everything else matches: items 1, 3, 4 and 7 fully, and item 5 with one [I] residue noted below.

Sources:
- Image: `image_mem.bin` only (base 0x400000), capstone 5.0.7.
- Repo at HEAD `6c9e5b6`: `profiles.rs` `DELAY_SITES` and its test bytes, `delay_count/live.rs` (stubs), `delay_count.rs` (`pre` / `post` / `lane_post` / `exit_post` / `box_entry` / `box_exit`), `phase0_notes.md` §36.41, `SPEC_COUNT.md`.

Tools (folder `re_junction/g6c/`):
- `c1.py`: the 23 sites' bytes, targets and callee `ret N`.
- `live2.py`: `gate_live.py` plus jump-table successors.
- `live3.py`: `live2.py` plus "a direct call reads `ecx` / `eax` / `edx` only if its callee does", and "`push ecx` / `push eax` / `push edx` followed by `fstp` / `movss dword ptr [esp]` is a float slot, not a read".
- `fu_all.py`: the first read of each volatile register after every site.
- `rdef.py` / `rdef_slot.py`: reaching definitions of a register or a stack slot.
- `stores.py`: recursive scan for stores whose base is not `esp`.

Outputs: `c1.txt`, `c2_entry.txt`, `c2_after.txt`, `c3_after.txt`, `fu_all.txt`, `rdef_c.txt`, `rdef_slot_c.txt`, `stores_72bd10.txt`, `l_*.txt`, `d_*.txt`.

Tags: [V] = read in the listing (or the repo source); [I] = inferred.

| Item | Verdict |
|---|---|
| 1 Site bytes (23) | **MATCH** |
| 2 `edx` at `0x733f53` / `0x734362`; nothing else live but `eax` | `edx` part **MATCH**; "no other register live" **MISMATCH at `0x733ada` (`ecx`)** |
| 3 `ebx` = entry, `esi` = agent in pass C | **MATCH** |
| 4 `0x72bf2f` frame; first blocker returns | **MATCH** |
| 5 Dry exitClear | **MATCH** for the stated claims (one [I] residue: the virtual route path of `0x71e1e0` at leg index 12) |
| 6 xmm / EFLAGS / `ecx` dead; nothing live at `0x7360b7` | xmm, EFLAGS, x87 and `0x7360b7` **MATCH**; `ecx` **MISMATCH at `0x733ada`** (the other 22 sites MATCH) |
| 7 `0x731ec0` / `0x72e4e0` argument order; zero-time path | **MATCH** |
| Stubs vs sites (`ret N`, kept registers, same `ecx` / args) | generic (21) and serial **MATCH**; `move_stub` **MISMATCH** (`ecx`) |

---

## 1. Site bytes: MATCH

From `c1.py`. "Callee rets" is every `ret` immediate found in the callee. "Table" is `DELAY_SITES.stack_bytes`. All 23 [V]:

```
Serial     0x7360b7 e8 d4 fc ff ff call 0x735d90 rets=['0x0']  table=0x0  owner=0x736080 MATCH
Green      0x7343dd e8 be 30 f9 ff call 0x6c74a0 rets=['0x8']  table=0x8  owner=0x7339e0 MATCH
Yield      0x73411b e8 80 33 f9 ff call 0x6c74a0 rets=['0x8']  table=0x8  owner=0x7339e0 MATCH
Allway     0x733f1d e8 7e 84 ff ff call 0x72c3a0 rets=['0x10'] table=0x10 owner=0x7339e0 MATCH
StopNoOpp  0x733fb8 e8 73 30 f9 ff call 0x6c7030 rets=['0x8']  table=0x8  owner=0x7339e0 MATCH
StopEmpty  0x73401b e8 b0 a6 ff ff call 0x72e6d0 rets=['0x1c'] table=0x1c owner=0x7339e0 MATCH
Cross      0x733f53 e8 98 b8 fe ff call 0x71f7f0 rets=['0x10'] table=0x10 owner=0x7339e0 MATCH
Rtor       0x734362 e8 89 b4 fe ff call 0x71f7f0 rets=['0x10'] table=0x10 owner=0x7339e0 MATCH
Merge      0x733cf5 e8 c6 bc ff ff call 0x72f9c0 rets=['0x14'] table=0x14 owner=0x7339e0 MATCH
Move       0x733ada e8 51 a0 fe ff call 0x71db30 rets=['0x8']  table=0x8  owner=0x7339e0 MATCH
ExitPre    0x730051 e8 ba bc ff ff call 0x72bd10 rets=['0x10'] table=0x10 owner=0x72fbc0 MATCH
ExitTurn   0x72f9e1 e8 2a c3 ff ff call 0x72bd10 rets=['0x10'] table=0x10 owner=0x72f9c0 MATCH
ExitAllway 0x733f0a e8 01 7e ff ff call 0x72bd10 rets=['0x10'] table=0x10 owner=0x7339e0 MATCH
ExitStop   0x733f9b e8 70 7d ff ff call 0x72bd10 rets=['0x10'] table=0x10 owner=0x7339e0 MATCH
ExitLane   0x72bf2f e8 2c 4b ff ff call 0x720a60 rets=['0xc']  table=0xc  owner=0x72bd10 MATCH
Enter0     0x72ade8 e8 d3 70 00 00 call 0x731ec0 rets=['0x20'] table=0x20 owner=0x72acd0 MATCH
Enter1     0x733f87 e8 34 df ff ff call 0x731ec0 rets=['0x20'] table=0x20 owner=0x7339e0 MATCH
Enter2     0x734396 e8 25 db ff ff call 0x731ec0 rets=['0x20'] table=0x20 owner=0x7339e0 MATCH
Enter3     0x7346c0 e8 fb d7 ff ff call 0x731ec0 rets=['0x20'] table=0x20 owner=0x7339e0 MATCH
Enter4     0x734769 e8 52 d7 ff ff call 0x731ec0 rets=['0x20'] table=0x20 owner=0x7339e0 MATCH
Enter5     0x734826 e8 95 d6 ff ff call 0x731ec0 rets=['0x20'] table=0x20 owner=0x7339e0 MATCH
ZeroExit   0x732394 e8 47 c1 ff ff call 0x72e4e0 rets=['0x18'] table=0x18 owner=0x731ec0 MATCH
BoxExit    0x734979 e8 62 9b ff ff call 0x72e4e0 rets=['0x18'] table=0x18 owner=0x7339e0 MATCH
```

- The image bytes equal the `spec` array in `profiles::tests::delay_count_sites_resolve_only_on_exact_bytes` in the same order. Each callee has exactly one `ret N`, and it equals the table value [V].
- The push counts at the call sites agree with each `N` [V]. Examples: 4 pushes before `0x733f53` and `0x734362`; 8 before each `0x731ec0` call; 6 before `0x734979` and `0x732394`; 3 before `0x72bf2f`.

## 2. `edx` at `0x733f53` / `0x734362`: MATCH. Nothing else live but `eax`: MISMATCH at `0x733ada` (`ecx`)

**The two `edx` sites [V]** (`g6c/l_item2.txt`):

```
0x733f43: mov edx, dword ptr [esi + 0x40]      ; load
0x733f46: push eax / 0x733f47 push ecx (float slot, 0x733f4c fstp [esp]) / 0x733f4f push ebp / 0x733f50 push ecx
0x733f51: mov ecx, edi
0x733f53: call 0x71f7f0
0x733f58: test al, al
0x733f5a: je 0x734131                          ; al == 0 -> bit 9
0x733f60..0x733f87: box path (call 0x731ec0)  ; al != 0 -> box
0x734131: or edx, 0x200
0x734137: mov dword ptr [esi + 0x40], edx      ; store

0x734343: and dword ptr [esi + 0x40], 0xffffff7f
0x73434a: mov edx, dword ptr [esi + 0x40]      ; load (after clearing bit 7)
0x734362: call 0x71f7f0
0x734367: test al, al
0x734369: je 0x7343a4                          ; al == 0 -> bit 9, else the box (0x734396)
0x7343a4: or edx, 0x200
0x7343aa: mov dword ptr [esi + 0x40], edx
```

- No instruction writes `edx` between the load and the call [V].
- `0x71f7f0` has 29 instructions, no `call`, and no instruction that writes `edx`, `dx` or `dl` (`l_71f7f0.txt`) [V].
- `fu_all.txt`: after `0x733f53`, the first `edx` read on every path is `0x734131`; after `0x734362` it is `0x7343a4` [V].
- The path kinds agree with `post`: `Cross`/`Rtor` map `al != 0` to box and `al == 0` to bit 9 [V].
- So the generic stub must save and restore `edx` at these two sites, and it does (`push edx` first, `mov edx,[esp+28]` before the original, `mov edx,[esp+28]` before `ret`) [V, `live.rs`].

**Every other site.** `fu_all.txt` gives the first read of each volatile register (`eax`, `ecx`, `edx`, EFLAGS, x87, `xmm0..7`) on every path from the return address, with jump tables followed:

```
Serial     (none)
Green      eax: 0x7343e2 test al,al          [edx: 0x734416 call 0x6c7170 -- tool artefact, see below]
Yield      eax: 0x734120 test al,al
Allway     eax: 0x733f22 test al,al
StopNoOpp  eax: 0x733fbd mov ebp,eax
StopEmpty  eax: 0x734020 cmp eax,-1
Cross      eax: 0x733f58 test al,al ; edx: 0x734131 or edx,0x200
Rtor       eax: 0x734367 test al,al ; edx: 0x7343a4 or edx,0x200
Merge      eax: 0x733cfa test al,al
Move       ecx: 0x733b2e call 0x720d90                       <-- LIVE ecx
ExitPre    eax: 0x730066 test al,al
ExitTurn   eax: 0x72f9e6 test al,al
ExitAllway eax: 0x733f0f test al,al
ExitStop   eax: 0x733fa0 test al,al
ExitLane   eax: 0x72bf34 cmp eax,[esp+0x28] [edx: 0x72bf20 call 0x728e30 -- artefact]
Enter0     eax: 0x72adf2 ret (EnterLink returns 0x731ec0's eax)
Enter1..5, BoxExit: (none)     [Enter2 edx: 0x7343dd call 0x6c74a0 -- artefact]
ZeroExit   eax: 0x7323a0 ret (0x731ec0 returns 0x72e4e0's eax)
```

- The three `edx` "reads" marked as artefacts come from `live3`'s depth-2 recursion cap, which assumes an unanalysed callee reads every register. Analysed directly with `live2`, none of `0x6c7170`, `0x728e30` or `0x6c74a0` reads `edx` (or `eax`) at entry. They are false hits [V].
- **`ecx` hits that are not reads** [V]:
  - `push ecx` reserving a float slot, overwritten by `fstp dword ptr [esp]` with no `esp` change in between: `0x733f47`→`0x733f4c` (reached after Green / Yield / Allway / StopNoOpp / StopEmpty through `0x733f34`), `0x73005c`→`0x730063` (ExitPre), `0x7346d6`→`0x7346dd` (Enter3). This also confirms SPEC_COUNT §A.0's [I] cases at `0x73005c` and `0x7346d6`.
  - The `live2` model, which treats every call as reading `ecx`, had also flagged Green / Yield / Allway / StopNoOpp / StopEmpty / ExitPre / Enter3. Each resolves to one of the slots above or to a reload of `ecx` before the next call.

**The `ecx` at `0x733ada` [V]:**

```
0x733ad6: push ebp                 ; rec
0x733ad7: push esi                 ; A
0x733ad8: mov ecx, edi             ; veh
0x733ada: call 0x71db30            ; 0x71db30: no call, never writes ecx (g6c/l_71db30_full.txt: ecx only read, [ecx+0x29c])
0x733adf: test byte ptr [esi + 0x40], 1    ; bit 0 (stop mode)
0x733ae3: je 0x733cda
0x733ae9: movss xmm0, [0xd852bc]           ; 0.5
0x733af1: comiss xmm0, [esi + 0x15c]       ; v' <= 0.5
0x733af8: jb 0x733cda
0x733afe..0x733b09: v' = 0
0x733b11: test dl, 1                       ; bit 4
0x733b14: je 0x733daf
0x733b1a..0x733b24: clear bit 4
0x733b1d: comiss xmm0, [esi + 0x174]
0x733b27: jbe 0x733cda
0x733b2d: push esi
0x733b2e: call 0x720d90                    ; ecx NOT reloaded since 0x733ad8
...
0x720d90: push ebx / push esi / mov esi,[esp+0xc] / push edi / xor edi,edi
0x720d99: mov ebx, ecx                     ; this
0x720db8: mov ecx, dword ptr [ebx + 0xa4]  ; veh fields
0x720dc9: mov ecx, dword ptr [ebx + 0xdc]
0x720de8: ret 4
```

- In vanilla, `ecx` at `0x733b2e` is veh because `0x71db30` keeps it [V]. The other three `0x720d90` callers in pass C (`0x733d9a`, `0x734053`, `0x734157`) set `ecx` themselves; only `0x733b2e` depends on the speed update keeping it [V for `0x733b2e`, by the first-use trace].
- **What `move_stub` does there** [V, `live.rs`]:
  - Lean path: `ret 8` with the original's `ecx` (correct while the callee is `0x71db30`).
  - Body path: `mov edx, esp; push ebx; push esi; push edx; call move_body` (Rust `extern "stdcall"`; `ecx` is volatile in that ABI), then `add esp, 8; ret 8`. Nothing saves or restores `ecx`.
- The body path is taken whenever `[A+0x40] & 0x15 != 0`. The game path to `0x733b2e` requires bit 0 (`0x733adf`), so **every time the game reaches `0x733b2e` with the stub active, the stub took the body path and `ecx` is whatever `move_body` left** [V for the stub and the game; I that the Rust body actually changes `ecx`: certain under the ABI, likely in practice for a 520-instruction body].
- **Consequence**: `0x720d90` runs with a wrong `this` (`[ebx+0xa4]`, `[ebx+0xdc]` dereferenced). The likely result is an access violation in the game, or a wrong result written to `[esp+0x24]` and used at `0x733b37`.
- The condition is a car in stop mode, snapped to `v' = 0`, with stop-line bit 4 set and `[A+0x174] < 0.5`. That is a car stopping at a stop line, so it is common [I].
- The doc comment in `live.rs` ("EFLAGS, `ecx` and `xmm0..7` are dead after every site [V]") and §36.41's Windows gate item 6 are wrong for this site.

**Suggested fix** (do not change anything else):
- In `move_stub`, keep the entry `ecx` across steps 2 and 3. For example, `push ecx` right after the scope tests and before the two value pushes. Then every `esp`-relative offset after it grows by 4: `[esp+4]` → `[esp+8]` for A, `push [esp+16]` ×2 → `push [esp+20]` ×2, `[esp+12]` → `[esp+16]`, `[esp+4]` (v) stays `[esp+4]` (still just above t). On both exits use `add esp, 8; pop ecx; ret 8`. `move_body`'s `f` stays `esp` at the call (the `[t, v, ecx, ret, A, rec]` order changes, so `w(3)` becomes `w(4)`).
- Alternatively, reload `ecx` from a saved word in the frame after `move_body`.
- Add the `ecx` rule to the `set_move_callee` contract: a replacement for `0x71db30` must return with `ecx` unchanged (the game reads it at `0x733b2e`). Even the lean path relies on that.
- The x86 round-trip test should check `ecx` after the stub at `0x733ada`. Today it checks `ebx` / `esi` / `edi` / `ebp` / `edx` only at the generic sites.

## 3. `ebx` = entry, `esi` = agent in pass C: MATCH

Entry loop of `0x7339e0` [V, `l_7339e0.txt`]:

```
0x7339fb: mov eax, [esp+0x6c]         ; arg 4 (E0+0x10) = &vector
0x7339ff: mov ebx, [eax]              ; first entry
0x733a04: mov [esp+0x6c], ebx         ; E0+0x10 := iterator
0x733a35: cmp dword ptr [ebx+0x10], 0 ; transIdx
0x733a39: lea eax, [ebx+0x10]
0x733a46: mov ebp, eax ; lea ecx,[edi+0x1d0] ; push ebp ; call 0x728e30   ; agent map lookup by &entry+0x10
0x733a54: mov ebp, [ebp] ; imul ebp,0x5c ; add ebp,[[edi+0xc]+0x14]       ; rec
0x733a63: mov esi, eax                ; esi = agent
...
0x733ad6: push ebp ; push esi ; mov ecx, edi ; 0x733ada call 0x71db30     ; (A = esi, rec)
...
0x734943: add ebx, 0x14 ; 0x734946 mov [esp+0x74], ebx ; cmp ebx,[esp+0x48] ; jne 0x733a16
```

Reaching definitions (`rdef_c.txt`) [V]:
- `esi` at `0x733ada`, `0x733f53`, `0x734362`, `0x733f1d` and `0x733cf5`: only `0x733a63` (the agent).
- `ebx` at `0x733ada`: `0x7339ff` and `0x734943` (the iterator).
- `ebx` at `0x733f53` and `0x734362`: those two, plus `0x733cd6 mov ebx,[esp+0x74]` (E0+0x10) and `0x73432a lea ebx,[ebx]` (a no-op). At `0x733f1d` and `0x733cf5`: the same without `0x73432a`.
- The slot E0+0x10 is reused for other data later in the body: `0x733e3d` stores `dir` into it. But the only writes of E0+0x10 that reach `0x733cd6` are `0x733a04` and `0x734946`, both of the iterator `ebx` (`rdef_slot_c.txt`) [V]. So the reload is the entry.
- `ebx`, `esi` and `edi` are callee-saved across the intermediate direct calls [V for each call's `ret` paths, as above]. For the indirect calls in this stretch (`0x733abe`, `0x733dce`) the same holds [I: MSVC ABI].
- `[ebx+0x10]` is `transIdx` (`0x733a35`) [V].
- At `0x733ada`, argument 1 = `esi` and argument 2 = `ebp` = rec. So `move_body`'s `esi != A` check holds by construction [V].

## 4. `0x72bf2f`'s frame: MATCH

`d` = `esp` depth below the entry `esp` E0 of `0x72bd10` (`d_72bd10.txt`) [V]:

```
0x72bd23 d=0x44 mov esi, ecx                         ; esi = veh (not written again in the function before 0x72bf2f)
0x72bdc1 d=0x58 call 0x71e1e0 ... 0x72bdd0 mov ebx,eax(>>1) ; 0x72bdf2 d=0x50 mov [esp+0x20]{E0-0x30}, ebx  ; link of leg idx edi
0x72be2d d=0x58 call 0x71e1e0(A, e[+0x10], edi+1)    ; 0x72be3d mov edi, eax(>>1) : edi = our exit link
0x72be55 d=0x58 call 0x720a60                         ; 0x72be7d d=0x4c mov [esp+0x28]{E0-0x24}, eax : our exit lane
0x72bf10 d=0x4c cmp dword ptr [ecx+0x10], 0 ; 0x72bf14 lea ebx,[ecx+0x10]  ; ebx = &e_B[+0x10]
0x72bf19 push ebx ; lea ecx,[esi+0x1d0] ; 0x72bf20 call 0x728e30
0x72bf25 mov edx,[ebx] ; push 0 ; 0x72bf29 mov ebp, eax (B) ; push edx ; push ebp ; mov ecx, esi
0x72bf2f d=0x58 call 0x720a60
0x72bf34 d=0x4c cmp eax, [esp+0x28]{E0-0x24}         ; exit lane
0x72bf38 jne 0x72bf8f
0x72bf3a movsx ecx, word [ebp+0x9c] ; 0x72bf41 movsx eax, word [ebp+0xa0] ; sar 1 ; sar 1
0x72bf4c cmp ecx, [esp+0x1c]{E0-0x30}                ; from-link
0x72bf50 je 0x72bf62                                  ; same approach -> add path
0x72bf52 cmp eax, edi ; jne 0x72bf8f
0x72bf56..0x72bf5f pop ebp/edi/esi ; xor al,al ; pop ebx ; add esp,0x3c ; ret 0x10   ; FIRST blocker returns 0
0x72bf62 cmp eax, edi ; jne 0x72bf8f ; 0x72bf66..0x72bf84 needed += len - off + [veh+0x2a4] ; 0x72bf8a [E0+0xc] = 1
```

- **Offsets [V]:**
  - At the call, `d = 0x58`; at stub entry (return address pushed), `esp = E0 − 0x5c`.
  - Exit lane E0−0x24 is stub `[esp+0x5c−0x24]` = `[esp+0x38]`. In the loop (`d = 0x4c`) the caller reads it as `[esp+0x28]`.
  - From-link E0−0x30 is stub `[esp+0x2c]` = caller `[esp+0x1c]`.
  - `regs()` reads `w(8 + 0x38/4)` and `w(8 + 0x2c/4)`, i.e. `F+32+0x38` and `F+32+0x2c`, where `F+32` is the stub-entry `esp`. Agrees [V].
- Neither slot is written inside the box loop `0x72bee1..0x72bfb3`. The first later write is `0x72bfe1 fstp [E0-0x30]`, after the loop [V].
- `edi` is not written in the loop [V].
- **Registers at the call [V]:** `ebp` = B (`0x72bf29`), `ebx` = `&e_B[+0x10]` (`0x72bf14`), `edi` = our exit link, `esi` = veh. These agree with `lane_post` (`e_b = ebx − 0x10`, `exit_link = edi`, `leave::LEG = 0x9c`, `NEXT_LEG = 0xa0`, `as u16 as i16 >> 1`).
- **Block / adds split [V]:** `lane_post` takes `to_exit = match && next == edi`, then `from != ourFrom` → block, else adds. That is the same condition as `0x72bf4c..0x72bf64`.
- **First blocker [V]:** `0x72bf56..0x72bf5f` returns 0 directly, so one block per call.
- `eax` after `0x72bf2f` is read only at `0x72bf34` [V, `fu_all`]. A fake lane changes only that compare.

## 5. The dry exitClear: MATCH (one [I] residue)

- **No store outside its frame at depth 0 [V]** (`stores_72bd10.txt`): `0x72bd10` has no store whose base is not `esp`. The three hits listed are `fld` loads.
- Its own stores to argument slots (`0x72bd5b` / `0x72bd60` / `0x72bd94` / `0x72bdb4` / `0x72be50` / `0x72bf8a` to E0+0xc / E0+0x10) land in the stub's re-pushed copies (first call) or in Rust's call frame (dry call). `regs()` reads the arguments from the caller's copies above the return address, so the dry call gets pristine arguments [V, `live.rs` frame layout].
- **Direct callees** [V]:
  - `0x60a2a0` stores only through its 3rd argument (`0x72beb2 lea eax,[esp+0x3c]`, 0x72bd10's frame). Its callee `0x60a0e0` stores through `[esp+0x24]`, the out pointer passed on (`0x60a132`).
  - `0x9072c0` (called by `0x6c72e0` and `0x6c79b0`) stores only through its argument, which both pass as their own stack (`lea ecx,[esp+8]` / `[esp+0xc]`).
  - `0x6c67f0`, `0x6c6810` / `0x6c4f50` and `0x720a60` (at depth 0) store nothing.
- **`0x728e30` [V]:**
  - It calls `0x7232d0` (find) and, if the iterator is not the end (`0x728e70 cmp ecx,eax; jne`), returns `&node+4` with no store.
  - Only on a miss does it build a default (`0x725fa0`, `0x725370`) and insert (`0x7273f0`). Its `fs:[0]` writes are the SEH frame push and pop, which are restored.
  - Keys inside exitClear: `0x72bf19` `&e_B[+0x10]` guarded by `cmp [ecx+0x10],0; jl skip` (`0x72bf10`), and `0x72c129` `[eax−4]` guarded by `cmp [eax−4],0; jl skip` (`0x72c120`). Both come from live vector entries.
  - That such a key is always present in the map is [I]. The game looks up the same keys in pass C (`0x733a4f`) and in its own exitClear calls.
- **`al` is the only result [V]:**
  - The four exit sites read only `al` (`test al,al` at `0x730066`, `0x72f9e6`, `0x733f0f`, `0x733fa0`), and `edx`, `ecx`, xmm and EFLAGS are dead after them (`fu_all`).
  - `exit_post` uses `again & 0xff`. `ExitClearFn` is `extern "thiscall" (this; e, A, link, dir) -> u32` with 4 stack arguments popped by the callee, which agrees with `ret 0x10`.
  - `0x72bd10` writes `edx` first (`0x72bd10 mov edx,[esp+0xc]`) and reads no `eax` or xmm at entry (`c2_entry.txt`). So Rust's `edx` / `eax` / xmm at the dry call do not matter [V].
- **Residue [I]:**
  - `0x71e1e0` with leg index ≥ 12 takes a slow path: `call [vtbl(veh)+0xf4]` = `0x733760` (pool getter, `create = 1`; phase0_notes l.741 / l.1225), then `0x89c110`. Index 12 is reachable from exitClear (`0x72be23 inc edi` after the `edi < 0xc` loop).
  - `0x89c110` stores only through its 3rd argument, which is `0x71e1e0`'s own argument slot (`0x71e26e lea ecx,[esp+0x28]`). This corrects its `0x89c152` indirect call to `ret 0x10`, which its epilogue confirms [V]. Its indirect calls (`pool->vt[0x1c]` = `0x89eed0`, `0x89c6ae`) are not resolved here.
  - `0x733760` can create a pool on a missing key. Under identical arguments and unchanged state, the dry call reaches it only if the first call did, or if hiding a blocker carries the walk further. In that case the game reaches the same path in its own later exitClear calls for that car [I].
  - None of this is a store by `0x72bd10` itself or by its depth-0 helpers.

## 6. xmm, EFLAGS, `ecx` dead; nothing live at `0x7360b7`: xmm / EFLAGS / x87 / `0x7360b7` MATCH; `ecx` MISMATCH at `0x733ada`

- **`fu_all.txt` [V]:** after no site is there a read of `xmm0..7`, EFLAGS or the x87 stack before a write.
  - After calls, the first EFLAGS consumer is always preceded by `test` / `cmp` / `comiss`.
  - x87 values used after a call are loaded after it (`fld`).
  - The caller holds nothing on the x87 stack across any of the 23 calls.
- **`ecx`:** dead after 22 sites [V, `fu_all` plus the float-slot cases in §2]. **Live after `0x733ada`** (§2). The generic stub returns `ecx` changed, which is fine at all 21 generic sites. `move_stub` returns `ecx` changed on its body path, which is not fine.
- **`0x7360b7` [V]:**
  - After `0x7360bc` only `ebx`, `edi` and `esi` (callee-saved) are live.
  - At `0x735d90`'s entry only `ecx` (and the callee-saved registers it preserves) is read. No `eax`, `edx`, xmm or flags input (`c2_entry.txt`).
  - `serial_stub` (`push ecx; push ecx; call serial_body@4; pop ecx; jmp [ORIG]`) clobbers only `eax` / `edx` / xmm / flags before the tail jump, and none of those is an input. Stack balanced.
- **No callee reads `eax`, `edx`, xmm, EFLAGS or x87 at entry** [V, `c2_entry.txt`, jump tables followed]. So clobbering `eax` before the original (the scope test, `pre`'s cookie, the pass-through's `mov eax,[kill]` / `fs:[0x24]`) is safe at all 23 sites.

## 7. Box entry / exit arguments; zero-time path: MATCH

`0x731ec0` reads argument 2 as the agent (`0x731ec6 mov esi,[E0+8]; and [esi+0x40],0xfefffdff; movsx ebx,[esi+0xa0]`) and argument 1 as the entry (`0x731ff6 mov ebx,[E0+4]; mov ecx,[ebx+0x10]` = transIdx) [V]. Call sites (last two pushes = argument 2, argument 1):

| Site | arg 2 | arg 1 | |
|---|---|---|---|
| `0x72ade8` | `push eax` (`0x72adbb mov eax,[E0+8]` of EnterLink = A; `0x72ade0 movss [eax+0x17c]`) | `push ebp` (`0x72ad25 mov ebp,[E0+4]` = e; `[ebp+0x10]`) | [V] |
| `0x733f87` | `0x733f83 push esi` | `0x733f84 push ebx` | [V] |
| `0x734396` | `0x734392 push esi` | `0x734393 push ebx` | [V] |
| `0x7346c0` | `0x7346bc push esi` | `0x7346bd push ebx` | [V] |
| `0x734769` | `0x734765 push esi` | `0x734766 push ebx` | [V] |
| `0x734826` | `0x734822 push esi` | `0x734823 push ebx` | [V] |

`0x72e4e0` reads argument 2 as the agent (`0x72e4e3 mov esi,[E0+8]; [esi+0x40]`) and argument 1 as the entry (`0x72e563 mov ecx,[E0+4]; mov edx,[ecx+0x10]`) [V]:

| Site | arg 2 | arg 1 | |
|---|---|---|---|
| `0x734979` | `0x734975 push esi` | `0x734976 push ebx` | [V] |
| `0x732394` | `0x732390 push esi` (`0x731ec0`'s agent) | `0x732391 push edx` (`0x73238a mov edx,[E0+4]`, `0x731ec0`'s entry) | [V] |

**Zero-time path [V]:**

```
0x732368: call 0x6c5060                ; leftover -> [E0+0x10]
0x73236d: fldz ; fld [E0+0x10] ; fcomi st(1) ; fstp st(1)
0x732377: jbe 0x7323a3                 ; leftover <= 0 -> normal entry
0x732379..0x732392: 6 args (edx=[E0+0x14], eax=[E0+0x1c], float slot, ecx=[E0+0x18], esi, edx=[E0+4]) ; ecx = veh
0x732394: call 0x72e4e0
0x732399..0x7323a0: pop edi/esi/ebp/ebx ; add esp,0x38 ; ret 0x20   ; eax = 0x72e4e0's result
```

- `eax` is live after `0x72ade8` (EnterLink returns it) and after `0x732394` (`0x731ec0` returns it). The generic stub returns the original's `eax` there (`post` returns `r.eax` for these sites) [V].
- `post` reads the arguments from the caller's copies. `0x731ec0` overwrites its own argument slots (`0x7320cf`, `0x7320ff` to E0+4), but those writes land in the stub's re-pushed copies, so `box_entry` sees the real `e` / `A` [V].

## Stubs vs sites

| Stub | `ret` | Registers kept | Original called with | Result | Verdict |
|---|---|---|---|---|---|
| generic (21) | `ret 4n`, `n = stack_bytes/4` = the callee's `ret N` for every site [V] | `ebx` / `esi` / `edi` / `ebp`: never written by the stub; `pre` / `post` are Rust `stdcall` (callee-saved by ABI [I]). `edx`: saved at `[F+28]` and restored before `ret` [V] | `ecx = [F+24]`, `edx = [F+28]` as on entry; `.rept n push [esp+32+4n]` re-pushes arguments n…1 in order [V: traced, each push lands on the next lower argument] | `post` → `r.eax` (the original's); ExitLane in a dry call: the fake lane, by design | **MATCH** |
| pass-through (all) | tail `jmp [ORIG]` | only `eax` and flags changed before the original; neither is an input | the game's own frame | the original's | **MATCH** |
| `serial_stub` | tail jump (`ret` of `0x735d90`) | `pop ecx` restores `ecx`; `eax` / `edx` / xmm changed, not inputs | `ecx` | the original's | **MATCH** |
| `move_stub` | `ret 8` on both paths; pushes balanced (`+8` v/t, body pops 12, `add esp,8`) [V] | `ebx` / `esi` / `edi` / `ebp` kept [V/I]; `edx` changed (dead [V]); `eax` changed (dead after `0x733ada` [V]); **`ecx` changed on the body path: LIVE at `0x733b2e`** | `push [esp+16]` ×2 after the two pushes = (rec, A) in order; `ecx` unchanged [V] | none needed (`eax` dead) | **MISMATCH** (`ecx`) |

Frame layout check [V, `live.rs`]:
- Pushes: `edx, ecx, ebp, edi, ebx, esi, 0, 0`. That gives `[F+0]` cookie, `+4` result, `+8` `esi`, `+12` `ebx`, `+16` `edi`, `+20` `ebp`, `+24` `ecx`, `+28` `edx`, `+32` return address, `+36` arguments.
- `regs()`: `w(1)` = `eax`, `w(2)` = `esi`, `w(3)` = `ebx`, `w(4)` = `edi`, `w(5)` = `ebp`, `w(6)` = `ecx`, args `w(9+i)`. Agrees.
- `move_body(f, esi, ebx)`: `f` = `[t, v, ret, A, rec]`, `on_move(rd, w(3)=A, esi, ebx, w(0)=t, w(1)=v)`. Agrees with the pushes (`[A+0x15c]` first = v at `f+4`, `[A+0x184]` = t at `f+0`).
