# Q10 — Pseudo-code of the four per-car bodies (A, C, walk, exitClear)

Source: `image_mem.bin` only (base `0x400000`), capstone 5.0.7 listings `l_735300.txt`, `l_7339e0.txt`, `l_72fbc0.txt`, `l_72bd10.txt`, plus `l_71db30.txt` (new, this pass) and small helpers (`0x6c6810`, `0x6c67f0`, `0x60a2a0`, `0x6cb190`, `0x71f7f0`, `0x720d90`, `0x720e00`). [V] = read in the code; [I] = inferred. Worked numbers use SPEC_COUNT §7: accel `a` = 1000, decel `D` = 1800, vmax 605, `G` = 3.0, `L` = 4.2, `dt` = 1/15, `h` = 1/90, 1 dt = 120 game s.

**Decompiler.** None was installed for Q10 (Ghidra 12.2 headless was added for Q22, §5 onward). `where` finds no `ghidra`, `idat`/`ida64`, `binaryninja`, `r2`/`radare2`, `rizin`, `cutter` or `retdec-decompiler`. Nothing matching is under `C:\Program Files`, `C:\Program Files (x86)`, `C:\tools` or `~`. The repo venv has none of `angr`, `r2pipe`, `rzpipe`, `pyghidra`, `binaryninja`, `miasm` or `pyvex`. **Everything below was structured by hand from the capstone listings.**

**Correction to the brief: these bodies are not SSE-only** [V, `q10_scan.py`]:
- A uses x87 only to move values (`fld`/`fstp`/`fst`: copy of the target from `rec+0x54`, and the `st0` return of `0x727e50`, `0x71f170`, `0x730fb0`). It does no x87 arithmetic.
- C does two x87 additions: `0x734531 fadd` (link move) and `0x73484e fadd` (box move). Both compute `s = arc(pos) + ds`, and `s` is rounded to float by the `fstp [esp]` that passes it on.
- The walk does 11 x87 operations (`fadd`/`fsub`/`fsubr`, and `fcompi` at `0x72ff76` / `0x73012d`). exitClear does 6 (`fsubr`/`fadd`).

  In both, the distances along the path are summed in x87 and rounded to float when stored to a local. The precision-control setting of the x87 unit is not visible here [I]. Every `arc()` helper returns `st0`.

## Notation

- `⟨h⟩` marks a direct read of `h = [veh+0x29c]`.
- `⟨H⟩` marks a use of `H = A+0x164`, the horizon. It depends on `h` (Q9 #1: `0x72e311..0x72e36b`, written by the pre-pass).
- Margins give the address of every branch, call and store. `F` = A's frame after `push ebx; push ebp`. `S` = C's frame after `push ebp; push esi` (`0x733a15`).

**Fields** (SPEC_COUNT §A.2 names; the rows marked † are not in §A.2 and take their name from SPEC_SKIP / Q9 / this file):

| Field | Name used |
|---|---|
| `[A+0x40]` | `flags`. Bit 0 stop mode, 1 hold, 5 all-way, 6 yield, 7 signal, 8 merge, 9 released, 10 in box, 12/13 lane change, 19/20 arrival, 22 lot drive. † Bit 2 leader-bound, 3 line seen, 4 line-bound, 15/16 forced brake, 17 on curve [I], 18 reservation stop, 21 / 24 walk marks |
| `[A+0x15c]` / `+0x160` / `+0x168` | `v` / `target` / `brake` |
| `[A+0x34]` / `+0x38` | `accel` / `decel` |
| `[A+0x134]` / `+0x178` | `curve` (used as `&A.curve`) / `param` (0..1) |
| `[A+0x16c]` / `+0x170` | `len` / `rear` |
| `[A+0x184]` / `+0x180` | `stood` / † `stuckT` |
| `[A+0x9c]` / `+0xa0` | `curLeg` / `nextLeg` (`link*2 \| dir`) |
| `[A+0x1d2]` / `+0x1d0` | `lane` / † `lane2` (second lane during a change) |
| † `[A+0x164]` | `H` |
| † `[A+0x174]` | `gap`: the bound gap A chose |
| † `[A+0x188]` | `lineD`: distance to a blocked line |
| † `[A+0x18c]` / `+0x190` | `walkDist` / `walkSpeed`: the walk's next speed point |
| † `[A+0x1a0]` | `resGap` |
| † `[A+0x1c0]` | `leaderIdx` |
| † `[A+0x17c]` | `nextParam` |
| † `[A+0xcc]` / `+0xd0` | path vector begin / end |
| † `[A+0x1d4]` | `lc` byte: bit 1 "must change lane", bit 6 "left try done" |

**Other state:**
- entry `e` (20 bytes): `e.pos = +0` (committed), `e.next = +4`, `e.transIdx = +0x10`;
- `rec = [[veh+0xc]+0x14] + transIdx·0x5c`: `rec+0x54` vmax / road target, `rec+0x58` trip clock, `rec+0x38` slot written on removal;
- `T[link] = [veh+0x21c] + link·0x4c`, 19 floats per link;
- `stopP(link,dir,lane) = T[link][(dir^1)·4 + lane]`;
- `startP(link,dir,lane) = T[link][8 + dir·4 + lane]` [V: `0x733c3b`, `0x7347bf`, `0x72c04a/58`];
- `G = [veh+0x2a4]`; `geom = [veh+0xdc]`.

**Helpers** (all `thiscall`, callee pops):

| Helper | Meaning |
|---|---|
| `arc(p, link, end)` = `0x6c6810` | arc length from end `end` of `link` to param `p`; `st0` [V] |
| `arcC(p, curve, 0)` = `0x6c4f50` | the same on a box curve [V] |
| `toParam(s, link, dir, &p, &left)` = `0x6c6860` | [V] |
| `toParamC(s, curve, 0, &p, &left)` = `0x6c5060` | [V] |
| `linkLen(link)` = `0x6c67f0` | `[geom+0xa0][link·0x50+0x24]` [V] |
| `leg(A, transIdx, k)` = `0x71e1e0` | the k-th path leg, `link*2 \| dir` [V shape] |
| `laneOn(A, transIdx, k)` = `0x720a60` | A's lane on leg k [I] |
| `node(link, end)` | `[[veh+0xa4]+0x7c][link·7 + end]` [V] |
| `ctype(node, link)` = `0x6c72e0` | junction control type; 1 yield [I], 3 all-way, 5 signal, 2 "none" [I] |
| `red(node, link)` = `0x6c74a0` | non-zero = must wait [V use] |

Constants loaded in these bodies [V]:

| Address | Value | Use |
|---|---|---|
| `0xd26ab0` | `FLT_MAX` (`0x7f7fffff`) | "none" sentinel |
| `0xcf7eec` | 0.0 | |
| `0xd852bc` | 0.5 | snap, wait-bit gap |
| `0xd26ad0` | 5.0 | `stuckT` reset; exitClear `needed` margin |
| `0xd29da0` | 10.0 | A: `stood` limit for `0x720f60`; exitClear: "standing" speed |
| `0xd26af8` | 100.0 | arrival speed |
| `0xcf850c` | 2.0 | |
| `0xd26994` | 1.1 | |
| `0xcf8ca0` | `0x7fffffff` | `andps` = `fabs` |
| `0xcf8cc0` | `0x80000000` | `xorps` = negate |
| `0xd84cdc` | 1.0 | |
| `0xd22dd0` | 200.0 | two-way branch of C |
| `0xd851ac` | 50.0 | walk bit 21 |
| `0xd26ac4` | int 4 | leg-list cap |

The idiom `ucomiss x,y; lahf; test ah,0x44; jp L` jumps to `L` when `x != y` (or unordered); `jnp L` jumps when `x == y` [V by flag arithmetic]. Below it is written `!=` / `==`.

---

## 1. Car-following A `0x735300(vec, link, dir, laneCount)`: per-car body `0x7353f6..0x735ce1` and the slot write

Frame `F`:
- `e` = `[F+0x14]`, `rec` = `[F+0x18]`, end = `[F+0x34]`;
- `link` = `[F+0x98]`, `dir` = `[F+0x9c]`, `laneCount` = `[F+0xa0]`;
- `slot[l]` = `[F+0x50+16l]` = `{agent, transIdx, pos, stopParam}`, initialised to `{0, −1, 0.0, stopP(link, dir, l)}` at `0x735346..0x7353a0`.

Candidate gaps:
- `gLead [F+0x1c]`, `gRes [F+0x20]`, `gMerge [F+0x24]`, `gLine [F+0x28]`;
- zone `zSpeed [F+0x2c]`, `zDist [F+0x30]`.

```c
// loop head 0x7353c0/0x7353c5: skip if e.transIdx < 0 (0x7353cc) or rec+0x30 == -1 (0x7353e2) → 0x735d68
A = agentMap.find(&e.transIdx);                                  // 0x7353f6 call 0x728e30
lane = (int8)A.lane;  A.leaderIdx = -1;                          // 0x735400, 0x735411
if (A.flags & b1 /*hold*/) {                                     // 0x735417 je 0x7354f5
    slot[lane].pos = e.pos;            /* x87 fld/fstp */        // 0x735424..0x735429
    goto WAITCHAIN;                                              // falls into 0x73542d
}
if (A.flags & b22 /*lot*/) goto WAITCHAIN;                       // 0x7354fa jne 0x73542d
if ((A.lc & 2) && 10.0f > A.stood)                               // 0x735500, 0x735518  [0xd29da0]
    signalDemand_0x720f60(A);                                    // 0x73551d
// ---- leader gap ---------------------------------------------------------------
if ((A.flags & b10) || slot[lane].transIdx == -1)                // 0x735534, 0x73555a
    gLead = lookAhead_0x730fb0(e, A, lane, link, dir, &A.leaderIdx);            // 0x735547 (st0)
else
    gLead = leaderGap_0x71f170(e, A, slot[lane].agent, slot[lane].transIdx,
                               slot[lane].pos, link, dir, &A.leaderIdx);        // 0x73557a ⟨H⟩ inside (Q9 #3)
// ---- stop-line gap --------------------------------------------------------------
gLine = A.lineD;                       /* written by the walk, §3 */            // 0x735586
// ---- merge gap --------------------------------------------------------------
gMerge = FLT_MAX;                                                               // 0x7355cd
if ((A.flags & (b9|b8)) && mergeBlocked_0x72f9c0(e, A, link, dir, 0))           // 0x73559c/0x7355a3, 0x7355bf
    gMerge = 0.0f;                                                              // 0x7355c8
// ---- reservation gap ----------------------------------------------------------
if (A.path.empty()) {                                                           // 0x7355e7
    gRes = A.resGap = resGap_0x727e50(e, A, rec, link, dir);   /* st0 */        // 0x735606, 0x73560b
} else if (resCheck_0x7250f0(A, rec, e, link, dir)) {                           // 0x73563a, 0x735641
    gRes = A.resGap = resGap_0x727e50(e, A, rec, link, dir);                    // via jmp 0x735604
} else {
    gRes = (A.v == 0.0f) ? FLT_MAX : A.resGap;                                  // 0x735668..0x735690
}
if (!A.path.empty() && gRes > A.H /*⟨H⟩*/) gRes = FLT_MAX;                      // 0x7356aa, 0x7356ac
// ---- binding selection 0x7356be..0x7358f2: strict minimum, FLT_MAX = absent -------
if (gLead != FLT_MAX && gMerge > gLead && gLine > gLead && gRes > gLead) {      // 0x7356d7..0x7356f2
    leaderHold = slot[lane].agent ? (slot[lane].agent->flags & b1) : 0;         // 0x7356fb..0x73570f
    LR = recs[A.leaderIdx];                                                     // 0x735713..0x735721
    if (((A.lc & 2) || leaderHold || rec.vmax54 > LR.vmax54)                    // 0x735727..0x73573d
        && lane != 0 && !(A.lc & 0x40)) {                                       // 0x735747, 0x73574c
        ok = laneTry_0x731dc0(e, A, lane - 1, link, dir, &slot[0]);             // 0x735770
        A.lc |= 0x40;                                  /* always */            // 0x735775
        if (ok) { changeLeft_0x720ff0(A, e.transIdx, link);                     // 0x735792
                  A.flags &= ~(b4|b18|b19|b20); A.gap = gLead; goto BRAKE; }    // 0x73579d, 0x7357a4
    }
    if (((A.lc & 2) || leaderHold || LR.vmax54 > rec.vmax54)                    // 0x7357be..0x7357d4
        && lane + 1 < laneCount) {                                              // 0x7357e5
        if (laneTry_0x731dc0(e, A, lane + 1, link, dir, &slot[0])) {            // 0x735805, 0x73580c
            changeRight_0x721050(A, e.transIdx, link);                          // 0x735818
            A.flags &= ~(b4|b18|b19|b20); A.gap = gLead; goto BRAKE; }          // 0x735823, 0x73582a
    }
    A.flags |= b0|b2;  A.flags &= ~(b4|b18|b19|b20);  A.gap = gLead;            // 0x73583d..0x735848
    goto BRAKE;
}
if (gLine != FLT_MAX && gMerge > gLine && gLead > gLine && gRes > gLine) {      // 0x73585c..0x73586b
    A.flags |= b4;                                                              // 0x73586d
    if (gLine <= A.v) A.flags |= b0; else A.flags &= ~b0;   /* m vs m/dt */     // 0x735871..0x735885
    A.flags &= ~(b2|b18|b19|b20);  A.gap = gLine;  goto BRAKE;                  // 0x735888, 0x73588f
}
if (gMerge != FLT_MAX && gLine > gMerge && gLead > gMerge && gRes > gMerge) {   // 0x7358a3..0x7358b2
    A.flags = (A.flags & ~(b2|b4|b18|b19|b20)) | b0;  A.gap = gMerge;           // 0x7358b4..0x7358c3
    goto BRAKE;
}
if (gRes != FLT_MAX && gMerge > gRes && gLead > gRes && gLine > gRes) {         // 0x7358d7..0x7358f2
    n = vcall sim[+0x44]->f1f8(A.path[0]);                                      // 0x73590c
    if      (resQ_0x71e350(n[1], n[0], 1))  A.flags |= b20|b0;                  // 0x73591c → 0x73599a
    else if (resQ_0x71e4d0(n))              A.flags = (A.flags & ~b0) | b19;    // 0x735928, 0x735931
    else if (resQ_0x71e470(n))              A.flags |= b18|b0;                  // 0x735944, 0x73594d
    else { u = vcall sim2[+0x48]->fbc(n[0]);                                    // 0x735965
      if      (resQ_0x71e5c0(u))            A.flags = (A.flags & ~b0) | b19;    // 0x73596c
      else if (resQ_0x71e580(u))            A.flags |= b18|b0;                  // 0x735988
      else                                  A.flags |= b20|b0; }                // 0x73599a
    A.flags &= ~(b2|b4);  A.gap = gRes;                                         // 0x7359a1, 0x7359b3
    if ((A.flags & b20) && (gRes > A.H /*⟨H⟩*/ || 100.0f > A.v)) A.flags &= ~b0; // 0x7359be..0x7359dd
    if ((A.flags & b18) && gRes > A.H /*⟨H⟩*/ && A.v != 0.0f)   A.flags &= ~b0; // 0x7359eb..0x735a16
    goto BRAKE;
}
// no strict minimum (all FLT_MAX, or a tie) → WAITCHAIN
WAITCHAIN:                                                                      // 0x73542d
if (A.flags & (b5|b6|b7|b8)) {                                                  // 0x735438..0x735462
    A.flags = (A.flags & ~(b2|b3)) | b0;  goto BRAKE;                           // 0x735a7c..0x735a82
}
if (A.flags & b1) {                                       /* hold */            // 0x73546f
    A.flags |= b0;                                                              // 0x735478
    keep = <model query chain> 0x638340 / 0x6be3a0 / 0x7b70b0(...);             // 0x7354a8, 0x7354af, 0x7354df
    if (!keep) A.flags &= ~b1;                                                  // 0x7354ec
    goto BRAKE;
}
/* free */                                                                      // 0x735a1b
if (lane + 1 < laneCount && laneTry_0x731dc0(e, A, lane + 1, link, dir, &slot[0])) { // 0x735a2a, 0x735a4a
    changeRight_0x721050(A, e.transIdx, link);  A.flags &= ~b0;                 // 0x735a5d, 0x735a62
} else {
    A.flags &= ~(b0|b2|b4|b18|b19|b20);  A.brake = 0.0f;                        // 0x735a6b, 0x735a72
}
// ---- brake block 0x735a1b..0x735cd1 (from 0x735a85) ------------------------------
BRAKE:
if (!(A.flags & b10) && (A.flags & (b16|b15))) A.flags |= b0;                   // 0x735a90..0x735aa9
if (A.flags & b0) {                                       /* stop mode */      // 0x735ab0
    A.target = 0.0f;                                                            // 0x735aca
    if (A.v == 0.0f)                         r = 0.0f;                          // 0x735ad8 → 0x735ada
    else if (A.gap <= 0.0f)                  r = A.decel;                       // 0x735aea
    else if (A.flags & (b16|b15))            r = A.decel;                       // 0x735af7/0x735b01 → 0x735b36
    else if (A.gap > A.H /*⟨H⟩*/) {          r = A.decel;                       // 0x735b03 release
        A.flags &= ~b0;  A.target = rec.vmax54;   /* x87 copy */ }              // 0x735b13, 0x735b19
    else                                     r = A.v*A.v / (A.gap*2.0f);        // 0x735b21..0x735b30
    r = min(r, A.decel*1.1f);                                                   // 0x735b39..0x735b46
    b = r * h;                                                   /* ⟨h⟩ */      // 0x735b49
    A.flags &= ~(b15|b16);                                                      // 0x735b56 / 0x735b67
    A.brake = (b > A.v) ? A.v : b;                                              // 0x735b5d / 0x735b6e
} else {                                                  /* free */
    A.target = rec.vmax54;                    /* x87 copy */                    // 0x735b7c, 0x735b84
    A.brake  = A.decel * h;                                      /* ⟨h⟩ */      // 0x735b8a, 0x735b92
}
if (A.H /*⟨H⟩*/ > A.gap && (A.flags & b20) && A.target > 100.0f)               // 0x735ba2, 0x735bb4, 0x735bc6
    A.target = 100.0f;                                                          // 0x735bcb
zone_0x71f530(e, A, &zDist, &zSpeed);                                           // 0x735be5
if (zSpeed > A.walkSpeed) { zSpeed = A.walkSpeed; zDist = A.walkDist; }         // 0x735bf8..0x735c0e
if (A.target > zSpeed && !(A.flags & b0) && zDist > 0.0f)                       // 0x735c27, 0x735c2d, 0x735c36
    A.brake = fabsf(zSpeed*zSpeed - A.v*A.v) * h / (zDist*2.0f); /* ⟨h⟩ */      // 0x735c40..0x735c71
A.target = min(A.target, zSpeed);                                               // 0x735c82, 0x735c8e
A.target = min(A.target, rec.vmax54);                                           // 0x735c9b, 0x735cae
A.brake  = min(A.brake, A.decel * h);                            /* ⟨h⟩ */      // 0x735cbb..0x735cd1
if (A.flags & b22) continue;                       /* no slot write */          // 0x735cdb → 0x735d68
// ---- slot write 0x735ce1..0x735d62 ----------------------------------------------
for (l in {A.lane, A.lane2 if A.lane2 != A.lane}) {                             // 0x735ce1, 0x735d2e
    slot[l].agent = A;  slot[l].transIdx = e.transIdx;                          // 0x735d06/0a, 0x735d46/4a
    slot[l].pos = (dir == 0) ? min(e.pos, slot[l].stopParam)
                             : max(e.pos, slot[l].stopParam);                   // 0x735d10..0x735d22, 0x735d50..0x735d62
}
```

Notes [V unless marked]:
- **Ties go nowhere.** A candidate wins only if it is strictly below each of the other three. Two equal minima, for example `gMerge = 0` with `gLead = 0`, fall through to WAITCHAIN, and then to the free branch unless a wait bit 5–8 is set.
- **`1.1·D` is dead** (Q9 #8): `b ≤ 1.1·D·h` is followed by the cap `min(brake, D·h)` at `0x735cbb`.
- **Every brake is a rate held for the whole step.** `h` appears four times, at `0x735b49`, `0x735b8a`, `0x735c65` and `0x735cbb`. `H` appears five times, at `0x7356ac`, `0x7359c0`, `0x7359f1`, `0x735b03` and `0x735b9a`.
- **Worked example** (line-bound, `v` = 300, `gap` = 30):
  - bit 0 is set (30 ≤ 300); `r` = 300²/60 = 1500;
  - `b` = 16.7 fine / 100 coarse; the cap `D·h` is 20 / 120, so `brake` = 16.7 / 100.
  - Free: `brake` = 20 / 120, `target` = `rec.vmax54` (605 at the median).
  - Zone brake for `v` = 300 toward 100 at 50 m: `h·|100² − 300²|/100` = 8.9 fine / 53.3 coarse (only if not in stop mode and `target` > 100).

---

## 2. Integrator C `0x7339e0(linkRec, link, dir, vec)`: per-car body, and `0x71db30`

Frame `S`:
- `newPos [S+0x10]`, `left [S+0x14]`, `out18 [S+0x18]` (init −1), `rec [S+0x1c]`;
- `ds [S+0x28]`, `&e.transIdx [S+0x2c]`, `laneTab [S+0x38]` = `[veh+0xa8] + linkRec.0x14·32`, end `[S+0x48]`;
- `removed` = byte `[S+0x68]` (the `linkRec` argument slot, reused);
- `link [S+0x6c]`, `dir [S+0x70]`, `e` = `[S+0x74]` (iterator in the `vec` slot).

```c
for (e = vec.begin; e != vec.end; e += 20) {                                    // 0x733a16 … 0x73494e
    removed = 0;  out18 = -1;                                                   // 0x733a1f, 0x733a24
    if (e.pos != e.next) continue;     /* entry-test: unstepped marker */       // 0x733a1a..0x733a2f → 0x734943
    if (e.transIdx < 0)  continue;                                              // 0x733a35..0x733a40
    A   = agentMap.find(&e.transIdx);                                           // 0x733a4f call 0x728e30
    rec = recs + e.transIdx*0x5c;                                               // 0x733a5a, 0x733a6c
    if (!(0.0f < A.stuckT)) {                         /* stuck test */          // 0x733a65 jb 0x733ad6
        A.stuckT = 5.0f;                                                        // 0x733a82 [0xd26ad0]
        if (!(A.flags & (b10|b17))) {                                           // 0x733a8d, 0x733a94
            if (!A.path.empty()) vcall veh->f14c(A, rec);                       // 0x733aa2, 0x733abe
            replan_0x7294b0(A, rec, e, link, dir, 0);                           // 0x733ad1
        }
    }
    vUpdate_0x71db30(A, rec);                          /* §2.1, ⟨h⟩ ×4 */       // 0x733ada
    // ---- snap ---------------------------------------------------------------
    if ((A.flags & b0) && 0.5f >= A.v) {                                        // 0x733ae3, 0x733af8 [0xd852bc]
        A.v = 0.0f;                                                             // 0x733b09
        if (!(A.flags & b4)) goto RESSTOP;                                      // 0x733b14 → 0x733daf
        A.flags &= ~b4;                                                         // 0x733b1a, 0x733b24
        // ---- wait-bit block 0x733b1d..0x733cd6 -------------------------------
        if (0.5f > A.gap) {                     /* start-of-step gap */         // 0x733b1d jbe 0x733cda
            k = juncLeg_0x720d90(A);    /* first of 12 legs ending at a junction, else -1 */ // 0x733b2e
            if (k != -1) {                                                      // 0x733b3a
                if ((A.flags & b17) && leg(A,e.transIdx,k+1) == leg(A,e.transIdx,k)) {  // 0x733b48..0x733b79
                    r = leg(A, e.transIdx, k);                                  // 0x733b89
                    replan_0x7294b0(A, rec, e, r>>1, r&1, 1);                   // 0x733ba2
                    to = A.nextLeg;  fr = A.curLeg;                             // 0x733ba7, 0x733bb9
                } else { to = leg(A, e.transIdx, k+1); fr = leg(A, e.transIdx, k); }    // 0x733bd6, 0x733bf1
                if (fr != to) {                                                 // 0x733c05..0x733c0b → 0x733cd6
                    A.nextParam = startP(to>>1, to&1, laneOn(A, e.transIdx, 0)); /* x87 copy */ // 0x733c32..0x733c4c
                    A.flags &= ~b17;                                            // 0x733c42
                    if (A.flags & b9)        A.flags |= b8;                     // 0x733c5a, 0x733c5c
                    else if (!(A.flags & b10)) {                                // 0x733c6b
                        nd = node(fr>>1, (fr&1)^1);                             // 0x733c6d..0x733c8a
                        setWait_0x71dc10(A, ctype(nd, fr>>1), nd, fr>>1); /* bit 5/6/7/8 */ // 0x733c97, 0x733ca0
                    }
                    boxPrep_0x722cf0(fr>>1, fr&1, to>>1, to&1, e, A, 0);        // 0x733cbb
                    buildCurve_0x6c68e0(&A+4, &A.curve);                         // 0x733cd1
                }
            }
        }
    }
    goto MERGE;
RESSTOP:                                         /* snapped, not line-bound */ // 0x733daf
    if (A.flags & b18) {                                                        // 0x733db4
        n = vcall sim[+0x44]->f1f8(A.path[0]);                                  // 0x733dce
        if (*n == -1) A.flags &= ~b18;                                          // 0x733dd3, 0x733dd5
        else if (resArrive_0x722130(A, rec, e.transIdx)) removed = 1;           // 0x733df0, 0x733dfd
    }
MERGE:                                                                          // 0x733cda
    if ((A.flags & b8) && !mergeBlocked_0x72f9c0(e, A, link, dir, 0))            // 0x733ce3, 0x733cf5
        A.flags &= ~b8;                                                         // 0x733cfe
    // ---- move ---------------------------------------------------------------
    ds = h * A.v;                                                /* ⟨h⟩ */      // 0x733d08..0x733d1d
    if (A.flags & (b12|b13))                                                    // 0x733d26, 0x733d2d
        laneStep_0x71ef60(A, e, rec, &ds, laneTab.f8);   /* may change ds */    // 0x733d48
    newPos = 0.0f;  left = 0.0f;                                                // 0x733d50, 0x733d56
    if (A.flags & (b10|b17|b22)) goto BOXMOVE;                                  // 0x733d67/75/83 → 0x734830
    if (A.flags & b5) goto ALLWAY;                                              // 0x733d91 (0x733d97..)
    if (A.flags & b6) goto YIELD;                                               // 0x734040 (0x734046..)
    if (A.flags & b7) goto SIGNAL;                                              // 0x734144 (0x73414a..)
    // link move 0x734516
    s = (float)(arc(e.pos, link, dir) + ds);                     /* x87 fadd */ // 0x73452c, 0x734531, 0x73454c
    toParam(s, link, dir, &newPos, &left);                                      // 0x73454f
    if (A.flags & (b20|b19))                                                    // 0x73455f, 0x734566
        arrive_0x7221d0(A, e, rec, ds, &newPos, &left, &removed);               // 0x734588
    if (removed) goto REMOVE;                                                   // 0x734592
    if ((A.flags & b22) && left > 0.0f) goto LOTLEAVE;                          // 0x7345a3, 0x7345b2 → 0x7345b4
    if (A.flags & b22) goto TAIL;                                               // 0x7345f4 → 0x73498e
    // ---- crossing path 0x7345fa..0x734826 ------------------------------------
    if (A.flags & (b3|b9)) {                                                    // 0x734602, 0x734610 → 0x7346ea
        nl = A.nextLeg >> 1;  nd = A.nextLeg & 1;                               // 0x7346ea..0x7346fc
        if (nl == link && nd == dir) { A.flags &= ~b9; goto CHECK; }            // 0x734700..0x734714
        if (left > 0.0f && inMap40_0x6cb190(nl)) {                              // 0x734726, 0x73472f
            A.nextParam = (float)nd;                                            // 0x73473d
            junctionEnter_0x731ec0(e, A, link, dir, &newPos, &removed, &out18, left); // 0x734769
            goto CHECK;
        }
        if (crossed_0x71f7f0(link, dir, newPos, A.lane)) {                      // 0x73478f, 0x734796
            A.nextParam = startP(nl, nd, laneOn(A, e.transIdx, 0));  /* x87 */  // 0x7347b2..0x7347d3
            boxPrep_0x722cf0(link, dir, nl, nd, e, A, 0);                       // 0x7347e2
            buildCurve_0x6c68e0(&A+4, &A.curve);                                // 0x7347f8
            shiftLegs_0x720e00(A);          /* +0x1c8 = curLeg, +0x1ca = nextLeg */ // 0x734800
            junctionEnter_0x731ec0(e, A, link, dir, &newPos, &removed, &out18, left); // 0x734826
        }
        goto CHECK;
    }
    if ((A.flags & b24) && left > 0.0f && link == (A.nextLeg >> 1)) {           // 0x73461e, 0x734631, 0x734649
        A.flags &= ~b24;  A.nextParam = (float)(A.nextLeg & 1);                 // 0x734659, 0x734670
        boxPrep_0x722cf0(link, dir, A.nextLeg>>1, A.nextLeg&1, e, A, 0);        // 0x734678
        buildCurve_0x6c68e0(&A+4, &A.curve);  shiftLegs_0x720e00(A);            // 0x73468e, 0x734696
        junctionEnter_0x731ec0(e, A, link, dir, &newPos, &removed, &out18, left); // 0x7346c0
        toParamC(left, &A.curve, 0, &newPos, &left);                            // 0x7346e0
        goto CHECK;
    }
    goto TAIL;
BOXMOVE:                                                                        // 0x734830
    s = (float)(arcC(A.param, &A.curve, 0) + ds);                /* x87 fadd */ // 0x734849, 0x73484e
    toParamC(s, &A.curve, 0, &newPos, &left);                                   // 0x734869
    if ((A.flags & b10) && (A.flags & (b20|b19)))                               // 0x734879..0x73488a
        arrive_0x7221d0(A, e, rec, ds, &newPos, &left, &removed);               // 0x7348ac
    if (removed) goto REMOVE;                                                   // 0x7348b6
    if (!(left > 0.0f)) goto TAIL;                                              // 0x7348c5
    if (A.flags & b22) goto LOTLEAVE2;                                          // 0x7348d6 → 0x7348dc
    enterLink_0x72e4e0(e, A, &removed, &out18, &newPos, left);   /* box exit */ // 0x734979
    left = 0.0f;                                                                // 0x734981
CHECK:  if (removed) goto REMOVE;                                               // 0x734987
TAIL:                                                                           // 0x73498e
    if (rec.trip58 > rec.limit0) { … 0xc27a70 / kill / replan 0x72ac60 … }      // 0x73499a..0x734a07
    if (left > 0.0f) {                                                          // 0x734a1a
        enterLinkNext_0x72acd0(e, A, &removed, &left, &newPos, link, dir, left);// 0x734a41
        if (removed) goto REMOVE;                                               // 0x734a4b
    }
    // ---- position store 0x734a51..0x734aab ----------------------------------
    if (A.flags & b10)             { A.param = newPos;  e.next = newPos; }      // 0x734a64, 0x734a72
    else if (A.flags & (b17|b22))  { A.param = newPos; }                        // 0x734aa3
    else                           { e.next  = newPos; }                        // 0x734a93
    continue;
REMOVE:  rec.slot38 = out18;  e.transIdx = -1;                                  // 0x734931..0x734940
}
```

Release blocks, outline only (not asked for in detail) [V]:
- **ALLWAY** `0x733d97..0x734033`, **YIELD** `0x734046..0x73413a`, **SIGNAL** `0x73414a..0x734511`.
- Each calls `0x720d90`. If it returns −1, it clears its own bit (`0x733da6` / `0x73405f` / `0x734163`).
- Otherwise it tests:
  - the control type (`0x6c72e0`);
  - the all-way ticket and exitClear (`0x733f0a`, `0x733f9b`, `0x72c3a0`);
  - the light `0x6c74a0`;
  - the RTOR / gap-out scans.
- **On success:**
  - `newPos = e.pos` (`0x733f2a` / `0x73404d` / `0x734151`), so the car does not move this step;
  - if `crossed_0x71f7f0(link, dir, newPos, lane)` (`0x733f53` / `0x734362`): `shiftLegs` + `junctionEnter(…, left = 0.0)`;
  - else `flags = edx | b9` (`0x734131` / `0x7343a4`). `edx` holds the flags across the call (SPEC_COUNT §0 fact 1).
- **On failure:** `newPos = e.pos` (`0x734029`). The all-way ticket is re-stamped at `0x733ed3`.
- Every exit goes to `CHECK` `0x734987`, never to the move.
- **Lot paths** (`LOTLEAVE` `0x7345b4..0x7345d8`, `LOTLEAVE2` `0x7348dc..0x73492f`): clear bit 22, then a virtual `0x1f8`. If the result is not −1: with bit 10, `0x720e90` and clear bit 10; then virtual `0x118(transIdx, n)` and `REMOVE`.

### 2.1 `0x71db30(A, rec)`, `__thiscall(veh)`, `ret 8` [V, full body]

```c
rec.trip58 = rec.trip58 + h;                                     /* ⟨h⟩ */      // 0x71db39, 0x71db41
v = A.v;  t = A.target;                                                         // 0x71db4a, 0x71db52
if (v > t) {                                                                    // 0x71db5a jbe 0x71db79
    v = v - A.brake;  if (t > v) v = t;    A.v = v;              /* max(t, v−b) */ // 0x71db5f..0x71db6f
} else if (t > v) {                                                             // 0x71db79 jbe 0x71db9f
    v = A.accel*h + v;  if (v > t) v = t;  A.v = v;  /* ⟨h⟩ min(t, v+a·h) */   // 0x71db83..0x71db97
}                                                    /* v == t: no store */
if (!(0.0f < A.v) && !(A.flags & b1)) {                                         // 0x71dba2 jb, 0x71dbb3
    A.stuckT = A.stuckT - h;                                     /* ⟨h⟩ */      // 0x71dbbd, 0x71dbc5
    A.stood  = h + A.stood;                                      /* ⟨h⟩ */      // 0x71dbcd..0x71dbdd
} else {
    A.stuckT = 5.0f;  A.stood = 0.0f;                                           // 0x71dbf0, 0x71dbf8
}
```

All of it is single-precision SSE. **Worked example:** free car at `v` = 300, `target` 605:
- `v'` = min(300 + 1000·h, 605) = 311.1 fine / 366.7 coarse;
- `ds = h·v'` = 3.457 m / 24.44 m;
- at the cap: `ds` = 6.72 / 40.33 m.

Snap: a stop-mode car with `v'` ≤ 0.5 is set to 0. It gets a wait bit only if `gap < 0.5` at the start of the step (Q9 §4).

---

## 3. Stop-line walk `0x72fbc0(e, link, dir)`, `__thiscall(veh)`, `ret 0xc`

Frame (`d` = 0x38):
- `acc [0x10]`: the distance from the car to the start of the current leg, starting at `−len`;
- `cur [0x14]`, `reach [0x18]`, `k [0x1c]`, `rest [0x20]`;
- `R` = `[0x24]`, later reused for `lane`;
- `nextLink [0x28]`, `nextRaw [0x30]`, `dLine [0x2c]`;
- `done` = byte `[0x44]` (the `dir` argument slot);
- the leg itself is in registers: `legLink = edi`, `legDir = ebx`.

```c
A = agentMap.find(&e.transIdx);                                                 // 0x72fbd7
A.flags &= ~b3;  A.lineD = A.walkDist = A.walkSpeed = FLT_MAX;                  // 0x72fbe6..0x72fc05
acc = -A.len;                                          /* xorps 0xcf8cc0 */     // 0x72fc13, 0x72fc1a
R = (A.flags & b4) ? A.gap + A.len : A.H /*⟨H⟩*/ - G;                           // 0x72fc20..0x72fc42
rest = 0.0f;                                                                    // 0x72fc4b
if (!(A.flags & (b10|b17))) {                          /* link car */           // 0x72fc5c, 0x72fc63
    cur = e.pos;  legLink = link;  legDir = dir;                                // 0x72fc65..0x72fc6f
    s = (float)(arc(cur, link, dir) + R);                        /* x87 */      // 0x72fc7f, 0x72fc84
} else {                                               /* box / curve car */
    rem = arcC(1.0, &A.curve, 0) - arcC(A.param, &A.curve, 0);   /* x87 */      // 0x72fcac, 0x72fcc8, 0x72fccd
    R2 = R - rem;                                                               // 0x72fce4
    if (0.0f > R2) return;              /* lineD stays FLT_MAX */               // 0x72fcf1 → 0x7302ca
    legLink = A.nextLeg >> 1;  legDir = A.nextLeg & 1;  cur = A.nextParam;      // 0x72fcf7..0x72fd0a
    acc = rem + acc;                                                            // 0x72fd04, 0x72fd21
    s = (float)(arc(cur, legLink, legDir) + R2);                 /* x87 */      // 0x72fd27, 0x72fd2c
}
toParam(s, legLink, legDir, &reach, &rest);                                     // 0x72fd46
done = 0;  k = 1;  lane = A.lane;                                               // 0x72fd4b..0x72fd5f
do {                                                   /* one leg iteration */  // 0x72fd63
    nextRaw = leg(A, e.transIdx, k);  nextLink = nextRaw >> 1;                  // 0x72fd76..0x72fd88
    if ([veh+0x30] == 0xcad37bd0 && 50.0f > acc && (T[legLink].u48 & 1))        // 0x72fd81, 0x72fd96, 0x72fda8
        A.flags |= b21;                                                         // 0x72fdaf
    if (nextLink == -1) {                              /* path end */           // 0x72fdb9
        A.flags |= b24;                                                         // 0x72fdbb
        acc = arc(stopP(legLink, legDir, lane), legLink, legDir) - arc(cur, legLink, legDir) + acc; // 0x72fdd2..0x72fe1e (x87)
        A.walkDist = acc;  A.walkSpeed = 0.0f;  done = 1;                       // 0x72fe22, 0x72fe0d, 0x72fe15
        continue;                                                               // → 0x73027e
    }
    if (inMap40_0x6cb190(legLink)) { A.flags |= b3; acc = FLT_MAX; done = 1; continue; } // 0x72fe34, 0x72fe3d → 0x72fff9
    p1 = T[legLink][lane];  p0 = T[legLink][lane+4];     /* stopP for dir 1 / dir 0 */ // 0x72fe5b, 0x72fe60
    // ---- reach test: is this leg's stop line strictly between cur and reach? --------
    seen = (legDir == 0) ? (p0 != 1.0f && p0 > cur && reach > p0)               // 0x72fe6e..0x72fe85
         : (legDir == 1) ? (p1 != 0.0f && cur > p1 && p1 > reach)               // 0x73001a..0x73003d
         : 0;
    if (seen) {                                                                 // → 0x730043
        A.flags |= b3;                                                          // 0x730047
        refused = !exitClear_0x72bd10(e, A, legLink, legDir);                   // 0x730051, 0x730068
        dLine = arc(stopP(legLink, legDir, lane), legLink, legDir) - arc(cur, legLink, legDir) + acc; // 0x73006d..0x7300b2 (x87)
        if (refused) { acc = dLine; done = 1; continue; }                       // 0x7300b6 → 0x7301bb
        if (A.v > 0.0f && [veh+0x30] != 0xcad37bd0)                             // 0x7300cb, 0x7300d4
            boxIntents[legLink][legDir].push_back(nextRaw);                     // 0x7300e8 call 0x465b80
        nd = node(legLink, legDir ^ 1);                                         // 0x7300ed..0x730108
        spd = turnSpeed_0x71e2a0(e.transIdx, nd, legLink, nextLink);  /* st0 */ // 0x73011e
        if (A.walkSpeed > spd) { A.walkDist = dLine; A.walkSpeed = spd; }       // 0x73012d..0x730147
        if (!(A.flags & b9) && [veh+0x30] != 0xcad37bd0) {                      // 0x730157, 0x730164
            if (red_0x6c74a0(nd, legLink)) { acc = dLine; done = 1; continue; } // 0x730176, 0x73017d
            c = ctype(nd, legLink);                                             // 0x73018b
            if ((c == 5 || c == 4) && mergeBlocked_0x72f9c0(e, A, legLink, legDir, k-1)) // 0x730190..0x7301b5
                { acc = dLine; done = 1; continue; }                            // 0x7301bb..0x7301c7
        }
        /* seen but not blocked: keep walking */                                // → 0x72ffa4
    } else if (legLink == nextLink && (reach == 1.0f || reach == 0.0f)          // 0x72fe8f, 0x72fe97, 0x72fea4
               && !turnAllowed(nodeTypeOf(nextLink))) {         /* bitset veh+0x25c */ // 0x72feb5..0x72fef9
        A.flags |= b24;                                                         // 0x72feff
        dU  = arc(reach, legLink, legDir) - arc(cur, legLink, legDir) + acc;    // 0x72ff16..0x72ff88
        spd = turnSpeed_0x71e2a0(e.transIdx, node(legLink, legDir^1), legLink, nextLink); // 0x72ff67
        if (A.walkSpeed > spd) { A.walkDist = dU; A.walkSpeed = spd; }          // 0x72ff76..0x72ff9c
    }
    // ---- advance or stop 0x72ffaa ------------------------------------------
    if (done) break;
    if (cur == reach && rest == 0.0f)            { acc = FLT_MAX; done = 1; }   // 0x72ffbb..0x72ffd5 → 0x72fff9
    else if (reach != 1.0f && reach != 0.0f)     { acc = FLT_MAX; done = 1; }   // 0x72ffd7..0x72fff3 → 0x72fff9
    else {                                       /* reach runs past this leg */ // 0x7301d1
        acc = arc(reach, legLink, legDir) - arc(cur, legLink, legDir) + acc;    // 0x7301e1..0x730217 (x87)
        r = leg(A, e.transIdx, k);  legLink = r >> 1;  legDir = r & 1;          // 0x73021e..0x73022c
        if (legLink == -1) { done = 1; }        /* acc kept */                  // 0x730231, 0x730233
        else {
            lane = laneOn(A, e.transIdx, k);  cur = (float)legDir;              // 0x73024c, 0x73026b..0x730273
            toParam(rest, legLink, legDir, &reach, &rest);                      // 0x730279
        }
    }
} while (++k, !done);                                                           // 0x73027e..0x730287
A.lineD = (A.v == 0.0f) ? FLT_MAX : acc;                                        // 0x73028d..0x7302c2
```

What one leg iteration decides [V]:
- **`lineD` is the distance to the first blocked line in reach.** "Blocked" means one of:
  - exitClear refused;
  - red;
  - for control types 4/5, `0x72f9c0` blocked;
  - or the end of the path.

  It is `FLT_MAX` in every other case: no line, a line in reach that is not blocked and the reach ends on that leg, or `v == 0`.
- **`dLine = arc(stopP) − arc(cur) + acc`,** with `acc` starting at `−len`. So `dLine = s(line) − s(e.pos) − len` on the first leg.
- **Bit 3 is set for every line seen,** blocked or not.
- **Released cars (bit 9) are never blocked by the light or the merge test,** only by exitClear.
- **The reach test is strict in param space.** The line is seen iff it is strictly inside `(cur, reach)`, i.e. `dLine + len < R`, up to the rounding of the param (Q9 wrote `≤`).
  - Worked example, `v` = 300: `R = H − G` = 32.66 fine / 53.64 coarse. A line 30 m ahead (`dLine` = 30, `dLine + L` = 34.2) is not seen fine but is seen coarse (Q9 case b).
- **Order inside a seen line:** exitClear is called (`0x730051`) **before** the light (`0x730176`), so exitClear runs on red as well.
- Intents are pushed only when the line is not refused by exitClear and `v > 0` (`0x7300b6`, `0x7300cb`).
- **The walk itself does not read `h`.** It reads `H` once (`0x72fc32`).

---

## 4. exitClear `0x72bd10(e, A, link, dir)`, `__thiscall(veh)`, `ret 0x10`, returns `al`

Frame `F` (after `push ebp`, `d` = 0x4c):
- `occ [0x14]`, `hi [0x18]`;
- `fromLink [0x1c]`, later `span`;
- `exitDir [0x20]`, `lo [0x24]`, `exitLane [0x28]`, `room [0x2c]`, `kSave [0x30]`;
- `fromLeg [0x34]`, later `needed`;
- `legs[4] [0x3c..]`;
- `more` = byte `[0x12]`, `hitStanding` = byte `[0x13]`;
- `e` = `[0x50]`, `A` = `[0x54]`;
- `claimed` = byte `[0x58]` (the `link` argument slot), `result` = byte `[0x5c]` (the `dir` argument slot);
- `exitLink = edi`.

```c
if (!A.path.empty() && A.path[1] == (link*2|dir)) return 1;                    // 0x72bd2a..0x72bd4c
fromLeg = link*2|dir;  claimed = 0;  started = 0;                               // 0x72bd4f..0x72bd60
for (k = 0; k < 12; k++) {                                                      // 0x72bd66 … 0x72be06
    if (!started) {
        if (leg(A, e.transIdx, k) != fromLeg) continue;                         // 0x72bd7a, 0x72bd83
        if ((A.flags & b17) && leg(A, e.transIdx, k+1) == fromLeg) k = kSave = k+1; // 0x72bd8e..0x72bdb2
        started = 1;                                                            // 0x72bdb4
    }
    r = leg(A, e.transIdx, k);  fromLink = r >> 1;  fromDir = r & 1;            // 0x72bdc1..0x72bdf2
    if (isJunction_0x6c79b0(node(fromLink, fromDir ^ 1))) goto FOUND;           // 0x72bdf6, 0x72bdfd
}
return 1;                                              /* no junction ahead */  // 0x72be0f
FOUND:
kSave = ++k;  r = leg(A, e.transIdx, k);  exitLink = r >> 1;  exitDir = r & 1;  // 0x72be23..0x72be44
result = 1;                                                                     // 0x72be50
exitLane = laneOn(A, e.transIdx, 0);   /* the constant 0 (push 0), not the loop index: always the lane on leg 1 [V image read 2026-12-04] */  // 0x72be55, 0x72be7d
needed   = A.len + 5.0f;                                       /* [0xd26ad0] */ // 0x72be64..0x72be94
nd = node(fromLink, fromDir ^ 1);                                               // 0x72be81..0x72be8f
// ---- box loop -------------------------------------------------------------------
if (ctype(nd, fromLink) != 2) {                                                 // 0x72be9a, 0x72bea2
    n = min(nodeLegs_0x60a2a0(nd, 4, legs), 4);                                 // 0x72beb6..0x72becd
    for (j = 0; j < n; j++) {                                                   // 0x72bee1 … 0x72bfb3
        bx = legs[j];  V = boxes[bx >> 1].entries[!(bx & 1)];   /* [veh+0x22c] */ // 0x72bee5..0x72befc
        for (eB in V) {                                                         // 0x72bf10 … 0x72bf9e
            if (eB.transIdx < 0) continue;                                      // 0x72bf17
            B = agentMap.find(&eB.transIdx);                                    // 0x72bf20
            if (laneOn(B, eB.transIdx, 0) != exitLane) continue;                // 0x72bf2f, 0x72bf38
            if ((B.nextLeg >> 1) != exitLink) continue;                         // 0x72bf52 / 0x72bf62
            if ((B.curLeg >> 1) != fromLink) return 0;      /* box block */     // 0x72bf4c → 0x72bf56..0x72bf5f
            needed += B.len - B.rear + G;  claimed = 1;     /* same approach */ // 0x72bf66..0x72bf8a
        }
    }
}
// ---- room walk 0x72bfd0..0x72c392 ---------------------------------------------------
room = 0.0f;  more = 0;                                                         // 0x72bfb9..0x72bfc1
for (;;) {                                                                      // 0x72bfd0
    hitStanding = 0;                                                            // 0x72bfd7
    span = linkLen(exitLink);                                    /* x87 */      // 0x72bfdc, 0x72bfe1
    lo = 0.0f;  hi = 1.0f;                                                      // 0x72c01c, 0x72c02b
    xn = node(exitLink, exitDir ^ 1);                                           // 0x72bff5..0x72c012
    if (ctype(xn, exitLink) != 2) {                                             // 0x72c031, 0x72c039
        if (exitDir == 0) { lo = startP(exitLink,0,exitLane); hi = stopP(exitLink,0,exitLane); } // 0x72c04a, 0x72c050
        else              { lo = stopP(exitLink,1,exitLane);  hi = startP(exitLink,1,exitLane); } // 0x72c058, 0x72c05e
        if (lo != 0.0f) span = span - arc(lo, exitLink, 0);       /* x87 fsubr */ // 0x72c07b..0x72c097
        if (hi != 1.0f) span = span - arc(hi, exitLink, 1);       /* x87 fsubr */ // 0x72c0ac..0x72c0c8
    }
    room = span + room;                                                         // 0x72c0d9, 0x72c103
    occ = 0.0f;                                                                 // 0x72c0fd
    V = linkLanes[exitLink][exitDir];          /* [veh+0x110]+link*0x38+0x18+dir*0x10 */ // 0x72c0e2..0x72c0fa
    for (eC = V.end - 1; eC >= V.begin; eC--) {          /* back to front */    // 0x72c120 … 0x72c1a8
        if (eC.transIdx < 0) continue;                                          // 0x72c127
        C = agentMap.find(&eC.transIdx);                                        // 0x72c130
        if (C.lane != exitLane && C.lane2 != exitLane) continue;                // 0x72c142, 0x72c14f
        claimed = 1;                                                            // 0x72c160
        if (10.0f >= C.v && (C.flags & b0)) {            /* STANDING */         // 0x72c159..0x72c16b → 0x72c1b3
            hitStanding = 1;                                                    // 0x72c1b7
            if      (exitDir == 0 && hi != 1.0f) t = arc(hi, exitLink, 0) - arc(eC.pos, exitLink, 0); // 0x72c1c0..0x72c20a
            else if (exitDir == 1 && lo != 0.0f) t = arc(lo, exitLink, 1) - arc(eC.pos, exitLink, 1); // 0x72c213..0x72c25e
            else                                 t = linkLen(exitLink) - arc(eC.pos, exitLink, exitDir); // 0x72c264..0x72c290
            occ = t + occ;                                       /* x87 fadd */ // 0x72c294, 0x72c298
            occ_eff = occ - C.rear;                                             // 0x72c29c, 0x72c2a2
            break;                                                              // → 0x72c2aa
        }
        occ = C.len - C.rear + G + occ;                          /* MOVING */   // 0x72c16d..0x72c18b
    }
    /* no standing car: occ_eff = occ */                                        // 0x72c193 / 0x72c1ae
    room = room - occ_eff;                                                      // 0x72c2af..0x72c2bc
    if (hitStanding) return (needed < room) ? result : 0;                       // 0x72c2c2 → 0x72c377..0x72c392
    if (room > needed) return result;            /* = 1 */                      // 0x72c2c8, 0x72c2cd → 0x72c387
    c = nodeLegs_0x60a2a0(xn, 4, legs);    /* same node as above */           // 0x72c2d3..0x72c2e7
    if (c == 1)     { more = 1; result = claimed ? 0 : 1; }                     // 0x72c2ef..0x72c308
    else if (c > 2) { more = 1; result = (claimed == 0); }                      // 0x72c30a..0x72c319
    kSave = ++k;  r = leg(A, e.transIdx, k);  exitLink = r >> 1;  exitDir = r & 1; // 0x72c32d..0x72c349
    exitLane = laneOn(A, e.transIdx, k);                                        // 0x72c355, 0x72c35f
    if (more) return result;                                                    // 0x72c35a, 0x72c363, 0x72c369
}                                                    /* c == 2: walk on */
```

**How `needed` and `room` are built** [V for the formulas, I where marked]:

**`needed`** = `A.len + 5.0`, plus `B.len − B.rear + G` for every box car `B` of the **same** approach that is on `exitLane` and heading for `exitLink`.
- A box car of **another** approach with the same lane and exit refuses at once (`0x72bf56`).
- With `L` = 4.2, `G` = 3, and `rear` = 0 [I: the live `+0x170` is not in §7]: `needed` = 9.2 m, +7.2 m per same-approach box car.

**`room` on one exit link** = `span − occ_eff`:
- `span` is the usable lane length, from `startP` to `stopP`, cut at link ends only when the param is not 0 or 1.
- The walk goes over the exit lane's entries **from the back** (`V.end`, nearest our junction [I: A runs `begin` → `end` front to back, SPEC_DISCHARGE]) toward the front.
- It counts every car whose `lane` or `lane2` is `exitLane`. All positions are the committed `eC.pos` (`+0`).

| Car on the exit lane | Rule | Contribution |
|---|---|---|
| **Moving** (`v > 10` m/dt, **or** stop-mode bit 0 clear, at any speed) | its **position is not read** | `len − rear + G` (7.2 m with `rear` = 0). The walk goes on past it |
| **Standing** (`v ≤ 10` **and** bit 0 set) | the first one met from the back **ends the walk**; cars in front of it are not counted | the distance from its committed position to the lane's stop line, minus its `rear`. So `room = s(eC.pos) − s(start) + C.rear − Σ_moving behind it (len − rear + G)` |

**Decision on one link:**
- With a standing car: clear iff `needed < room` (strict, `0x72c37d`).
- Without one: clear iff `room > needed` (strict, `0x72c2c8`).
- Otherwise `room` carries over (it can be negative) and is added to the next link's `span`, if the exit link ends at a 2-leg node.
- If it ends at a 1-leg node or a node with more than 2 legs: **`result = !claimed`**.

  So a lane too short for `needed` is accepted only if no car (link or same-approach box) was seen on it [V]. With `claimed` set, it refuses.

**Worked example**, `S` = 60 m exit lane, `rear` = 0:
- Empty: room 60 > 9.2 → clear.
- One car moving at 11 m/dt **anywhere**, even 2 m from the start: room 52.8 → clear.
- The same car standing (bit 0, `v` ≤ 10) with its committed position 8 m from the lane start: room = 8 + 0 = 8 ≤ 9.2 → **refused**.
- A queue tail standing at 20 m with two moving cars behind it: room = 20 − 14.4 = 5.6 → refused.

**exitClear reads no `h`** [V: no `[x+0x29c]` read in `0x72bd10..0x72c392`]. Its step dependence comes only through the other cars' committed positions and speeds, and through who is in bit 0. A coarse step makes "`v ≤ 10` with bit 0" (a stop in one step, Q9 §4) and large position jumps more likely [I].

---


## 5. Q22 / A1 — Pass C release blocks: ALLWAY, YIELD, SIGNAL (with right turn on red and gap-out), and the two-way path

*Inside §5, a reference "§n" (§0–§6) means §5.n of this file; Q10's own sections are cited as "Q10 §n".*

Completes the block that `docs/re/PSEUDO_CAR_STEP.md` §2 lists as "Release blocks, outline only".

**Source and tool.** `image_mem.bin` only (base `0x400000`, `.text` decrypted). Disassembled with **capstone 5.0.7** (Python, idle priority) by `a1_dis.py`; RNG reachability from `a1_rng.py`. When Q10 was written no decompiler was installed, so the structure below was built by hand from the listings, with the stack depth tracked at every `[esp+x]` access.

**Listings (local scratch folder `re_junction\`, not in the repo):**
- `a1_7339e0_rel.txt`: `0x733d08..0x734530`, all four blocks;
- `a1_7339e0_head.txt` / `a1_7339e0_tail.txt`: loop head and `CHECK`/`TAIL`/position store;
- `a1_71dc10.txt`: setWait;
- `a1_722cf0.txt`: boxPrep, scanned for flag writes;
- `a1_71e1e0.txt`: `leg()`.
- Earlier helper listings reused: `l_720d90`, `l_6c72e0`, `l_6c7360`, `l_6c74a0`, `l_6c6f50`, `l_6c6c80`, `l_6c7170`, `l_6cbe20`, `l_72c3a0`, `l_72e6d0`, and `h_readers/l_6c7030`.

**Second tool: Ghidra 12.2.** It was used to cross-check. Headless decompiler output came from a local headless wrapper (portable Ghidra 12.2 + JDK 25, outside the repo and the game folders), run on the same `image_mem.bin` with no auto-analysis.
- Files: `g_0x7339e0.c` (pass C), plus `g_0x71dc10.c`, `g_0x6c7360.c`, `g_0x6c7030.c`, `g_0x6c7170.c`, `g_0x6c74a0.c`, `g_0x6c6c80.c`, `g_0x6c6f50.c`, `g_0x720d90.c`, `g_0x71e1e0.c` (same local scratch folder, written 2026-12-04 09:33).
- The other `g_*.c` files in the folder belong to other tasks.
- §6 lists the comparison and every disagreement.

**Provenance marks (both tools):**
- **{B}**: Ghidra's C and the capstone listing agree. This covers the condition, the bit mask or constant, the callee address and the branch target.
- **{C}**: capstone listing only. Ghidra shows nothing usable there, or something wrong (see §6).
- **{G}**: Ghidra only. Nothing in this file is {G}.

**Default:** every pseudo-code line in §1–§4 is **{B} for its control flow** (test, mask, constant, call target, goto). **Call argument lists, `ret` sizes and frame-slot names (`S+x`) are {C}**, because Ghidra had no callee signatures (§6, D1–D4). Lines that differ from this default are marked inline.

**Tags:** [V] = read in the code at the address given; [I] = inferred.

Notation as in `PSEUDO_CAR_STEP.md`:
- `S` = C's frame after `push ebp; push esi` (`0x733a15`). Registers are `edi = veh`, `esi = A`, `ebx = e` (the 20-byte entry). Every call here is `__thiscall`, callee pops, and the `ret` size is checked by `a1_rng.py`.
- Every block below starts at depth 0 (`esp == S`). Each `[esp+x]` access was reduced to an `S+` offset using the pushes outstanding at that point.

---

### 5.0. Shared facts

#### 5.0.1 Routing into the blocks [V]
After the move prologue (`ds = h·v`, lane step, `newPos = left = 0.0` at `0x733d50` / `0x733d56`), the flags word `eax = A.flags` (`0x733d5c`) is tested in this order:

```c
if (A.flags & (b10|b17|b22)) goto BOXMOVE;   // 0x733d67, 0x733d75, 0x733d83 → 0x734830
if (A.flags & b5)  goto ALLWAY;              // 0x733d91 je 0x734038, else falls into 0x733d97
if (A.flags & b6)  goto YIELD;               // 0x734040 je 0x73413f, else 0x734046
if (A.flags & b7)  goto SIGNAL;              // 0x734144 je 0x734516, else 0x73414a
/* link move 0x734516 */
```

- A car with more than one wait bit goes to the first block in this order only [V].
- Bit 8 (merge) is handled earlier, at `MERGE` (`0x733ce3`), and has no block here.
- The wait bits are set by setWait `0x71dc10` (§0.3), called from the snap's wait-bit block (`0x733ca0`) or again by these blocks when the control type changed.

#### 5.0.2 Common prefix of all three blocks: the junction leg pair [V]
Each block computes:

```c
k  = juncLeg_0x720d90(A);              /* ecx=veh, ret 4: index 0..11 of the first leg in A+0x9c whose
                                          end node passes 0x6c79b0 ("is a junction" [I]); -1 if none or a −1 leg */
if (k == -1) { A.flags &= ~ownBit; goto CHECK; }
to = leg_0x71e1e0(A, e.transIdx, k+1);  /* ret 0xc */
fr = leg_0x71e1e0(A, e.transIdx, k);
frLink = fr>>1;  frDir = fr&1;  toLink = to>>1;  toDir = to&1;
nd = node(frLink, frDir^1) = [[veh+0xa4]+0x7c][frLink*7 + (frDir^1)];
ct = ctype_0x6c72e0(geom; nd, frLink);  /* ret 8 */
```

**`leg()` and the RNG** [V `0x71e1e0..0x71e29b`]:
- For `k < 12` it returns the stored word `A[0x9c + 4k]`.
- For `k >= 12` it extends the path with PickNext `0x89c110` (`0x71e275`). PickNext draws from the LCG `0xe7ad80` / `0x929010` on a tie (`0x89c367`, `0x89c642`, `0x89c7f3`).
- So **when `k == 11`, the call `leg(k+1 = 12)` in each block can consume a random number** [V path] {B}: `g_0x71e1e0.c` shows the PickNext call. This is the only RNG reach from these blocks. How often it happens is [I] (it needs the first junction to be the 12th stored leg).

**The junction record** [V `0x6c72e0`, `0x6c7360`, `0x6c7030`, `0x6c7170`, `0x6c74a0`, `0x6c6c80`, `0x6c6f50`]:
- `R = [geom+0x14] + map(geom+0x24)[nd].idx · 0xd4`.
- The approach entries are `R+0 / R+4`, a vector of 0x5c-byte entries. Each has `+0` leg code (`link*2|d`), `+8` control type and `+0x4c` a pointer to int counters (`[0]` pedestrians [I, PHASE1 §24], `[1]` box cars, set by `0x720e00`).
- There are two axis groups, `g` at `R+0x94` (axis 0) and `R+0xb4` (axis 1). In each: `g+0 / g+4` the two links of the axis, `g+8` green, `g+0x10` timer (counts down), `g+0x14` state (0 red, 1 yellow, 2 green, 3 long green; PHASE1 §24.2), `g+0x18` demand byte, `g+0x1b` box-hold byte.

**`ctype(nd, link)` `0x6c72e0`** [V]:
- returns entry`+8` of the approach whose link is `link`;
- returns 3 when the node has no record or no such entry (`0x6c7346`).

#### 5.0.3 setWait `0x71dc10(A, ct, nd, link)`, `ret 0x10` [V, full body]
A jump table at `0x71dc80`, indexed by `ct−1`:
- ct 1: `flags |= b6`;
- ct 2: nothing;
- ct 3: `flags |= b5`, then `A.ticket(+0x1ce, u16) = [0xfe5cdc]++`;
- ct 4: `flags |= b8`;
- ct 5: `flags |= b7`, then demand `0x6c6f50(nd, link)`;
- ct ≥ 6: nothing.

#### 5.0.4 The shared crossing test `0x733f34` (`XTEST`) [V]
YIELD (`0x73412c`), SIGNAL green (`0x7343ed`) and the ALLWAY / two-way release `0x733f2a` all jump here, at depth 0. `newPos` already equals `e.pos`.

```c
XTEST:                                                                         // 0x733f34
    fl = A.flags;                         /* after the caller cleared its bit */ // 0x733f43 (edx)
    if (crossed_0x71f7f0(link, dir, newPos, (int8)A.lane)) {   /* ret 0x10, edx kept [V SPEC_COUNT §0] */ // 0x733f34..0x733f53
        shiftLegs_0x720e00(A);              /* ret 4: +0x1c8/+0x1ca legs, box counters +1 */ // 0x733f63
        junctionEnter_0x731ec0(e, A, link, dir, &newPos, &removed, &out18, 0.0f); /* ret 0x20 */ // 0x733f87
    } else
        A.flags = fl | b9;                  /* "permission granted" (PHASE1 §24.3) */ // 0x734131, 0x734137
    goto CHECK;                                                                // 0x733f8c / 0x73413a
```

- `link` and `dir` are C's own arguments (`[S+0x6c]` / `[S+0x70]`), not `frLink`.
- No curve is built here. The turn curve was built when the wait bit was set (`0x733cd1`) [V that no `0x6c68e0` call lies on this path; I that the old curve is the one used].

#### 5.0.5 Exit [V]
Every exit of every block goes to `CHECK` `0x734987` {B}. The steps below are {C}, from `a1_7339e0_tail.txt`; Ghidra's tail was not compared line by line:
- `removed`? Then `REMOVE`.
- Otherwise `TAIL`: the trip-timeout test, then `left > 0` (always false here: `left` stays 0.0, because no block passes `&left`).
- Then the position store (`0x734a51`):
  - with `b10`: `A.param = e.next = newPos`;
  - with `b17|b22`: `A.param = newPos`;
  - else `e.next = newPos`.

So **what a block leaves in `newPos [S+0x10]` becomes `e.next`** for a car that is not in a box.

---

### 5.1. ALLWAY block `0x733d97..0x734033` (bit 5)

**Entry:** `flags & b5`, and none of `b10|b17|b22` [V `0x733d91`]. This block does **not** pre-load `newPos` (YIELD and SIGNAL do). `newPos` is still 0.0 from `0x733d50` [V].

Frame slots used: `S+0x30 = to` (full leg code), `S+0x34 = toLink`, `S+0x74 = frDir` (the iterator slot, used as scratch; the loop end rewrites it from `ebx` at `0x734946` [V]), `S+0x2c = nd` (overwrites `&e.transIdx`; not read again in this iteration [V tail]), `ebp = frLink`.

```c
ALLWAY:                                                                        // 0x733d97
    k = juncLeg_0x720d90(A);                                                   // 0x733d9a
    if (k == -1) { A.flags &= ~b5;  goto CHECK; }      /* newPos stays 0.0 (!) {C}, see §6 D2 */ // 0x733da1, 0x733da6, 0x733daa
    to = leg(A, e.transIdx, k+1);   S30 = to;   S34 = to>>1;                   // 0x733e12, 0x733e1c, 0x733e25
    fr = leg(A, e.transIdx, k);     frLink = fr>>1 (ebp);  S74 = frDir = fr&1; // 0x733e29..0x733e3d
    nd = node(frLink, frDir^1);     S2c = nd;                                  // 0x733e34..0x733e5d
    ct = ctype_0x6c72e0(nd, frLink);                                           // 0x733e61
    if (ct != 3) {                       /* the control type changed under the car */ // 0x733e67 cmp 3, jne
        A.flags &= ~(b5|b9);                                                   // 0x733e70 (0xfffffddf)
        setWait_0x71dc10(A, ct, nd, frLink);           /* new wait bit by ct */ // 0x733e7c
        boxPrep_0x722cf0(frLink, frDir, toLink, toDir, e, A, 0);  /* ret 0x1c */ // 0x733e9a
        buildCurve_0x6c68e0(geom; &A+4, &A.curve);                             // 0x733eb0
        goto CHECK;                          /* newPos stays 0.0 (!) {C}, see §6 D2 */ // 0x733eb5
    }
    xt = crossCtype_0x6c7360(nd, frLink);                                      // 0x733ec5
    if (A.leaderIdx(+0x1c0) != -1) goto RESTAMP;       /* has a leader: not the head */ // 0x733eca, 0x733ed1
    if (xt != 3) goto TWOWAY;                          /* §4 */                 // 0x733ef7, 0x733efa → 0x733f91
    // ---- four-way all-way stop -------------------------------------------
    if (!exitClear_0x72bd10(e, A, frLink, frDir)) goto RESTAMP;  /* ret 0x10, al */ // 0x733f0a, 0x733f11
    if (!allway_0x72c3a0(e, A, frLink, frDir)) goto HOLD;        /* ret 0x10, al */ // 0x733f1d, 0x733f24
RELEASE:                                                                       // 0x733f2a
    newPos = e.pos;                                         /* x87 copy */      // 0x733f2a, 0x733f2c
    A.flags &= ~b5;                                                            // 0x733f30
    goto XTEST;                                             /* §0.4, falls through */ // 0x733f34
RESTAMP:                                                                       // 0x733ed3
    A.ticket(+0x1ce) = [0xfe5cdc];  [0xfe5cdc] += 1;        /* u16 */          // 0x733ed3..0x733ee6
    newPos = e.pos;                                                            // 0x733ee0, 0x733eec
    goto CHECK;                                                                // 0x733ef2
HOLD:                                                                          // 0x734029
    newPos = e.pos;                                                            // 0x734029, 0x73402d
    goto CHECK;                                                                // 0x734033
```

**Callees outside scope:**
- `0x6c7360(nd, link)`, `ret 8`, **control type of the cross axis** [V]:
  - if `link` is in axis 0 (`R+0x94/0x98`), it returns entry`+8` of the first approach whose link is in axis 1 (`R+0xb4/0xb8`), and the other way round;
  - it returns 3 when there is no record or no match.
  - So `xt == 3` means a four-way stop, and `xt != 3` a two-way stop (stop on our axis only) [I].
- `exitClear 0x72bd10(e, A, link, dir)`, `ret 0x10`: room on the exit for the car (`PSEUDO_CAR_STEP` §4) [V shape].
- `allway 0x72c3a0(e, A, link, dir)`, `ret 0x10`, `al = 1` granted [V SPEC_COUNT §3]. It refuses on:
  - a conflicting released (bit 5/9) link car (`0x71f6e0`);
  - an older ticket (`B.+0x1ce < A.+0x1ce`, u16 `jb` at `0x72c57a`);
  - a conflicting box car.

**Reads:**
- own car: `flags`, `+0x9c` legs, `+0x1c0` leaderIdx, `e.pos`, `e.transIdx`;
- junction: the ctype of our and of the cross approach;
- through the callees: other cars' positions, tickets and bits 5/9, and the box contents.
- No light state, no RNG (except `leg(12)`, §0.2).

**Writes:**
- `flags` bit 5 cleared (release, or when no junction / the type changed) and bit 9 cleared (type changed);
- bit 9 set by XTEST;
- ticket `+0x1ce` and the global `[0xfe5cdc]` (RESTAMP);
- `newPos`.

**Ticket re-stamp rules** [V]:
- RESTAMP runs while the car has a leader, and when exitClear fails;
- an `0x72c3a0` refusal goes to `HOLD` **without** a re-stamp;
- the two-way path never re-stamps (§4).
- So a head car that loses only on the ticket keeps its ticket and stays in the queue. A head car blocked by a full exit moves to the back of the order every sub-step.

**Finding [V code / I effect]: `newPos = 0.0` on two ALLWAY exits.** The `k == −1` exit (`0x733da6`) and the `ct != 3` exit (`0x733e6c..0x733eb5`) leave `newPos [S+0x10] = 0.0`, as set at `0x733d50`:
- no store to `S+0x10` lies on these paths (checked at every `[esp+x]` write);
- `setWait` and `boxPrep` write no flag bits (`0x722cf0..0x72326f`: no `+0x40` write, only curve floats).
- So the position store (`0x734a8d`) writes **`e.next = 0.0`**, not `e.pos`.
- YIELD and SIGNAL copy `e.pos` into `newPos` before their `k == −1` test (`0x73404d`, `0x734151`); ALLWAY does not.
- Effect [I]: for one commit the car's parameter on its link jumps to 0.0. Both exits need a path or junction change under a car already standing in bit 5: a re-plan dropped the junction, or a control-type edit. They should be rare. No live data was checked.

---

### 5.2. YIELD block `0x734046..0x73413a` (bit 6)

**Entry:** `flags & b6`, and none of `b10|b17|b22|b5` [V `0x734040`].

Frame slots used: `S+0x34 = to` (full code), `S+0x30 = frDir`, `S+0x74 = nd`, `ebp = frLink`.

```c
YIELD:                                                                         // 0x734046
    newPos = e.pos;                                                            // 0x734046, 0x73404d
    k = juncLeg_0x720d90(A);                                                   // 0x734053
    if (k == -1) { A.flags &= ~b6;  goto CHECK; }                              // 0x73405a, 0x73405f, 0x734063
    to = leg(A, e.transIdx, k+1);  S34 = to;                                   // 0x734073, 0x734080
    fr = leg(A, e.transIdx, k);    frLink = fr>>1 (ebp);  S30 = frDir = fr&1;  // 0x734084..0x734098
    nd = node(frLink, frDir^1);    S74 = nd;                                   // 0x73408f..0x7340b8
    ct = ctype_0x6c72e0(nd, frLink);                                           // 0x7340bc
    if (ct != 1) {                                                             // 0x7340c7 cmp 1, je 0x734115
        A.flags &= ~(b6|b9);                                                   // 0x7340cc (0xfffffdbf)
        setWait_0x71dc10(A, ct, nd, frLink);                                   // 0x7340d7
        boxPrep_0x722cf0(frLink, frDir, to>>1, to&1, e, A, 0);                 // 0x7340f5
        buildCurve_0x6c68e0(geom; &A+4, &A.curve);                             // 0x73410b
        goto CHECK;                                     /* newPos == e.pos */  // 0x734110
    }
    if (mustStop_0x6c74a0(nd, frLink)) goto CHECK;      /* hold, newPos == e.pos */ // 0x73411b, 0x734122
    A.flags &= ~b6;                                                            // 0x734128
    goto XTEST;                                                                // 0x73412c → 0x733f34
```

**`mustStop 0x6c74a0(nd, link)`**, `ret 8`, `al` [V]: it loops over the approach entries with `link == link`:
- ct 1 (yield): `al = (*(entry+0x4c))[0] != 0`;
- ct 3: `al = 1`;
- ct 5/6: per axis containing `link`: state 0/1 gives `al = 1`, state 2/3 gives `al = 0`; then, if `al == 0` and `[0] != 0` and `timer > 0.5·green` (`0xdfedf4` = 0.5), `al = 1`;
- ct 2/4: unchanged;
- with no record: 0.

**Finding [V]: the YIELD release in C tests only `(*(entry+0x4c))[0]`**, the pedestrian counter [I, PHASE1 §24]:
- no exitClear, no conflict scan and no other car is read here;
- the yield-to-priority-traffic gating must come later, through bit 9, in the walk / A pass (`0x72f9c0`) [I, SPEC_LATE_ADMISSION K1–K4].

**Reads:** own `flags`, legs, `e.pos`; the junction's ctype and the pedestrian counter. No light, no other car, no RNG (except `leg(12)`).

**Writes:** bit 6 cleared (release / no junction); bits 6 and 9 cleared plus a new wait bit (type changed); bit 9 via XTEST; `newPos`.

---

### 5.3. SIGNAL block `0x73414a..0x734511` (bit 7)

**Entry:** `flags & b7`, and none of `b10|b17|b22|b5|b6` [V `0x734144`].

**Frame slots:**

| Slot | Content |
|---|---|
| `S+0x20` | `nd` |
| `S+0x24` | `frLink` |
| `S+0x2c` | `toLink` |
| `S+0x30` | `toDir` |
| `S+0x34` | loop index `i` |
| `S+0x40` | end pointer of the box vector |
| `S+0x44` | `bi = cl*4 + d` (box index × 4 + dir) |
| `S+0x5c` / `S+0x60` | `cross[2]` for right turn on red |
| `S+0x54` / `S+0x58` | `cross2[2]` for gap-out |
| `S+0x74` (byte) | `blocked` / `busy` |
| `ebp` | `frDir` until `0x73420b`, then `frLink` |

```c
SIGNAL:                                                                        // 0x73414a
    newPos = e.pos;                                                            // 0x73414a, 0x734151
    k = juncLeg_0x720d90(A);                                                   // 0x734157
    if (k == -1) { A.flags &= ~b7;  goto CHECK; }                              // 0x73415e, 0x734163, 0x73416a
    to = leg(A, e.transIdx, k+1);  S30 = toDir = to&1;  S2c = toLink = to>>1;  // 0x73417a, 0x734189, 0x734192
    fr = leg(A, e.transIdx, k);    frDir = fr&1 (ebp);  frLink = fr>>1;        // 0x734196..0x73419f
    nd = node(frLink, frDir^1);    S20 = nd;  S24 = frLink;                    // 0x7341a2..0x7341ca
    ct = ctype_0x6c72e0(nd, frLink);                                           // 0x7341ce
    if (ct != 5) {                                                             // 0x7341d7 cmp 5, je 0x73420b
        A.flags &= ~(b7|b9);                                                   // 0x7341e0 (0xfffffd7f)
        setWait_0x71dc10(A, ct, nd, frLink);                                   // 0x7341ed
        boxPrep_0x722cf0(frLink, frDir, toLink, toDir, e, A, 0);   /* shared tail */ // 0x7341fe..0x734206 → 0x7340f3, 0x7340f5
        buildCurve_0x6c68e0(geom; &A+4, &A.curve);                             // 0x73410b
        goto CHECK;                                                            // 0x734110
    }
    demand_0x6c6f50(nd, frLink);     /* axis of frLink: g.demand(+0x18) = 1 */  // 0x734217
    blocked = 0;                                                               // 0x73422d (byte S+0x74)
    turn = turnType_0x6cbe20(nd, frLink, toLink);                /* ret 0xc */  // 0x734235
    if (turn != 3) goto LIGHT;                                                 // 0x73423a, 0x73423d → 0x7343bf
    // ---- right turn on red, two cross approaches 0x734243..0x7343b9 ---------
    cross[0] = cross[1] = -1;                                                  // 0x734251, 0x734255
    crossApproaches_0x6c7170(nd, frLink, cross);   /* ret 0xc */               // 0x73425f
    for (i = 0; i < 2; i++) {                                                  // 0x734264, 0x7343ad..0x7343b9
        c = cross[i];  cl = c>>1;  d = (~c)&1;                                 // 0x734270..0x73427e
        if (cl == -1) continue;                                                // 0x734281, 0x734284
        bi = cl*4 + d;  vec = [veh+0x22c] + bi*16;      /* box cl, dir d: car entries */ // 0x73428a..0x73429a
        for (b = vec.begin; b != vec.end; b += 20) {                            // 0x73429d..0x7342e9
            if (b.transIdx < 0) continue;                                      // 0x7342b1, 0x7342b8
            B = agentMap.find(&b.transIdx);             /* 0x728e30, ecx=veh+0x1d0, ret 4 */ // 0x7342c1
            if ((int16)B[+0x1ca] == (toLink*2 | toDir)) { blocked = 1; goto NEXT_I; } // 0x7342c6..0x7342da → 0x73439d
        }
        if (blocked) continue;                          /* carries over from i = 0 */ // 0x7342eb, 0x7342f0
        lst = [veh+0x22c] + (bi+2)*16;                  /* box cl, intent int list of dir d */ // 0x7342f6..0x734309
        for (j = 0; j < lst.size/4; j++)                                       // 0x73430b..0x73433a
            if (lst[j] == (toLink*2 | toDir)) { blocked = 1; goto NEXT_I; }    // 0x734330, 0x734332 → 0x73439d
        // RTOR release
        A.flags &= ~b7;  fl = A.flags;                                         // 0x734343, 0x73434a
        if (crossed_0x71f7f0(link, dir, newPos, (int8)A.lane)) {   /* edx kept */ // 0x734362
            shiftLegs_0x720e00(A);                                             // 0x73436e
            junctionEnter_0x731ec0(e, A, link, dir, &newPos, &removed, &out18, 0.0f); // 0x734396
        } else
            A.flags = fl | b9;                                                 // 0x7343a4, 0x7343aa
    NEXT_I: ;                                                                  // 0x7343ad
    }
LIGHT:                                                                         // 0x7343bf
    if (!(A.flags & b7)) goto CHECK;                    /* released by RTOR */ // 0x7343bf..0x7343c7
    if (!mustStop_0x6c74a0(nd, frLink)) {               /* green */            // 0x7343dd, 0x7343e4
        A.flags &= ~b7;                                                        // 0x7343e6
        goto XTEST;                                                            // 0x7343ed → 0x733f34
    }
    // ---- gap-out scan, red: 0x7343f2..0x734511 ------------------------------
    cross2[0] = cross2[1] = -1;  busy = 0;                                     // 0x7343f9, 0x7343fd, 0x73440e
    crossApproaches_0x6c7170(nd, frLink, cross2);                              // 0x734416
    for (c in cross2[0], cross2[1]) {                   /* unrolled */          // 0x73441b / 0x734486
        cl = c>>1;  d = (~c)&1;  if (cl == -1) continue;                       // 0x73442a / 0x734493
        if (!empty([veh+0x110] + cl*0x38 + 0x18 + d*0x10)) busy = 1;  /* link cl, dir d cars */ // 0x73443e..0x73444f / 0x7344aa..0x7344bb
        if (!empty([veh+0x22c] + (cl*4+d)*16))           busy = 1;  /* box cars */   // 0x734454..0x73446d / 0x7344c0..0x7344d8
        if (!empty([veh+0x22c] + (cl*4+d+2)*16))         busy = 1;  /* box intents */ // 0x734472..0x734481 / 0x7344dd..0x7344eb (2nd: jne CHECK)
    }
    if (busy) goto CHECK;                                                      // 0x7344f1, 0x7344f6
    gapOut_0x6c6c80(nd, frLink);                                               // 0x73450c
    goto CHECK;                                                                // 0x734511
```

**Callees outside scope** [V bodies]:
- `demand 0x6c6f50(nd, link)`, `ret 8`: finds the axis `a` with `link` in `{g+0, g+4}` and sets `R[+0xac + 0x20a] = 1` (the demand byte). It is idempotent, and is called on every C visit of a bit-7 car (and once from setWait).
- `turnType 0x6cbe20(nd, fromLink, toLink)`, `ret 0xc`: a per-turn table at `geom+0xe4`, keyed by the pair.
  - It returns 3 when entry`+0xc == 0xe816f049`, 2 when `== 0x3eb432`, otherwise 1, and 0 when the pair is not found. Another path, through `0x6c5a10`, handles nodes absent from map `geom+0x40`.
  - 2 = left or U (SPEC_COUNT §2, PHASE1). **3 = right turn [I]** (it is the only type that gets the red-light release).
- `crossApproaches 0x6c7170(nd, link, int* out)`, `ret 0xc`: writes the leg code (entry`+0`) of every approach entry on the **other** axis.
  - There is no bound on the count; the caller gives 2 slots. A node with more than two cross approach entries would overrun `S+0x60` / `S+0x58` [V code; I that it cannot happen].
- `gapOut 0x6c6c80(nd, link)`, `ret 8`: for our axis `g` and the other axis `o`:
  - if `g.state == 0` (red) and `o.box(+0x1b) == 0` and `o.state == 2`, it sets `g.demand = 1`;
  - and if also `o.green − o.timer > 1.0` (`0xd84cdc`), it sets `o.timer = 0`, which ends the cross green.
- `0x728e30`: agent lookup by `transIdx` (the map at `veh+0x1d0`).
- `B[+0x1ca]`: the box car's exit leg, written by `shiftLegs 0x720e00` (`PSEUDO_CAR_STEP` §2: `+0x1ca = nextLeg`).
- Box layout `[veh+0x22c] + box·0x40`: car vectors at `+0` / `+0x10` (dir 0/1) and intent int lists at `+0x20` / `+0x30` [V, phase0 container table].

**Reads:**
- own car: `flags`, legs, `lane`, `e.pos`;
- junction: ctype, the turn table, the cross approach list, the light state / timer / green, the pedestrian counter (through `mustStop`);
- other cars: the `+0x1ca` exit leg of every car in the cross approaches' boxes; whether any car is on the cross links, in their boxes or in their intent lists (gap-out: presence only, any lane, any distance).
- No RNG (except `leg(12)`).

**Writes:**
- own car: bit 7 cleared (no junction / green / RTOR); bits 7 and 9 cleared plus a new wait bit (type changed); bit 9 (XTEST or RTOR); `newPos` through `junctionEnter`;
- junction: our axis demand byte (always); our demand and the cross timer (gap-out).

**Findings [V]:**
1. **The right-turn-on-red scan runs before the light test, and never reads the light.**
   - A turn-type-3 car is released by the RTOR path whenever no box car of a cross approach has our exit leg as `+0x1ca` and no cross intent list holds our exit leg. That holds on green as well as on red.
   - Only a blocked right turner reaches `LIGHT`.
   - It does not read pedestrians (`+0x4c[0]`) or cross cars still on their links.
2. **The RTOR loop can release twice in one C call.**
   - `blocked` is set only on a hit and is never reset between `i = 0` and `i = 1`.
   - Bit 7 is not re-tested inside the loop.
   - So when both cross approaches are clear, the release body runs twice. The second run calls `crossed()` with the `newPos` that the first `junctionEnter` may have changed, and can call `shiftLegs` + `junctionEnter` a second time [V code; I effect]. The phase0 notes saw the double record (the "executing twice in one C call" note).
   - Conversely, a hit on `i = 0` skips `i = 1`.
3. **Gap-out** runs only when the light says stop. Any car anywhere on either cross link (dir `d`), in its box or in its box intent list counts as busy.
4. The light state seen is the value at C's visit. The controller `0x6c65b0` runs elsewhere in the frame (PHASE1 §24.2).

---

### 5.4. Two-way path `0x733f91..0x734023` (inside ALLWAY)

**Entry:** bit 5 set, `ct(nd, frLink) == 3`, `leaderIdx == −1` and `xt = crossCtype(nd, frLink) != 3` [V `0x733e67`, `0x733eca`, `0x733efa`]. The frame is the ALLWAY frame (§1). Two slots are reused:
- `S+0x34` = `oLink`, overwriting `toLink`;
- `S+0x74` = the length of `oLink`, overwriting `frDir`.

`S+0x3c` holds the search budget.

```c
TWOWAY:                                                                        // 0x733f91
    if (!exitClear_0x72bd10(e, A, frLink, frDir)) goto HOLD;   /* no re-stamp */ // 0x733f9b, 0x733fa2 → 0x734029
    o = opposite_0x6c7030(nd, toLink);                         /* ret 8 */     // 0x733fb8
    if (o == -1) goto RELEASE;                                                 // 0x733fbf, 0x733fc2 → 0x733f2a
    budget = 200.0f;  S3c = budget;  S34 = oLink = o>>1;       /* 0xd22dd0 */  // 0x733fc8, 0x733fd9, 0x733fdd
    len = linkLen_0x6c67f0(oLink);  S74 = len;                 /* ret 4, st0 */ // 0x733fe3, 0x733fe8
    ln  = laneOn_0x720a60(A, e.transIdx, 0);                   /* ret 0xc */   // 0x733ff5
    r = upstream_0x72e6d0(e.transIdx, oLink, (~o)&1, ln, len, &budget, 1);     /* ret 0x1c */ // 0x733ffa..0x73401b
    if (r == -1) goto RELEASE;                                 /* nobody within 200 m */ // 0x734020, 0x734023 → 0x733f2a
HOLD:  newPos = e.pos;  goto CHECK;                                            // 0x734029..0x734033
```

**Callees** [V bodies]:
- `opposite 0x6c7030(nd, link)`, `ret 8`: for each axis (`ebp` = 0, then 0x20):
  - if `R[0x94+ebp] == link`, it returns the leg code of the approach entry on `R[0x98+ebp]`;
  - if `R[0x98+ebp] == link`, it returns the one on `R[0x94+ebp]`;
  - otherwise −1.
  - So it returns the approach **opposite the exit link on the same axis**: the traffic that runs straight into our exit [I meaning].
- `upstream 0x72e6d0(ownIdx, link, dir, lane, s_ref, float* budget, flag)`, `ret 0x1c` (SPEC_LATE_ADMISSION §K4):
  - scans `link`/`dir` from the front for cars in `lane` and blocks on the first with `s + H > s_ref` (`H = +0x164`, the h-dependent horizon);
  - then recurses upstream while `*budget > 0`, decrementing the caller's stack copy (the `.rdata` 200.0 is never written);
  - returns −1 when clear. Box cars are not searched.
- `laneOn 0x720a60(A, transIdx, 0)`: A's lane on leg 0 [I], passed as the lane to search.

**Reads:**
- own: legs, `transIdx`, lane;
- junction: our ctype, the cross ctype, the axis pairing;
- other cars: through exitClear (the exit), and through `0x72e6d0` (positions and horizons of cars up to 200 m upstream on the opposing approach, same lane).
- No light, no RNG.

**Writes:** none of its own. Release: bit 5 cleared (`0x733f30`), then XTEST. Hold: `newPos = e.pos` only. No ticket re-stamp [V].

**Observations [I]:**
- Only the approach opposite the exit is checked, in the car's own lane. Traffic on the main road that crosses the car's path without entering its exit is not checked here. It is left to exitClear and to the later bit-9 gating.
- If the turn is straight across the minor axis, `opposite(toLink)` returns the car's own approach. The search then runs on its own link behind it, with `s_ref = len`.

---

### 5.5. Decision points in these blocks

| Address | Test | Reads | Writes on the branch | Tag |
|---|---|---|---|---|
| `0x733d91` | `flags & b5` → ALLWAY | own flags | — | [V] |
| `0x734040` | `flags & b6` → YIELD | own flags | — | [V] |
| `0x734144` | `flags & b7` → SIGNAL, else link move | own flags | — | [V] |
| `0x733da4` / `0x73405d` / `0x734161` | `juncLeg(A) == −1` | own legs `+0x9c`, node "is junction" `0x6c79b0` | clear own bit; ALLWAY `e.next = 0.0`, YIELD/SIGNAL `e.next = e.pos` | [V] |
| `0x733e12` / `0x734073` / `0x73417a` | `leg(k+1)` with `k == 11` → PickNext | path, LCG on a tie | LCG state | [V path] |
| `0x733e67` | ctype ≠ 3 | junction approach `+8` | clear b5, b9; setWait (new bit, maybe ticket/demand); curve; ALLWAY `e.next = 0.0` | [V]; effect [I] |
| `0x7340c7` | ctype ≠ 1 | same | clear b6, b9; setWait; curve | [V] |
| `0x7341d7` | ctype ≠ 5 | same | clear b7, b9; setWait; curve | [V] |
| `0x733ed1` | `leaderIdx(+0x1c0) != −1` | own `+0x1c0` | ticket re-stamp `+0x1ce`, `[0xfe5cdc]++`; hold | [V] |
| `0x733efa` | cross ctype ≠ 3 → two-way | cross axis approach `+8` (`0x6c7360`) | — | [V]; meaning [I] |
| `0x733f11` | exitClear (all-way) | exit link, other cars (`0x72bd10`) | fail: re-stamp, hold | [V] |
| `0x733f24` | `0x72c3a0` all-way grant | other bit-5/9 cars, tickets, box cars | fail: hold (no re-stamp); pass: clear b5 → XTEST | [V] |
| `0x733fa2` | exitClear (two-way) | exit link, other cars | fail: hold | [V] |
| `0x733fc2` | opposing approach `== −1` | axis pairing (`0x6c7030`) | release (clear b5 → XTEST) | [V] |
| `0x734023` | upstream search `== −1` | cars ≤ 200 m upstream on the opposing approach, own lane, their `+0x164` | release / hold | [V]; scope [I] |
| `0x734122` | `mustStop(nd, frLink)` (yield) | pedestrian counter `+0x4c[0]` | pass: clear b6 → XTEST | [V] |
| `0x734217` | (no branch) demand | — | our axis demand byte = 1 | [V] |
| `0x73423d` | `turnType == 3` → RTOR scan | turn table `geom+0xe4` | — | [V]; "right" [I] |
| `0x734284` | `cross[i] == −1` | `0x6c7170` output | skip approach | [V] |
| `0x7342da` | box car with `+0x1ca == toLeg` | other cars' exit legs, cross box | `blocked = 1` | [V] |
| `0x7342f0` | `blocked` (carries over) | local | skip approach | [V] |
| `0x734332` | intent list contains `toLeg` | cross box intent list | `blocked = 1` | [V] |
| `0x734369` / `0x733f5a` | `crossed(link, dir, newPos, lane)` | own `newPos`, lane, stop geometry | box entry (`0x720e00`, `0x731ec0`) or `flags |= b9` | [V] |
| `0x7343c7` | bit 7 still set after RTOR | own flags | — | [V] |
| `0x7343e4` | `mustStop` (signal) | light state `g+0x14`, timer, green, `+0x4c[0]` | green: clear b7 → XTEST | [V] |
| `0x73444d`, `0x73446b`, `0x73447f`, `0x7344b9`, `0x7344d6`, `0x7344eb` | cross link / box / intent list non-empty | other cars' presence (any lane) | `busy = 1` | [V] |
| `0x7344f6` | `busy` | local | not busy: gap-out (our demand, maybe the cross timer = 0) | [V] |
| inside `0x6c6c80` | `g.state == 0 && o.box == 0 && o.state == 2`; `o.green − o.timer > 1.0` | light record | demand; `o.timer = 0` | [V] |

---

### 5.6. Cross-check with Ghidra 12.2 (`g_0x7339e0.c` and the helpers)

#### 5.6.1 Where the two agree {B}
**Pass C, all four blocks:**
- the block order: bit 10 / 17 / 22, then 5, 6, 7 (`g_0x7339e0.c` lines ~243–250);
- the `juncLeg == −1` exits with masks `0xffffffdf`, `0xffffffbf`, `0xffffff7f`;
- the ctype comparisons 3 / 1 / 5, with masks `0xfffffddf`, `0xfffffdbf`, `0xfffffd7f`, then `0x71dc10` and the shared `boxPrep` + `buildCurve` tail (`LAB_007340f3`);
- `0x6c7360`;
- `ppppfVar3[0x70] == −1`, which is `A+0x1c0`;
- `xt == 3`;
- exitClear → `LAB_00733ed3` (re-stamp `+0x1ce = _DAT_00fe5cdc`, `++`);
- `0x72c3a0` → `LAB_00733f2a`, else `LAB_00734029`;
- the two-way chain (`0x6c7030 != −1` → `_DAT_00d22dd0` = 200.0 → `0x6c67f0` → `0x720a60` → `0x72e6d0 != −1` → `LAB_00734029`);
- XTEST (`0x71f7f0`, then `extraout_EDX | 0x200` or `0x720e00` + `0x731ec0`);
- the YIELD `0x6c74a0 == 0` → clear bit 6 → XTEST;
- SIGNAL:
  - `0x6c6f50`; `blocked` (`param_4` low byte) set to 0; `0x6cbe20 == 3`;
  - the `0x6c7170` loop with `i` (`pppfStack_30`) exiting at `1 < i`;
  - the box scan `*(short*)(B+0x1ca) == toLink*2 | toDir` → `LAB_0073439d` (`blocked = 1`);
  - `if ((char)param_4 == 0)` → the intent scan → the RTOR release. Ghidra also shows `blocked` never reset inside the loop, which confirms §3 finding 2;
  - `LAB_007343bf` bit-7 test → `0x6c74a0` → clear bit 7 → `LAB_00733f34`;
  - the unrolled gap-out with the final `goto LAB_00734987`, then `0x6c6c80` when `blocked == 0`.

**Helpers (§0.2, §0.3, §2, §3, §4):** Ghidra's C agrees with my reading of `0x71dc10` (switch 1/3/4/5), `0x6c7360`, `0x6c7030`, `0x6c7170` (the output is unbounded), `0x6c74a0` (the cases 1 / 3 / 5–6, the 1.75 defaults, the half-green rule), `0x6c6c80`, `0x6c6f50` and `0x720d90` (12-leg cap). It also shows the PickNext path in `0x71e1e0` for `k >= 12`.

#### 5.6.2 Where they disagree (all {C} is right)
| # | Place | Ghidra says | Capstone listing says | Which is right, and why |
|---|---|---|---|---|
| D1 | every call in the blocks, e.g. `0x733e9a` boxPrep, `0x733ec5` `0x6c7360` | `func_0x00722cf0(ppppfVar15, ppppfStack_20, 0, unaff_ESI & 1, ppppfVar14)` (5 args, wrong order, a spurious 0); `int FUN_006c7360(undefined1 param_1)` (1 arg); most calls are shown with no arguments | `boxPrep(frLink, frDir, toLink, toDir, e, A, 0)`: 7 pushes, `ret 0x1c`; `0x6c7360(nd, frLink)`: 2 pushes, `ret 8` | **Capstone.** The headless run has no auto-analysis and no callee signatures, so Ghidra cannot match the pushes to parameters. The push order and each callee's own `ret N` (`a1_rng.py`) settle it. |
| D2 | `newPos [S+0x10]` | named `unaff_EBP` at `0x733d50` (`= 0`), YIELD `0x73404d` and SIGNAL `0x734151` (`= *e`); but `ppppfStack_54` at the ALLWAY stores `0x733f2a` / `0x733ed3` / `0x734029` and as the `newPos` argument of XTEST `0x733f3b` and RTOR `0x73434d`. Ghidra therefore implies that YIELD's and SIGNAL's pre-load is not the value XTEST reads | one slot, `S+0x10`, at all these sites (depth 0 at each, from the pushes and `ret` sizes) | **Capstone.** Ghidra does not know that the unsigned callees pop their arguments (`0x720d90` `ret 4`, `0x6c72e0` `ret 8`, `0x71e1e0` `ret 0xc`, …), so its `esp` model drifts after each such call. The stores before the first call (YIELD / SIGNAL pre-load) land on one name and the stores after several calls on another. The same instruction form (`[esp+0x10]` at depth 0) is used at every site. |
| D3 | two-way `0x733fe8` (`fstp [esp+0x74]`, the length of `oLink`) | `param_3 = (float)fVar17;` (the `dir` argument slot, `S+0x70`) | `S+0x74` (the iterator / `vec` slot) | **Capstone.** `0x6c67f0` ends in `ret 4`, so after `push eax; call` the depth is 0 and `[esp+0x74]` is `S+0x74`. Ghidra keeps the pushed argument on its stack model (off by 4). This matters: if Ghidra were right, `dir` would hold a float length when XTEST reads `[S+0x70]` at `0x733f3f`. |
| D4 | two-way budget | stores 200.0 to `uStack_28` but passes `&ppppfStack_38` as the budget pointer (two different slots) | both are `S+0x3c` (`0x733fdd` store at depth 4; `0x734000` `lea [esp+0x40]` at depth 4) | **Capstone.** Ghidra is inconsistent within its own output (same drift as D2). |
| D5 | `0x71e1e0` loop bound | `if (param_1 < 0) return −1;` on the agent pointer | `0x71e229..0x71e23b` tests `k − 12` (`[esp+0x1c]` after 4 pushes = argument 3) | **Capstone.** After the indirect `call edx` (`0x71e21a`, unknown purge) Ghidra renames the stack argument. The decision ("`k < 12` → stored leg, else PickNext `k − 11` times") is unchanged. |
| D6 | helper arguments (`0x6c74a0`, `0x6c6c80`, `0x6c6f50`, `0x6c7360`, `0x6c7030`, `0x6c7170`) | the link argument appears as `unaff_retaddr` / `in_stack_00000018`; the node-map result as `unaff_EBP` / `&param_1` | link = argument 2, node = argument 1 (map lookup `0x9072c0` with an out-pointer) | **Capstone** for the names. There is **no semantic disagreement**: the same fields are compared, and the cases and return values agree. |

**No disagreement exists on any branch, condition, bit mask, constant or callee address** in `0x733d97..0x734511`.

**The §1 finding `newPos = 0.0`** on the ALLWAY `k == −1` and `ct != 3` exits stands on the capstone trace. Ghidra also shows no store to either of its `newPos` names on those two paths. Because of D2 that is consistent but weak support, not an independent proof.

### 5.7 Coverage (A1)
- **Complete [V]:** all four blocks, every branch and call, with arguments from the push order and stack depth, and the `ret` sizes checked.
- **Callees named, not expanded:** `0x72bd10`, `0x72c3a0`, `0x72e6d0`, `0x731ec0`, `0x71f7f0`, `0x720e00`, `0x722cf0`, `0x6c68e0`, `0x6cbe20` (its `0x6c5a10` branch), `0x6c79b0`.
- **Open [I]:**
  - turn type 3 = right;
  - `+0x4c[0]` = pedestrians;
  - `(~c)&1` = the inbound direction of a cross approach;
  - the real effect of `e.next = 0.0` on the two ALLWAY exits;
  - the effect of a double RTOR box entry;
  - whether a node can have more than two cross approach entries (overrun of `cross[2]`).


## 6. Q22 / A2: the junction-box side of the car step: BOXMOVE, A′/C′, JunctionEnter, EnterLink, the leftover path

*Inside §6, a bare reference §0–§9 means §6.0–§6.9 of this file; other documents are named (Q10 = this file's §1–§4).*

In this file's notation (Notation section, frames `S`, helper names, `bN` = bit N of `A.flags`).

### 6.S Source and tools (A2)

- **Image:** `image_mem.bin` only (base `0x400000`, `.text` decrypted). No process access, no build.
- **Tool 1, capstone 5.0.7** (Python, idle priority): `a2_dis.py` (linear listing, with float constants resolved) and `a2_callers.py` (every `E8`/`E9` to a target). Listings (local scratch folder `re_junction`, not in the repo):
  - `a2_734830.txt` (BOXMOVE plus C's tail, to `0x734aab`), `a2_7339e0.txt` (C), `a2_735300.txt` (A), `a2_736080.txt` (the frame);
  - `a2_731ec0.txt`, `a2_72e4e0.txt`, `a2_72acd0.txt`, `a2_72ac60.txt`;
  - `a2_730fb0.txt` (look-ahead), `a2_7270f0.txt` + `a2_tmp.txt` (vector insert), `a2_720e00.txt`, `a2_720e90.txt`, `a2_720d90.txt`, `a2_6cb190.txt`, `a2_6c7830.txt`, `a2_727b80.txt`, `a2_731dc0h.txt`;
  - callers: `a2_callers_out.txt`, `a2_callers2_out.txt`.
- **Tool 2, Ghidra 12.2 decompiler**, headless (a local headless wrapper, portable Ghidra 12.2 + JDK 25, no auto-analysis). It was allowed mid-task by the parent and used only to cross-check. Outputs: `g_0x7339e0.c`, `g_0x734830.c`, `g_0x735300.c`, `g_0x731ec0.c`, `g_0x72e4e0.c`, `g_0x72acd0.c`, `g_0x7270f0.c`, `g_0x720e00.c`, `g_0x720e90.c`, `g_0x720d90.c`, `g_0x730fb0.c`, `g_0x736080.c`, `g_0x7221d0.c`.

**Marks.**
- `[V]` = read at the address given. `[I]` = inferred.
- After `[V]`, the source of the statement:
  - `·CG` = capstone and Ghidra agree;
  - `·C≠G` = capstone, where Ghidra's output exists and **disagrees**. Each case is listed in §8, and capstone is right in each;
  - `·C` = capstone only, **not cross-checked with Ghidra**. Either no Ghidra output covers the statement (e.g. `0x731dc0`, `0x72ba90`, `0x72b890`), or that statement's text was not compared.

  Argument lists are always from capstone push sequences. Ghidra's argument lists were compared only where marked `·CG`.

  **Ghidra was used for part of this pass only.** Every Ghidra comparison here uses the `g_*.c` files written in that part. No further Ghidra or Java run was made.
- Names in *italics* come from phase0_notes §27/§28: ShiftRefill `0x7295e0`, FullReplan `0x7294b0`, ReserveStops-caller `0x727b80`.

**Ghidra caveat (the cause of every §8 disagreement):**
- With no analysis and no callee signatures, Ghidra treats every `thiscall` callee as popping nothing. Its stack depth after each call is therefore off by the callee's `ret N`.
- After the first call in a body, Ghidra's names for stack locals and out-pointers drift. Control flow, flag masks, field offsets and constants are unaffected.

> **Side effect on the shared Ghidra project:** my first the Ghidra wrapper call asked for `0x734830`. No function contained it in the un-analysed project, so `DecompileAt.java` **created `FUN_00734830`** (body `0x733a16..0x734aaf`), and the project was saved.
> - Since then, `0x7339e0` decompiles with its body cut at `0x73482f` (`g_0x7339e0.c` header).
> - Anyone decompiling C, or any address in `0x734830..0x734aaf`, gets the split pair. The parent should delete that function in the project, or re-import the image.

---

### 6.0 How the frame calls the box passes [V·CG]

`0x736080` (frame, `thiscall(veh)`), in order. `linkRec_i = [veh+0x110] + i·0x38`; `laneCount_i = [[veh+0xa8] + linkRec_i.0x14·32 + 4]`.

| # | site | callee | arguments | vector walked |
|---|---|---|---|---|
| 6 | `0x7360b7` | pre-pass `0x735d90` | — | box horizon, intents and walk for box cars (SPEC_MICRO_BOX §1.1) |
| 7 | `0x736135` | A `0x735300` | `(linkRec_i+0x18+dir·0x10, i, dir, laneCount_i)` | link `i`, dir 0/1, skipped if empty (`0x736126`) |
| **8** | **`0x7361c8`** | **A′ = A `0x735300`** | **`([veh+0x22c] + i·0x40 + dir·0x10, i, dir, laneCount_i)`** | box `i` (`i` = approach link), dir 0/1. Count = `([veh+0x230]−[veh+0x22c])>>6` (`0x73616b`). Skipped if empty (`0x7361b9`) |
| 9–11 | `0x7362c9` | lots `0x72f5f0` | | |
| 12 | `0x736381` | C `0x7339e0` | `(linkRec_i, i, dir, linkRec_i+0x18+dir·0x10)` | link |
| **13** | **`0x736406`** | **C′ = C `0x7339e0`** | **`(linkRec_i, i, dir, [veh+0x22c] + i·0x40 + dir·0x10)`** | box `i` |
| 14/15 | `0x7364df`, `0x7364f7` | lot integrators `0x72d3d0`, `0x72e970` | | |
| E / E′ | `0x736641`, `0x736711` | commit `0x72ae80` | | links, then boxes: `e.pos = e.next`, `e+8 = e+0xc` for `transIdx ≥ 0` (phase0 §36.15.x) |

- **A′ and C′ have no entry points of their own.** They are the same bodies, called with the box vector. Each box `i` is a 64-byte record of four `{begin,end,cap,?}` vectors. The frame walks only `+0x00` (dir 0) and `+0x10` (dir 1) [V `0x7361ce`, `0x73640c`]. `+0x20`/`+0x30` are not walked here [I: the walk's `boxIntents` push, §3 of PSEUDO].
- **A′ receives the box's approach `link`/`dir`,** so its slot init is `stopP(i, dir, l)` (`0x735346..0x7353a0`), the same as for link `i`.
- **C′ receives `linkRec_i`,** so its `laneTab` is the approach link's.

---

### 6.1 BOXMOVE `0x734830..0x734986` (inside C `0x7339e0`; frame `S`)

**Entry** [V·CG]: `0x733d67` (`b10`), `0x733d75` (`b17`) or `0x733d83` (`b22`) jumps here after `ds = h·v'` (`0x733d08`) and the optional `laneStep_0x71ef60` (`0x733d48`). `newPos = left = 0.0` (`0x733d50`, `0x733d56`).

Registers:
- `esi` = A, `ebx` = e, `edi` = veh, `ebp` = `&A.curve` (`0x734838`);
- `[S+0x10]` newPos, `[S+0x14]` left, `[S+0x18]` out18, `[S+0x1c]` rec, `[S+0x28]` ds;
- `[S+0x68]` removed, `[S+0x6c]` link, `[S+0x70]` dir.

```c
BOXMOVE:                                                                        // 0x734830
s = (float)(arcC(A.param, &A.curve, 0) + ds);   /* x87 fld/fadd */              // 0x734830, 0x734849 call 0x6c4f50 (thiscall geom=[veh+0xdc], ret 0xc), 0x73484e fadd [S+0x28]   [V·CG]
toParamC(s, &A.curve, 0, &newPos, &left);       /* thiscall geom, ret 0x14 */   // 0x734852..0x734869 call 0x6c5060   [V·C≠G: Ghidra names the two out-pointers wrongly, §8 D6]
if ((A.flags & b10) && (A.flags & (b20|b19)))                                   // 0x734873/0x734879 je, 0x73487d/0x734883, 0x734885/0x73488a   [V·CG]
    arrive_0x7221d0(A, e, rec, ds, &newPos, &left, &removed);   /* thiscall veh */ // 0x73488c..0x7348ac (pushes &removed, &left, &newPos, ds, rec, e, A)   [V·C≠G]
if (removed) goto REMOVE;                                                       // 0x7348b1 cmp [S+0x68],0 / 0x7348b6 jne 0x734931   [V·CG]
if (!(left > 0.0f)) goto TAIL;                  /* comiss / jbe */              // 0x7348b8..0x7348c5 → 0x73498e   [V·CG]
if (A.flags & b22) {                            /* LOTLEAVE2 */                 // 0x7348cb..0x7348d6 je 0x73495e   [V·CG]
    A.flags &= ~b22;                                                            // 0x7348e2/0x7348e7   [V·CG]
    n = vcall [veh+0x44]->vt[0x1f8](A.path[0]);  /* A.path[0] = *[A+0xcc] */    // 0x7348dc, 0x7348ea..0x7348f8   [V·CG]
    if (*n == -1) goto CHECK;                   /* car stays; b22 already cleared */ // 0x7348fc/0x734900 je 0x734987   [V·CG]
    if (A.flags & b10) { claimRelease_0x720e90(A); A.flags &= ~b10; }           // 0x734906..0x73490f, 0x734914, 0x734919   [V·CG]
    vcall veh->vt[0x118](e.transIdx, n);        /* thiscall veh */              // 0x734920..0x73492f   [V·CG]
    goto REMOVE;                                                                // falls into 0x734931   [V·CG]
}
enterLink_0x72e4e0(e, A, &removed, &out18, &newPos, left);  /* §4; thiscall veh, ret 0x18 */ // 0x73495e..0x734979   [V·C≠G: Ghidra drops these args]
left = 0.0f;                                                                    // 0x73497e/0x734981   [V·CG]
CHECK:  if (removed) goto REMOVE;                                               // 0x734987/0x73498c   [V·C≠G: see §8 D6]
TAIL:                                                                           // 0x73498e
if (rec.trip58 > rec.limit0) {                  /* [rec+0x58] > [rec+0] */      // 0x734992..0x73499a jbe 0x734a0d   [V·CG]
    if (!cdecl_0xc27a70(e.transIdx, [veh+0x44], rec, &S50, &S4c)) goto REMOVE;  // 0x73499c..0x7349b9 (add esp,0x14); LCG 0x929010 inside (phase0 l.1986)   [V·CG]
    A.dw58 = 0;                                                                 // 0x7349d4   [V·CG]
    tripReplan_0x72ac60(rec, A, e, link, dir, 1);  /* thiscall veh, ret 0x18 */ // 0x7349bf..0x7349db   [V·CG]
    if (!0x71da90(A)) { vcall [veh+0x44]->vt[0x1ec](e.transIdx); goto REMOVE; } // 0x7349e3/0x7349ea, 0x7349ec..0x7349fd   [V·CG]
    if (removed) goto REMOVE;                                                   // 0x734a02/0x734a07   [V·CG]
}
if (left > 0.0f) {                                                              // 0x734a0d..0x734a1a   [V·CG]
    advance_0x72acd0(e, A, &removed, &out18, &newPos, link, dir, left);  /* §5 */ // 0x734a1c..0x734a41   [V·CG]
    if (removed) goto REMOVE;                                                   // 0x734a46/0x734a4b   [V·CG]
}
if (A.flags & b10)            { A.param = newPos;  e.next = newPos; }           // 0x734a56/0x734a5c, 0x734a64, 0x734a72   [V·CG]
else if (A.flags & (b17|b22)) { A.param = newPos; }                             // 0x734a7e..0x734a8b, 0x734aa3   [V·CG]
else                          { e.next  = newPos; }                             // 0x734a93   [V·CG]
continue;                                                                       // 0x734943   [V·CG]
REMOVE: rec.slot38 = out18;  e.transIdx = -1;  continue;                        // 0x734931..0x734940   [V·CG]
```

**End of BOXMOVE.** The box-specific code is `0x734830..0x734986`. From `0x73498e` it shares C's `TAIL` / position store / `REMOVE` (`0x73498e..0x734aab`); C returns at `0x73495b` (`ret 0x10`). The next function starts at `0x734ab0` [V·C].

**Notes:**
- **Correction to PSEUDO_CAR_STEP §2, line `enterLinkNext_0x72acd0(e, A, &removed, &left, &newPos, link, dir, left)`.** The fourth argument is **`&out18`**, not `&left`.
  - `0x734a33 lea eax,[esp+0x28]` runs after four pushes, so it is `S+0x18` [V·CG; Ghidra: `&param_5`, the same slot it uses as out18 in `REMOVE`].
  - So `0x72acd0` can write `rec.slot38` through `out18`. It cannot change C's `left`.
- **Box/curve cars reach `TAIL` with `left` = 0** after the exit (`0x734981`). So `0x72acd0` at `0x734a41` runs for them only if `left > 0` on the `left ≤ 0` path, which is impossible. **For `b10` cars, `0x72acd0` is reached only from inside `0x72e4e0` (§4)** [V].
- **`b17`/`b22` cars use the same mover.** `arrive` is `b10`-only (`0x734879`). With `b17` and leftover, they also leave through `0x72e4e0` [V].
- **No read of `h` here except `ds`** (computed before, at `0x733d08`) [V·C, as Q14 §3].
- **Random numbers:** only `0xc27a70` (trip-timeout path) draws from the LCG [phase0 l.1986]. ShiftRefill / FullReplan inside `0x72e4e0` / `0x72acd0` can draw on PickNext ties (phase0 l.301) [I].

---

### 6.2 A′: A `0x735300` on a box vector: what differs [V unless marked]

Every car in a box vector has `b10` [V: the only box-vector insert is `0x7323d4`, after `0x731fc2` sets `b10`]. The exception: a car whose `b10` was cleared while it stayed in the vector (the §4 duplicate-insert edge, [I] rare). The A body is the same code. It differs only at its `b10` tests and inside callees:

| site | test | effect for a box car | source |
|---|---|---|---|
| `0x73552c..0x735534` | `b10` | **always the look-ahead** `0x730fb0(e, A, lane, link=i, dir, &A.leaderIdx)` at `0x735547`, never `0x71f170` | [V·CG] (`g_0x735300.c` l.80) |
| `0x735a8a..0x735a90` | `b10` | forced brake (`b15`/`b16` → `b0`) skipped | [V·CG] (l.267) |
| laneTry `0x731dc0`: `0x731dd0 test eax,0x14237ea; jne 0x731eb2` | mask includes `b10` | every lane-change try returns 0 | [V·C] |
| slot write `0x735ce1..0x735d62` | none | runs for box cars. It is dead for them, because no box car reads slots (`0x735534` bypasses `0x73554e`) | [V·C] |

Consequences:
- **Binding.** `gLead` comes from the look-ahead. `gLine = A.lineD` is written by the pre-pass box walk (`0x735f61` → walk `0x72fbc0`, box branch `0x72fc5c`, PSEUDO §3). `gMerge` and `gRes` (`0x727e50`, with its own `b10` test at `0x727ee6`) are as for link cars.
- **Lane tries.** On a leader bind with a lane-change motive, `0x735775` still sets `A.lc |= 0x40` after a failed left try [V·C].
- **Free branch.** `laneTry` returns 0, so it always takes `0x735a6b` (clear `b0,b2,b4,b18–20`, `brake = 0`) [V·C].

#### 6.2.1 What the look-ahead does for a box car (head of `0x730fb0`) [V·C, structure ·CG]

Signature: `__thiscall(veh; e, A, lane, link, dir, int* leaderIdx)`, `ret 0x18`, returns `st0`. Frame after `sub 0x88` + 4 pushes: `e` `[+0x9c]`, `A` `[+0xa0]`, `lane` `[+0xa4]`, `link` `[+0xa8]`, `dir` `[+0xac]`, `leaderIdx` `[+0xb0]`.

```c
R = A.H;                                                                        // 0x730fc9   [V·CG]
if ((A.flags & b2) && A.gap + G + A.len > A.H) R = A.gap + G + A.len;           // 0x730fc1..0x731001   [V·CG]
k = 1;  onCurve = 0;  built = 0;                                                // 0x730fe9, 0x731011, 0x73123d   [V·C]
if (A.flags & b10) {                                                            // 0x73100c/0x73101f   [V·CG]
    start = A.param;                                                            // 0x731021, 0x73102f   [V·CG]
    toParamC((float)(arcC(start, &A.curve, 0) + R), &A.curve, 0, &reachU, &rest); // 0x731043, 0x731048, 0x731063   [V·CG]
    onCurve = 1;                                                                // 0x73103e (byte [+0x13])   [V·CG]
    /* link, dir stay = the approach (A′'s i, dir) */                           // 0x731068, 0x73106f   [V·C]
}                                                         /* b17 / link branches: 0x73107b.., not box */
acc = -(G + A.len);                                                             // 0x731189..0x7311a4   [V·CG]
save A+4..A+0x30 to locals;  kLane = k - 1;                                     // 0x7311aa..0x73124b   [V·CG]
LOOP:                                                                           // 0x731270
if (onCurve) {
    exitLane = laneOn(A, e.transIdx, kLane);                                    // 0x73129d   [V·C]
    nl = leg(A, e.transIdx, k);                                                 // 0x7312d5   [V·C]
    B  = boxLeader_0x72ba90(e.transIdx, lane, exitLane, link, dir, nl, start, reachU, &uB, &rearB); // 0x7312f7   [V·C]
    *leaderIdx = B;                                                             // 0x731303   [V·CG]
    if (B != -1) { gap = (arcC(uB, &A.curve, 0) - arcC(start, &A.curve, 0)) + (rearB + acc); goto OUT; } // 0x73130e..0x731356   [V·CG: both arcC calls and the add; operand names ·C]
} else {
    B = linkTail_0x72b890(e.transIdx, lane?, link, dir, start, reachU, &uB, &rearB); // 0x73138e   [V·C; arg roles I]
    *leaderIdx = B;  if (B != -1) goto 0x731d79;                                // 0x73139a, 0x73139f   [V·CG]
}
/* no leader: walk on (next leg, special-link test 0x6cb190, curve builds 0x722cf0/0x6c68e0 at 0x731622/0x73163f
   with onCurve = built = 1 at 0x7315cc/0x7315d1), loop back to 0x731260; not expanded here */  // 0x7313a5..0x731853   [V·C outline]
gap = FLT_MAX;                                                                  // 0x731855..0x731864   [V·CG]
OUT: if (built && (A.flags & (b10|b22|b17))) { restore A+4..A+0x30; buildCurve_0x6c68e0(&A+4, &A.curve); } // 0x73186a..0x73193a   [V·C; Ghidra drops it, §8 D7]
return gap;                                                                     // 0x73193f fld, ret 0x18   [V·CG]
```

- The box car's leader is a box car of the **same approach vector** (`link=i`, `dir`) whose next leg equals `nl = leg(A, idx, 1)`, the exit [V via Q20 filters]. Its param is mapped onto **A's own** curve: `arcC(uB, &A.curve)` [V·C].
- If none is in `(start, reachU]`, the walk goes on, and `0x72b890` is used once the probe is off the curve [V·C outline; detail as Q14 §1.2, Q20].

---

### 6.3 C′: C `0x7339e0` on a box vector: what differs [V unless marked]

| site | test | effect for a box car | source |
|---|---|---|---|
| `0x733a1a..0x733a2f` | `e.pos != e.next` → skip | A car that entered the box **this step** has `e.pos = u₀`, `e.next = (float)dir` (`0x7323bf`, `0x7323c2`), so C′ skips it. The commit E′ (`0x736711`) then sets `e.pos = e.next = dir`, and C′ steps it next step from `A.param`. A car with `u₀ == dir` exactly would be stepped at once [I] | [V·CG] |
| `0x733a7f..0x733a8d` | stuck: `b10` | `stuckT = 5.0` (`0x733a82`), **no replan** | [V·CG] (l.86) |
| `0x733ada` | — | `vUpdate_0x71db30` is identical (R1 site) | [V·C] |
| `0x733ae3..0x733cd6` | snap / wait-bit block | **Reachable for a box car:** `b0`, `v' ≤ 0.5`, `b4`, `gap < 0.5`, `juncLeg_0x720d90(A) != -1`, `fr != to`. Then:<br>• `A.nextParam` is rewritten (`0x733c4c`) and `b17` cleared (`0x733c42`);<br>• `b9 → b8` (`0x733c5c`);<br>• `setWait` is skipped for `b10` only (`0x733c66/0x733c6b → 0x733ca5`);<br>• **`boxPrep_0x722cf0(fr,to,…)` + `buildCurve_0x6c68e0` still run** (`0x733cbb`, `0x733cd1`).<br>For a box car `A.curLeg` is still the approach (legs shift only at exit, §4), so `fr`/`to` = approach/exit and the curve is rebuilt for the same movement [I: same bytes if lane, `+0x19c`, `e+8` are unchanged] | [V·CG] (l.188) |
| `0x733daf..0x733dfd` | `RESSTOP` (`b18`) | same as link cars | [V·C] |
| `0x733cda..0x733cfe` | `b8` and `mergeBlocked` | same | [V·C] |
| `0x733d26..0x733d48` | `b12/b13` → `laneStep_0x71ef60` | no `b10` guard. The box branch of JunctionEnter does not clear `b12/b13` (only the lot branch does, `0x732200`, and EnterLink, `0x72e4fd`). So a car that entered mid lane change runs `laneStep` in C′ [V code; I reachability] | [V·CG] |
| `0x733d67` | `b10` → BOXMOVE (§1) | | [V·CG] (l.246) |
| `0x734a56..0x734a72` | store | `A.param = e.next = newPos` | [V·CG] |

No crossing counter, stop-line crossing or release block (all-way / yield / signal) is reachable for a `b10` car: all of them sit after `0x733d67` [V·CG].

---

### 6.4 EnterLink (box/curve exit) `0x72e4e0(e, A, u8* removed, int* out18, float* newPos, float left)`, `__thiscall(veh)`, `ret 0x18`

**Callers** [V·C `a2_callers_out.txt`]:
- `0x734979` (BOXMOVE, `left > 0`, not `b22`);
- `0x732394` (JunctionEnter, when the box is crossed within the same call).

Frame after 4 pushes: `e [+0x14]`, `A [+0x18]` (`esi`), `removed [+0x1c]`, `out18 [+0x20]`, `newPos [+0x24]`, `left [+0x28]` (also used as `&left` out).

```c
if (A.flags & b10) {                                                            // 0x72e4e7..0x72e4f2   [V·CG]
    claimRelease_0x720e90(A);   /* +0x1c8/+0x1ca := -1, 0x6c7830(1,node,link) each, clears b14 */ // 0x72e4f5   [V·CG]
    A.flags &= ~(b12|b13);  A.f194 = 0.0f;                                      // 0x72e4fd, 0x72e504   [V·CG]
}
nl = (short)A.nextLeg >> 1;  nd = A.nextLeg & 1;                                // 0x72e50c..0x72e51f   [V·CG]
s = (float)(arc(A.nextParam, nl, nd) + left);              /* x87 */            // 0x72e513, 0x72e52c, 0x72e535   [V·CG]
toParam(s, nl, nd, newPos, &left);                         /* writes *newPos and left */ // 0x72e539..0x72e54b call 0x6c6860   [V·CG]
if (A.flags & b17) ln = A.lane;                                                 // 0x72e550..0x72e55a   [V·CG]
else { ln = laneOn(A, e.transIdx, 0);  A.lane2 = A.b1d1 = A.lane = ln; }        // 0x72e563..0x72e581   [V·CG]
e.f8 = e.fc = A.f19c + (float)ln;                                               // 0x72e587..0x72e5a6   [V·CG]
if (left > 0.0f) {                                         /* exit link too short */ // 0x72e59b..0x72e5b1   [V·CG]
    ShiftRefill_0x7295e0(A, e, nl, nd);                                         // 0x72e5b3..0x72e5b9   [V·CG]
    advance_0x72acd0(e, A, removed, out18, newPos, nl, nd, left);   /* §5 */    // 0x72e5be..0x72e5df   [V·C≠G]
    A.flags &= ~(b10|b17|b24);                                                  // 0x72e5e4   [V·CG]
    return;                                                                     // 0x72e5ef   [V·CG]
}
e.pos  = nd ? 1.0f : 0.0f;                   /* start of the exit link: marker */ // 0x72e5f2..0x72e602   [V·CG]
e.next = *newPos;                                                               // 0x72e606, 0x72e60b   [V·CG]
rec = recs + e.transIdx*0x5c;                                                   // 0x72e608..0x72e61d   [V·CG]
if (A.flags & b17) { vcall veh->vt[0x14c](A, rec);  FullReplan_0x7294b0(A, rec, e, nl, nd, 1); } // 0x72e617..0x72e645   [V·C≠G: Ghidra passes nd as rec, §8 D4]
else if (A.path.begin == A.path.end)  FullReplan_0x7294b0(A, rec, e, nl, nd, 1); // 0x72e64c..0x72e663   [V·CG]
else                                  ShiftRefill_0x7295e0(A, e, nl, nd);       // 0x72e66a..0x72e670   [V·CG]
if (vecInsert_0x7270f0(linkRec[nl]+0x18+nd·0x10, e, A, nl)) {                   // 0x72e675..0x72e6a1   [V·CG]
    *removed = 1;  *out18 = nl*2 | nd;                                          // 0x72e6a3..0x72e6b4   [V·C≠G]
}
A.flags &= ~(b10|b17|b24);                                                      // 0x72e6b6   [V·CG]
```

**Where control goes after:**
- `*removed = 1` makes the caller (C′ `0x734987`, or JunctionEnter's caller) run `REMOVE`: the box entry gets `transIdx = -1` and `rec.slot38 = nl*2|nd`.
- The car is now in the exit link's vector with `e.pos ≠ e.next`. Link pass #12 has already run, so nothing steps it again this step. E′ commits it [V·CG frame order; I "nothing else"].

**`vecInsert_0x7270f0(vec, entry, A, link)`, `__thiscall(veh)`, `ret 0x10`, returns `al`** [V·CG]:
- If `vec` already holds an entry with the same `transIdx`, it returns 0 and inserts nothing (`0x727107..0x727115`, `0x727229`).
- Otherwise, when `link != -1`: `A.flags` bit 27 = `T[link].u48 & 1` (else it clears bits 21 and 27) (`0x72713f..0x727153`). Then `0x83cba0(A, rec, link)` manages bit 29 / `A+0x60` / `rec+0x34` (`0x72716a..0x7271d9`).
- `push_back` the 20-byte entry, return 1 (`0x7271e5..0x727226`).
- With `link == -1`: it clears bit 27 only (`0x727128`).

If the insert fails (duplicate): `removed` stays 0, but `b10` is cleared. The car is then left in its old vector without `b10` [V code; I: should not occur].

---

### 6.5 Leftover `0x72acd0(e, A, u8* removed, int* out18, float* newPos, link, dir, float left)`, `__thiscall(veh)`, `ret 0x20`

**What the leftover is.** `left` is the distance a car's `ds` runs past the end of the piece it is on:
- the link end (the `toParam` overshoot in C's link move, `0x73454f`);
- or the exit link end after a box exit (`0x72e5df`).

**When it is reached** [V·C `a2_callers_out.txt`]:
- **`0x734a41`, C's `TAIL`:** a link car whose move ran past the link end without taking the crossing path. That means no `b3`/`b9`/`b24` (`0x734602`/`0x734610`/`0x73461e`), or the crossing tests failed. So it is the node where the walk saw no stop line (PSEUDO §3: `lineD` FLT_MAX, `b3` clear) [I: a node without a junction box, e.g. a link-to-link joint].
- **`0x72e5df`:** after a box exit whose exit link is shorter than the leftover.
- **`0x72d7d4`:** the lot pull-out integrator `0x72d3d0` [V caller; not expanded].

Frame after 5 pushes: `e [+0x18]`, `A [+0x1c]`, `removed [+0x20]`, `out18 [+0x24]`, `newPos [+0x28]`, `link [+0x2c]`, `dir [+0x30]`, `left [+0x34]`. Local `k [+0x10]` (the `push ecx` slot). Prev link/dir are kept swapped in the arg slots (`[+0x30]` = link, `[+0x2c]` = dir).

```c
k = 0;                                                                          // 0x72acea   [V·CG]
for (i = 0; i < 12; i++)                                  /* legs at A+0x9c, stride 4 */
    if ((short)A.leg[i] == (link*2 | dir)) { k = i + 1; break; }                // 0x72ace3..0x72ad06   [V·CG]
pL = link;  pD = dir;                                                           // 0x72ad17, 0x72ad1b   [V·CG]
if (!(left > 0.0f)) return;                                                     // 0x72ad0a..0x72ad1f   [V·CG]
do {                                                                            // 0x72ad30
    r = leg(A, e.transIdx, k);                                                  // 0x72ad3b..0x72ad40   [V·CG]
    if (r < 0) { left = 0.0f; }               /* path end: car stays at the end of its piece */ // 0x72ad47 → 0x72ad7c   [V·CG]
    else {
        L = r >> 1;  D = r & 1;  len = [[veh+0xa4]+0x90][L];   /* f32 per link */ // 0x72ad4f..0x72ad66   [V·CG]
        if (!(left > len)) {                    /* lands on L */                // 0x72ad69/0x72ad6c jbe 0x72ad9a   [V·CG]
            if (left > 0.0f && inMap40_0x6cb190(L)) {      /* special link */   // 0x72ad9a..0x72adb1   [V·CG]
                A.nextParam = (float)D;                                         // 0x72add9, 0x72ade0   [V·CG]
                junctionEnter_0x731ec0(e, A, pL, pD, newPos, removed, out18, left); // 0x72adb3..0x72ade8   [V·CG]
                return;                                                         // 0x72adf2   [V·CG]
            }
            toParam(left, L, D, &p, &rest);   /* p into the left slot, rest into [+0x2c], unused */ // 0x72adf5..0x72ae0f   [V·CG]
            e.pos = (float)D;  e.next = p;            /* marker: start of L, new pos */ // 0x72ae1a..0x72ae2d   [V·C≠G: Ghidra writes the wrong value, §8 D5]
            ShiftRefill_0x7295e0(A, e, L, D);                                   // 0x72ae14..0x72ae32   [V·C≠G]
            if (vecInsert_0x7270f0(linkRec[L]+0x18+D·0x10, e, A, L))            // 0x72ae37..0x72ae63   [V·C≠G]
                { *removed = 1;  *out18 = L*2 | D; }                            // 0x72ae65..0x72ae75   [V·C≠G]
            return;                                                             // 0x72ae7c   [V·CG]
        }
        left -= len;  pL = L;  pD = D;           /* whole link L skipped this step */ // 0x72ad6e..0x72ad76   [V·CG]
    }
    k++;                                                                        // 0x72ad7f   [V·CG]
} while (left > 0.0f);                                                          // 0x72ad83..0x72ad90   [V·CG]
return;                                                                         // 0x72ad97   [V·CG]
```

**What it decides:**
- **Path end (`r < 0`).** Nothing is written. The caller stores `newPos` as it was: the end of the current piece, since `toParam` clamps.
- **Leftover longer than a whole link (`left > len`).** That link is skipped. No node, light or box test runs for the skipped link's far end, and no vector holds the car on it [V].
- **Landing on a special link (`0x6cb190`).** JunctionEnter runs with the *previous* link (`pL`, `pD`) as the approach. `A.nextLeg` is **not** updated here: JunctionEnter reads `A.nextLeg` (`0x731ed1`) [V]. Whether `A.nextLeg >> 1 == L` holds at that point depends on how many links were skipped [I].
- **Ordinary landing.** The car moves to `L`'s vector at param `p`, with the marker `e.pos = D`.
- **`newPos` is never written** by `0x72acd0` itself, except through JunctionEnter. On the landing path the car is removed, so the stale `newPos` is not stored [V].
- **Reads:** own path legs, link lengths `[[veh+0xa4]+0x90]`, special-link map. **No light, no other car, no `h`, no RNG** in the body. ShiftRefill may draw (phase0 l.301) [I].

---

### 6.6 JunctionEnter `0x731ec0(e, A, link, dir, float* newPos, u8* removed, int* out18, float left)`, `__thiscall(veh)`, `ret 0x20`

**Callers** [V·C]:
- `0x733f87` (all-way release, `left = 0`);
- `0x734396` (signal release, `left = 0`);
- `0x7346c0` (`b24` U-turn path);
- `0x734769` (`b3|b9` with next link special);
- `0x734826` (ordinary crossing);
- `0x72ade8` (§5).

`link`/`dir` = the approach being left.

Frame after `sub 0x38` + 4 pushes: locals `[+0x10..+0x47]`; `e [+0x4c]`, `A [+0x50]` (`esi`), `link [+0x54]`, `dir [+0x58]`, `newPos [+0x5c]`, `removed [+0x60]`, `out18 [+0x64]`, `left [+0x68]`.

Arg slots reused as locals:
- `e`-slot: `stopP`, then the `done` byte;
- `A`-slot: `u` (lot) / `arc(newPos)` (box);
- `link`-slot: `stopP` (box);
- `dir`-slot: `rest` (box).

**It builds no curve** [V·CG: no call to `0x722cf0` / `0x6c68e0` in `0x731ec0..0x7323fa`]. It reads `A.curve` as built earlier by `boxPrep` + `buildCurve` in C, or as left by the probe (Q15 §2.3).

```c
A.flags &= ~(b9|b24);                                                           // 0x731eca (0xfefffdff)   [V·CG]
nl = (short)A.nextLeg >> 1;                                                     // 0x731ed1..0x731ee1   [V·CG]
if (inMap40_0x6cb190(nl)) {                         /* special (lot) link: try the lot branch */ // 0x731ee4/0x731eeb   [V·CG]
    geomLotPair_0x6cbd90(nl, (short)A.leg2 >> 1, &L1c, &L18);   /* A.leg2 = A+0xa4 */ // 0x731ef1..0x731f0c   [V·CG]
    X = 0x6c6570(L1c, L18);                         /* thiscall geom */         // 0x731f11..0x731f21   [V·C≠G: Ghidra args wrong, §8 D1]
    0x6cc400(&L2c, nl);                             /* fills L2c, L30 */        // 0x731f26..0x731f38   [V·CG]
    P = vcall [veh+0x44]->vt[0x8c](&L2c);                                       // 0x731f3d..0x731f4d   [V·CG]
    if (P == 0 || X == -1) goto BOX;                                            // 0x731f53/0x731f55, 0x731f57/0x731f5a   [V·CG]
    Q = 0x6d1a00(P, *P, P.f2ac);                    /* thiscall geom */         // 0x731f5c..0x731f6d   [V·CG]
    if (Q == 0) goto BOX;                                                       // 0x731f76/0x731f78   [V·CG]
    R = 0x7302e0(&L2c);                             /* thiscall veh+0x168 */    // 0x731f7d..0x731f8c   [V·CG]
    cnt = (Q.fc8 - Q.fc4) >> 2;  if (cnt <= 0) goto BOX;                        // 0x731f95..0x731fa8   [V·CG]
    for (j = 0; j < cnt; j++) if (Q.ad4[j].w0 == X) goto LOT;   /* stride 0x18 */ // 0x731faa..0x731fbc   [V·CG]
    goto BOX;                                                                   // falls to 0x731fbe   [V·CG]
LOT:                                                                            // 0x731fe9
    slot = Q.ad4[j].w1;                                                         // 0x731ff2   [V·CG]
    rec.slot38 = slot*2;                                                        // 0x731fe9..0x732004   [V·CG]
    if ((Q.f74 - Q.f70)>>2 > (R.end - R.begin)/0x24) 0x730440(R; (Q.f74-Q.f70)>>2); // 0x732008..0x732041   [V·CG]
    A.f48 = *P;  A.f4c = L2c;  A.f50 = L30;  A.f54 = P.f2ac;                    // 0x732046..0x73206a   [V·CG]
    u = (float)(arc(*newPos, link, dir) - arc(stopP(link,dir,A.lane), link, dir) + left); /* x87 */ // 0x73205a..0x7320d8   [V·CG]
    done = 0;                                                                   // 0x7320cf   [V·CG]
    while (u > 0.0f) {                              /* walk the lot curves */   // 0x7320e0/0x7320e4, 0x73219a..0x7321a7   [V·CG]
        if (done) goto SHIFT;                                                   // 0x732124/0x732129   [V·CG]
        if (slot == -1) { done = 1; continue; }                                 // 0x73212f..0x73213b   [V·CG]
        toParamC(u, &Q.curves[slot] /* [Q+0x108c]+slot*0x28 */, 0, &e.next, &u); // 0x73213d..0x732164   [V·CG]
        if (u == 0.0f) 0x60a370(Q+4; slot, &A+4);   /* ends on this curve */    // 0x732169..0x732185   [V·C≠G: Ghidra tests the wrong local, §8 D2]
        else          slot = 0x60b2c0(Q+4; slot, 1);/* next curve */            // 0x73218c..0x732198   [V·CG]
    }
    if (done) goto SHIFT;                                                       // 0x7321ad/0x7321b2   [V·CG]
    lr = [veh+0xa8] + X*32;  n = lr.w4;  l = A.lane;                            // 0x7320e8..0x7320ff   [V·CG]
    if (l > n - 1) l = n - 1;  else if (n == 1 && lr.f8 == 0.0f) l = 0;         // 0x732103..0x7321d8   [V·CG]
    A.lane2 = A.b1d1 = A.lane = l;  e.f8 = (float)l + A.f19c;                   // 0x7321da..0x7321f8   [V·CG]
    A.flags = (A.flags & ~(b12|b13)) | b11;                                     // 0x7321fd..0x73220a   [V·CG]
    vecInsert_0x7270f0(R.begin + slot*0x24, &{e.next, -1.0f, e.f8, e.f8, e.transIdx}, A, -1); /* result ignored */ // 0x73220d..0x732256   [V·CG]
    0x60a370(Q+4; slot, &A+4);                                                  // 0x73225b..0x732264   [V·CG]
    *out18 = (short)A.curLeg;  *removed = 1;                                    // 0x732269..0x73227a   [V·C≠G]
SHIFT:
    ShiftRefill_0x7295e0(A, e, (short)A.nextLeg >> 1, A.nextLeg & 1);           // 0x732281..0x732295   [V·CG]
    return;                                                                     // 0x7322a1   [V·CG]
}
BOX:                                                                            // 0x731fbe
A.flags |= b10;                                                                 // 0x731fc2   [V·CG]
if (dir == 0) { e.pos = 1.0f; e.next = 0.0f; } else { e.pos = 0.0f; e.next = 1.0f; } /* link-end marker, overwritten below */ // 0x731fcd..0x7322b3   [V·CG]
reserveStops_0x727b80(A, rec, e.transIdx, A.nextParam, nl, A.nextLeg & 1);      // 0x7322b8..0x7322e3   [V·CG]
u0 = (float)(arc(*newPos, link, dir) - arc(stopP(link,dir,A.lane), link, dir) + left); /* x87 fsubr/fadd */ // 0x7322e8..0x73234b   [V·CG]
toParamC(u0, &A.curve, 0, newPos, &rest);                                       // 0x73234f..0x732368   [V·CG]
if (rest > 0.0f) {                                    /* box crossed in this call */ // 0x73236d..0x732377   [V·CG]
    enterLink_0x72e4e0(e, A, removed, out18, newPos, rest);   /* §4; tail */    // 0x732379..0x732394   [V·C≠G: Ghidra args garbled, §8 D1]
    return;                                                                     // 0x7323a0   [V·CG]
}
A.param = *newPos;                                                              // 0x7323a9, 0x7323af   [V·CG]
e.pos = *newPos;  e.next = (float)dir;               /* marker: C′ skips it this step */ // 0x7323b6..0x7323c2   [V·CG]
if (vecInsert_0x7270f0([veh+0x22c] + (link*4 + dir)*16, e, A, link)) {         // 0x7323bc..0x7323d4   [V·CG]
    *out18 = (short)A.curLeg;  *removed = 1;                                    // 0x7323dd..0x7323ee   [V·C≠G]
}
return;                                                                         // 0x7323f8   [V·CG]
```

**What it reads, writes and decides:**
- **Reads:**
  - own `nextLeg`, `leg2`, `lane`, `nextParam`, `curve`, `+0x19c`;
  - the stop parameter of the approach lane;
  - the special-link map; lot records via geom and sim vcall `0x8c`.
- **It does not read** other cars, the light, the control type, `h` or the RNG [V body].
  - `0x727b80` reserves stops and is a no-op unless the stop queue is empty and `A+0x1c4 ≠ 0` (phase0 l.300) [I].
  - ShiftRefill may draw on ties [I].
- **The box/lot choice is fixed by map data.** It is not a traffic decision.
- **The only "traffic" choice is `rest > 0`:** the leftover past the stop line, `u₀`, is longer than the whole box curve.
  - Then the car **never enters the box vector**. It goes straight to the exit link in the same call: it is invisible to `0x72ba90`, exitClear's box loop and the box intents for that step [V].
  - In the old link vector it is removed through EnterLink's `*removed = 1`.
- **`u₀` on the release paths** (`left = 0`, `newPos = e.pos`): `u₀ = arc(e.pos) − arc(stopP)`. For a car standing at the line this is ≤ 0 or tiny [I], so it starts at the curve start.
- **`b11` is set only on the lot branch.** `b12/b13` are cleared only on the lot branch.
- **Lot branch.** `removed = 1` only when the lot curve walk ends inside a curve. If `slot == -1` is reached first, the car is **not** removed and only ShiftRefill runs. The caller then goes on to `TAIL` with its own `left` (C) [V code; I meaning].

---

### 6.7 Decision points in these functions

Reads: `A` = own agent, `O` = other cars, `J` = junction/light state, `M` = map/static data, `R` = RNG.

| address | test | reads | writes / effect | mark |
|---|---|---|---|---|
| `0x733d67`/`75`/`83` | `b10` / `b17` / `b22` → BOXMOVE | A flags | — | [V·CG] |
| `0x734879..0x73488a` | `b10 && (b20 \|\| b19)` → `arrive_0x7221d0` | A flags | newPos, left, removed (in arrive) | [V·CG] |
| `0x7348b6` | `removed` | local | → REMOVE: `rec+0x38`, `e.transIdx = -1` | [V·CG] |
| `0x7348c5` | `left > 0` (strict) | `toParamC` overshoot (A, `h` via `ds`) | else store `A.param`/`e.next` | [V·CG] |
| `0x7348d6` | `b22` → lot leave, else `0x72e4e0` | A flags | clears `b22` | [V·CG] |
| `0x734900` | `*vcall_1f8(A.path[0]) == -1` | A path, sim | → CHECK (car kept) | [V·CG] |
| `0x73490f` | `b10` | A flags | `0x720e90` (claims released), clear `b10` | [V·CG] |
| `0x73499a` | `rec.trip58 > rec[0]` | own trip clock | `0xc27a70` (**R**), `A+0x58 = 0`, `0x72ac60`, `0x71da90`, cancel vcall `0x1ec` | [V·CG] |
| `0x734a1a` | `left > 0` → `0x72acd0` | local | §5 | [V·CG] |
| `0x734a5c`/`84`/`8b` | `b10` / `b17\|b22` / else | A flags | `A.param`, `e.next` | [V·CG] |
| `0x735534` | `b10` → look-ahead | A flags | `A.leaderIdx` | [V·CG] |
| `0x730ffa`/`0x730fff` | `b2 && gap+G+len > H` | A | probe reach | [V·CG] |
| `0x73101f` | `b10` → probe starts on own curve | A | onCurve | [V·CG] |
| `0x731284` | onCurve → `0x72ba90`, else `0x72b890` | A, **O** (box/exit-link cars' `+0x178`, `+0x170`, lanes, `+0xa0`) | leaderIdx, gap | [V·C] |
| `0x731308` | box leader found | O | `gap = arcC_A(uB) − arcC_A(start) + rearB − (G+L)` | [V·CG] (operands ·C) |
| `0x73186a`, `0x731882..0x731893` | built && `b10\|b22\|b17` → restore curve | A | `A+4..+0x30`, `A+0x134` | [V·C≠G] (D7) |
| `0x731dd0` | `flags & 0x14237ea` (has `b10`) → laneTry 0 | A | — | [V·C] |
| `0x735a8a` | `b10` → skip forced brake | A | — | [V·CG] |
| `0x733a1a..0x733a2f` | `e.pos != e.next` → skip (fresh box entry) | entry | — | [V·CG] |
| `0x733a8d` | `b10` → no stuck replan | A | `stuckT = 5` | [V·CG] |
| `0x733c6b` | `b10` → no `setWait` (curve still rebuilt `0x733cbb`) | A | `nextParam`, `b17` off, `b8`, `A+4`, `A+0x134` | [V·CG]; same-curve [I] |
| `0x733d26` | `b12\|b13` → `laneStep` (no `b10` guard) | A | ds, lane | [V·CG]; reach [I] |
| `0x72e4f2` | `b10` | A | `0x720e90`, clear `b12/13`, `+0x194 = 0` | [V·CG] |
| `0x72e558` | `b17` → keep lane, else `laneOn(A,idx,0)` | A path | `+0x1d0..2`, `e+8`, `e+0xc` | [V·CG] |
| `0x72e5b1` | `left > 0` after `toParam` on exit link | A, **M** (link length via `toParam`) | ShiftRefill + `0x72acd0` | [V·CG] |
| `0x72e5f4` | `nd != 0` | A | `e.pos` marker 1.0/0.0, `e.next` | [V·CG] |
| `0x72e624` / `0x72e658` | `b17` / path empty | A | FullReplan(…,1) or ShiftRefill (**R** possible inside) | [V·CG]; R [I] |
| `0x72e6a1` | insert ok (no duplicate) | target vector (O: `transIdx` only) | `removed = 1`, `out18 = key` | [V·CG] |
| `0x727107..0x727115` | duplicate `transIdx` in target vector | vector | no insert, return 0 | [V·CG] |
| `0x72713f..0x727153` | `T[link].u48 & 1` | M | bit 27 set / bits 21+27 cleared | [V·CG] |
| `0x72717c..0x7271b5` | `0x83cba0` result, bit 29, `rec+0x34` | A, rec | bit 29, `A+0x60`, `rec+0x34` | [V·CG] |
| `0x72acfa` | path leg == `(link,dir)` | A legs | k | [V·CG] |
| `0x72ad1f` | `left > 0` | arg | else return | [V·CG] |
| `0x72ad47` | `leg(k) < 0` (path end) | A path | left = 0, return | [V·CG] |
| `0x72ad6c` | `left > len(L)` → skip whole link | M | `left −= len` | [V·CG] |
| `0x72ada1`/`0x72adb1` | `left > 0 && inMap40(L)` | M | `A.nextParam = D`, JunctionEnter | [V·CG] |
| `0x72ae63` | insert ok | vector | `removed`, `out18`; `e.pos = D`, `e.next = p` | [V·C≠G] (D5) |
| `0x731eca` | (none, always) | — | clear `b9`, `b24` | [V·CG] |
| `0x731eeb` | `inMap40(nextLink)` | M | lot try | [V·CG] |
| `0x731f55`/`5a`/`78`/`a8`/`b4` | P, X, Q, count, slot match | M, sim | fall to BOX on any miss | [V·CG] |
| `0x7320e4` / `0x7321a7` | `u > 0` (past the stop line) | A pos, M stopP | lot-curve walk | [V·CG] |
| `0x732132` | `slot == -1` | M | done → no insert, not removed | [V·CG] |
| `0x73217a` | `rest == 0` on lot curve | A | `0x60a370` (seat on curve) / next slot | [V·C≠G] (D2) |
| `0x732108`, `0x7321c0`, `0x7321d6` | lane clamp to lot lane count | A lane, M | `+0x1d0..2`, `e+8` | [V·CG] |
| `0x731fcf` | `dir` | arg | marker `e.pos/e.next` | [V·CG] |
| `0x732377` | `rest > 0`: box crossed in one call | A pos, `left`, `A.curve` | → `0x72e4e0`; no box-vector insert | [V·CG] |
| `0x7323db` | box insert ok | box vector | `removed = 1`, `out18 = curLeg`; `A.param`, `e.pos = u`, `e.next = dir` | [V·CG] |

**None of these five functions reads the light, the control type or another car's speed** [V bodies]. Other cars enter only:
- through the look-ahead's leader search (§2.1), in A′;
- through the duplicate check of `0x7270f0`.

Junction state enters only as the occupancy claims released in `0x720e90` (`0x6c7830(1, node, link)` on `+0x1c8`/`+0x1ca`; set by `0x720e00` via `0x6c77e0`) [V·CG; meaning "claim count" I].

---

### 6.8 Capstone against Ghidra: every disagreement

The control flow agrees everywhere except D6 and D7. All other disagreements are argument or local-variable mapping. The root cause is the one named above: Ghidra assumes callees pop nothing, so its stack offsets drift after each `thiscall` (`ret N`). The capstone push sequences are explicit, so **capstone is right in every case below**.

| # | function | Ghidra says | capstone says (right) | why |
|---|---|---|---|---|
| D1 | `0x731ec0` | 4 params; `0x6c6570(unaff_EBP, unaff_ESI)`; `0x72e4e0(unaff_ESI, A, uStack_30, puStack_2c, puStack_34, uStack_38)`; out-pointer targets `*unaff_EBX`/`*unaff_EBP` | 8 args `ret 0x20`; `0x6c6570(L1c, L18)` (`0x731f11..0x731f1a`); `0x72e4e0(e, A, removed, out18, newPos, rest)` (`0x732379..0x732391`); `*out18`, `*removed` (`0x7323e4..0x7323ee`) | stack drift after the first call |
| D2 | `0x731ec0` lot loop | tests `fStack_28 == 0` | tests `[esp+0x50]` = `rest` written by `0x6c5060` (`0x732169`) | drift: `fStack_28` is the stale `Q` local |
| D3 | `0x731ec0` | `func_0x007270f0(*param_3 + iVar8*0x24, …)`; box vector `(param_3 + iVar8)*0x10` | `R.begin + slot*0x24`; `(dir + link*4)*16` (`0x7323bc`) | naming only: Ghidra's `param_3` is typed `int*`, so `+ iVar8` means `+4·link`. The values agree |
| D4 | `0x72e4e0` | 3 params; `0x7294b0(A, nextDir, …)` in the `b17` branch; `0x72acd0` args = registers; `puVar5 = 0x72e675` (a return address as data) | 6 args `ret 0x18`; `0x7294b0(A, rec, e, nl, nd, 1)` (`0x72e634..0x72e645`); `0x72acd0(e, A, removed, out18, newPos, nl, nd, left)` (`0x72e5be..0x72e5df`) | drift |
| D5 | `0x72acd0` | `e[1] = param_3` (`e.next` = the `removed` pointer); `0x7295e0(unaff_EBP, …)`; `0x7270f0(…, &param_8, …)`; `*puVar7 = 1`, `*puVar8 = key` | `e.next = p` from `toParam` (`0x72ae24..0x72ae2d`); `0x7295e0(A, e, L, D)`; `0x7270f0(vec, e, A, L)`; `*removed = 1`, `*out18 = key` (`0x72ae65..0x72ae75`) | drift after `0x6c6860` (`ret 0x14`) |
| D6 | BOXMOVE (as `FUN_00734830`, a function I created by asking for that address) | after `0x72e4e0`, falls into the lot path (`flags &= ~b22`, vcall `0x1f8`) | `0x73497e`/`0x734981` (`left = 0`), `0x734987 cmp removed / jne REMOVE`, then `0x73498e` TAIL. The lot path starts only at `0x7348dc`, reached from `0x7348d6` | Ghidra's structuring of a function whose entry is a mid-body jump target, with drifted stack. The bytes at `0x734979..0x73498e` are unambiguous |
| D6b | BOXMOVE | `toParamC` outs `&param_2`, `&param_1`; later `param_4` as left, `param_3` as newPos | `&left = S+0x14`, `&newPos = S+0x10` | drift by `0xc` after `0x6c4f50` |
| D7 | `0x730fb0` | "Removing unreachable block 0x731877 / 0x731884 / 0x73188e / 0x731899" (the curve restore) | `0x73186a cmp byte [esp+0x2f],0; je 0x73193f`. The byte is set at `0x7315cc` (`[esp+0x3b]` with 3 pushes = `+0x2f`) on the curve-build path (`0x731622`/`0x73163f`). So the restore is reachable (as Q15 §2.2) | drift makes Ghidra think the flag is always 0 |
| D8 | `0x720d90` | the found path ends in `break;` with no return value | returns the index `edi` (`0x720deb`) | decompiler output defect for this loop |

**Agreements worth stating** [·CG]:
- the frame pass order and arguments (§0);
- every `b10` site in A and C (`g_0x735300.c` l.80, l.267; `g_0x7339e0.c` l.86, l.188, l.246);
- `0x7270f0` (duplicate → 0; bits 21/27/29) in full;
- `0x720e00` / `0x720e90` in full;
- JunctionEnter's branch structure, lane clamp and lot entry layout `{e.next, −1.0, e+8, e+8, transIdx}`;
- `0x72acd0`'s loop and its JunctionEnter argument order.

---

### 6.9 Corrections to existing docs

1. **PSEUDO_CAR_STEP §2:** `enterLinkNext_0x72acd0(e, A, &removed, &left, …)` → `(e, A, &removed, &out18, &newPos, link, dir, left)` (§1 note) [V·CG].
2. **phase0_notes §28.1:** "JunctionEnter … builds the turn curve (`agent+0x134`)" is wrong.
   - It builds none [V·CG: no `0x722cf0`/`0x6c68e0` in `0x731ec0..0x7323fa`]. It reads the curve built by C (`0x733cbb`/`0x7347e2`/`0x734678`/`0x7340f5`/`0x733e9a`), or whatever the probe left (Q15).
   - "a3/a4 = node/approach [I]" → **a3/a4 = approach link and direction** [V: the box vector key at `0x7323bc`, and the `stopP(link,dir)` at `0x7322f3..0x732306`].
3. **SPEC_MICRO_BOX §2.2 table, "box exit clears bits 10/17/24":** confirmed [V·CG] (`0xfefdfbff` at `0x72e5e4`/`0x72e6b6`). Add that `b12/b13` and `+0x194` are cleared at `0x72e4fd`/`0x72e504`, for `b10` cars only.
4. **SPEC_MICRO_BOX short answer 2, "a car that enters the box … first moves in C′ of the next coarse step":** confirmed, with two exceptions:
   - `u₀ == dir` exactly (it would be stepped the same step) [V·CG mechanism, I frequency];
   - **`rest > 0`**: the car crosses the whole box inside JunctionEnter and is never in a box vector (§6) [V·CG].

### 6.10 Not done (A2)

- The look-ahead's walk past the box curve (`0x7313a5..0x731d79`) and `0x72b890` are outlined only.
- `arrive_0x7221d0`, `0x727b80`, ShiftRefill and FullReplan are named, not expanded.
- `0x6cb190` is "link is a key in the map at `geom+0x40`" [V: `0x8d1870` lookup against the end sentinel]. That the map is "lot/driveway links" is [I].
- No live check (by rule).

## 7. Q22 / A3 — Lane changes and the conflict tests (`0x734b80`, `0x731dc0`, `0x72e6d0`, `0x72c660`, `0x72bc40`)

This block uses that file's Notation (fields, `stopP`, `arc`, `node`, `ctype`, `G`, `geom`, FLT_MAX idiom).

**Source.** `image_mem.bin` only (base `0x400000`, `.text` decrypted). No process was touched; nothing was built; no repo file was edited.

**Tools.**
- **capstone 5.0.7** (Python, idle priority) via `fn.py fn` → listings (local scratch folder `re_junction`, not in the repo) `a3_734b80.txt`, `a3_731dc0.txt`, `a3_72e6d0.txt`, `a3_72c660.txt`, `a3_72bc40.txt`, `a3_734ab0.txt`, `a3_720ff0.txt`, `a3_721050.txt`, `a3_71f170.txt`, `a3_730fb0.txt`. Caller scan: `a3_callers.py` → `a3_callers.txt` (every `E8` in `0x401000..0xa00000` whose target is one of the six functions).
- **Ghidra 12.2 headless decompiler** (a local headless wrapper, portable Ghidra 12.2 + JDK 25, added mid-task; same image, no auto-analysis) → `g_0x734b80.c`, `g_0x731dc0.c`, `g_0x72e6d0.c`, `g_0x72c660.c`, `g_0x72bc40.c`, `g_0x734ab0.c`. Callees have no signatures, so Ghidra loses the stack depth after calls with `ret N` and x87 returns; §7.9 lists every disagreement.
- The pseudo-code was structured by hand from the capstone listing, then checked against Ghidra.
- **Ghidra was run once** (one batch call for the six functions above), before the parent stopped its use: it raised a Windows Firewall prompt. It was not run again. **Not cross-checked with Ghidra (capstone only):**
  - the setters `0x720ff0` / `0x721050` (§7.8, §7.10 rows `0x72100f`, `0x721014`);
  - `0x6c4f50` (the meaning of `arcC(…, 1)` as "remaining", §7.5) and `0x6c6810` / `0x6c67f0`;
  - the stores of `0x71f170` and `0x730fb0`, and the curve rebuild in `0x730fb0` (§7.2);
  - `0x60a2a0`, `0x7227d0`'s direct callees `0x609ed0` / `0x6c7c00`, `0x71f860`'s call list (the "no RNG" note);
  - the caller scan (§7.0) and the flag values at the other callers `0x72fb9d`, `0x73401b`, `0x72ef40` (§7.3).

**Tags.** [V] = read at the address given. [I] = inferred. Source of each line: **cs** = capstone listing, **gh** = Ghidra C, **cs+gh** = both agree. Where only **cs** is given, Ghidra's output for that statement is garbled or missing (see §7.9), and the capstone reading stands.

All five functions are `__thiscall(veh = ecx)`, callee pops.

---


### 7.0 Call graph and callers [V cs, `a3_callers.txt`]

| Callee | Call sites | Caller |
|---|---|---|
| `0x734b80` lane pass, `ret 0x10` | `0x73604c` | pre-pass `0x735d90`, step 4, once per link·dir (Q7 item 1) |
| `0x734ab0` left-try wrapper, `ret 0x14` | `0x734dda` | lane pass, reservation branch only |
| `0x731dc0` veto, `ret 0x18` | `0x734ae2` (via `0x734ab0`), `0x734e1d` (lane pass); `0x735770`, `0x735805`, `0x735a4a` (A) | |
| `0x72e6d0` upstream search, `ret 0x1c` | `0x731e9a` (veto, flag 1), `0x734ffd` / `0x73515b` (lane pass, flag 1), `0x72e84e` (itself, flag 0), `0x72fb9d` (merge test in `0x72f9c0`, flag 0), `0x73401b` (two-way stop in C, flag 1), `0x72ef40` (departure `0x72e970`, flag 1) | |
| `0x72c660` conflict rule, `ret 0x18` | `0x72e6fc` only | |
| `0x72bc40` box-queue test, `ret 0x18` | `0x72e7b8` only | |

### 7.1 The lane pass `0x734b80(vec, link, dir, laneCount)`, `ret 0x10`

Frame after `push ebx; push ebp; push edi` (`0x734c2c`), as Q7 §Q2 [V cs]:
- `veh [esp+0x10]`, `rt [esp+0x14]` (road-type record, mandatory branch only), `leadIdx [esp+0x18]`, `gap [esp+0x1c]`, `F [esp+0x20]` (follower id), budget `[esp+0x24]` (left) / `[esp+0x28]` (right), `end [esp+0x2c]`, map iterator `[esp+0x30]`;
- `slot[l]` = `{agent [esp+0x38+16l], transIdx [+0x3c], pos [+0x40], stopParam [+0x44]}`, `l` = 0..3;
- `e` = cursor `[esp+0x7c]` (the `vec` argument slot), `link [esp+0x80]`, `dir [esp+0x84]`, `laneCount [esp+0x88]`.

```c
// ---- slot init 0x734b8f..0x734c14 (every call; stack locals, nothing carries over) [V cs+gh]
for (l = 0; l < 4; l++) slot[l] = {0, -1, 0.0f, stopP(link, dir, l)};   // T[link][(dir^1)*4 + l]
if (vec.begin == vec.end) return;                                        // 0x734c24 → 0x7352f2
for (e = vec.begin; e != vec.end; e += 20) {                             // 0x734c38 … 0x7352e9  (front → back, Q21 §2.2)
    if (e.transIdx == -1) continue;                    /* only -1, not <0 */      // 0x734c3b → 0x7352da [cs+gh]
    A = agentMap.find(&e.transIdx);                                                // 0x734c4a call 0x728e30 [cs+gh]
    fl = A.flags;  A.lc &= ~0x40;           /* "left try done" cleared, always */ // 0x734c51, 0x734c54 [cs+gh]
    lane = (int8)A.lane;                                                           // 0x734c5b
    if (fl & 0x14237ea) goto REGISTER_ONLY;  /* bits 1,3,5-10,12,13,17,22,24 */   // 0x734c64 → 0x734c6c [cs+gh]

    // ---- reservation branch 0x734ce9..0x734e33 (any v) -------------------------
    if (!A.path.empty() && (fl & (b20|b18))) {                                     // 0x734cf5, 0x734d03, 0x734d0d [cs+gh]
        it = occMap(veh+0x64).find(&A.path[0] /* wpId [I] */);                     // 0x734d26 call 0x76fcd0 [cs+gh]
        if (it == occMap.end()) {                      /* waypoint gone */         // 0x734d3f → 0x734e9d [cs+gh]
            A.path[0] = A.path.back();  A.path.end -= 12;  /* swap-remove */       // 0x734ea3..0x734eb5 [cs+gh]
            if (A.path.empty()) A.flags &= ~(b18|b20);    /* 0xffebffff */        // 0x734ec8, 0x734eca [cs+gh]
            goto ROUTE;                                   /* 0x734ed1 */
        }
        side = (int8)it->value[2];                     /* [I] kerb side of the stop */ // 0x734d45, 0x734d48
        if (side == dir)                                   A.lc3 = laneCount - 1;  // 0x734d52, 0x734d64 [cs+gh]
        else if ((T[A.curLeg>>1].f48 & 8) && side == 0)    A.lc3 = laneCount - 1;  // 0x734d7e, 0x734d85, 0x734d92 [cs+gh]
        else                                               A.lc3 = 0;              // 0x734d9a [cs+gh]
        if (lane != A.lc3) {                                                       // 0x734daa → 0x734e35 [cs+gh]
            A.flags = fl & ~b14;                       /* written before the try */ // 0x734db0, 0x734db8 [cs+gh]
            if (lane > A.lc3) {                                                    // 0x734dbb [cs+gh]
                if (leftTry_0x734ab0(e, A, link, dir, &slot[0]))                   // 0x734dda [cs+gh]  §7.2a
                    changeLeft_0x720ff0(A, e.transIdx, link);                      // 0x734deb [cs+gh]
            } else if (lane + 1 < laneCount) {                                     // 0x734df3 [cs+gh]
                if (veto_0x731dc0(e, A, lane + 1, link, dir, &slot[0]))            // 0x734e1d [cs+gh]
                    changeRight_0x721050(A, e.transIdx, link);                     // 0x734e2e [cs+gh]
            }
        }
        goto SLOTS;                                                                // 0x734e39
    }
ROUTE:                                                                             // 0x734ed1
    if (!targetLane_0x7227d0(A)) {             /* writes A.lc3 from the route */   // 0x734ed8 [cs+gh]
        A.flags &= ~b14;  goto SLOTS;                                              // 0x7352bb [cs+gh]
    }
    if (lane == A.lc3 || !(A.v > 0.0f)) {      /* [0xcf7eec] = 0.0 */             // 0x734eee, 0x734f03 → 0x735281 [cs+gh]
    HOLDBIT:
        if (A.leaderIdx != -1) {                                                   // 0x73528e [cs+gh]
            L = agentMap.find(&A.leaderIdx);                                       // 0x735297 [cs+gh]
            if (L.flags & (b1|b18)) { A.flags &= ~b14; goto SLOTS; }               // 0x7352a6, 0x7352ad → 0x7352bb [cs+gh]
        }
        A.flags |= b14;  goto SLOTS;                                               // 0x7352af [cs+gh]
    }
    // ---- mandatory change, v > 0, 0x734f09..0x73527c ---------------------------
    rt = roadType(link);  /* [veh+0xa8] + linkRec(link).f14*32; rt.f4 = lanes */  // 0x734f10..0x734f35 [cs+gh]
    if (lane > A.lc3) { tl = lane - 1; if (tl < 0) goto SETB14; }                  // 0x734f39, 0x734f3f, 0x734f42 [cs+gh]
    else              { tl = lane + 1; if (tl >= laneCount) goto SETB14; }         // 0x735098, 0x7350a0 [cs+gh]
    leadIdx = -1;                                                                  // 0x734f51 / 0x7350af
    gap = (slot[tl].transIdx == -1)                                                // 0x734f5c / 0x7350ba [cs+gh]
        ? lookAhead_0x730fb0(e, A, tl, link, dir, &leadIdx)                        // 0x734f75 / 0x7350d3 [cs+gh]
        : leaderGap_0x71f170(e, A, slot[tl].agent, slot[tl].transIdx, slot[tl].pos,
                             link, dir, &leadIdx);                 /* st0 */       // 0x734fa3 / 0x735101 [cs; gh drops st0]
    sA = arc(e.pos, link, dir);                                                    // 0x734fc5 / 0x735123 [cs]
    budget = 200.0f;                                     /* [0xd22dd0] */          // 0x734fd1, 0x734ff7 / 0x73512f, 0x735155 [cs]
    F = upstream_0x72e6d0(e.transIdx, link, dir, tl, sA, &budget, 1);              // 0x734ffd / 0x73515b [cs]  §7.3
    if (gap == FLT_MAX) {                              /* no leader in tl */       // 0x735019 / 0x735177 [cs+gh]
        if (F == -1) goto CHANGE;                                                  // 0x73501e / 0x73517c [cs+gh]
        if (rt.lanes == 3 && A.lane == 1) goto SETB14;  /* middle of 3 */          // 0x73518a, 0x735193 [cs+gh]
        agentMap.find(&F)->flags |= b15;               /* courtesy brake */        // 0x7351a4, 0x7351a9 [cs+gh]
        A.flags |= b14;  goto SLOTS;                                               // 0x7351b0 [cs+gh]
    }
    if (F == -1 || F == leadIdx) {                                                 // 0x735038/0x73503e, 0x7351bf/0x7351c5 [cs+gh]
        L = agentMap.find(&leadIdx);                                               // 0x73521f [cs+gh]
        if (L.flags & (b1|b18)) { A.flags |= b14; goto SLOTS; }   /* twice */      // 0x73522e, 0x735235 → 0x73525d, 0x735264 [cs+gh]
        goto STOPWAIT;
    }
    Fc = agentMap.find(&F);  Fc.flags |= b15;                                      // 0x735053/0x735058, 0x7351d2/0x7351d7 [cs+gh]
    if (gap > 0.0f && G > gap && Fc.v == 0.0f) goto CHANGE;   /* squeeze */        // 0x73506b, 0x735078, 0x735089 / 0x7351ea, 0x7351f7, 0x735208 [cs+gh]
STOPWAIT:                                                                          // 0x73523f
    if (rt.lanes == 3 && A.lane == 1) goto SETB14;                                 // 0x73508f/0x73520e/0x73523b, 0x735248 [cs+gh]
    A.flags |= b16;  A.flags |= b14;  goto SLOTS;      /* stop and wait */         // 0x73524a, 0x735251 [cs+gh]
CHANGE:
    if (tl < lane) changeLeft_0x720ff0(A, e.transIdx, link);                       // 0x735024 → 0x73502b [cs+gh]
    else           changeRight_0x721050(A, e.transIdx, link);                      // 0x735270 → 0x735277 [cs+gh]
    goto SLOTS;                                        /* b14 untouched */
SETB14:
    A.flags |= b14;                                                                // 0x7352af [cs+gh]
SLOTS:                                                                             // 0x734e35 / 0x734e39
    REGISTER(A.lane);  if (A.lane2 != A.lane) REGISTER(A.lane2);                   // 0x734e39..0x734e98, → 0x734ccd [cs+gh]
    continue;
REGISTER_ONLY:                                                                     // 0x734c6c..0x734cdb
    REGISTER(lane);  if (A.lane2 != lane) REGISTER(A.lane2);                       // 0x734cb7, 0x734cc5 [cs+gh]
}
// REGISTER(l): slot[l].agent = A; slot[l].transIdx = e.transIdx;
//              slot[l].pos = (dir == 0) ? min(e.pos, slot[l].stopParam) : max(e.pos, slot[l].stopParam);
//              (0x734e54..0x734e76, 0x734c7f..0x734cab, 0x7352c7..0x7352d4) [cs+gh]
```

Notes [V unless marked]:
- **`CHANGE` is the same block for both directions in the code**: the left branch's `CHANGE` is `0x735024` (`0x720ff0`), the right branch's is `0x735270` (`0x721050`). `tl < lane` above is my label for "which branch we are in", not a test in the code.
- **Bit 14** is written on every non-masked car except one that changes lane in the mandatory branch, or one in the reservation branch with `lane == lc3` (left as it was). Its only reader found is the veto entry (`0x731ddb`) [V cs; I that there is no other reader, Q7 found none]. So **bit 14 = "no discretionary change this sub-step"**: A's three vetoes return 0 at once for such a car [V].
- **Bit 16** (own) makes A force stop mode and brake at full `decel` (`0x735a90..0x735aa9`, `0x735af7`; §1). A refused mandatory change therefore stops the car in its lane unless it is in the middle lane of a 3-lane road or its leader holds (bits 1/18).
- **Bit 15** (another car) is the courtesy brake: the follower's A does the same as for bit 16 [V §1]. `F` can be a car of this link·dir, a car on an upstream link up to 200 m back, **or a box car** (§7.3). A's forced-brake test skips bit-10 cars (`0x735a90`), and A clears 15/16 only inside its stop-mode branch (`0x735b56`/`0x735b67`). So bit 15 written on a box car is not acted on there and is not cleared by a free A [V §1 code; I consequence: it persists until a stop-mode A of that car, possibly its first link A].
- **Squeeze rule.** A finite leader gap with `0 < gap < G` (`G = [veh+0x2a4]`, 3.0 m) and a standing follower lets the change go ahead (after bit 15 is already set on the follower). What `gap` is exactly is set by `0x71f170` / `0x730fb0`, not re-derived here (Q9 #3: found iff `g + G + L < max(H, bit2 ? +0x174 + G + L : 0)`).
- **The left wrapper `0x734ab0`** sets `A.lc |= 0x40` (§7.2a). A's leader-branch left try needs `!(A.lc & 0x40)` (`0x73574c`), so a reservation-branch left try in the lane pass suppresses A's left try for that car in the same sub-step [V both sites; I that this is intended].
- **Path pop** happens at any `v`, and then the car goes on to the route branch in the same iteration.
- **No RNG** [V]: callees are `0x728e30`, `0x76fcd0`, `0x734ab0`, `0x731dc0`, `0x720ff0`, `0x721050`, `0x7227d0` (its direct callees `0x609ed0` = bitset test, `0x6c7c00` = geometry), `0x730fb0`, `0x71f170`, `0x6c6810`, `0x72e6d0`; `0x71f860` (curve) calls only `0x6c68e0`. `0x730fb0` and `0x71f170` were not expanded below their call lists (geometry helpers only, plus one `call edx` in `0x730fb0` at `0x7317c5`) [I: no RNG].
- **No light state** is read in the lane pass (`red` `0x6c74a0` is not called) [V].

### 7.2 The veto `0x731dc0(e, A, newLane, link, dir, &slot[0])`, `ret 0x18`, returns `al`

Frame after `push ecx; push esi; push ebx; push ebp; push edi`: `res` = byte `[esp+0x13]` (set 0 at `0x731dcb`), `e [esp+0x18]`, `A`-slot `[esp+0x1c]` (reused as `leadIdx`; `A` stays in `edx`), `newLane [esp+0x20]`, `link [esp+0x24]` (`ebp`), `dir [esp+0x28]` (`edi`; the slot is then reused for `gap` and then for the 200 m budget), `&slot [esp+0x2c]` [V cs].

```c
if (A.flags & 0x14237ea) return 0;                                    // 0x731dd0, 0x731dd5 → 0x731eb2 [cs+gh]
if (A.flags & b14)       return 0;                                    // 0x731ddb..0x731de0 → 0x731eb2 [cs+gh]
leadIdx = -1;                                                         // 0x731dff [cs+gh]
if (slot[newLane].transIdx == -1)                                     // 0x731df6, 0x731e0a [cs+gh]
    gap = lookAhead_0x730fb0(e, A, newLane, link, dir, &leadIdx);    // 0x731e20 [cs+gh]
else
    gap = leaderGap_0x71f170(e, A, slot[newLane].agent, slot[newLane].transIdx,
                             slot[newLane].pos, link, dir, &leadIdx); // 0x731e45 [cs+gh]
if (gap != FLT_MAX) return 0;                /* res byte = 0 */       // 0x731e54..0x731e5f → 0x731ea6 [cs; gh: garbage return]
sA = arc(e.pos, link, dir);                  /* 0x6c6810, st0 */      // 0x731e61..0x731e6f [cs+gh]
budget = 200.0f;                             /* [0xd22dd0], stack copy */ // 0x731e78, 0x731e94 [cs]
F = upstream_0x72e6d0(e.transIdx, link, dir, newLane, sA, &budget, 1);  // 0x731e9a [cs; gh wrong arg4/arg6]
return (F == -1) ? 1 : 0;                                             // 0x731e9f..0x731ea6 [cs+gh]
```

**5.2a `0x734ab0(e, A, link, dir, &slot)`, `ret 0x14`** [V cs+gh]:
```c
if (A.lane == 0 || (A.lc & 0x40)) return 0;                           // 0x734abd, 0x734ac6
r = veto_0x731dc0(e, A, A.lane - 1, link, dir, &slot);                // 0x734ae2
A.lc |= 0x40;                                /* always */             // 0x734ae7
return r;
```
In the lane pass `A.lc & 0x40` was cleared for this car at `0x734c54`, so the wrapper's guard never fails there [V order].

**What the veto writes** [V cs]: its own stores are frame-only (`0x731dcb`, `0x731dff`, `0x731e4a`, `0x731e94`). Through callees:
- `0x71f170` writes only `*outIdx` (its stores `0x71f3fb`, `0x71f4af`, `0x71f4fe`; the out pointer is the veto's frame here, **not** `A+0x1c0`);
- `0x72e6d0` writes `*budget` (frame);
- `0x72c660`, `0x72bc40` store nothing [V: no store besides `push` / frame `fstp`];
- **`0x730fb0` can rebuild A's own junction curve**: `0x722cf0` at `0x731622` / `0x731d44` and `0x6c68e0` at `0x73163f` / `0x731d5e` write `A+4..` and `A+0x134..` (SPEC_LEADER_PREDICT §"the probe"). Its restore block `0x731877..0x73193a` runs only for bits 10/17/22, which the veto's mask excludes. So a veto that finds an empty target slot can leave A's curve fields rebuilt [V call sites; I that the build is reached from the veto; I harmless, since C rebuilds the curve at the crossing].
- `0x728e30` (agent lookup) has callees `0x725fa0`, `0x725370`, `0x7273f0` (insert path?) [I, not examined].

### 7.3 The upstream search `0x72e6d0(ownIdx, link, dir, lane, sRef, &budget, flag)`, `ret 0x1c`, returns an id or −1

Frame after `sub esp,0x14` and four pushes: `ids[4] [esp+0x14]`, `budLocal [esp+0x10]`, args `ownIdx [esp+0x28]`, `link [esp+0x2c]`, `dir [esp+0x30]`, `lane [esp+0x34]`, `sRef [esp+0x38]`, `&budget [esp+0x3c]`, `flag [esp+0x40]` (reused for `n`) [V cs].

```c
r = conflict_0x72c660(ownIdx, link, dir, lane, sRef, flag);           // 0x72e6fc [cs; gh: args lost]
if (r != -1) return r;                                                // 0x72e704 [cs+gh]
*budget -= flag ? sRef : lenTab[link];      /* lenTab = [[veh+0xa4]+0x90] */ // 0x72e712..0x72e733 [cs; gh drops the sRef case]
if (0.0f > *budget) return -1;                                        // 0x72e737..0x72e73d [cs+gh]
N = node(link, dir);                        /* [[veh+0xa4]+0x7c][link*7+dir]: the upstream node */ // 0x72e743..0x72e757 [cs+gh]
n = min(legsAt_0x60a2a0(graph=[veh+0xa4]; N, 4, ids), 4);  /* [0xd26ac4] = 4 */ // 0x72e762..0x72e77e [cs+gh]
if (n > 2) {                                /* valence > 2: a junction */ // 0x72e77b, 0x72e782 [cs+gh]
    for (k = 0; k < n; k++) {                                         // 0x72e790 … 0x72e7eb
        inL = ids[k] >> 1;  inS = ~ids[k] & 1;
        z = boxQueue_0x72bc40(inL, inS, link, dir, lane, sRef);       // 0x72e7b8 [cs; gh: arg names garbled]
        if (z != -1 && z != ownIdx) return z;                         // 0x72e7c0, 0x72e7c6 [cs; gh compares with link]
        if (ctype_0x6c72e0(geom; N, inL) == 3) ids[k] = -1;  /* all-way stop: no recursion */ // 0x72e7d4, 0x72e7dc, 0x72e7de [cs+gh]
    }
}
budLocal = *budget;                         /* read once */           // 0x72e7f1..0x72e7fb [cs+gh]
for (k = 0; k < n; k++) {                                             // 0x72e805 … 0x72e85f
    inL = ids[k] >> 1;  inD = ~ids[k] & 1;                            // 0x72e809..0x72e812 [cs+gh]
    if (inL == -1 || inL == link || inD != dir) continue;             // 0x72e817, 0x72e81d, 0x72e823 [cs+gh]
    r = upstream_0x72e6d0(ownIdx, inL, inD, lane,
                          linkLen_0x6c67f0(inL) + sRef, &budLocal, 0);  // 0x72e82c, 0x72e831, 0x72e84e [cs; gh wrong arg4]
    if (r != -1) return r;                                            // 0x72e856 [cs+gh]
}
return -1;                                                            // 0x72e861 [cs+gh]
```

Notes [V cs unless marked]:
- **The lane is not remapped** across links: the same index is tested on every upstream link and box (`lane` is passed through unchanged at `0x72e7a4` and `0x72e840`) [I: a lane-count change across a node makes this approximate].
- **Siblings share the budget.** `budLocal` is set once before the loop, and each recursive call subtracts its link's `lenTab` from it (`0x72e733` in the callee). A later sibling therefore searches with less budget than an earlier one. Deeper levels use their own `budLocal`.
- A link is scanned in full by `0x72c660` even when its length is more than the budget left; the budget only stops the step past its upstream node.
- The box loop runs over all `n` legs, including the own link's leg and legs whose direction would fail the recursion filter. The all-way-stop exclusion applies only at valence > 2.
- `lenTab[link]` (`[[veh+0xa4]+0x90]`, used for the budget) and `linkLen` (`0x6c67f0` = `[[geom+0xa0] + link*0x50 + 0x24]`, used for `sRef`) are different tables [V]; I assume both are the link length [I].
- **The flag-1 callers that are not on the scanned link get no link scan** [V mechanism; I who is on which link]. With `flag = 1`, `0x72c660` first skips to the entry with `transIdx == ownIdx` and returns −1 if there is none (§7.4). The veto and the lane pass pass the car's own link (it is in that vector). The two-way stop `0x73401b` passes `sRef = linkLen(o)` for another link `o`, and the departure `0x72ef40` is for a car leaving a lot. If that car is not in the vector, those calls search only the upstream links and boxes.

### 7.4 The conflict rule `0x72c660(ownIdx, link, dir, lane, sRef, flag)`, `ret 0x18`

Frame after five pushes: `arcZ [esp+0x10]`, `ownIdx [esp+0x18]`, `link [esp+0x1c]`, `dir [esp+0x20]`, `lane [esp+0x24]`, `sRef [esp+0x28]`, `flag [esp+0x2c]`; `esi` = cursor, `ebp` = `end` [V cs].

```c
v = linkVec(link, dir);           /* [veh+0x110] + link*0x38 + 0x18 + dir*0x10 */ // 0x72c668..0x72c68b [cs+gh]
if (v.begin == v.end) return -1;                                       // 0x72c68f [cs+gh]
z = v.begin;
if (flag) while (z != v.end && z.transIdx != ownIdx) z += 20;          // 0x72c69b..0x72c6b4 [cs+gh]
if (z == v.end) return -1;                                             // 0x72c6b9 → 0x72c70e [cs+gh]
for (; z != v.end; z += 20) {                    /* front → back */    // 0x72c6c0 … 0x72c773
    if (z.transIdx < 0 || z.transIdx == ownIdx) continue;              // 0x72c6c8, 0x72c6d2 [cs+gh]
    Z = agentMap.find(&z.transIdx);                                    // 0x72c6df [cs+gh]
    if (Z.lane != lane && Z.lane2 != lane) {                           // 0x72c6f3, 0x72c6fe [cs+gh]
        if (z.pos == *(float *)v.end) return -1;  /* reads past the last entry */ // 0x72c700..0x72c70c [cs+gh]
        continue;
    }
    arcZ = arc(z.pos, link, dir);                                      // 0x72c72f [cs+gh]
    if (flag && arcZ + Z.rear > sRef) continue;        /* rear ahead of the point */ // 0x72c73d..0x72c755 [cs+gh]
    if ((Z.H - Z.rear) + (arcZ + Z.rear) > sRef) return z.transIdx;   /* = arcZ + H */ // 0x72c757..0x72c76c, 0x72c784 [cs+gh]
}
return -1;                                                             // 0x72c77c [cs+gh]
```

- **The `*(float*)v.end` exit** compares a wrong-lane car's committed position with the float stored at the vector's end pointer, one past the last entry (spare capacity or the next heap word). If they are equal, the whole search ends with "none" [V cs+gh; I meaning: probably a compiler artefact of an iterator test; rare, but it can let a change through].
- **Vector order.** begin = front (sorted by `+0` in the prologue `0x83eda0`, Q21 §2.2). With `flag = 1` the scan therefore covers only the cars behind the own entry. With `flag = 0` it starts at the front of the link.
- The rear pre-filter (flag 1) removes a car only when `arcZ + rear > sRef`. With `rear ≤ 0` (Q21 §1.2) and a sorted vector, that is only a tie or a car sorted behind but positioned ahead [I: effectively a no-op in the pre-pass and in A].

### 7.5 The box-queue test `0x72bc40(inLink, inSide, link, dir, lane, sRef)`, `ret 0x18`

```c
b = [veh+0x22c] + inLink*0x40 + inSide*0x10;      /* box vector of that approach [I] */ // 0x72bc40..0x72bc5a [cs+gh]
if (b.begin == b.end) return -1;                                        // 0x72bc5f [cs+gh]
key = link*2 | dir;                                                     // 0x72bc69..0x72bc77 [cs+gh]
for (z = b.begin; z != b.end; z += 20) {                                // 0x72bc80 … 0x72bcf3
    if (z.transIdx < 0) continue;                                       // 0x72bc87 [cs+gh]
    Z = agentMap.find(&z.transIdx);                                     // 0x72bc90 [cs+gh]
    if (Z.lane != lane && Z.lane2 != lane) continue;                    // 0x72bca4, 0x72bcaf [cs+gh]
    if ((int16)Z.nextLeg != key) continue;    /* bound for our link·dir */ // 0x72bcb1..0x72bcbc [cs+gh]
    rem = arcC(Z.param, &Z.curve, 1);         /* 0x6c4f50: tab[9] - arc(0..p) */ // 0x72bcbe..0x72bcd7 [cs+gh]
    if (rem + Z.H >= sRef) return z.transIdx;                           // 0x72bcdc..0x72bcec, 0x72bcff [cs+gh]
}
return -1;                                                              // 0x72bcf8 [cs+gh]
```

- `0x6c4f50(p, tab, 1)` returns `tab[9] − interp(tab, p)`, the arc **remaining** to the curve's end (`0x6c5009..0x6c504d`; `p ≥ 1` → 0, `p ≤ 0` → `tab[9]`) [V cs]. Box curves run from param 0 to 1 (C's box move uses `toParamC(s, curve, 0, …)`, §2) [I].
- **The box test is not the link test's geometry.** The link rule blocks when Z's horizon reaches past the point (`arcZ + H > sRef`). A box car Z at `rem` before the box exit is `rem + sA` from our car, so the matching test would be `H − rem > sRef`. The code tests `rem + H ≥ sRef`, which is stricter by `2·rem` and uses `≥` instead of `>` [V formula; I that this is a sign slip in the original code rather than intent].
- **No self-exclusion.** The first hit is returned. The caller ignores a hit equal to `ownIdx` (`0x72e7c6`) but then does not look at later cars of that box vector [V]. For the lane-change callers the own car is a link car and is never in a box vector [I].
- It reads no junction or light state; the `ctype == 3` exclusion is in the caller.

### 7.6 What exactly is compared (scope item 2)

For a veto of car A on `link`, direction `dir`, to target lane `tl` [V cs+gh unless marked]:

1. **Leader side.** The target lane's nearest registered car ahead (`slot[tl]`: built front-to-back in the calling pass; its `pos` is the committed `+0` clamped to `stopP(link, dir, tl)`) is measured by `0x71f170`. If the slot is empty, the look-ahead `0x730fb0` is used. **Any finite result vetoes.** By Q9 #3 a leader counts when `g + G + L_A < max(H_A, bit2_A ? gap174_A + G + L_A : 0)`, with `g` measured to the leader's committed `+0` and rear [V Q9, not re-derived here].
2. **Point of reference** for the follower side: **`sA = arc(A.e.pos, link, dir)`**, A's committed `+0` (its rear reference point, Q21 §1.2), measured from the upstream end in the direction of travel. No offset is applied: not A's length `+0x16c`, not its `rear`, not `G`, not its speed.
3. **Same link** (`0x72c660`, flag 1): every car Z behind A in the vector, with `Z.lane == tl` **or** `Z.lane2 == tl` (so a car still changing out of or into `tl` counts). Z is skipped if `arcZ + Z.rear > sA`. **Z blocks if `arc(Z.e.pos, link, dir) + Z.H > sA`**, where `Z.H = [Z+0x164]` is Z's own horizon. No constant enters this comparison.
4. **Upstream links** (recursion, flag 0), for each incoming link `in` at the upstream node N whose direction bit `~leg & 1` equals `dir` (and `in ≠ link`): `sRef = linkLen(in) + sA`. **Z on `in` with lane `tl` blocks if `arc(Z.pos, in, inDir) + Z.H > linkLen(in) + sA`**, i.e. `H_Z > (distance from Z to N) + sA` [I reading]. Deeper levels add each link's length the same way.
5. **Boxes at N** (valence > 2 only): a box car Z of approach `in`, lane `tl`, with `nextLeg == link·2|dir`, blocks if `remaining(Z) + Z.H ≥ sRef` (5.5).
6. **Constants:** the budget **200.0** (`0xd22dd0`, copied to the stack at `0x731e94`). The top level spends `sA`, so the search reaches `200 − sA` metres upstream of the node, i.e. about 200 m behind A. Each upstream link spends `lenTab[in]`; the recursion stops past a node once the budget is below 0. The leg cap is **4** (`0xd26ac4`). Approaches with `ctype == 3` (all-way stop) at a junction of valence > 2 are not followed. `G = [veh+0x2a4]` (3.0) appears only inside `0x71f170` and in the lane pass's squeeze rule, not in the follower test.

### 7.7 What each read sees: committed state, or written earlier in the same sub-step

Sub-step order: prologue sort → pre-pass {(2) `0x72e2c0` + `0x72b690` for every car; (3) walks; (4) lane passes, interleaved with walks by link index} → A → C (phase0 §27 table at line 1982; Q7 §Q2) [I order, V sites].

| Read | In the lane pass | In A's vetoes |
|---|---|---|
| `e.pos` (`+0`) of A and of every Z | committed by the previous sub-step [I] | same |
| `Z.H` (`+0x164`) | **this sub-step's**, written in pre-pass step 2 (Q9 #1) [I order] | same |
| `Z.lane` / `Z.lane2` | can already hold **this pass's** change for cars ahead in this vector or on links passed earlier [V writes `0x720ff0`/`0x721050`; I order] | after every lane pass; plus A's own changes of cars already run in A |
| `slot[]` | this pass, cars ahead (front-to-back) | A's slots, cars ahead already run in A |
| own bit 2, `+0x174`, `+0x1c0` (used by `0x71f170`, `HOLDBIT`) | previous sub-step's A | before this A writes them (A writes `+0x174` after the try, `0x7357a4`), so also the previous A's |
| own bit 14, `lc & 0x40` | written here | **this sub-step's** lane pass |
| own `v` (`+0x15c`), follower `v` (squeeze) | previous C | previous C (A writes `v` only through C) |
| leader bits 1 / 18 (`HOLDBIT`, `0x735214`) | previous A / pre-pass | — |
| `Z.rear`, `Z.nextLeg`, `Z.param`, `Z.curve` | static per car, or previous C | same |
| waypoint map `veh+0x64`, `T[curLink].f48`, road type `f4`, `ctype` | live map / static | static |
| random numbers | none [V] | none [V] |
| light state (`red`) | not read [V] | not read [V] |

### 7.8 How often per car per sub-step

- **Lane pass:** one iteration per link car (each car is in one link·dir vector). Box cars are not iterated [I: they live in `veh+0x22c`], but can receive bit 15. Per iteration there is at most one lane-change attempt: either one veto (reservation branch) or one inline leader search + one `0x72e6d0` (mandatory branch), never both. There is at most one setter call and at most one bit-15 write on another car [V].
- **Veto `0x731dc0`:** at most 3 calls per car: ≤ 1 from the lane pass, and ≤ 2 from A (leader branch: left `0x735770` then right `0x735805`; or the free branch `0x735a4a`, exclusive with it) [V structure §1]. After any setter has run, bits 12/13 are in the mask and every later veto returns at `0x731dd5`. If the lane pass set bit 14, all of A's vetoes return at `0x731de0`.
- **Setters `0x720ff0` / `0x721050`:** at most one effective call per car per sub-step [V by the mask]. A clamped call (lane < 0 or ≥ 4, `0x72100f` / `0x721014`) sets no bit and builds no curve, but still writes `+0x1d0`/`+0x1d1`/`+0x1d2`.
- **`0x72e6d0`:** ≤ 3 top-level calls per car for lane changes (1 lane pass + 2 A). Each call fans out to ≤ 4 legs per node, to a depth set by the 200 m budget. Other callers: the merge test `0x72fb9d` (walk, ctype 4), two-way stop `0x73401b` (C), departure `0x72ef40`.
- **`0x72c660`:** one call per `0x72e6d0` invocation (each recursion level). **`0x72bc40`:** ≤ 4 per `0x72e6d0` invocation at a node of valence > 2.
- **Reads of a car Z by others' searches:** unbounded by Z itself. Any number of cars ahead of Z, up to 200 m, can read `Z.H` and `Z.lane`/`lane2` in one sub-step.

### 7.9 Ghidra vs capstone: every disagreement

Ghidra ran without auto-analysis and without callee signatures. It loses track of the stack after `thiscall` callees that pop their arguments, and drops `st0` returns. In every case below the capstone reading is right: it follows `esp` instruction by instruction, and the offsets agree with the other callers.

| # | Where | Ghidra | Capstone (correct) | Why |
|---|---|---|---|---|
| 1 | `0x731e8e` veto → `0x72e6d0` arg 4 | `puVar8` (= `&leadIdx`) | `newLane` (`eax = [esp+0x20]` at `0x731e74`) | after 5 pushes `[esp+0x20]` is arg 3; Ghidra mis-tracked the stack after `0x71f170` (`ret 0x20`) |
| 2 | `0x731e82` veto → budget pointer | `auStack_2 - 0xe` | `&arg5 slot`, where 200.0 is stored at `0x731e94` (`[esp+0x44]` after 7 pushes = `[esp+0x28]`) | same cause |
| 3 | `0x731ea6` veto return when the gap is finite / follower found | `param_5 >> 24` | byte `[esp+0x13]`, set to 0 at `0x731dcb` and never written again | Ghidra merged the local byte with the arg slot |
| 4 | `0x72e716` budget, `flag ≠ 0` | `fStack_4`, uninitialised: the `sRef` subtraction is lost | `*budget -= sRef` (`subss xmm0,[esp+0x38]`) | `[esp+0x38]` is arg 5 after 4 pushes |
| 5 | `0x72e6fc` arguments to `0x72c660` | none shown (`func_0x0072c660()`) | `(ownIdx, link, dir, lane, sRef, flag)` from the pushes `0x72e6eb..0x72e6f9` | no signature for the callee |
| 6 | `0x72e7c2` box-hit exclusion | compares with `iStack_38 = param_2` (link) | compares with `[esp+0x28]` = arg 1 `ownIdx` | stack offset after the `0x72bc40` call (`ret 0x18`) |
| 7 | `0x72e7b2..0x72e7b5` arguments to `0x72bc40` | `(inL, inS, unaff_EBP, unaff_EBX, fStack_14, uStack_10)` | `(inL, inS, link, dir, lane, sRef)` | Ghidra did not recover the frame (`unaff_*`); the shape is the same |
| 8 | `0x72e849` recursion arg 4 | `unaff_EBX` (Ghidra's dir) | `lane` (`[esp+0x40]` after 3 pushes = arg 4) | same |
| 9 | `0x72e84b` recursion budget pointer | `&uStack_3c` | `&budLocal` (`[esp+0x10]`, `lea eax,[esp+0x14]` after one push) | same; Ghidra's `iStack_38 = *puStack_c` is the `budLocal = *budget` copy |
| 10 | `0x734fa3` / `0x735101`, `0x734f75` / `0x7350d3` lane pass: the gap | the `st0` return is not stored; `fStack_5c` is never assigned | `fstp [esp+0x1c]` at `0x734faf` / `0x73510d` | no signature: the x87 return is dropped |
| 11 | `0x734fc5` / `0x735123` lane pass `arc(...)` | `(*puStack_14, link, uStack_c)` | `(e.pos, link, dir)` (`fld [cursor]`, push `dir`, `link`) | Ghidra aliased the cursor with slot 2's `stopParam` |
| 12 | `0x734ffd` / `0x73515b` lane pass `0x72e6d0` arg 3 / arg 6 | `uStack_18` / `auStack_66 - 0xe` / `- 0x12` | `dir` / `&budget` (`[esp+0x24]` left, `[esp+0x28]` right) | same |
| 13 | types | `0x72c660` returns `float`; transIdx compared as `float` (`-NAN` = −1) | integer compares (`cmp`, `test ecx,ecx; jl`) | type inference only; same values |

**Where they agree** [cs+gh]: every branch of all six functions (including the `*(float*)end` exit in `0x72c660`, the `≥` in `0x72bc40`, the squeeze rule, the 3-lane-middle exception, the double `|= b14`, the path pop and the slot `min`/`max` registration), every store to agent fields, and the callees and agent-field offsets.

### 7.10 Decision points in these functions

| Address | Test | Reads | Writes | Tag |
|---|---|---|---|---|
| `0x734c3b` | entry `transIdx == −1` → skip | `e.transIdx` | — | [V] |
| `0x734c54` | (always) | — | `A.lc &= ~0x40` | [V] |
| `0x734c64` | `flags & 0x14237ea` → register only | `A.flags` | slots | [V] |
| `0x734cb7` / `0x734e82` | `lane2 ≠ lane` → second slot | `+0x1d0`, `+0x1d2` | slot `lane2` | [V] |
| `0x734cf5`, `0x734d03`, `0x734d0d` | path not empty and bit 20 or 18 → reservation branch | `+0xcc`, `+0xd0`, flags | — | [V] |
| `0x734d3f` | waypoint not in `veh+0x64` → pop `path[0]` | map, path | `path`, `+0xd0` | [V] |
| `0x734ec8` | path now empty → clear 18, 20 | path | flags | [V] |
| `0x734d52`; `0x734d7e`, `0x734d85` | kerb side == dir → last lane; one-way bit 3 and side 0 → last lane; else 0 | map value byte 2, `dir`, `T[curLink].f48` | `+0x1d3` | [V]; side = kerb [I] |
| `0x734daa` | `lane == lc3` → slots only | `+0x1d2`, `+0x1d3` | — | [V] |
| `0x734db8` | (lane ≠ lc3) | — | clear bit 14 | [V] |
| `0x734dbb` | `lane > lc3` → left wrapper, else right | lanes | — | [V] |
| `0x734abd`, `0x734ac6` | `lane == 0` or `lc & 0x40` → no try | `+0x1d2`, `+0x1d4` | `lc |= 0x40` after the try | [V] |
| `0x734df3` | `lane + 1 < laneCount` | lane, `laneCount` | — | [V] |
| `0x734de1` / `0x734e24` | veto true → setter | veto | lanes, bit 12/13, curve | [V] |
| `0x734edf` | `0x7227d0` false → clear bit 14 | route, static | `+0x1d3`, bit 14 | [V]; `0x7227d0` not expanded |
| `0x734eee`, `0x734f03` | `lane == lc3` or `v ≤ 0` → hold-bit rule | lanes, `+0x15c` | — | [V] |
| `0x73528e`, `0x7352a6`, `0x7352ad` | leader exists and has bit 1 or 18 → clear 14, else set 14 | `+0x1c0`, leader flags | bit 14 | [V] |
| `0x734f39` | `lane > lc3` → left, else right | lanes | — | [V] |
| `0x734f42` / `0x7350a0` | target lane out of range → bit 14 | lane, `laneCount` | bit 14 | [V] |
| `0x734f5c` / `0x7350ba` | target slot empty → look-ahead, else leader gap | `slot[tl]` | (`0x730fb0` may rebuild A's curve) | [V]; curve [I] |
| `0x735019` / `0x735177` | `gap == FLT_MAX` | gap | — | [V] |
| `0x73501e` / `0x73517c` | no follower → change | `F` | setter | [V] |
| `0x73518a`, `0x735193` | 3-lane road and lane 1 → bit 14 only | `rt.f4`, `+0x1d2` | bit 14 | [V] |
| `0x7351a9`, `0x7351b0` | (follower, no leader) | — | `F.flags |= b15`, own bit 14 | [V] |
| `0x735038`, `0x73503e` / `0x7351bf`, `0x7351c5` | no follower, or follower == leader | `F`, `leadIdx` | — | [V] |
| `0x73522e`, `0x735235` | leader has bit 1 or 18 → bit 14 only | leader flags | bit 14 | [V] |
| `0x735058` / `0x7351d7` | (follower ≠ leader, leader present) | — | `F.flags |= b15` | [V] |
| `0x73506b`, `0x735078`, `0x735089` / `0x7351ea`, `0x7351f7`, `0x735208` | `0 < gap < G` and follower `v == 0` → change | gap, `[veh+0x2a4]`, `F.+0x15c` | setter | [V]; meaning [I] |
| `0x73523f`, `0x735248` | 3-lane and lane 1 → bit 14, else bits 16 and 14 | `rt.f4`, `+0x1d2` | bits 14, 16 | [V] |
| `0x72100f`, `0x721014` (`0x721074`) | new lane < 0 or ≥ 4 → clamp, no bit | `+0x1d2` | `+0x1d0..+0x1d2`; else bit 12/13, `+0x198`, curve | [V] |
| `0x731dd5` | `flags & 0x14237ea` → 0 | own flags | — | [V] |
| `0x731de0` | bit 14 → 0 | own flags | — | [V] |
| `0x731e0a` | target slot empty → look-ahead, else leader gap | slot | (curve, as above) | [V] |
| `0x731e5f` | gap finite → 0 | gap (own `H`, bit 2, `+0x174`, `+0x16c`, `G`; leader `+0`, rear) | — | [V]; formula per Q9 #3 |
| `0x731ea4` | follower search −1 → 1 | §7.3 | — | [V] |
| `0x72e704` | own-link scan hit → return | §7.4 | — | [V] |
| `0x72e714` | flag → budget −= sRef, else −= lenTab | flag, `[[veh+0xa4]+0x90]` | `*budget` | [V] |
| `0x72e73d` | budget < 0 → −1 | budget | — | [V] |
| `0x72e76b` | > 4 legs → cap 4 | `0x60a2a0` count | — | [V] |
| `0x72e782` | valence > 2 → box loop | n | — | [V] |
| `0x72e7c0`, `0x72e7c6` | box hit ≠ own → return | §7.5 | — | [V] |
| `0x72e7dc` | `ctype(N, in) == 3` → drop leg | junction control type | `ids[k] = −1` | [V] |
| `0x72e817`, `0x72e81d`, `0x72e823` | leg −1, same link, direction ≠ dir → skip | leg | — | [V] |
| `0x72e856` | recursion hit → return | — | `budLocal` (via callee) | [V] |
| `0x72c68f` | empty vector → −1 | vector | — | [V] |
| `0x72c6a0`, `0x72c6b9` | flag: skip to own entry; not found → −1 | `transIdx` | — | [V] |
| `0x72c6c8`, `0x72c6d2` | dead entry or own → skip | `transIdx` | — | [V] |
| `0x72c6f3`, `0x72c6fe` | `Z.lane` or `Z.lane2` == lane | `Z+0x1d2`, `Z+0x1d0` | — | [V] |
| `0x72c70c` | wrong lane and `Z.pos == *(float*)end` → −1 | `+0`, the word past the vector | — | [V]; meaning [I] |
| `0x72c755` | flag and `arcZ + rear > sRef` → skip | `Z+0`, `Z+0x170` | — | [V] |
| `0x72c76c` | `arcZ + Z.H > sRef` → return Z | `Z+0`, `Z+0x164` | — | [V] |
| `0x72bc5f` | empty box vector → −1 | box vector | — | [V] |
| `0x72bc87` | dead entry → skip | `transIdx` | — | [V] |
| `0x72bca4`, `0x72bcaf` | lane match | `Z+0x1d2`, `Z+0x1d0` | — | [V] |
| `0x72bcbc` | `Z.nextLeg == link·2|dir` | `Z+0xa0` (int16) | — | [V] |
| `0x72bcec` | `remaining(Z) + Z.H ≥ sRef` → return Z | `Z+0x178`, `Z+0x134` table, `Z+0x164` | — | [V]; sign [I] |

### 7.11 Open
- `0x730fb0` (look-ahead) and `0x71f170` (leader gap) are named, not expanded; their exact "found" condition is taken from Q9 #3.
- `0x7227d0` (route target lane, 18 write sites) is not expanded.
- Bit 15 on a box car or on a car 200 m upstream: whether it is ever consumed in a sensible way (5.1 notes) was not traced.
- The flag-1 callers `0x73401b` / `0x72ef40`: whether their car is in the scanned link's vector (5.3, last note) was not checked.


## 8. Q22 / A4 — Lot pass, the gate, the intent lists, the junction controller's timing

*Inside §8, a bare reference §1–§7 means §8.1–§8.7 of this file; other documents are named (Q10 = this file's §1–§4).*

Same notation as this file ( see its "Notation" section; `⟨h⟩` = read of `h = [veh+0x29c]`; `G = [veh+0x2a4]`; `geom = [veh+0xdc]`; `T[link] = [veh+0x21c] + link·0x4c`; `startP`/`stopP`/`arc`/`toParam`/`arcC`/`toParamC`/`leg`/`laneOn`/`node`/`ctype` as defined there).

### 8.S Sources and tools (A4)

- **Image:** `image_mem.bin` (raw dump, base `0x400000`, `.text` decrypted). No process access.
- **Disassembler:** capstone 5.0.7 in Python (`fn.py` in the local scratch folder `re_junction`, not in the repo; recursive-descent lister; run at idle priority). Listings written this pass:
  `a4_l_72e970.txt` (departure), `a4_l_72d3d0.txt` (lot drive), `a4_l_7221d0.txt` (arrival), `a4_l_72f9c0.txt` (gate), `a4_l_6c65b0.txt` (controller), `a4_l_735d90.txt` (pre-pass), `a4_l_736080.txt` (sub-step driver), `a4_l_729ed0.txt` (EnterRoadFromLot), `a4_l_72b890.txt` (room test), `a4_l_71dc10.txt` (wait flags), `a4_l_6d1fc0.txt`, `a4_l_60b2c0.txt`, `a4_l_83bbd0.txt`, `a4_l_71da20.txt`.
- **Decompiler cross-check:** Ghidra 12.2 headless (a local headless wrapper, portable Ghidra 12.2 + JDK 25, same image, no auto-analysis). It was run **once** (one batch, 11 functions); it was not used again, so nothing else was decompiled and the rest of the work uses only the capstone listings and the `g_*.c` files already written. Output used: `g_0x72f9c0.c`, `g_0x72e970.c`, `g_0x72d3d0.c`, `g_0x7221d0.c`, `g_0x6c65b0.c`, `g_0x735d90.c`, `g_0x72b890.c`, `g_0x729ed0.c`, `g_0x6c6c80.c`, `g_0x6c74a0.c`, `g_0x720920.c`.
- **Provenance tag on every pseudo-code line** (after the address): `{CG}` = control flow and callee agree in both the capstone listing and Ghidra; `{C}` = from the capstone listing only (Ghidra absent, wrong or silent there); `{G}` = Ghidra only (none in this file: every Ghidra statement used was checked against the listing). **Argument lists, stack slots and calling conventions always come from the capstone listing** (Ghidra has no callee signatures and no stack analysis here, so its argument lists are unreliable; see §6).
- [V] = read in the code at the given address; [I] = inferred.

Calling conventions [V]: every `0x7xxxxx` car function here is `__thiscall(ecx = veh)`, callee pops. Helpers `0x6c....` are `__thiscall(ecx = geom)` unless noted. `0x624b10`, `0x41d620`, `0x71da20` are `__cdecl` (caller `add esp`).

---

### 8.1 The lot pass

#### 8.1.0 Where it runs [V]

Pass D of the sub-step body `0x736080` (one call per car step), after C (#12) and C' (#13):

```c
for (node in lotMap /* buckets [veh+0x16c], count [veh+0x170], chain +0x38 */) {   // 0x736435..0x736472 {C}
    E = node.elems;  n = (node.elemsEnd - node.elemsBegin) / 0x24;                 // 0x736478..0x7364a0 {C}
    for (i = 0; i < n; i++) {                                                       // 0x7364b4 … 0x73659e {C}
        el = E + i*0x24;            /* el+0x00 = vec0 (in), el+0x10 = vec1 (out) */
        if (vec0 empty && vec1 empty) continue;                                     // 0x7364c3..0x7364cd {C}
        if (!vec0.empty) lotDrive_0x72d3d0(&el.vec0, i);       /* thiscall, ret 8 */ // 0x7364df {C}
        if (!vec1.empty) depart_0x72e970(&el.vec1, i);         /* thiscall, ret 8 */ // 0x7364f7 {C}
        node = lotMap.find(node.key);   /* re-lookup: the calls may rehash */       // 0x7364fc..0x736588 {C}
    }
}
```
- So **both lot functions run once per car step**, each over a whole lot-element vector, in element order, `vec0` before `vec1` [V].
- They read `h` (`0x72d524`, `0x72eb18`) ⟨h⟩ [V].
- New-entry marker in lot vectors: `e.next == -1.0f` (`0xcf8d54`) → set `e.next = e.pos` and skip this pass (`0x72d3ff..0x72d417`, `0x72e9ad..0x72e9c6`) [V]. Both functions append moved cars with that marker, so a car is stepped at most once per pass [V].

Field names used below (in addition to PSEUDO_CAR_STEP):

| Field | Name | Evidence |
|---|---|---|
| `[A+0x04..+0x30]` | `bez`: a cubic Bézier stored by component: `x[4]` at `+0x04`, `y[4]` at `+0x14`, `z[4]` at `+0x24` | writes `0x72f506..0x72f590`, `0x7226eb..0x72276f` [V] |
| `[A+0x48]`, `[A+0x4c]`, `[A+0x54]` | lot key / origin ids passed to `lotOf` | `0x72e9e7..0x72e9f9` [V]; meaning [I] |
| `[A+0x17c]` | `nextParam`; in the lot pass: the param of the car's road connection point | `0x72ee0c`, `0x72efef` [V] |
| `[A+0x19c]` | lateral jitter, in lanes | `0x72f0b7`, `0x72a02c` [V] |
| `[A+0x1d4]` byte, bit 5 (`0x20`) | `noInsertTest`: skips both insertion tests | `0x72eeb7`, `0x72ef07` [V]; meaning [I] |
| `A.flags` bit 1 | in the lot: "held while the lot exists" | `0x72e9e3..0x72ea0a` [V]; set by EnterRoadFromLot `0x72a1c4` [V] |
| bit 11 | lot drive ends by EnterLink instead of parking | `0x72d6f4..0x72d7e3` [V]; meaning [I] |
| bit 17 | on the pull-out curve | set `0x72efe1` [V] |
| bit 22 | on the pull-in curve (lot arrival) | set `0x72230a` [V] |
| bit 23 | departing car still on its lot-element curve `A.curve` | test `0x72eb40`, clear `0x72ebc2` [V] |
| bit 25 | parked / waiting to depart | cleared `0x72efd1`; set to `0x2000000` alone by `0x720920` (Ghidra) [V]; meaning [I] |
| bit 28 | lot drive: parking refused, retry | set `0x72d81d`, test `0x72d4ad`, `0x72d7e8` [V] |
| `rec+0x38` | where the car is: `elem*2 \| side` in a lot, `link*2 \| dir` on a road | `0x72ed8e`, `0x72d6bc`, `0x72a11f` [V] |
| `lot+0x108c` | lot element curves, 40 bytes each | `0x72ebe5`, `0x72d54e` [V] |
| `rt = [veh+0xa8] + [[veh+0x110] + link·0x38 + 0x14]·0x20` | road type record of a link: `rt+4` lane count per direction [I], `rt+8` lane width [I], `rt+0x10` lateral base [I] | `0x72ee62..0x72ee78`, `0x72eea9`, `0x72f24d` [V] |

#### 8.1.1 Departure `0x72e970(vec1, elemIdx)`, `__thiscall(veh)`, `ret 8`

Frame `B` = `esp` after `push ebx/ebp/edi` (`orig − 0x114`): `cur [B+0x18]`, `end [B+0x78]`, `elemIdx [B+0x11c]`, `lotGone` byte `[B+0x13]` (later reused for `pastLine`), `lot [B+0x14]` (later reused for `link`), `left [B+0x1c]`, `lane [B+0x20]`, `elemCurve`/`rt`/`transIdx` `[B+0x24]` (one slot, reused), `pIns [B+0x28]`, `pos [B+0x2c..0x34]`, `rest [B+0x38]`, `tan [B+0x3c..0x44]`, `ds [B+0x48]`, `dirSign [B+0x4c]`, `T0 [B+0x50..0x58]`, `tol [B+0x5c]`, `P0 [B+0x60..0x68]`, `sConn [B+0x6c]`, `dist [B+0x70]`.

```c
for (e = vec1.begin; e != vec1.end; e += 20) {                                    // 0x72e9a0 … 0x72f5d1 {CG}
    if (e.transIdx < 0) continue;                                                  // 0x72e9a0 {CG}
    if (e.next == -1.0f) { e.next = e.pos; continue; }        /* new entry */      // 0x72e9ad..0x72e9c6 {CG}
    A = agentMap.find(&e.transIdx);                           /* 0x728e30 */       // 0x72e9d2 {CG}
    lotGone = 0;                                                                   // 0x72e9de {CG}
    if (A.flags & b1) {                                                            // 0x72e9e3 {CG}
        if (lotOf_0x6d1fc0(geom; &A.u4c, A.u48, A.u54)) continue;  /* held */      // 0x72e9f9, 0x72ea00 {CG}
        A.flags &= ~b1;  lotGone = 1;                                              // 0x72ea06, 0x72ea0a {CG}
    }
    rec = recs + e.transIdx*0x5c;                                                  // 0x72ea0f..0x72ea17 {CG}
    speed_0x71db30(A, rec);                                   /* v toward target, ⟨h⟩ inside */ // 0x72ea1e {CG}
    if ((A.flags & b0) && 2.0f > A.v) {                                            // 0x72ea23, 0x72ea35 {CG}
        A.v = 0.0f;                                                                // 0x72ea4d {CG}
        if (A.flags & b4) { A.flags &= ~b4; goto LEAVE; }                          // 0x72ea55..0x72ea61 {CG}
    }
    if (lotGone) goto LEAVE;                                                       // 0x72eae7 {CG}
    lot = lotOf_0x6d1fc0(geom; &A.u4c, A.u48, A.u54);                              // 0x72eb04 {CG}
    if (!lot) goto LEAVE;                                                          // 0x72eb0f {CG}
    ds = h * A.v;  left = 0.0f;                               /* ⟨h⟩ */            // 0x72eb18..0x72eb31 {CG}
    if (!(ds > 0.0f)) continue;                                                    // 0x72eb37 {CG}
    if (A.flags & b23) {                                      /* still on A.curve */ // 0x72eb40 {CG}
        s = arcC(e.pos, &A.curve, 0) + ds;                    /* x87 fadd */       // 0x72eb64, 0x72eb6d {CG}
        toParamC(s, &A.curve, 0, &e.next, &left);                                  // 0x72eb87 {CG}
        if (left == 0.0f) continue;                           /* stays on curve */ // 0x72eb92..0x72eb9d {CG}
        e.pos = 1.0f;  A.flags &= ~b23;  ds = left;                                // 0x72ebbe, 0x72ebc2, 0x72ebcd {CG}
        lotGraph_0x60a370(lot+4; elemIdx, &A.bez);            /* load element Bézier */ // 0x72ebd3 {CG}
    }
    elemCurve = lot.curves[elemIdx];                          /* [lot+0x108c] + elemIdx*40 */ // 0x72ebe1..0x72ec05 {CG}
    s = arcC(e.pos, elemCurve, 1) + ds;                                            // 0x72ec09, 0x72ec0e {CG}
    toParamC(s, elemCurve, 1, &e.next, &left);                                     // 0x72ec30 {CG}
    if (!(left > 0.0f)) continue;                             /* moved inside element */ // 0x72ec42 {CG}
    do {                                                                           // 0x72ec57 {CG}
        nx = succ_0x60b2c0(lot+4; elemIdx, 0);   /* the single successor, or -1 */ // 0x72ec61 {CG}
        if (nx == -1) goto LEAVE;                             /* end of lot path */ // 0x72ec6b {CG}
        toParamC(left, lot.curves[nx], 1, &e.next, &left);                         // 0x72eca0 {CG}
        if (left == 0.0f) lotGraph_0x60a370(lot+4; nx, &A.bez);                    // 0x72ecab..0x72ecc4 {CG}
    } while (left > 0.0f);          /* NB: succ is taken from elemIdx again each time */ // 0x72ecd6 → 0x72ec50 {CG}
    if (nx == elemIdx) continue;                                                   // 0x72ecdc {CG}
    it = lotMap_0x42f6e0(veh+0x168; &A.u4c);                                       // 0x72ecfb {CG}
    if (it == lotMap.end) continue;                                                // 0x72ed13 {CG}
    ne = { pos = e.next, next = -1.0f, u8 = e.uc, uc = e.uc, transIdx = e.transIdx }; // 0x72ed1c..0x72ed79 {CG}
    e.transIdx = -1;                                                               // 0x72ed32 {CG}
    pushBack_0x7270f0(&it.node.elems[nx].vec1, &ne, A, -1);                        // 0x72ed82 {CG}
    rec.u38 = nx*2 | 1;                                                            // 0x72ed87..0x72ed8e {CG}
    continue;

LEAVE:                                         /* try to enter the road */         // 0x72ea64
    link = A.curLeg >> 1;  dir = A.curLeg & 1;                                     // 0x72ea64..0x72ea72 {CG}
    if (link == -1 || link < 0 || link >= graph.flagCount                          // 0x72ea76..0x72ea93 {CG}
        || (graph.linkFlags[link] & 1)) {                /* [[veh+0xa4]+0x6c][link] */ // 0x72ea98 {CG}
        if (!veh->vf_0xcc /*0x71edb0*/(A, &link, &A.nextParam, rec)) {             // 0x72eaba, 0x72eabe {CG}
            t = e.transIdx;  e.transIdx = -1;                                      // 0x72eac4..0x72eace {CG}
            sim->vf_0x1ec(t);                    /* [veh+0x44]; drop the trip [I] */ // 0x72eae0 {CG}
            continue;
        }
        r  = veh->vf_0xf4 /*0x733760*/(rec.u30, 1);                                // 0x72eda6 {CG}
        dir = veh->vf_0x160 /*0x7278d0*/(r, e.transIdx, link, A.nextParam);        // 0x72edc9 {C: args}
        replan_0x7294b0(A, rec, e, link, dir, 1);                                  // 0x72edde {C: args}
    }
INSERT:                                                                            // 0x72ede7
    tol = ([veh+0x30] == 0x6afe622f) ? 50.0f : 10.0f;    /* 0xd851ac / 0xd29da0 */ // 0x72ede7..0x72ee06 {CG}
    sConn = arc(A.nextParam, link, dir);                                           // 0x72ee1e, 0x72ee23 {CG}
    toParam(G + A.len + sConn + tol, link, dir, &pAhead, &rest);   /* x87 adds */  // 0x72ee27..0x72ee53 {CG}
    rt = roadType(link);                                                           // 0x72ee62..0x72ee7f {CG}
    lane = (side_0x83bbd0(e.transIdx, link, A.nextParam) == dir) ? rt.u4 - 1 : 0;  // 0x72ee9c..0x72eead {CG}
    if (!(A.u1d4 & 0x20)) {                                                        // 0x72eeb7 {CG}
        if (roomAhead_0x72b890(e.transIdx, lane, link, dir,                        // 0x72eef5 {C: args}
                               A.nextParam, pAhead, &tmpPos, &tmpRear) != -1)
            continue;                                    /* REFUSED: a car ahead */ // 0x72eefa {CG}
    }
    dist = 200.0f;                                                   /* 0xd22dd0 */ // 0x72ef0e {CG}
    if (!(A.u1d4 & 0x20)) {                                                        // 0x72ef07 {CG}
        if (searchUp_0x72e6d0(e.transIdx, link, dir, lane, sConn, &dist, 1) != -1) // 0x72ef40 {C: args}
            continue;                                    /* REFUSED: a car behind */ // 0x72ef48 {CG}
    }
    t = e.transIdx;  e.transIdx = -1;                    /* leaves the lot vector */ // 0x72ef4e..0x72ef74 {CG}
    toParam(sConn + tol, link, dir, &pIns, &rest);                                 // 0x72ef55, 0x72ef8a {CG}
    if (!veh->vf_0x15c /*EnterRoadFromLot 0x729ed0*/(t, link, dir, pIns)) {        // 0x72efac, 0x72efb0 {C: args}
        sim->vf_0x1ec(t);                                /* drop the trip [I] */   // 0x72f5c0 {C: arg}
        continue;
    }
    veh->vf_0x14c /*0x7242d0*/(A, rec);                                            // 0x72efc2 {CG}
    A.lane = lane;  A.nextParam = pIns;                                            // 0x72efd7, 0x72efef {CG}
    A.flags = (A.flags & ~b25) | b17;                    /* on the pull-out curve */ // 0x72efd1, 0x72efe1 {CG}
    graph_0x60a370(graph; link, &bzL);                                             // 0x72f001 {CG}
    P0 = rec.pose(+0x3c..+0x44);  if ([veh+0x30] == 0xcad37bd0) P0.z -= 12.0f;    // 0x72f006..0x72f038 {CG}
    T0 = rec(+0x48..+0x50);  dirSign = (float)(1 - 2*dir);                         // 0x72f04b..0x72f088 {C: dirSign}
    pastLine = crossing_0x71f7f0(link, dir, A.nextParam, A.lane);   /* → [B+0x13] */ // 0x72f08e, 0x72f0a0 {CG}
    A.u19c = rand_0x71da20(0.0f, 0.05f) + 0.5f;  /* U[0.45,0.55], LCG 0x1037954 */ // 0x72f093..0x72f0b7 {CG}
    nLink = A.nextLeg >> 1;  nDir = A.nextLeg & 1;                                 // 0x72f0bd..0x72f0cd {CG}
    if (nLink == -1 || (!(rest > 0.0f) && !pastLine)) {          /* stays on link */ // 0x72f0d1..0x72f0ee {CG}
        A.nextLeg = link*2 | dir;                                                  // 0x72f2a5..0x72f2b6 {CG}
        graph_0x60a370(graph; link, &bzN);                                         // 0x72f2c4 {CG}
        bezPoint_0x624b10(&bzN, pIns, &pos, &tan);       /* cdecl */              // 0x72f2e3 {CG}
        nrm = unit(-tan.y, tan.x, 0);   S = dirSign;                               // 0x72f2ec..0x72f368 {CG}
    } else {                                                     /* onto next leg */
        graph_0x60a370(graph; nLink, &bzN);                                        // 0x72f103 {CG}
        if (pastLine) A.nextParam = startP(nLink, nDir, A.lane);                   // 0x72f10f..0x72f12e {CG}
        else          toParam(rest, nLink, nDir, &A.nextParam, &rest);             // 0x72f156 {CG}
        bezPoint_0x624b10(&bzN, A.nextParam, &pos, &tan);                          // 0x72f177 {CG}
        nrm = cross_0x41d620(...);  S = (float)(1 - 2*nDir);  rt = roadType(nLink); // 0x72f17c..0x72f1f1 {CG}
    }
    off = ((A.lane + A.u19c) * rt.u8 + rt.u10) * ([veh+0x1cc] ? -1 : 1) * S;       // 0x72f1f9..0x72f264 / 0x72f34e..0x72f39e {C: S, see §6 D3}
    P3 = pos + nrm*off;  T3 = tan*S;                                               // 0x72f268..0x72f2a0 / 0x72f3a2..0x72f3d7 {CG}
    d  = 1.5f * |P3 - P0|;                                       /* 0xd077a8 */    // 0x72f3db..0x72f41d {CG}
    k3 = min(1, d/|T3|) / 3;  k0 = min(1, d/|T0|) / 3;           /* 0xd03068 */    // 0x72f44d..0x72f4e6 {CG}
    A.lane2 = A.u1d1 = A.lane;                                                     // 0x72f49b, 0x72f4a1 {CG}
    A.bez = { P0, P0 + T0*k0, P3 - T3*k3, P3 };                  /* SoA */         // 0x72f506..0x72f590 {CG}
    buildArc_0x6c68e0(geom; &A.bez, &A.curve);                                     // 0x72f5a9 {CG}
}
```

What the departure decides, per car per car step [V unless marked]:
- **The insertion gate is two tests, both skipped when `A.u1d4 & 0x20`:**
  1. `roomAhead_0x72b890` (§1.2): no car on `lane` of `(link, dir)` whose committed `pos`, or its rear point, is in `(nextParam, pAhead]`, where `pAhead` is `G + len + tol` beyond the connection point (17.2 m with G = 3, L = 4.2, tol = 10).
  2. `searchUp_0x72e6d0(…, sConn, &dist = 200, 1)`: no car within 200 m upstream of the connection point on `lane`. **`sConn` is an arc length**, not a param (`0x72ee23`); the gate's merge call also passes an arc length (`linkLen`, `0x72fb6a`).
- **No yield to other lanes or to oncoming traffic** (only `lane` of `(link, dir)` is read) [V for these two callees' arguments; I that their bodies read no other lane].
- **Lane** = `rt.u4 − 1` if the car's pose is on side `dir` of the link (`0x83bbd0`: sign of the dot product of (rec pose − link point) with the link normal, flipped by `[veh+0x1cc]`), else 0 [V formula; I "curb lane"].
- **Insertion point** = `tol` (10 m; 50 m for system `0x6afe622f`) past the connection point (`0x72ef55`).
- **Refusal leaves no mark**: no flag, counter or timer is written on refusal. `e.next` keeps whatever the element walk wrote. The car retries in the next car step, as long as it reaches `LEAVE` again: that needs `ds = h·v > 0` and the path end within `ds` (`0x72eb37`, `0x72ec6b`), or the `b0 && v < 2 && b4` snap, or `lotGone`, or `lot == 0` [V]. A car whose `v` reaches 0 without bit 4 does not retry [I: whether `0x71db30` can leave `v = 0` here depends on its target, not read].
- **Random number:** one draw from the second LCG (`0x1037954` via `0x929010`) per successful departure (`0x72f0a9`); none on refusal [V].
- **Successor quirk:** `succ_0x60b2c0` is always called with the starting `elemIdx` (`ebp` is reloaded from `[B+0x11c]` at `0x72ec50`), so the loop re-applies `toParamC` on the same next element with the shrinking `left` [V]; the car never moves more than one element per call [I effect].

#### 8.1.2 Callees of the gate side of the departure

**`roomAhead_0x72b890(ti, lane, link, dir, pFrom, pTo, &outPos, &outRear)`, `ret 0x20`** [V, listing; Ghidra agrees on the loop]:
```c
V = linkLanes[link][dir];   /* [veh+0x110] + link*0x38 + 0x18 + dir*0x10 */       // 0x72b89a..0x72b8b6 {CG}
for (c = V.end - 1; c >= V.begin; c--) {                     /* from the back */   // 0x72b8d4 … 0x72ba74 {CG}
    if (dir == 0 ? !(c.pos > pFrom) : !(pFrom > c.pos)) continue;   /* ahead only */ // 0x72b8e4..0x72b8f6 {CG}
    if (c.transIdx < 0 || c.transIdx == ti) continue;                              // 0x72b902, 0x72b90a {CG}
    C = agentMap.find(&c.transIdx);                                                // 0x72b91b {CG}
    if (C.lane != lane && C.lane2 != lane) continue;                               // 0x72b922..0x72b93a {CG}
    if ((C.flags & b22) && C.v > 0.0f) continue;      /* pulling into a lot */     // 0x72b940..0x72b95a {CG}
    r = arc(c.pos, link, dir) + C.rear;                                            // 0x72b985..0x72b996 {CG}
    pR = (r > 0) ? toParam(r, link, dir) : (float)dir;                             // 0x72b9c9 / 0x72b9dc {CG}
    if (c.pos in (pFrom, pTo] || pR in (pFrom, pTo]) {       /* by dir */          // 0x72b9ec..0x72ba30 {CG}
        *outPos = c.pos;  *outRear = (r < 0) ? C.rear - r : C.rear;                // 0x72ba10..0x72ba56 {CG}
        return c.transIdx;                                                         // 0x72ba5a {CG}
    }
}
return -1;                                                                         // 0x72ba7d {CG}
```
It reads the **committed** `+0` of every entry, **including entries appended earlier in the same pass** (it walks the vector as it stands).

**`EnterRoadFromLot_0x729ed0(ti, link, dir, pIns)` = `vf_0x15c`, `ret 0x10`** [V: vtable `0xd26b84` holds `0x729ed0` at `+0x15c` and `0x7368e0` at `+0x94` = slot 37; I: that the cartraffic instance uses this vtable]:
```c
rec = recs + ti*0x5c;  A = agentMap.find(&ti);                                     // 0x729edd..0x729ef3 {CG}
veh->vf_0x11c /*0x729d50*/(ti, -1);                                                // 0x729f09 {C: args}
rec.u30 = first stop s in rec.stops with veh->vf_0xf4(s,1).u30 > 0; 0x71e650(A, rec, ti) if found // 0x729f30..0x729f7a {CG}
if (rec.u30 < 0) return 0;                                                         // 0x729f83 {CG}
rec.u38 = -1;  lc = 0.0f;                                                          // 0x729f90, 0x729fce {CG}
if (ti == sim->vf_0x1dc(sim->vf_0x1d8(&tmp, ti))) {   /* [I: a selected/followed car] */ // 0x729fd4..0x729fea {C}
    if (rt.u4 >= 1) { A.u19c = 0.45f + 0.1f*rand(LCG 0x1037954); lc = rt.u4 - A.u19c; stop.u78 = FLT_MAX; } // 0x72a007..0x72a034 {CG}
    else            lc = randInt_0x928fe0(rt.u4) + 0.5f*(...);                     // 0x72a03b..0x72a09e {C}
}
tmp = { pos = pIns, next = pIns, u8 = lc, uc = lc, transIdx = ti };   /* +0 == +4 */ // 0x72a0b6..0x72a0dd {C}
replan_0x7294b0(A, rec, &tmp, link, dir, 1);                                       // 0x72a0e1 {CG}
if (A.curLeg == -1) return 0;                                                      // 0x72a0ea {CG}
pushBack_0x7270f0(&linkLanes[link][dir], &tmp, A, link);    /* appended at the back */ // 0x72a111 {CG}
rec.u38 = link*2 | dir;                                                            // 0x72a116..0x72a11f {CG}
/* pose lookup through sim->vf_0x1d4 / vf_0x88 / 0x7b70b0; if a non-zero pose: */  // 0x72a122..0x72a1be {CG}
    A.flags |= b1;  rec.pose(+0x3c..+0x44) = that pose;                            // 0x72a1c4..0x72a1d2 {CG}
return 1;                                                                          // 0x72a1da {CG}
```

#### 8.1.3 "At most one lot exit per link direction per step": where it comes from

**There is no flag and no counter** [V, by the complete write lists of `0x72e970`, `0x729ed0` and pass D above: they write only the car (`A`, `rec`, its lot/link entries), the trip (`sim->vf_0x1ec`), the second LCG and, in `0x729ed0`, `stop.u78`; nothing keyed by link or link-direction].

The limit is **emergent**, from the order of reads and writes inside one pass D [V for each step; I for the conclusion]:
1. Car X departs: `EnterRoadFromLot` appends X to `linkLanes[link][dir]` with `pos = pIns = toParam(sConn + tol)` (`0x72a111`), and the departure sets `X.lane` (`0x72efd7`) and `X.lane2` (`0x72f49b`) before the loop moves on.
2. Car Y of the same lot element, later in the same `vec1` loop (or of a later element / lot in the same pass D), with the same connection point and lane: `roomAhead_0x72b890` walks `linkLanes[link][dir]` from the back, meets X first, and X's `pos` lies in Y's window `(pConn, toParam(sConn + G + len + tol)]` because `tol < G + len + tol`. Y is refused (`0x72eefa`).
3. X is not skipped by the bit-22 rule (`0x72b946`): departing cars do not carry bit 22 [I: bit 22 is cleared when a car is handed to the lot, `0x7345b4..0x7345d8` / `0x7348dc..0x73492f` per junction_step_rules].

Consequences:
- The limit is per **(connection point, lane)**, not per link direction. Two lots whose windows do not overlap can each release one car onto the same link direction in the same car step [I].
- It is not "per step" either: Y stays refused while X (or any car) is in the window, which is game-time (X has to travel about `G + len` = 7.2 m) [I]. At a fine step this can take several car steps; at a coarse step one.
- A car with `A.u1d4 & 0x20` skips both tests and is never limited [V].

#### 8.1.4 Lot drive `0x72d3d0(vec0, elemIdx)`, `__thiscall(veh)`, `ret 8`

Frame `B` = `orig − 0x50`: `cur [B+0x10]`, `left [B+0x14]`, `lot [B+0x18]`, `key [B+0x1c]`, `elemCurve [B+0x24]`, `ds [B+0x28]`, `end [B+0x30]`, `elemIdx [B+0x58]`.

```c
for (e = vec0.begin; e != vec0.end; e += 20) {                                    // 0x72d3f2 … 0x72d6d7 {CG}
    if (e.transIdx < 0) continue;                                                  // 0x72d3f2 {CG}
    if (e.next == -1.0f) { e.next = e.pos; continue; }                             // 0x72d3ff..0x72d417 {CG}
    A = agentMap.find(&e.transIdx);  rec = recs + e.transIdx*0x5c;                 // 0x72d423..0x72d432 {CG}
    speed_0x71db30(A, rec);                                                        // 0x72d439 {CG}
    key = sim->vf_0x8c /*0x5e45c0*/(&A.u4c);                                       // 0x72d44d {CG}
    if (!key || !(A.flags & b11)) {                                                // 0x72d455..0x72d462 {CG}
        A.flags &= ~b1;                                                            // 0x72d464 {CG}
        if (A.path.empty() || sim->vf_0x1f8 /*0x5e4a80*/(A.path[0]).uc == 0) {     // 0x72d468..0x72d48a {CG}
            lotGoneFallback_0x720920(e, A, rec);   /* new stop + re-park, or drop */ // 0x72d491 {CG}
            continue;
        }
    }
    left = 0.0f;                                                                   // 0x72d4a2 {CG}
    if (A.flags & b28) goto END;                         /* waiting to park */     // 0x72d4b3 {CG}
    if (A.flags & b0) {                                                            // 0x72d4b9 {CG}
        if (A.v <= 2.0f && (A.flags & b4)) { A.flags &= ~b4; A.v = 0.0f; goto END; } // 0x72d4cd..0x72d4ea {CG}
        if (A.v <= 0.1f) A.v = 0.0f;                             /* 0xd851a8 */    // 0x72d4ef..0x72d4fc {CG}
    }
    lot = lotFromKey_0x6d1a00(geom; key, A.u48, A.u54);                            // 0x72d513 {CG}
    if (!lot) { lotGoneFallback_0x720920(e, A, rec); continue; }                   // 0x72d51e → 0x72d48c {CG}
    ds = h * A.v;  if (!(ds > 0.0f)) continue;           /* ⟨h⟩ */                 // 0x72d524..0x72d541 {CG}
    elemCurve = lot.curves[elemIdx];                                               // 0x72d54e..0x72d567 {CG}
    toParamC(arcC(e.pos, elemCurve, 0) + ds, elemCurve, 0, &e.next, &left);       // 0x72d56b..0x72d58e {C: curve arg, §6 D5}
    if (!(left > 0.0f)) continue;                                                  // 0x72d5a0 {CG}
    do {                                                                           // 0x72d5a6 {CG}
        nx = succ_0x60b2c0(lot+4; elemIdx, 1);                                     // 0x72d5b4 {CG}
        if (nx == -1) goto END;                          /* end of lot path */     // 0x72d5be → 0x72d6e7 {CG}
        toParamC(left, lot.curves[nx], 0, &e.next, &left);                         // 0x72d5f3 {CG}
        if (left == 0.0f) lotGraph_0x60a370(lot+4; nx, &A.bez);                    // 0x72d5fe..0x72d617 {CG}
    } while (left > 0.0f);                                                         // 0x72d629 {CG}
    if (nx == elemIdx) continue;                                                   // 0x72d62f {CG}
    it = lotMap_0x42f6e0(veh+0x168; &A.u4c);  if (it == end) continue;             // 0x72d648..0x72d660 {CG}
    pushBack_0x7270f0(&it.node.elems[nx].vec0, &{e.next, -1.0f, e.u8, e.u8, ti}, A, -1); // 0x72d6af {CG}
    rec.u38 = nx*2;  e.transIdx = -1;                                              // 0x72d6bc, 0x72d6c2 {CG}
    continue;
END:                                                                               // 0x72d6ef
    if (A.flags & b11) {                                 /* hand to a link */     // 0x72d6f4 {CG}
        A.flags &= ~b11;  boxRelease_0x720e90(A);                                  // 0x72d700..0x72d70b {CG}
        f = linkRec[A.curLeg >> 1].dword[~A.curLeg & 1];                           // 0x72d710..0x72d73c {CG}
        A.flags &= ~(b12|b13);  A.u194 = 0.0f;                                     // 0x72d73f, 0x72d750 {CG}
        ln = pickLane_0x720c70(e.transIdx, A, f, 0);                               // 0x72d771 {CG}
        A.lane = A.lane2 = A.u1d1 = ln;  e.u8 = e.uc = A.u19c + ln;                // 0x72d77f..0x72d7bd {CG}
        tmpLeg = -1;  EnterLink_0x72acd0(e, A, &b54, &tmpLeg, &f2c, A.nextLeg>>1, A.nextLeg&1, left); // 0x72d7d4 {C: args}
        rec.u38 = tmpLeg;  e.transIdx = -1;                                        // 0x72d7dd, 0x72d6c2 {CG}
    } else {
        if (!(A.flags & b28)) lotCommit_0x720480(A, e, key, elemIdx, 0);           // 0x72d7e8..0x72d7fb {CG}
        if (resArrive_0x722130(A, rec, e.transIdx)) e.transIdx = -1;   /* parked */ // 0x72d808..0x72d811 {CG}
        else A.flags |= b28;                         /* full: retry next car step */ // 0x72d81d {CG}
    }
}
```
- **Capacity gate:** `0x722130` at the path end, retried every car step while bit 28 is set (no timer, no random number) [V; matches §27.6].
- Stop snap differs from the departure: `v ≤ 2.0` here (`0x72d4d0 jb`), `v < 2.0` in the departure (`0x72ea3c jbe`) [V].

#### 8.1.5 Arrival `0x7221d0(A, e, rec, ds, &newPos, &left, &removed)`, `__thiscall(veh)`, `ret 0x1c`

Called from C at `0x734588` (link) and `0x7348ac` (box), only with bit 19 or 20 [V, PSEUDO_CAR_STEP §2].

```c
if (A.path.empty()) return;                                                        // 0x7221d8..0x7221e7 {CG}
if (A.flags & b20) {                                                               // 0x7221f5 {CG}
    tol = ([veh+0x30] == 0x6afe622f) ? 50.0f : 10.0f;                              // 0x7221fa..0x72220b {CG}
    if (tol < A.gap - ds) return;                        /* not yet within tol */  // 0x722213..0x722227 {CG}
    A.flags &= ~b20;                                                               // 0x72222d {CG}
} else if (!(ds > A.gap)) return;                        /* stop point not reached */ // 0x722237..0x722247 {CG}
stop = A.path[0];                                                                  // 0x722250..0x72225c {CG}
if (A.flags & b19) {                                     /* curb delivery */       // 0x72225e {CG}
    s = sim->vf_0x1f8(stop);                                                       // 0x72226f {CG}
    if (s.u0 != -1 && resArrive_0x722130(A, rec, e.transIdx)) { *removed = 1; return; } // 0x722271..0x72229b {C: args, §6 D6}
    A.flags &= ~b19;  return;                                                      // 0x7222a5 {CG}
}
if (A.flags & b10) { A.flags &= ~b10; boxRelease_0x720e90(A); }                    // 0x7222b5..0x7222ca {CG}
s = sim->vf_0x1f8(stop);                                                           // 0x7222dc {CG}
if (!lotAccept_0x83cac0(e.transIdx, s.u4, stop, 0, 0, 1)) return;                  // 0x7222fd, 0x722304 {C: args}
A.flags |= b22;                                          /* on the pull-in curve */ // 0x72230a {CG}
P0 = rec(e.transIdx).pose;  T0 = rec.u48..u50;                                     // 0x722311..0x722363 {CG}
if ([veh+0x30] == 0xcad37bd0)                                                      // 0x72231d {CG}
    P0.z -= (A.flags & b27) ? 8.0f : (A.u1bc == 0 || A.u1bc == 1) ? 12.0f : 4.0f*A.u1bc + 8.0f; // 0x72236b..0x7223bd {CG}
bezPoint_0x624b10(&A.bez, 0.0f, &q, &tq);  q += normal(tq) * (rt(A.u1cc).u8*0.5f + rt.u10) * ([veh+0x1cc] ? -1 : 1) if rt.u4 != 0; // 0x7223d7..0x7224a1 {CG}
unit = sim->vf_0x128(s.u4);  q = xform(unit+0x24, q);  P3 = unit.pos(+0x28..+0x30) + q;  // 0x7224ba..0x7225a3 {CG}
A.bez = { P0, P0 + T0*k0, P3 - T3*k3, P3 };  (k as in §1.1, 1.5 and 1/3)          // 0x7225a3..0x72276f {CG}
buildArc_0x6c68e0(geom; &A.bez, &A.curve);                                         // 0x722787 {CG}
toParamC(ds, &A.curve, 0, &A.param, left);  *newPos = A.param;                     // 0x7227af..0x7227bd {CG}
```
- Arrival reads no random number and no other car [V: no LCG call, no `agentMap.find`].
- It reads `ds` and `A.gap` (`+0x174`), so its trigger is step-dependent: a coarse step reaches `ds > gap` from farther back [V reads; I effect].

---

### 8.2 The gate `0x72f9c0(e, A, link, dir, k)`, `__thiscall(veh)`, `ret 0x14`, returns `al` (1 = blocked)

Callers [V]: the walk `0x7301ae` (`k` = walk index − 1, ctype 4/5 only), A `0x7355bf` (`k = 0`, bit 8 or 9), C `0x733cf5` (`k = 0`, bit 8). Frame: result byte at `orig − 1` (the `push ecx` slot), `ebx = e`, `ebp = link`, `edi = node offset`, then the node.

```c
result = 0;                                                                        // 0x72f9dc {C: §6 D1}
if (!exitClear_0x72bd10(e, A, link, dir)) return 1;     /* thiscall, ret 0x10 */   // 0x72f9e1..0x72f9f7 {CG}
nd = node(link, dir ^ 1);                     /* [[veh+0xa4]+0x7c][link*7 + (dir^1)] */ // 0x72f9fa..0x72fa20 {CG}
c = ctype_0x6c72e0(geom; nd, link);                                                // 0x72fa25 {CG}
if (c == 3) return 0;                         /* all-way: order handled by tickets */ // 0x72fa2a..0x72fa2d {CG}
if (c == 4) goto MERGE;                                                            // 0x72fa33..0x72fa36 {CG}
/* every other ctype (1 yield, 2 none, 5/6 signal …) */
xLink = leg(A, e.transIdx, k + 1) >> 1;                 /* exit link */            // 0x72fa3c..0x72fa66 {CG}
if (turnType_0x6cbe20(geom; nd, link, xLink) != 2) return 0;   /* not a crossing turn */ // 0x72fa6b..0x72fa73 {CG}
o = opposing_0x6c7030(geom; nd, link);                  /* ret 8 */               // 0x72fa81 {CG}
if (o == -1) return 0;                                                             // 0x72fa86..0x72fa89 {CG}
L = boxIntents(o >> 1, ~o & 1);     /* [veh+0x22c] + (o>>1)*0x40 + ((~o&1)+2)*0x10 */ // 0x72fa8f..0x72faa7 {CG}
for (j = 0; j < L.size(); j++) {                                                   // 0x72faa9 … 0x72fb06 {CG}
    t = L[j] >> 1;                                                                 // 0x72fac1..0x72fac3 {CG}
    if (t == link) return 1;                     /* opposing car heads into our entry */ // 0x72fac5..0x72fac7 {CG}
    if (t == xLink && roadType(xLink).u4 == 1) return 1;   /* our exit, one lane */ // 0x72facd..0x72faf2 {CG}
}
return 0;                                                                          // 0x72fb08..0x72fb11 {CG}
MERGE:                                                                             // 0x72fb14
xLink = leg(A, e.transIdx, k + 1) >> 1;                                            // 0x72fb24..0x72fb3c {CG}
o = opposing_0x6c7030(geom; nd, xLink);           /* the other leg into xLink [I] */ // 0x72fb40 {CG}
if (o == -1) return 0;                                                             // 0x72fb47..0x72fb4a {CG}
dist = 200.0f;                                  /* 0xd22dd0, stored in the dir arg slot */ // 0x72fb4c, 0x72fb5f {C}
s = linkLen(o >> 1);                            /* st0 → the k arg slot */         // 0x72fb65, 0x72fb6a {C: §6 D2}
ln = laneOn(A, e.transIdx, 0);                  /* A's lane on leg 0 */           // 0x72fb7b {CG}
if (searchUp_0x72e6d0(e.transIdx, o >> 1, ~o & 1, ln, s, &dist, 0) != -1) return 1; // 0x72fb9d..0x72fba7 {C: args}
return 0;                                                                          // 0x72fbac {CG}
```

What it reads [V]:
- **Own car:** `A` path legs `k+1` (exit) and `0` (lane), `e.transIdx`; through exitClear everything listed in PSEUDO_CAR_STEP §4.
- **Other cars:** exitClear's exit-lane cars (committed `+0`, `v`, bit 0) and same-approach box cars; the opposing approach's **intent list** (int values only: no position, speed or time); the merging leg's cars within 200 m upstream of its end (`0x72e6d0`, flag 0).
- **Junction:** `ctype` (`0x6c72e0`), turn type (`0x6cbe20`), opposing leg (`0x6c7030`), `roadType(xLink).u4` (lane count).
- **No signal state, no timer, no random number, no `h`** [V: no `+0x29c` read, no call to `0x6c74a0`/`0x929010` in `0x72f9c0..0x72fbb5`].
- **The left-turn test is a list membership test.** An opposing car blocks iff it pushed an intent this pre-pass (§3), whatever its distance (within the pushers' own ranges) [V].
- Signal approaches with ctype 6 never reach the gate from the walk (the walk calls it for 4/5 only, `0x730190..0x7301b5`) [V].

---

### 8.3 The intent lists ("boxIntents")

**Location and layout** [V]:
- Array of 64-byte records at `[veh+0x22c]` .. `[veh+0x230]`, **one per link** (`count = (end − begin) >> 6`, `0x735d98..0x735da6`). Record `R = [veh+0x22c] + link·0x40`:

| Offset | Content |
|---|---|
| `R+0x00` / `R+0x10` | box-car entry vectors (20-byte entries), side 0 / 1: the cars in the junction box approached from `(link, side)` (box entry `0x7323bc..0x7323d4` pushes to `(link*4 + dir)*16`) |
| `R+0x20` / `R+0x30` | **intent lists**, side 0 / 1: `std::vector<int>`, `begin +0`, `end +4` (capacity `+8`, `+0xc` unused here [I]) |

- **Element:** one `int` = a leg code `link*2 | dir`: the **next leg after the pusher's current approach**, i.e. where it will exit the junction [V: walk `[esp+0x30] = leg(A, ti, k)` at `0x72fd76`; `0x72b85e` `leg(A, ti, c+1)`; `0x72b6eb` `leg(A, ti, 1)`]. No dedup (`0x465b80` = `vector<int>::push_back`, `__thiscall(vec; const int*)`, `ret 4`) [V per SPEC_COUNT].
- **Side** = the pusher's travel direction on the approach link (walk: `(legDir + legLink*4 + 2) << 4`, `0x7300d6..0x7300dd`) [V].

**Who clears it and when** [V]: the pre-pass `0x735d90`, at its very start, sets `end = begin` for `R+0x20` and `R+0x30` of every record (`0x735dae..0x735dcd`; Ghidra agrees). The pre-pass is #6 of the sub-step body (`0x7360b7`), so **the lists are rebuilt once per car step (sub-step), not once per frame** [V].

**Who pushes, in pre-pass order** [V]:

| # | Site | Pusher | Condition | Value |
|---|---|---|---|---|
| 1 | `0x72b71f` in `0x72b690` (loop 1: boxes `0x735e33`, then links `0x735ed6`) | box car (bit 10) | `param (+0x178) < 0.8` (`0x72b6f0..0x72b703`) | `leg(A, ti, 1)`, into its box vector's `(link, side)` |
| 2 | `0x72b874` in `0x72b690` | moving link car | `v > 0` (`0x72b767`); leg end `c` within `clamp(v, 40, 200)`; `c < 11`; system ≠ `0xcad37bd0` (Q7) | `leg(A, ti, c+1)`; at most one push per call |
| 3 | `0x7300e8` in the walk `0x72fbc0` (loop 2: boxes `0x735f61`, links `0x73602b`) | car whose stop line is in reach and **not refused by exitClear** | `v > 0` (`0x7300bc..0x7300cb`); system ≠ `0xcad37bd0` (`0x7300cd`) | `leg(A, ti, k)` into `(legLink, legDir)` |

**Readers** [V]:
- the gate `0x72f9c0` at `0x72fa9b` (opposing approach `(o>>1, ~o&1)`; match by link, §2), called from the walk (pre-pass), A and C;
- C at `0x7342fa..0x73433a` (right-turn-on-red block: scans a list for a value equal to `link*2|dir`; found → `0x73439d`, else bit 7 cleared at `0x734343`) [V scan; I which list `[esp+0x44]` selects].

**Order effect** [V, SPEC_COUNT §2.3]: a gate call inside the pre-pass walk sees pushes #1 and #2 of every car, but walk pushes (#3) only of link-dirs walked before it. A and C (after the pre-pass) see all of them. A standing car (`v = 0`) pushes nothing (#2, #3), so a stopped opposing queue never blocks a crossing turn; a box car pushes until `param ≥ 0.8` whatever its speed.

---

### 8.4 Junction controller `0x6c65b0(dt)`: what changes per frame and what per car step

#### 8.4.1 The controller, once per frame [V listing; Ghidra agrees line for line]

`__thiscall(ecx = geom; float dt)`, `ret 4`. Called once per outer frame from `0x6d1e80` (PHASE1 §15, live: 1,166 calls in 30 s, `this == geom`) with the frame's signal-clock `dt`.

Records: `[geom+0x14]` .. `[geom+0x18]`, stride `0xd4`. Group `g ∈ {0,1}` of record `J` at `Gg = J + 0x94 + g·0x20`; `o = (g+1) mod 2`:

| Field | Offset in record | Name |
|---|---|---|
| `Gg+0x00`, `Gg+0x04` | `J+0x94/0x98 + g·0x20` | the group's two links (`−1` = unused group) |
| `Gg+0x08` | `J+0x9c + g·0x20` | `green` (duration) |
| `Gg+0x0c` | `J+0xa0 + g·0x20` | `yellow` (duration) |
| `Gg+0x10` | `J+0xa4 + g·0x20` | `timer` |
| `Gg+0x14` | `J+0xa8 + g·0x20` | `state`: 0 red, 1 yellow, 2 green, 3 long green |
| `Gg+0x18` | `J+0xac + g·0x20` | `demand` byte |
| `Gg+0x19` | `J+0xad + g·0x20` | `ped` call byte |
| `Gg+0x1a` | `J+0xae + g·0x20` | `preempt` byte |
| `Gg+0x1b` | `J+0xaf + g·0x20` | `boxHold` byte |
| `Gg+0x1c` | `J+0xb0 + g·0x20` | `nextLong` byte |
| `J+0x00..+0x04` | | approach records, stride `0x5c`: `+0` leg code, `+8` ctype, `+0x4c` → int counters (`[0]` read by the stop query) (`0x6c74a0`, Ghidra) |
| `geom+0x150` / `+0x154` / `+0x15d` | | debounce accumulator / last id / `permit` byte |

```c
id = (s = singleton_0x405cb0()) ? s->vf_0x98() : -1;                               // 0x6c65bb..0x6c65e0 {CG}
if (s && id >= 0 && geom.u154 == id) {                                             // 0x6c65e2..0x6c65ec {CG}
    geom.u150 += dt;  geom.permit = (geom.u150 > 2.0f);         /* 0xcf850c */     // 0x6c65ff..0x6c6614, 0x6c6633 {CG}
} else { geom.u154 = id;  geom.u150 = 0.0f;  geom.permit = 1; }                   // 0x6c6625..0x6c6633 {CG}
for (J in records) {                                                               // 0x6c6680 … 0x6c67e0 {CG}
    turnedRed = -1;  long = 0;                                                     // 0x6c6687, 0x6c668a {CG}
    for (g = 0; g < 2; g++) {                                                      // 0x6c6690 … 0x6c6778 {CG}
        if (Gg.link0 == -1) continue;                                              // 0x6c6696 {CG}
        Gg.timer -= dt;                                  /* every group, every frame */ // 0x6c66a0..0x6c66ab {CG}
        if (Gg.state == 1) {                                                       // 0x6c66af {CG}
            if (Gg.timer <= 0) { Gg.timer = 0.0f; Gg.state = 0; Gg.ped = 0;        // 0x6c6753..0x6c675f {CG}
                                 if (Gg.nextLong) { Gg.nextLong = 0; long = 1; }   // 0x6c6762..0x6c676a {CG}
                                 turnedRed = g; }                                  // 0x6c676f {CG}
        } else if (Gg.state == 2 || Gg.state == 3) {                               // 0x6c66b8..0x6c66be {CG}
            if (!Go.demand && !Go.boxHold && !Go.preempt && !Gg.ped && Gg.timer <= 0)
                Gg.timer = 0.25f * Gg.green;                     /* rest in green */ // 0x6c66d9..0x6c6704 {CG}
            if (!Gg.boxHold && !Gg.preempt) {                                      // 0x6c6708..0x6c6710 {CG}
                if (Gg.timer <= 0 && geom.permit) {              /* → yellow */    // 0x6c6712..0x6c671d {CG}
                    Gg.state = 1;  Gg.timer = Gg.yellow;                           // 0x6c671f..0x6c6729 {CG}
                    Gg.demand = Gg.ped = Gg.preempt = 0;  Go.demand = 0;           // 0x6c672b..0x6c6737 {CG}
                    continue;
                }
            } else if (Gg.timer <= 0) Gg.timer = 0.25f * Gg.green;  /* hold */     // 0x6c673c..0x6c674a {CG}
            Gg.preempt = 0;                                                        // 0x6c674e {CG}
        }                                                /* state 0: timer only */
    }
    if (turnedRed != -1) {                                                         // 0x6c677e {CG}
        Gn = group (turnedRed+1) mod 2;                                            // 0x6c6783..0x6c6795 {CG}
        if (long) { Gn.timer = 5.0f * Gn.green; Gn.state = 3; }   /* 0xd03028 */  // 0x6c679d..0x6c67b1 {CG}
        else      { Gn.timer = Gn.green;        Gn.state = 2; }                    // 0x6c67bd..0x6c67cd {CG}
    }
}
```

#### 8.4.2 Per frame against per car step

| What | Changes | Written by | Read by (per car step) |
|---|---|---|---|
| `state` (`J+0xa8+g·0x20`) | **once per frame only** | the controller (`0x6c6722`, `0x6c675c`, `0x6c67b1`, `0x6c67c3`) [V]; no car-side writer found [V for the five car-side signal functions below] | stop query `0x6c74a0` (walk `0x730176`, C `0x7343dd`) |
| `timer` (`J+0xa4+g·0x20`) | per frame (`−= dt`, reloads) **and per car step**: gap-out `0x6c6c80` (from C `0x73450c`) sets the cross group's `timer = 0` when `o.state == 2`, `!o.boxHold` and `o.green − o.timer > 1.0`; emergency `0x6c6d40` zeroes the cross timer [V call site; body per Ghidra and PHASE1 §24.2] | | stop query's pedestrian hold `timer > 0.5·green` (`0xdfedf4`): a gap-out in this car step can lift a cross approach's hold **within the frame**, before the state changes [V reads; I that this matters] |
| `demand` (`+0x18`) | per car step | `0x6c6f50` from `0x71dc77` (wait flag set, ctype 5) and C `0x734217`; `0x6c6c80` [V call sites] | controller only (rest-in-green, yellow clear) |
| `preempt` (`+0x1a`), `boxHold` (`+0x1b`), `ped` (`+0x19`) | per car step / per pedestrian tick | `0x6c6d40` (via `0x720f60`), `0x6c6de0` / `0x6c6f10`, `0x6c6fc0` (PHASE1) | controller only |
| `permit` (`geom+0x15d`) | once per frame | controller | controller only |
| approach counter `*(appr+0x4c)[0]` | outside the car step (pedestrian module `0x736c12`, `0x743436`, …; SPEC docs) | | stop query: **yield** (ctype 1) stops iff `!= 0`; signals use it for the pedestrian hold |
| **all-way order**: global `u16` ticket counter `0xfe5cdc`, car ticket `A+0x1ce` | **per car step** | stamp on wait-flag set, ctype 3: `0x71dc2c..0x71dc44` (`A.ticket = ctr++`, bit 5) [V]; **re-stamp in C** while held: `0x733ed3..0x733ee6` when the car has a leader in its lane (`A.leaderIdx != -1`, `0x733eca`) or exitClear refuses (`0x733f11`) [V] | all-way test `0x72c3a0`: `cmp ticket, other.ticket; jb` at `0x72c573..0x72c57a` [V]; order depends on call order within the car step and wraps at 65,536 stamps |
| **yield state** (bit 6) | per car step | set by `0x71dc10` case ctype 1 (`0x71dc21..0x71dc25`) [V] | released in C via the stop query (case 1, counter) |
| wait-flag map [V, jump table `0x71dc80`] | | `0x71dc10(A, ctype, …)`: 1 → bit 6; 2 → none; 3 → bit 5 + ticket; 4 → bit 8; 5 → bit 7 + `0x6c6f50` demand; ≥ 6 → none | |

Summary [V unless marked]: **the light (state) is constant within a frame**; timers can be zeroed by cars mid-frame (gap-out, preemption), which only changes the stop query's pedestrian-hold answer until the next controller call [I effect]. **All-way order and yield are fully per car step** (tickets and re-stamps per car step; the yield counter is external). Nothing in the controller reads `h`, cars, or random numbers [V: `0x6c65b0..0x6c67ed`].

---

### 8.5 Decision points in these functions

| Address | Test | Reads | Writes | Tag |
|---|---|---|---|---|
| `0x72e9e3` / `0x72ea00` | departure: held car, lot still exists → skip | `A.flags` b1; `lotOf(A.u4c, u48, u54)` | `A.flags` &~b1, `lotGone` | [V] |
| `0x72ea23..0x72ea58` | departure stop snap: `b0 && v < 2.0`; then `b4` → leave | `A.flags` b0/b4, `A.v` | `A.v = 0`, b4 cleared | [V] |
| `0x72eb37` | departure moves only if `h·v > 0` | `h`, `A.v` | — | [V] |
| `0x72eb40` / `0x72eb9d` | still on `A.curve` (b23); curve finished? | b23, `e.pos`, `A.curve` | `e.next`, `e.pos = 1`, b23, `A.bez` | [V] |
| `0x72ec42`, `0x72ec6b`, `0x72ecd6` | element walk: done / path end / next element | `e.pos`, lot curves, `succ(elemIdx)` | `e.next`, `A.bez` | [V] |
| `0x72ecdc`, `0x72ed13` | move to next element's vec1 | lot map | entry move, `rec.u38` | [V] |
| `0x72ea76..0x72ea98` | connection link valid and not flagged | `A.curLeg`, `graph+0x6c` link flags | — | [V] |
| `0x72eabe` | road connection found (`vf_0xcc`) else drop trip | lot/road geometry [I] | trip dropped / replan `0x7294b0` | [V] |
| `0x72eea3` | curb lane: `side == dir` → last lane else 0 | rec pose, link geometry, `[veh+0x1cc]` | `lane` | [V] |
| `0x72eeb7`, `0x72ef07` | bypass insertion tests (`A.u1d4 & 0x20`) | `A.u1d4` | — | [V] |
| `0x72eefd` | **insertion: room ahead** (§1.2) | other cars on `(link,dir,lane)`: committed `+0`, `rear`, `lane/lane2`, b22, `v` | — (refusal writes nothing) | [V] |
| `0x72ef48` | **insertion: nobody within 200 m upstream** | other cars via `0x72e6d0` | — | [V call; I body] |
| `0x72efb0` | EnterRoadFromLot succeeded, else drop trip | trip stops, `vf_0xf4`, replan | link entry appended, `rec.u38`, b1, pose | [V] |
| `0x72f0a9` | lateral jitter draw | **LCG `0x1037954`** | `A.u19c` | [V] |
| `0x72f0d1..0x72f0ee` | insertion stays on link, or spills to next leg (`rest > 0` or past line) | `A.nextLeg`, `rest`, `0x71f7f0` | `A.nextLeg` / `A.nextParam`, `A.bez` | [V] |
| `0x72d462` | lot drive: key missing or b11 clear → check path, else fallback `0x720920` | `sim->vf_0x8c`, b11, `A.path[0]` stop | b1 cleared; fallback re-parks/drops | [V] |
| `0x72d4b3` | lot drive: b28 waiting → straight to park retry | b28 | — | [V] |
| `0x72d4cd`, `0x72d4f7` | lot drive snap: `v ≤ 2 && b4` → end; `v ≤ 0.1` → 0 | `A.v`, b0, b4 | `A.v`, b4 | [V] |
| `0x72d541` | lot drive moves only if `h·v > 0` | `h`, `A.v` | — | [V] |
| `0x72d5be` | lot path end | `succ(elemIdx, 1)` | — | [V] |
| `0x72d6fa` | end: b11 → EnterLink; else park | b11 | lane, link entry, `rec.u38` | [V] |
| `0x72d80f` | **park capacity** `0x722130` | destination capacity (`transport+0x64` map, §33.1) | removed, or b28 | [V] |
| `0x7221f8..0x722247` | arrival trigger: b20 within tol (10/50) of `gap`, else `ds > gap` | `A.gap`, `ds` (`h·v`), system id | b20 cleared | [V] |
| `0x722261` / `0x722290` | curb delivery capacity `0x722130` | stop record | removed, or b19 cleared | [V] |
| `0x722304` | lot accept `0x83cac0` | stop, trip | b22, `A.bez`, `A.param`, `*newPos` | [V] |
| `0x72f9e8` | gate: exitClear refused → blocked | exit lane cars, box cars (PSEUDO §4) | — | [V] |
| `0x72fa2d` | gate: ctype 3 → free | node ctype | — | [V] |
| `0x72fa73` | gate: turn type ≠ 2 → free | `0x6cbe20(nd, link, xLink)` | — | [V] |
| `0x72fa89` | gate: no opposing leg → free | `0x6c7030(nd, link)` | — | [V] |
| `0x72fac7`, `0x72faf2` | gate: opposing intent into our entry, or into our 1-lane exit → blocked | intent list `(o>>1, ~o&1)` (rebuilt per car step), `roadType(xLink).u4` | — | [V] |
| `0x72fb4a`, `0x72fba5` | gate merge (ctype 4): other leg exists and a car within 200 m upstream of its end → blocked | `0x6c7030(nd, xLink)`, `0x72e6d0(…, linkLen, 200, 0)` | — | [V] |
| `0x735dae..0x735dcd` | (not a test) intent lists cleared | — | `R+0x24 = R+0x20`, `R+0x34 = R+0x30` | [V] |
| `0x72b703` / `0x72b767` / `0x7300cb` | intent push conditions (§3) | `param`, `v`, exitClear result | intent lists | [V] |
| `0x6c65ec`, `0x6c6612` | controller permit (debounce 2.0) | singleton id, `geom+0x150` | `geom+0x150/0x154/0x15d` | [V] |
| `0x6c66af`, `0x6c6756` | yellow → red at `timer ≤ 0` | `timer`, `nextLong` | `state`, `timer`, `ped`, `nextLong` | [V] |
| `0x6c66d9..0x6c66f9` | rest in green | other group's `demand/boxHold/preempt`, own `ped`, `timer` | `timer = 0.25·green` | [V] |
| `0x6c6708..0x6c671d` | green → yellow (`timer ≤ 0`, permit, no hold/preempt) | `boxHold`, `preempt`, `timer`, permit | `state`, `timer`, demand/ped/preempt bytes | [V] |
| `0x6c677e`, `0x6c6797` | other group → green / long green | `turnedRed`, `long` | `state`, `timer` | [V] |
| `0x6c74a0` (case by ctype) | stop query: 1 yield counter; 3 always stop; 5/6 state 0/1 stop, 2/3 go unless counter and `timer > 0.5·green` | approach ctype, counter, group state/timer/green | — | [V Ghidra; PHASE1 §24.3] |
| `0x6c6c80` | gap-out: red group, cross green (state 2, no box hold) | states, `green − timer > 1.0` | `demand`, cross `timer = 0` | [V Ghidra; call site `0x73450c` V] |
| `0x71dc14..0x71dc1a` | wait flag by ctype (jump table `0x71dc80`) | ctype | bits 5–8, ticket, demand | [V] |
| `0x733eca`, `0x733f11` | all-way re-stamp while held (leader or exit refused) | `A+0x1c0`, exitClear | `A+0x1ce`, `0xfe5cdc` | [V] |
| `0x72c57a` | all-way order: lower ticket first | `A+0x1ce` of both cars | — | [V] |

---

### 8.6 Ghidra against the capstone listing: every disagreement

Ghidra ran with no auto-analysis and no callee signatures, so it mis-sizes stack frames and argument lists. The control flow (every branch, loop and callee) **agrees in all eleven functions**; the disagreements are all in argument/slot attribution:

| # | Where | Ghidra says | Listing says | Right, and why |
|---|---|---|---|---|
| D1 | `0x72f9c0` prototype and default result | 4 params; `dir` read as `unaff_retaddr ^ 1`, `k` as `uStack_4 + 1`; default return `uStack_19 = param_2 >> 24` | `ret 0x14` (5 stack args); `dir = [orig+0x10]`, `k = [orig+0x14]`; result byte at `orig−1` set to 0 at `0x72f9dc` | **Listing.** `ret 0x14` and the five pushes at each caller (`0x7301ae`, `0x7355bf`, `0x733cf5`) fix the count; the `mov byte [esp+0x1f], 0` is explicit |
| D2 | `0x72f9c0` merge: `0x6c67f0` result and `0x72e6d0` args | `linkLen` result dropped; passes `uStack_14` (a param copy) as the position and `&iStack_18` as `&dist` | `fstp [esp+0x28]` stores `linkLen(o>>1)` into the `k` slot, which is then pushed as the float position; `200.0` is stored in the `dir` slot and passed by address | **Listing.** Ghidra does not model the x87 return of an unsigned callee nor the reuse of argument slots |
| D3 | `0x72e970`, no-next-leg branch: lateral offset | `… * (float)side * 0.0` (offset always 0) | `mulss xmm0, xmm7` with `xmm7 = [B+0x4c]`, written at `0x72f088` as `(float)(1 − 2·dir)` and not overwritten before `0x72f37b` | **Listing.** I traced every write to `[B+0x4c]` between `0x72f088` and `0x72f37b`: the only intervening calls (`0x624b10`) write `B+0x2c..0x34` and `B+0x3c..0x44` |
| D4 | `0x72e970`: `vf_0x15c` and `vf_0x1ec` args | `vf_0x15c(uStack_104)` (one arg); on failure `vf_0x1ec(0)` | `vf_0x15c(ti, link, dir, pIns)` (four pushes, callee `ret 0x10`); `vf_0x1ec([B+0x24])` = the saved `transIdx` (`0x72ef74`) | **Listing.** The pushes are explicit; `[B+0x24]` is written at `0x72ef74` |
| D5 | `0x72d3d0`: first `toParamC` curve arg | passes `iStack_38` (the lot pointer) | passes `[B+0x24]` = `elemCurve`, written at `0x72d567` | **Listing.** Same slot aliasing as D3; `arcC` (`0x72d56b`) and `toParamC` must use the same curve |
| D6 | `0x7221d0` prototype and the `0x722130` args | 4 params; `0x722130` called with `A+0x10` | `ret 0x1c` (7 args); `0x722130(A, rec, e.transIdx)` with `e = [orig+8]` | **Listing.** Ghidra merged arg 0 (`A`) and arg 1 (`e`); C's call site `0x734588` pushes seven arguments (PSEUDO_CAR_STEP §2) |
| D7 | `0x72d3d0`: `EnterLink_0x72acd0` | 8 args in a different order, `unaff_ESI` last | `(e, A, &B+0x54, &B+0x20, &B+0x2c, nLink, nDir, left)` | **Listing** (explicit pushes `0x72d77e..0x72d7d1`) |
| D8 | `0x6c6c80` gap-out (used only for §4.2) | args shown as `param_1` / `unaff_retaddr` / `in_stack_00000018` | not listed this pass | **Neither checked in full**: I used only Ghidra's body shape (group search, conditions, writes), which matches PHASE1 §24.2 [V there]. Treat its argument mapping as [I] |
| D9 | `0x6c74a0` stop query | same argument confusion (`unaff_EBP`, `unaff_retaddr`) | not listed this pass | as D8: body shape used, matches PHASE1 §24.3 |

No statement in §1–§4 rests on Ghidra alone except the bodies of `0x6c6c80`, `0x6c74a0` and `0x720920`, which are marked as such (and agree with PHASE1 where PHASE1 covers them).

**Not cross-checked with Ghidra (capstone listing only)** — every statement at these sites:
- Pass D of the sub-step body `0x736080` (§1.0, `0x736435..0x73659e`): all `{C}`.
- `0x6d1fc0`, `0x60b2c0`, `0x83bbd0`, `0x71da20` (the helper semantics used in §1.1: `lotOf`, `succ`, `side`, `rand(a, b) = U[a−b, a+b]`).
- The wait-flag setter `0x71dc10` and its jump table `0x71dc80` (§4.2, §5).
- The all-way ticket sites: stamp `0x71dc2c..0x71dc44`, C re-stamp `0x733eca..0x733ee6` and `0x733f0a..0x733f11`, compare `0x72c568..0x72c57a` (§4.2, §5).
- The intent pushers `0x72b6c2..0x72b71f`, `0x72b845..0x72b874`, `0x7300b6..0x7300e8` and the C reader `0x7342f6..0x734343` (§3).
- The caller sites `0x734217`, `0x71dc77`, `0x73450c` (§4.2).
- The vtable slot resolution (`0xd26b84`, `0xd20888`): a raw read of the image.
- The `{C}`-tagged lines and every argument list in §1–§2.

**Cross-checked** (Ghidra's `g_*.c` agrees with the listing on control flow, callees and writes): `0x72f9c0`, `0x72e970` (including the Bézier writes `A[1..12]` and `0x6c68e0`), `0x72d3d0`, `0x7221d0` (including `0x6c68e0`, `toParamC` into `A+0x178`, `*newPos`), `0x6c65b0` (line for line), the clear at the top of `0x735d90`, `0x72b890` (all eight parameters and both window tests), `0x729ed0`.

---

### 8.7 Coverage and open points

- **Complete** (every branch and call): `0x72f9c0`, `0x72e970`, `0x72d3d0`, `0x7221d0`, `0x6c65b0`, `0x72b890`, the clear in `0x735d90`, pass D of `0x736080`, `0x71dc10`.
- **Summarised**: `0x729ed0` (the selected-car lateral branch `0x72a03b..0x72a09e` and the pose lookup `0x72a122..0x72a1be` in one line each); the Bézier arithmetic (formula with address ranges, not per instruction).
- **Named, not expanded**: `0x72e6d0` (upstream search; its flag 0/1 meaning), `0x71edb0` (`vf_0xcc`, road connection), `0x7278d0` (`vf_0x160`), `0x7242d0` (`vf_0x14c`), `0x83cac0` (lot accept), `0x722130` (park/deliver capacity), `0x720c70`, `0x72acd0`, `0x6cbe20`, `0x6c7030`.
- **Open [I]:** meaning of bits 1, 11, 23, 25 in the lot context and of `A.u1d4 & 0x20`; which list C's right-turn-on-red reader selects (`[esp+0x44]`); whether `0x71db30` can leave a waiting departure at `v = 0` (it would then stop retrying); the singleton behind the controller's debounce id (`0x405cb0`, `vf_0x98`).

## 9. Q24 / A: small routines

**Provenance.** Capstone only (5.0.7, Python, idle priority), on `image_mem.bin` (base `0x400000`, `.text` decrypted; md5 identical to the scratchpad copy). **No Ghidra in this pass.** No process access, no build.
- Listings reused: `l_720d90`, `q23_6cbe20`, `q23_6c5a10`, `l_6c7360`, `l_6c7170`, `l_6c74a0`, `l_6cb190`, `l_q6_0x720a60`, `l_71f7f0`, `l_720e00`, `l_720e90`, `q23_722130`, `l_0x7227d0`, `a3_720ff0`, `a3_721050`, `a3_734ab0`, `a2_6c7830`, `l_72c3a0`.
- New listings (`q24a_list.py`, which calls `q23fn.listing`): `q24a_6c7030`, `q24a_71f6e0`, `q24a_6c79b0`, `q24a_71e2a0`, `q24a_71da90`, `q24a_6cbd90`, `q24a_8d1870`, `q24a_9072c0`, `q24a_6cbb50`, `q24a_6c5700`, `q24a_60a2a0`, `q24a_60a0e0`, `q24a_6c7940`, `q24a_6c77e0`, `q24a_6c5520`, `q24a_6c5560`, `q24a_609ed0`, `q24a_6c7c00`, `q24a_71f860`, `q24a_7242d0`, `q24a_5e4a80`, `q24a_5d6700`, `q24a_5df580`, `q24a_730fb0_full`.
- Scans:
  - `q24a_callers.py` → `q24a_callers_out.txt`: every `E8 rel32` in `0x401000..0xa00000` that hits one of the routines, each site mapped to the car-step function whose CFG contains it;
  - `q24a_rng.py` → `q24a_rng_out.txt`: direct-call closure to depth 4, with references to `0x929010` / `0xe7ad80` / `0xc2c980` / `0x1037954` / `0x928fe0` / `0x89c110`;
  - `q24a_w23c.py` → `q24a_w23c_out.txt`: the stores to `+0x23c..+0x248`.

Notation as in §0 (Notation): `⟨…⟩` margins give the address; `F`/`S` frames are not used here. Every routine below is `__thiscall` with the callee popping its arguments (`ret N`), unless stated otherwise. `orig` is `esp` at entry (it points at the return address), so `[orig+4]` is argument 0. Each claim is tagged [V] (read at the address given) or [I] (inferred).

---

### 9.0 Shared layouts (used by several routines)

**Hash map `0x8d1870` (find), `__thiscall(map; Iter* out, int* key)`, `ret 8`** [V `q24a_8d1870`]:
```c
b = (u32)*key % map.count;           /* map+8 = bucket count; unsigned div */      // 0x8d1878..0x8d1882
for (n = map.buckets[b]; n; n = n.next) if (n.key == *key) { *out = {n, &buckets[b]}; return out; }  // 0x8d1887..0x8d189a, 0x8d18c3
*out = { map.buckets[map.count], &map.buckets[map.count] };   /* end */            // 0x8d189c..0x8d18b9
```
- Layout: `map+4` → bucket array (`u32*`), `map+8` → bucket count.
- Node: `+0` key, `+4..` value, `+0x10` next [V].
- **End sentinel:** the value stored in the extra slot `buckets[count]`. Callers test `it.node == buckets[count]` [V `0x6cb19d`, `0x6cbe32`].
- `0x6cbb50` (`operator[]`, `ret 4`): returns `&node.+4` after a find [V]. On a miss it inserts a default value: `−1, −1` from `0xdfeb44/48`, through `0x8d18f0`. That insert path is **not reached** from the car step: `0x6cbd90` calls `0x6cbb50` only after a successful find [V `0x6cbdcb`, `0x6cbdf9`].

**Tree map `0x9072c0` (find), `__thiscall(map; Iter* out, int* key)`, `ret 8`** [V `q24a_9072c0`]:
```c
end = map+4;  n = [map+0xc] /* root */;  cand = end;                                  // 0x9072c0..0x9072cb
while (n) { if (n.key(+0x10) < *key) n = n[+0]; else { cand = n; n = n[+4]; } }    // 0x9072d4..0x9072e4
*out = (cand != end && !(*key < cand.key)) ? cand : end;                           // 0x9072e7..0x907300
```
- Node: `+0` right child, `+4` left child, `+0x10` key, `+0x14` value. These are EASTL `rbtree_node_base` offsets [I].
- `end` = `map+4`.

**The junction maps of `geom = [veh+0xdc]`** [V by use]:

| Object | Kind | Key → value | Used by |
|---|---|---|---|
| `geom+0x24` (end `geom+0x28`, root `geom+0x30`) | tree map | node id `nd` → record index `idx` (`+0x14`) | `0x6c79b0`, `0x6c7030`, `0x6c7360`, `0x6c7170`, `0x6c74a0`, `0x6c7940`, `0x6c77e0`, `0x6c7830`, `0x6cbe20` fallback |
| `geom+0x40` (buckets `+0x44`, count `+0x48`) | hash map | **link** → `v0` at node `+4` (a per-link turn id [I]) | `0x6cb190`, `0x6cbe20`, `0x6cbd90` |
| `geom+0xe4` / `+0xe8` | vector, stride `0x18` | `+4` vFrom, `+8` vTo, `+0xc` tag (FNV-1 of `"right"` / `"left"`) | `0x6cbe20` |
| `geom+0x14` | record array, stride `0xd4` | `R = [geom+0x14] + idx·0xd4` | all junction readers |
| `geom+0x148` | graph object (`+0x7c` link records, `+0x130` first leg per node, `+0xd0` type table) | | `0x6cbe20` → `0x6c5a10`, `0x6c7c00`. The same object as `[veh+0xa4]` [I] |

**The junction record `R` (0xd4)**:
- `+0` / `+4`: approach vector begin / end, stride `0x5c` (count = `(end − begin) / 0x5c`, through the magic `0xb21642c9` and `sar 6`) [V `0x6c74d9..0x6c74ef`]. Each entry has:
  - `+0` the leg code `link·2 | e`. That `e` is the link end at this node is [I], from the callers' `(~c)&1` used as the car direction;
  - `+8` ctype;
  - `+0x4c` → `int cnt[]`. `cnt[0]` is read by the stop query [V]. `cnt[1]` is the box counter written by `0x720e00` / `0x720e90` [V, §9.13].
- `+0x10`: the graph node id [V use, `0x6c5a1c`].
- Groups `g ∈ {0,1}` at `R+0x94 + 0x20·g`: `+0/+4` links, `+8` green, `+0x10` timer, `+0x14` state (§8.4).

**Car-side tables** [V by use]:
- `[veh+0x110] + link·0x38`: `+0 / +4` the node at end 0 / 1 (`0x71f74b`), `+0x14` road-type index, `+0x18 + d·0x10` the car vector.
- `[veh+0xa8] + rt·0x20`: `+4` the lane count.
- `T[link] = [veh+0x21c] + link·0x4c`:
  - floats `+0..+0x3c` (stop / start lines);
  - bytes `+0x40 + end·4 + i`: the turn-conflict mask per exit leg `i` (§9.6);
  - byte `+0x48`, bit 3: "lane-mapping flag" [V use; I name].
- `[veh+0x25c]`, `[veh+0x27c]`: 256-bit sets over the road-type index. `0x609ed0(idx)` (`ret 4`) returns `idx < 0x100 && bit set` [V `q24a_609ed0`].
- Graph `[veh+0xa4]`:
  - `+0x6c / +0x70`: a vector of per-link `u32` flags (bit 0 tested by `0x720e90`);
  - `+0x7c`: link records, 7 dwords each: `[e]` the node at end `e` (`node()`), `[4+e]` the next leg code around that node (a ring), `[6]` the type index [V `0x60a0fb`, `0x6c7c7a`].

**Agent path slots `A+0x9c + 4·i`, i < 12** [V]:
- `+0` (int16) leg code;
- `+2` (byte) leg type (9 tested by `0x71da90` and `0x7227d0`);
- `+3` (byte) lane-mapping kind of entering leg `i`, 0..3 (`0x720a60`, `0x7227d0`).

**`nodeLegs 0x60a2a0(graph; nd, cap, int* out)`, `ret 0xc`, `eax` = count** [V, 27 + 48 instructions, expanded]:
```c
f = graph[+0x130][nd];  if (f < 0) return 0;                                       // 0x60a2a0..0x60a2af
if (cap > 0) { *out++ = f; cap--; }                                                // 0x60a2ba..0x60a2c1
return 1 + ring_0x60a0e0(graph; f>>1, f&1, 0, cap, out);                           // 0x60a2c4..0x60a2d6
/* ring_0x60a0e0(L0, e0, flip, cap, out), ret 0x14:
   n = links[L0·7 + 4 + e0]; i = 0;                                                   // 0x60a0e4..0x60a103
   while ((n>>1) != L0) {                                                             // 0x60a106, 0x60a14f
       if (i < cap) out[i] = (n>>1)·2 | (flip ? (n&1)^1 : (n&1));                     // 0x60a110..0x60a132
       n = links[(n>>1)·7 + 4 + (n&1)];  i++;                                         // 0x60a135..0x60a14c
   }
   return i; */                                                                       // 0x60a153..0x60a157
```
- It counts every leg of the ring but writes at most `cap`. The callers clamp the count to 4 (`0xd26ac4`).
- The ring stops when it reaches the start **link** (`>>1`), not the start leg [V `0x60a106`, `0x60a14f`].

---

### 9.1 `0x720d90` junction leg, `juncLeg(A)`

(a) `__thiscall(veh; Agent* A)`, `ret 4`, returns `eax` = index 0..11, or −1 [V `q24a`/`l_720d90`].

(b)
```c
for (i = 0; i < 12; i++) {                                                         // 0x720d97, 0x720dd9..0x720de0
    leg = (int16)A.slot[i].leg;  L = leg >> 1;                                     // 0x720da1..0x720da6
    if (L == -1) return -1;                                                        // 0x720da8, 0x720dab → 0x720de2
    nd = [[veh+0xa4]+0x7c][L·7 + ((~leg)&1)];          /* node at the far end */    // 0x720dad..0x720dc6
    if (isJunction_0x6c79b0(geom; nd)) return i;                                   // 0x720dcf..0x720dd7 → 0x720deb
}
return -1;                                                                         // 0x720de2..0x720de8
```

(c) **Contract:** in: A's 12 leg slots and the junction tree map. Out: the index of the first leg whose far-end node has a junction record; −1 if there is none or an empty slot (−1 link) comes first. Writes: none [V].

(d) **Callers in the car step** [V `q24a_callers_out`]: C `0x733b2e` (wait-bit block, §2), `0x733d9a` (ALLWAY), `0x734053` (YIELD), `0x734157` (SIGNAL). There are no others.

---

### 9.2 `0x6cbe20` turn type, `turnType(nd, frLink, toLink)`, with `0x6cbd90` and `0x6c5a10`

(a) `__thiscall(ecx = geom; int nd, int frLink, int toLink)`, `ret 0xc`, `eax` ∈ {0, 1, 2, 3} [V].

(b)
```c
if (map40.find(frLink) == end) goto FALLBACK;          /* key = frLink, not nd */  // 0x6cbe2c..0x6cbe54
if (map40.find(toLink) == end) return frLink == toLink;                            // 0x6cbe5a..0x6cbe82 → 0x6cbf51..0x6cbf58
turnIds_0x6cbd90(frLink, toLink, &vf, &vt);   /* vf = map40[frLink].v0, vt = map40[toLink].v0 */ // 0x6cbe88..0x6cbe96
for (t = geom.turns(+0xe4); t != geom.turnsEnd(+0xe8); t += 0x18)                 // 0x6cbe9b..0x6cbec2
    if (t.+4 == vf && t.+8 == vt) {                                                // 0x6cbeb3..0x6cbebb
        if (t.tag(+0xc) == 0xe816f049) return 3;     /* FNV-1("right") */          // 0x6cbed0..0x6cbed8, 0x6cbeff
        if (t.tag      == 0x003eb432) return 2;      /* FNV-1("left") */           // 0x6cbeda..0x6cbedf, 0x6cbef0
        return 1;                                                                  // 0x6cbee4
    }
return 0;                                                       /* no turn entry */ // 0x6cbec4..0x6cbecd
FALLBACK:                                                                          // 0x6cbf0e
it = map24.find(nd);                                                               // 0x6cbf0e..0x6cbf1b
if (it == end) return frLink == toLink;                                            // 0x6cbf20..0x6cbf29 → 0x6cbf51
R = [geom+0x14] + it.idx·0xd4;                                                     // 0x6cbf2b..0x6cbf3a
return geoTurn_0x6c5a10(R; frLink, toLink, graph = [geom+0x148]);                  // 0x6cbf2e..0x6cbf42
```
- **The table path never reads `nd`** [V]: it is keyed by the per-link ids alone.

**`0x6cbd90(fr, to, int* o1, int* o2)`, `ret 0x10`** [V, 50 instructions, expanded]:
```c
*o1 = -1;  *o2 = -1;                                                               // 0x6cbd9e, 0x6cbda7
if (map40.find(fr) != end) *o1 = *map40[fr];   /* 0x6cbb50 → &node.+4 */           // 0x6cbdb8..0x6cbddb
if (map40.find(to) != end) *o2 = *map40[to];                                       // 0x6cbde6..0x6cbe09
```

**`geoTurn 0x6c5a10(R; fr, to, graph)`, `ret 0xc`** [V `q23_6c5a10`]:
```c
n = min(nodeLegs_0x60a2a0(graph; R.node(+0x10), 4, buf), 4);                       // 0x6c5a16..0x6c5a4d
if (fr == to) return (n == 1) ? 1 : 2;               /* dead end → 1, else U → 2 */ // 0x6c5a4f..0x6c5a64
if (n == 2) return 1;                                                              // 0x6c5a67..0x6c5a77
for (g = 0; g < 2; g++)                                                            // 0x6c5a7a..0x6c5a9c
    if ((R.g[g].l0 == fr && R.g[g].l1 == to) || (R.g[g].l0 == to && R.g[g].l1 == fr)) return 1; /* same axis */ // 0x6c5a82..0x6c5a93
o = octant_0x6c5700(R; fr, to);                                                    // 0x6c5a9e..0x6c5aa2
switch (o) /* table 0x6c5adc */ {                                                  // 0x6c5aa7..0x6c5aac
    case 0: case 1: case 2: case 8: return 2;                                      // 0x6c5ab3
    case 3: case 4:                 return 1;                                      // 0x6c5a6c
    case 5: case 6: case 7:         return 3;                                      // 0x6c5ac1
    default:                        return 0;                /* o > 8 */           // 0x6c5acf
}
```
- **`octant 0x6c5700(R; a, b)`**, `ret 8`, 226 instructions, not expanded.
  - It returns 8 when `a == b` (`0x6c570f..0x6c571f`).
  - Otherwise it returns a value in 0..7: the octant of the angle between the two approach entries' directions. The bins are offset by π/8 (`0xdfeb4c` = π/4 × 0.5), and the angle is wrapped to [0, 2π) (`0xdfeb58`).
  - The orientation flips on the byte `[[0xfe1408]+0x15e]`: `0x638300` is `mov eax,[0xfe1408]; ret`. That byte is the driving side [I].
  - No RNG, no writes outside its frame [V `q24a_rng_out`: 2 indirect calls through `[0xcee5f0]` inside `0x921xxx` math, I = a CRT trig import].

(c) **Contract:** in: link ids, the turn table, the junction tree map and, on the fallback, the record's axes and approach angles. Out: 3 right, 2 left/U, 1 straight/other, 0 unknown. Writes: none (frame only) [V].

(d) **Callers in the car step:**
- gate `0x72fa6b` (`== 2`, §8.2);
- C `0x734235` (SIGNAL, `== 3`).

Outside the car step: `0x716286`, `0x7181f4`, `0x728d55`. `0x6c5a10` has one caller, `0x6cbf42` [V].

---

### 9.3 `0x6c7030` opposing approach, `opposite(nd, link)`

(a) `__thiscall(geom; int nd, int link)`, `ret 8`, `eax` = a leg code, or −1 [V `q24a_6c7030`].

(b)
```c
it = map24.find(nd);  if (it == end) return -1;                                    // 0x6c7039..0x6c7058 → 0x6c714c
R = [geom+0x14] + it.idx·0xd4;                                                     // 0x6c705e..0x6c706c
for (g = 0; g < 2; g++) {                               /* ebp = 0, 0x20 */        // 0x6c7064, 0x6c713b..0x6c7146
    if (R.g[g].l0 == link)                                                         // 0x6c7080..0x6c708b
        for (j = 0; j < nAppr; j++) if (appr[j].leg>>1 == R.g[g].l1) return appr[j].leg;  // 0x6c708d..0x6c70da → 0x6c7159
    if (R.g[g].l1 == link)                                                         // 0x6c70e0..0x6c70ea
        for (j = 0; j < nAppr; j++) if (appr[j].leg>>1 == R.g[g].l0) return appr[j].leg;  // 0x6c70ec..0x6c7135 → 0x6c7159
}
return -1;                                                                         // 0x6c714c..0x6c7156
```
- First match in approach-vector order. Axis 0 before axis 1. When `l0 == link` finds no entry, `l1 == link` of the same group is still tried [V].

(c) **Contract:** in: the junction record (axes, approach leg codes). Out: the full leg code (direction bit included) of the approach on the same axis as `link`, at the other end; −1 if none. Writes: none [V].

(d) **Callers in the car step:** gate `0x72fa81` and `0x72fb40`, C `0x733fb8` (two-way, §5.4). Outside: `0x714325`, `0x716295`, `0x718203`.

---

### 9.4 `0x6c7360` cross type, `crossCtype(nd, link)`

(a) `__thiscall(geom; int nd, int link)`, `ret 8`, `eax` = ctype [V `l_6c7360`].

(b)
```c
it = map24.find(nd);  if (it == end) return 3;                                     // 0x6c7365..0x6c7382 → 0x6c7416
R = …;                                                                             // 0x6c7388..0x6c7394
if (R.g0.l0 == link || R.g0.l1 == link) {                                          // 0x6c739a..0x6c73b2 → 0x6c742e
    for (j = 0; j < nAppr; j++) {                                                  // 0x6c742e..0x6c7479
        c = appr[j].leg >> 1;
        if (c == R.g1.l0 || c == R.g1.l1) return appr[j].ctype(+8);                // 0x6c7463..0x6c7471 → 0x6c7488
    }
    return 3;                                                                      // 0x6c747b..0x6c7485
}
if (R.g1.l0 == link || R.g1.l1 == link) {                                          // 0x6c73b4..0x6c73c2
    for (j = 0; j < nAppr; j++) {                                                  // 0x6c73c4..0x6c7414
        c = appr[j].leg >> 1;
        if (c == R.g0.l0 || c == R.g0.l1) return appr[j].ctype;                    // 0x6c7400..0x6c740c → 0x6c7423
    }
}
return 3;                                                                          // 0x6c7416..0x6c7420
```

(c) **Contract:** in: the record's axes and approach ctypes. Out: the ctype of the first approach (vector order) on the other axis; 3 when there is no record, `link` is on no axis, or there is no match. Writes: none [V]. §5.1 already covers this; this is the full branch set.

(d) **Callers in the car step:** C `0x733ec5` (ALLWAY) only [V].

---

### 9.5 `0x6c7170` cross approaches, `crossApproaches(nd, link, int* out)`

(a) `__thiscall(geom; int nd, int link, int* out)`, `ret 0xc`. **No return value**: `eax` is left over [V `l_6c7170`].

(b)
```c
it = map24.find(nd);  if (it == end) return;                                       // 0x6c7173..0x6c7190 → 0x6c72cb
R = …;                                                                             // 0x6c7196..0x6c71a2
if (R.g0.l0 == link || R.g0.l1 == link) {                                          // 0x6c71aa..0x6c71bc → 0x6c7250
    for (j = 0; j < nAppr; j++) {                                                  // 0x6c7250..0x6c72c7
        c = appr[j].leg;
        if (c>>1 == R.g1.l0 || c>>1 == R.g1.l1) *out++ = c;                        // 0x6c7299..0x6c72bc
    }
    return;                                                                        // 0x6c72c9..0x6c72ce
}
if (R.g1.l0 == link || R.g1.l1 == link)                                            // 0x6c71c2..0x6c71d0
    for (j = 0; j < nAppr; j++) {                                                  // 0x6c71d6..0x6c7246
        c = appr[j].leg;
        if (c>>1 == R.g0.l0 || c>>1 == R.g0.l1) *out++ = c;                        // 0x6c7218..0x6c723b
    }
return;                                                                            // 0x6c7248..0x6c724d / 0x6c72c9
```

(c) **Contract:** in: the record. Out: appends the leg codes of every approach on the other axis to `out`. It writes no count and no bound: the caller presets −1 slots [V]. Writes: `out[0..]` (caller frame).

(d) **Callers in the car step:**
- C `0x73425f` (RTOR) and `0x734416` (gap-out), each with 2 slots;
- `0x6c7c00` at `0x6c7c39`, with 2 slots; `0x6c7c00` is reached from `0x7227d0`, §9.15.

Outside: `0x6c7a05`.

---

### 9.6 `0x71f6e0` path conflict, `compatible(B, myLink, myNext, laneB, laneA)`

(a) `__thiscall(veh; Agent* B, int myLink, int myNext, int laneB, int laneA)`, `ret 0x14`, `al` [V `q24a_71f6e0`]. **1 = compatible (no conflict), 0 = conflict.** The caller `0x72c3a0` refuses on 0 (`0x72c552..0x72c556`, `0x72c601..0x72c603`) [V].

Arguments at both sites [V `l_72c3a0` `0x72c536..0x72c546`, `0x72c5e5..0x72c5f5`]:
- `B` = the other car;
- `myLink` = C's `link` argument (`[orig+0xc]` of `0x72c3a0`);
- `myNext` = `A.nextLeg>>1` (`0x72c3f9`);
- `laneB` = `laneOn(B, b.transIdx, 0)`;
- `laneA` = `laneOn(A, e.transIdx, 0)`.

(b)
```c
bL = B.curLeg(+0x9c) >> 1;  bD = B.curLeg & 1;  bN = B.nextLeg(+0xa0) >> 1;       // 0x71f6eb..0x71f705
if (bL == myLink && bN == myNext && laneB != laneA) return 1;   /* same move, other lane */ // 0x71f707..0x71f71d
if (bL != myNext) return 0;                     /* B on any other approach: conflict */ // 0x71f726, 0x71f728 → 0x71f7d9
nd = [veh+0x110][bL·0x38 + (bD^1)·4];           /* node ahead of B */               // 0x71f72e..0x71f74b
n = min(nodeLegs_0x60a2a0(graph; nd, 4, legs), 4);                                 // 0x71f74e..0x71f76e
for (i = 0; i < n && legs[i]>>1 != bN; i++);   if (i == n) return 1;               // 0x71f770..0x71f78e
m = T[bL].mask[(bD^1)·4 + i];                   /* byte at T+0x40 */               // 0x71f791..0x71f7a0
for (j = 0; j < n && legs[j]>>1 != myLink; j++); if (j == n) return 1;             // 0x71f7a3..0x71f7bf
return (m & (1 << j)) ? 0 : 1;                                                     // 0x71f7c2..0x71f7d6
```

(c) **Contract:** in: B's `curLeg` / `nextLeg`, both lanes, the node's leg ring, and the per-turn masks `T[link]+0x40`. Out: 1 compatible / 0 conflict. Writes: none [V].
- Meaning [I]:
  - a car on my own approach with my exit, in another lane, is compatible;
  - a car coming toward me out of my exit link is compatible unless its turn's mask has my approach's bit;
  - every other car is a conflict.

(d) **Callers in the car step:** all-way `0x72c3a0` at `0x72c549` and `0x72c5f8` only.
- `0x72c549`: link cars of each approach, **bit 9** only. Bit-5 cars go to the ticket test `0x72c568` instead [V `0x72c529..0x72c566`].
- `0x72c5f8`: every box car of the approach's box.

---

### 9.7 `0x6c74a0` stop query, `mustStop(nd, link)`: the branches §5.2 / §8.4 lack

(a) `__thiscall(geom; int nd, int link)`, `ret 8`, `al` [V `l_6c74a0`].

(b)
```c
bl = 0;  it = map24.find(nd);  if (it == end) return 0;                            // 0x6c74b3..0x6c74c3 → 0x6c75d7
for (j = 0; j < nAppr; j++) {                          /* every matching entry */  // 0x6c74f7, 0x6c75bf..0x6c75c7
    if (appr[j].leg>>1 != link) continue;                                          // 0x6c7513..0x6c751b
    switch (appr[j].ctype - 1) /* table 0x6c75e0; > 5 → skip */ {                  // 0x6c7521..0x6c752e
    case 0 /*ct1*/: bl = (appr[j].cnt[0] != 0); break;            /* overwrites */ // 0x6c7535..0x6c753b
    case 2 /*ct3*/: bl = 1; break;                                                 // 0x6c75bd
    case 1: case 3: /*ct2, ct4*/ break;                           /* bl unchanged */ // 0x6c75bf
    case 4: case 5: /*ct5, ct6*/                                                   // 0x6c7543
        tm = gr = 1.75f;                                  /* 0xdfeb3c defaults */  // 0x6c74ff, 0x6c7549..0x6c754c
        for (g = 0; g < 2; g++)                                                    // 0x6c7547, 0x6c759a..0x6c75a3
            if (R.g[g].l0 == link || R.g[g].l1 == link) {                          // 0x6c7555..0x6c7560
                tm = R.g[g].timer;  gr = R.g[g].green;    /* last axis wins */     // 0x6c756e, 0x6c7577
                switch (R.g[g].state) /* 0x6c75f8; > 3 → unchanged */ {            // 0x6c7582..0x6c758d
                case 0: case 1: bl = 1; break;                                     // 0x6c7594
                case 2: case 3: bl = 0; break;                                     // 0x6c7598
                }
            }
        if (!bl && appr[j].cnt[0] != 0 && tm > 0.5f·gr) bl = 1;   /* 0xdfedf4 */   // 0x6c75a5..0x6c75bd
        break;
    }
}
return bl;                                                                         // 0x6c75cd..0x6c75d4
```

**What §5.2 / §8.4 do not state** [V]:
1. `bl` starts at 0 and **carries across entries**. Several approach entries with the same link (both directions) all run. The last ct-1 entry overwrites, a ct-3 entry sets 1 for good, and a signal entry can clear an earlier 1 (state 2/3).
2. ct 2, ct 4, ct ≤ 0 and ct > 6 leave `bl` as it is (`0` if nothing else matched).
3. Signal, `link` on no axis: the defaults are `tm = gr = 1.75`. The pedestrian hold then fires whenever `cnt[0] != 0` (1.75 > 0.875).
4. Signal, `link` on both axes: the second axis decides both the state and the hold numbers.
5. A state > 3 leaves `bl` unchanged.
6. The hold test runs only if `bl == 0` after the axis loop. It uses `cnt[0]` of the same entry.

(c) **Contract:** in: the record (approach ctype, `cnt[0]`, group state / timer / green). Out: 1 = must stop. Writes: none [V].

(d) **Callers in the car step:** walk `0x730176`; C `0x73411b` (YIELD), `0x7343dd` (SIGNAL). Outside: `0x7161ed`, `0x716263`, `0x717aa4`, `0x719107`.

---

### 9.8 `0x71e2a0` turn speed, `turnSpeed(ti, nd, link, nextLink)`

(a) `__thiscall(veh; int ti, int nd, int link, int nextLink)`, `ret 0x10`, **`st0`** = float [V `q24a_71e2a0`].

(b)
```c
f = 1.0f;                                                 /* 0xd84cdc */           // 0x71e2a9, 0x71e2c1
c = turnClass_0x6c7940(geom; nd, link, nextLink);                                  // 0x71e2b4..0x71e2c7
switch (c) /* table 0x71e328; > 8 → f stays 1.0 */ {                               // 0x71e2cc..0x71e2d1
    case 0: case 7: f = veh[+0x244]; break;                                        // 0x71e2e2
    case 1: case 6: f = veh[+0x240]; break;                                        // 0x71e2ec
    case 2: case 5: f = veh[+0x23c]; break;                                        // 0x71e2f6
    case 3: case 4: f = 1.0f;        break;                                        // 0x71e300
    case 8:         f = veh[+0x248]; break;                                        // 0x71e2d8
}                                                                                  // 0x71e308
return recs[ti].vmax(+0x54) * f;          /* x87: fld, fmul (single operand) */    // 0x71e30e..0x71e320
```

**`turnClass 0x6c7940(nd, link, next)`, `ret 0xc`** [V, 39 instructions, expanded]:
```c
if (next == -1) return 9;                                                          // 0x6c7948..0x6c7952
it = map24.find(nd);                                                               // 0x6c7955..0x6c7962
if (it == end) return (link != next) ? 3 : 8;                                      // 0x6c796e, 0x6c798e..0x6c79a0
return octant_0x6c5700(R; link, next);                                             // 0x6c7972..0x6c798b
```

**The factors** [V: the cartraffic constructor, the same function that stores vtable `0xd26b84` at `0x7331cc`]:
- `+0x23c = 0.55` (`0xd22dec`, `0x73324c..0x733254`);
- `+0x240 = 0.30` (`0xcf8d64`, `0x733276`);
- `+0x244 = 0.15` (`0xd26988`, `0x733298`);
- `+0x248 = 0.05` (`0xd2b86c`, `0x7332a8`).

No other store to these offsets lies in `0x71xxxx..0x73xxxx` (`q24a_w23c_out`). The other hits are in unrelated classes [I that nothing overrides them later].

So: straight or no next leg ×1.0; octants 2/5 ×0.55; 1/6 ×0.30; 0/7 ×0.15; U-turn (8) ×0.05.

(c) **Contract:** in: own `rec.vmax`, the node's approach angles, the veh factors. Out: the turn's speed. Writes: none [V].

(d) **Callers in the car step:** walk `0x72ff67` and `0x73011e` (the turn-speed point `+0x18c/+0x190`, §3). No others [V].

---

### 9.9 `0x6cb190` the special-link map, `inMap40(link)`

(a) `__thiscall(geom; int link)`, `ret 4`, `al` [V `l_6cb190`].

(b)
```c
endv = geom.map40.buckets[geom.map40.count];                                       // 0x6cb190..0x6cb19d
return map40.find(&link).node != endv;                                             // 0x6cb1a0..0x6cb1b2
```

(c) **Contract:** in: hash map `geom+0x40` (layout §9.0; key = link, node `+4` = turn id). Out: 1 if `link` is a key. Writes: none [V].
- The keys are the links that carry entries in the turn table `geom+0xe4` (§9.2) [V shared map].
- That these are lot / driveway links (§6.9) is still [I]. The same map also feeds the turn ids, so "links with explicit turn data" is an equally good reading [I].

(d) **Callers in the car step:** leftover `0x72adaa`, walk `0x72fe34`, look-ahead `0x73140a` and `0x7316cf`, JunctionEnter `0x731ee4`, C `0x73472f`. Outside: `0x728c39`, `0x72dccd`, `0x89c278`.

---

### 9.10 `0x6c79b0` is junction, `isJunction(nd)`

(a) `__thiscall(geom; int nd)`, `ret 4`, `al` [V `q24a_6c79b0`].

(b)
```c
return map24.find(&nd) != geom+0x28;                                               // 0x6c79b4..0x6c79d2
```

(c) **Contract:** `nd` has a junction record. Writes: none [V].

(d) **Callers in the car step:**
- `0x720d90` at `0x720dd0` (§9.1);
- exitClear `0x72bdf6`;
- `0x720f60` at `0x720faa`.

Outside: 13 sites (`0x70bcb9` … `0x89f0f3`, list in `q24a_callers_out`), including the PickNext family `0x89c1e5` / `0x89c8e4` / `0x89cfef`.

---

### 9.11 `0x720a60` lane on the next link, `laneOn(A, ti, k)`

(a) `__thiscall(veh; Agent* A, int ti, int k)`, `ret 0xc`, `eax` ∈ [0, 3] [V `l_q6_0x720a60`].

(b)
```c
r = (int8)A.lane(+0x1d2);                                                          // 0x720a68..0x720a6f
if (k+1 >= 12) goto CLAMP;                                                         // 0x720a73..0x720a83
kind = (int8)A.slot[k+1].b3;                             /* A+0xa3 + 4k */         // 0x720a89
switch (kind) {
case 3:                                                                            // 0x720aac
    n0 = lanes(leg(A, ti, k));  n1 = lanes(leg(A, ti, k+1));     /* rt +4 */       // 0x720ab0..0x720b08
    if (n0 > n1 && A.lane < n0 - n1) return 0;                                     // 0x720b0c..0x720b1d → 0x720c4c
    r = A.lane - n0 + n1;  break;                       /* keep the high side */   // 0x720b23..0x720b27
case 2:                                                                            // 0x720b30
    n1 = lanes(leg(A, ti, k+1));                                                   // 0x720b34..0x720b63
    if (A.lane > n1 - 1) r = n1 - 1;  else r = A.lane;  break;  /* keep the low side */ // 0x720b66..0x720b6f, 0x720c40
case 1:                                                                            // 0x720b78
    L0 = leg(A, ti, k) >> 1;  n0 = lanes(L0);  f0 = T[L0].b48 & 8;                 // 0x720b78..0x720bcf
    L1 = leg(A, ti, k+1) >> 1; n1 = lanes(L1);                                     // 0x720bc4..0x720bea
    if (n1 < n0) {                                                                 // 0x720bed..0x720bef
        if (f0 && (T[L1].b48 & 8)) r = (int)trunc((float)n1 / (float)n0 * (float)r); // 0x720bf1..0x720c1f (single, cvttss2si)
        else if (r > n1 - 1) r = n1 - 1;                                           // 0x720c21..0x720c28 → 0x720c3e/40
    } else if (n1 > n0) r = r + 1;                                                 // 0x720c2a..0x720c2c
    else if (A.lane > n1 - 1) r = n1 - 1;                                          // 0x720c32..0x720c40
    break;
default: break;                                          /* kind 0 or ≥ 4 */        // 0x720aa6 → 0x720c44
}
CLAMP: return r < 0 ? 0 : (r > 3 ? 3 : r);                                         // 0x720c44..0x720c63
```
- `lanes(leg)` = `[veh+0xa8][ [veh+0x110][(leg>>1)·0x38 + 0x14] ·0x20 + 4 ]` [V].
- `leg()` = `0x71e1e0`. It is called only with `k` and `k+1 ≤ 11`, so it **never reaches PickNext**: there is no RNG on this path [V `0x720a7a`, `0x71e1e4`]. The `q24a_rng_out` hit is that unreachable `k ≥ 12` branch.

(c) **Contract:** in: own `A.lane`, slot `k+1`'s kind byte, legs `k` and `k+1`, the lane counts, `T[].b48` bit 3. Out: A's current lane mapped onto leg `k+1`, clamped to [0, 3]. Writes: none [V].
- Correction: the Notation row "`laneOn` = A's lane on leg k [I]" should read "A's current lane mapped onto leg k+1 by slot[k+1].b3" [V].

(d) **Callers in the car step** (19):
- boxPrep `0x722e6a`;
- `0x727e50` at `0x7282ef` and `0x728506`;
- `0x72ba90` at `0x72bb0f`;
- exitClear `0x72be55`, `0x72bf2f`, `0x72c355`;
- all-way `0x72c417`, `0x72c4d6`, `0x72c5e0`;
- EnterLink `0x72e570`;
- gate `0x72fb7b`;
- walk `0x73024c`;
- look-ahead `0x73129d`, `0x73153a`, `0x731d08`;
- C `0x733c32`, `0x733ff5`, `0x7347b2`.

Outside: `0x724861`, `0x7249da`, `0x72db7d`, `0x72dde8`.

---

### 9.12 `0x71f7f0` crossed, `crossed(link, dir, pos, lane)`

(a) `__thiscall(veh; int link, int dir, float pos, int lane)`, `ret 0x10`, `al`. It does not touch `edx`, `ebx`, `esi`, `edi` or `ebp` [V `l_71f7f0`].

(b)
```c
p1 = T[link][lane];        /* = stopP(link, 1, lane) */                            // 0x71f7f0..0x71f801
p0 = T[link][4 + lane];    /* = stopP(link, 0, lane) */                            // 0x71f806
if (dir == 0) {                                                                    // 0x71f80c..0x71f812
    if (p0 == 1.0f) return 0;                       /* no line at the end */       // 0x71f814..0x71f81f
    return pos > p0;                                /* NaN → 0 */                  // 0x71f821..0x71f82e
}
if (dir == 1) {                                                                    // 0x71f831..0x71f834
    if (p1 == 0.0f) return 0;                                                      // 0x71f836..0x71f841
    return p1 > pos;                                                               // 0x71f843..0x71f84c
}
return 0;                                                                          // 0x71f84f..0x71f851
```

(c) **Contract:** in: `T[link]` stop lines and the given position. Out: 1 if `pos` is strictly past the stop line in the direction of travel. A line at the very end (1.0 / 0.0) counts as "no line". Writes: none [V].

(d) **Callers in the car step:** `0x727e50` at `0x728241`; departure `0x72f08e`; C `0x733f53` (XTEST), `0x734362` (RTOR), `0x73478f`. Outside: `0x724781`.

---

### 9.13 `0x720e00` and `0x720e90` box counters, `shiftLegs(A)` / `unshiftLegs(A)`

(a) Both are `__thiscall(veh; Agent* A)`, `ret 4`, with no useful return [V].

(b)
```c
/* 0x720e00: entering the box */
A.legIn(+0x1c8)  = A.curLeg(+0x9c);                                                // 0x720e06, 0x720e16
cntAdd_0x6c77e0(geom; 1, node(curL, curD^1), curL);      /* approach link */       // 0x720e0d..0x720e43
A.legOut(+0x1ca) = A.nextLeg(+0xa0);                                               // 0x720e48, 0x720e56
cntAdd_0x6c77e0(geom; 1, node(nextL, nextD),  nextL);    /* exit link, its near end */ // 0x720e4f..0x720e81
```
- There is **no −1 guard**. With `curLeg == −1` the node index becomes `−7 + 0` (out of bounds) [V `0x720e1d..0x720e37`]. Every car-step call follows `crossed()` true or a box move, where both legs are valid [I].

```c
/* 0x720e90: leaving the box */
A.flags &= ~b14;                                         /* 0xffffbfff */           // 0x720e9c
L = A.legIn;  A.legIn = -1;                                                        // 0x720e95, 0x720eb2
if (L >= 0 && (L>>1) < graph.linkFlags.size && !(graph.linkFlags[L>>1] & 1))       // 0x720ebf..0x720ed6
    cntSub_0x6c7830(geom; 1, node(L>>1, (L&1)^1), L>>1);                           // 0x720ed8..0x720ef6
L = A.legOut; A.legOut = -1;                                                       // 0x720efc, 0x720f0f
if (L >= 0 && (L>>1) < graph.linkFlags.size && !(graph.linkFlags[L>>1] & 1))       // 0x720f1c..0x720f32
    cntSub_0x6c7830(geom; 1, node(L>>1, L&1), L>>1);                               // 0x720f34..0x720f4f
```
- `graph.linkFlags` = `[[veh+0xa4]+0x6c .. +0x70]`, `u32` per link.

**Callees** [V, expanded]:
- `0x6c77e0(i, nd, link)`, `ret 0xc`: `it = map24.find(nd)`; if found, `0x6c5520(R; i, link)` (`0x6c77e2..0x6c781e`).
  - `0x6c5520(R; i, link)`, `ret 8`: the **first** approach `a` with `a.leg>>1 == link` gets `a.cnt[i]++` (`0x6c5530..0x6c554a`).
- `0x6c7830(i, nd, link)`, `ret 0xc`: the same, through `0x6c5560`.
  - `0x6c5560(R; i, link)`, `ret 8`: the first approach with `leg>>1 == link` **and** `cnt[i] != 0` gets `cnt[i]--`, clamped at ≥ 0 (`0x6c5573..0x6c55a3`).
  - If a link's first matching entry has 0, a later entry with the same link is decremented instead [V].

(c) **Contracts:**
- `0x720e00`: in: own legs. Writes `A+0x1c8`, `A+0x1ca`, and `cnt[1]` +1 on the approach entry of `curLink` **and** on the entry of `nextLink` at the junction.
- `0x720e90`: in: own `+0x1c8/+0x1ca` and the graph link flags. Writes `A.flags` (b14 cleared), `+0x1c8 = +0x1ca = −1`, and `cnt[1]` −1 on both entries (skipped for a −1 leg or a flagged link).

So `cnt[1]` counts box cars that enter from **or** exit to that link [V].

(d) **Callers in the car step:**
- `0x720e00`: C `0x733f63` (XTEST), `0x73436e` (RTOR), `0x734696`, `0x734800`. Outside: `0x72a4ec`.
- `0x720e90`: C `0x734914` (BOXMOVE exit), EnterLink `0x72e4f5`, lot drive `0x72d70b`, arrival `0x7222ca`, and `0x722130` at `0x72218f`. Outside: `0x723ff0`, `0x72a4b3`, `0x72ac4a`.

---

### 9.14 `0x722130` capacity / hand-over to the destination, `deliver(A, rec, ti)`

(a) `__thiscall(veh; Agent* A, Rec* rec, int ti)`, `ret 0xc`, `al` [V `q23_722130`].

(b)
```c
wp = sim->vf_0x1f8 /*0x5e4a80*/(*A.path(+0xcc));  /* = [sim+0x2dc] + id·32 */      // 0x722131..0x72214e
if (!sim->vf_0x1e0 /*0x5d6700*/(ti, wp.+4, wp.+8)) return 0;                       // 0x722150..0x72216e → 0x7221ba
veh->vf_0x14c /*0x7242d0*/(A, rec);                     /* release stop reservations */ // 0x722170..0x722180
if (A.flags & b10) unshiftLegs_0x720e90(A);            /* §9.13 */                 // 0x722182..0x72218f
A.flags &= 0xfff3fbff;                                  /* clear b10, b18, b19 */  // 0x722194
sim->vf_0x1e4 /*0x5df580*/(ti, wp.+4, wp.+8);           /* result ignored */       // 0x72219b..0x7221af
return 1;                                                                          // 0x7221b1..0x7221b7
```
- `sim = [veh+0x44]`. Its vtable is `0xd20888`: the only `.rdata` dword equal to `0x5e4a80` is at `0xd20a80` = `0xd20888 + 0x1f8` [V]. That `[veh+0x44]` uses this vtable is [I], from the existing `vf_0x1f8 = 0x5e4a80` annotation (§8.1.4).
- `veh->vf_0x14c` = `[0xd26b84 + 0x14c]` = `0x7242d0` [V].

**Callees** (named; none expanded except `0x5e4a80`):
- `0x5e4a80(id)`, `ret 4`: `return [this+0x2dc] + id·32` [V, 4 instructions].
- `0x5d6700(ti, b, s)`, `ret 0xc`, 189 instructions: the **accept test**, with side effects [V structure; I meaning]. It returns 0 when:
  - the sim re-entrancy byte `+0x406` is set;
  - building `b` (`[sim+0x554] + b·0x380`) has `+0x64 == 0`;
  - `0x6201e0` fails;
  - or, under a `+0xb0` flag, a resource row has `used + need > cap` (`0x5d6910..0x5d6932`).

  On the way it can lazily allocate a slot (`0x61e490`, written to `[b+0x36c][s·8+4]`), fire event `0x22` through `0x5d0740` (with `+0x406` set as a guard), and free a temporary (`0x401270`). **These writes happen even when it then refuses** [V `0x5d67b4..0x5d683b`].
- `0x5df580(ti, b, s)`, `ret 0xc`, 282 instructions: the hand-over into the building. Contract unknown beyond "returns 0 at once if `+0x406` is set" (`0x5df586`) and sim-side writes through `0x5d0740`, `0x61e490`, `0x5cce20`, `0x5df0e0`, `0x5d4fe0`.
- `0x7242d0(A, rec)`, `ret 8`, 61 instructions: cartraffic slot 83, release stop reservations (`occ+4 −= n`), then slot 42 `0x7240a0` → `0x89f410` → `0x89f020`, which **may allocate** (phase0 §36.18, line 2378) [named].

(c) **Contract:** in: own path[0], `ti`, and the destination building state. Out: 1 = accepted and handed over, 0 = refused. Writes:
- own `A.flags` (b10/b18/b19), `+0x1c8/+0x1ca` and the junction `cnt[1]` (through `0x720e90` when b10);
- the stop reservations and the path pool (`0x7242d0`);
- **sim / building global state** (`0x5d6700` even on refusal; `0x5df580`).

RNG: unknown (sim virtuals not expanded; `q24a_rng` found no direct reference to depth 4, but the indirect calls are not followed).

(d) **Callers in the car step:** C `0x733df0` (b18 stand), lot drive `0x72d808`, lot pass `0x72f973`, arrival `0x722289`. Outside: `0x7292ef`. Q23 §5.2 has the site table.

---

### 9.15 `0x7227d0` route lane, `targetLane(A)`

(a) `__thiscall(veh; Agent* A)`, `ret 4`, `al`. **1 = a target lane was written to `A+0x1d3`** (`lc3`). **0 = none, and `+0x1d3` is not written** [V: every `ret` with `al = 1` is preceded by a `+0x1d3` store on its path, and no `al = 0` path stores; 18 store sites, `0x722986..0x722cc8`].

Frame (after `sub 0x34` and four pushes; `orig−X`) [V]:
- `wpLink −0x18`, `wpDir −0x2c`;
- `prevDir −0x20`, `prevLink −0x1c`;
- `veh −0x24`, `k −0x14`;
- `rtK −0x28`, `nK −0x30`, `flagK −0x31` (byte), `prevFlag −0x32` (byte);
- `atWp` in A's argument slot `orig+4` (byte);
- `ebx = nPrev`, `ebp = &A.slot[k].b3`, `edi = A`.

(b)
```c
wpLink = wpDir = -1;                                                               // 0x7227df..0x7227ea
if (A.path(+0xcc) != A.pathEnd(+0xd0)) { w = *(int*)(A.path + 4); wpDir = w&1; wpLink = w>>1; } // 0x7227ee..0x722806
prevLink = A.curLeg>>1;  prevDir = A.curLeg&1;                                     // 0x72280a..0x72281c
if (prevLink == -1) return 0;                                                      // 0x722820..0x72282b
prevFlag = T[prevLink].b48 >> 3 & 1;  nPrev = lanes(prevLink);                     // 0x72282e..0x72286d
for (k = 1; k < 12; k++) {                                                         // 0x722875, 0x722941..0x72296a
    L = A.slot[k].leg >> 1;  dK = A.slot[k].leg & 1;                               // 0x722883..0x72288e
    if (L == -1) return 0;                                                         // 0x722892..0x722895
    atWp = (prevLink == wpLink) && (wpDir == prevDir || prevFlag);                 // 0x72289b..0x7228b6
    flagK = T[L].b48 >> 3 & 1;  rtK = rt(L);  nK = lanes(L);                       // 0x7228bb..0x7228f5
    switch ((int8)A.slot[k].b3) /* table 0x722cdc; > 3 → NEXT */ {                 // 0x7228ec..0x7228fe
    case 0:                                                                        // 0x722905
        if (A.slot[k-1].b2 == 9) return 0;                                         // 0x722905..0x722909
        if (!bit_0x609ed0(veh+0x25c, rtK) && atWp) goto WPSIDE;                    // 0x72290b..0x722927 → 0x722ae1
        if (A.lane <= nK - 1) break;                       /* NEXT */              // 0x72292d..0x72293b
        if (!atWp) { lc3 = nPrev - 1; return 1; }                                  // 0x722ad6..0x722adb → 0x722c36
        goto WPSIDE;                                                               // 0x722ae1
    case 1:                                                                        // 0x722aff
        if (flagK || prevFlag) return 0;                                           // 0x722aff..0x722b0b
        if (!bit(veh+0x25c, rtK) && atWp) goto WPSIDE;                             // 0x722b11..0x722b2d → 0x722b4c
        if (A.lane <= nK - 1) return 0;                                            // 0x722b2f..0x722b3f
        if (atWp) goto WPSIDE;                                                     // 0x722b45..0x722b4a
        lc3 = A.lane - 1; return 1;                                                // 0x722b7a..0x722b8b
    case 2:                                           /* low-side turn */          // 0x72297c
        if (atWp) { lc3 = nPrev - 1; return 1; }                                   // 0x72297c..0x722994
        if ((A.lc(+0x1d4) & 2) || bit(veh+0x27c, rtK)) return 0;                   // 0x722997..0x7229b6
        if (!flagK) { if (!prevFlag) { lc3 = 0; return 1; }                        // 0x7229b8..0x7229bc, 0x722a78..0x722a7d → 0x722a42
                      lc3 = A.lane; goto LOW; }                                    // 0x722a7f..0x722a8b
        lc3 = A.lane;  thru = 0x6c7c00(geom; prevLink, prevDir^1);                 // 0x7229c2..0x7229e1
        if (thru && nPrev <= nK) return 1;                                         // 0x7229e6..0x7229f0
    LOW:
        if (nPrev > nK) { if (A.lane >= nK) lc3 = nK - 1; return 1; }              // 0x722a11..0x722a31 / 0x722a83..0x722aab
        if (nPrev <= 2) { if (A.lane != 0) lc3 = 0; return 1; }                    // 0x722a34..0x722a52 / 0x722aae..0x722ab5
        if (A.lane >= nPrev - 2) lc3 = nPrev - 3;  return 1;                       // 0x722a55..0x722a75 / 0x722ab7..0x722ad3
    case 3:                                           /* high-side turn */         // 0x722b8e
        if (atWp) { lc3 = nPrev - 1; return 1; }                                   // 0x722b8e..0x722b93 → 0x722c36
        if ((A.lc & 2) || bit(veh+0x27c, rtK)) return 0;                           // 0x722b99..0x722bbc
        if (!flagK) { if (!prevFlag) { lc3 = nPrev - 1; return 1; }                // 0x722bc2..0x722bc6, 0x722c6d..0x722c72 → 0x722c36
                      lc3 = A.lane; goto HIGH; }                                   // 0x722c74..0x722c80
        lc3 = A.lane;  thru = 0x6c7c00(geom; prevLink, prevDir^1);                 // 0x722bcc..0x722beb
        if (thru && nPrev <= nK) return 1;                                         // 0x722bf0..0x722bfa
    HIGH:
        if (nPrev > nK) { if (A.lane < nPrev - nK) lc3 = nPrev - nK; return 1; }   // 0x722bfc..0x722c1c / 0x722c86..0x722ca4
        if (nPrev <= 2) { if (A.lane != nPrev - 1) lc3 = nPrev - 1; return 1; }    // 0x722c23..0x722c47 / 0x722ca7..0x722cb4
        if (A.lane < nPrev - 2) lc3 = nPrev - 2;  return 1;                        // 0x722c4a..0x722c6a / 0x722cb9..0x722cd6
    }
    /* NEXT */ prevLink = L; prevDir = dK; prevFlag = flagK; nPrev = nK;           // 0x722941..0x722966
}
return 0;                                                                          // 0x722970..0x722979
WPSIDE: lc3 = (wpDir == 0) ? nPrev - 1 : 0;  return 1;                             // 0x722ae1..0x722afc / 0x722b4c..0x722b77, 0x722c36
```
- `lanes()` and `rt()` are as in §9.11. `lc3` = `A+0x1d3` (byte).
- `A.path + 4`: the dword after the first path word. That it is the destination's leg code is [I]: it is split into link / dir and compared with the legs [V].

**`0x6c7c00(link, end)`, `ret 8`**, 122 instructions, named [V structure; I meaning]:
- `nd = [[geom+0x148]+0x7c][link·7 + end]`;
- `cross[2] = {−1, −1}`; `crossApproaches_0x6c7170(nd, link, cross)` (§9.5); if either is −1, return 0;
- for each of the two cross links, the type `graph.types[rec[6]]` → `geom+0x10 → vf_0x98` → property `0x0f9b2e0f` through `0x40b9c0` (cdecl). If the property is set, count it, and note which end of the cross link is `nd`;
- returns 1 iff both have the property **and** they meet `nd` at different ends, i.e. the cross road runs straight through [I meaning].
- `0x0f9b2e0f` is not the FNV-1 or FNV-1a of any of ~40 guessed names [V `q24a`, no hit].

(c) **Contract:** in: own path slots (`+0x9c..`, kinds `b3`, types `b2`), `A.lane`, `A.lc` bit 1, the path's destination word, the lane counts, `T[].b48` bit 3, the road-type sets `veh+0x25c` / `+0x27c`, and the junction cross approaches (through `0x6c7c00`). Out: 1 and `lc3`, or 0. Writes: **only `A+0x1d3`** [V: there is no other store besides frame slots and the `orig+4` argument slot].

Reading [I]:
- the first leg whose kind is 2 or 3 (a turn) fixes the target to the inner lanes of the current link (2 → low indices, 3 → high indices), loosened on a lane drop;
- kind 0 passes if the lane exists on the next link, and kind 1 needs a lane drop;
- near the destination (`atWp`) the target is the curb side given by `wpDir`.

(d) **Callers in the car step:** lane pass `0x734ed8` only [V]. If it returns false, the lane pass clears b14 (`0x734edf`, §7).

---

### 9.16 `0x720ff0` and `0x721050` lane setters, `laneDown(A, ti, link)` / `laneUp(A, ti, link)`

(a) Both: arguments `(Agent* A, int ti, int link)`, `ret 0xc`. `ecx` is not read in the body. It passes through, unchanged, as `this` to `0x71f860` [V]. The return in `eax` (from `0x71f860` or A) is not read by any caller (Q23 §3).

(b)
```c
/* 0x720ff0 (−1, bit 12) — 0x721050 is the same with +1 and bit 13 */
A.lane2(+0x1d0) = A.lane1(+0x1d1) = A.lane(+0x1d2);                                // 0x720ff4..0x721000 / 0x721054..0x721060
A.lane = (int8)(A.lane - 1);                     /* +1 */                          // 0x721006..0x721009 / 0x721066..0x721069
if ((int8)A.lane < 0) { A.lane = 0; return; }    /* no bit, no curve */            // 0x72100f, 0x721030 / 0x72106f, 0x721090
if ((int8)A.lane >= 4) { A.lane = 3; return; }                                     // 0x721011..0x721014, 0x72103a / 0x721071..0x721074, 0x72109a
A.flags |= 0x1000;                               /* 0x2000 */                      // 0x72101a / 0x72107a
laneCurve_0x71f860(veh; A, link, ti);            /* ret 0xc */                     // 0x721016..0x721028 / 0x721076..0x721088
```
- **`0x71f860(A, link, ti)`**, 127 instructions, named. It builds the lane-change Bézier at `A+0xdc..+0x108` and the chord table `+0x10c..+0x130` (through `0x6c68e0`), and sets `+0x198 = 0`. See Q18 §"The curve" and GATE_BFBE346 §4(b) [V there].
  - `Lc = 7.5 + 72.5·v/vmax` (150/250 for class `0x6afe622f`); `w` = the road-type lane width, or 5.
  - It makes no RNG reference [V `q24a_rng`].
- The cap is **3, not the link's lane count** [V]. The caller is responsible for not asking for a lane the link does not have.

(c) **Contract:** in: own lane. Writes: own `+0x1d0/+0x1d1/+0x1d2`, `flags` b12 (or b13), and the curve fields `+0xdc..+0x130`, `+0x198` (only when the new lane is in [0, 3]) [V].

(d) **Callers in the car step:**
- `0x720ff0`: lane pass `0x734deb`, `0x73502b`; A `0x735792`;
- `0x721050`: lane pass `0x734e2e`, `0x735277`; A `0x735818`, `0x735a5d`.

No others [V].

---

### 9.17 `0x734ab0` the veto wrapper, `leftTry(e, A, link, dir, &slot)`

(a) `__thiscall(veh; Entry* e, Agent* A, int link, int dir, Slot* slot)`, `ret 0x14`, `al` [V `a3_734ab0`].

(b)
```c
if (A.lane == 0) return 0;                                                         // 0x734ab5..0x734abd → 0x734af2
if (A.lc(+0x1d4) & 0x40) return 0;                                                 // 0x734abf..0x734ac6 → 0x734af2
r = veto_0x731dc0(e, A, (int8)A.lane - 1, link, dir, slot);   /* ret 0x18, al */   // 0x734ac8..0x734ae2
A.lc |= 0x40;                                                  /* also when r == 0 */ // 0x734ae7
return r;                                                                          // 0x734aee..0x734aef
```
- **`0x731dc0`** (named; §7.2): 1 = change allowed. It refuses:
  - on the mask `A.flags & 0x14237ea`;
  - on b14;
  - on a gap or an upstream-search hit (`0x72e6d0`, budget 200).

  It writes its frame and, through `0x730fb0`, can rebuild A's own junction curve (§7.2).

(c) **Contract:** in: own lane and `lc`, and everything the veto reads (§7.2). Out: 1 = a left change (lane − 1) is allowed. Writes: own `A.lc |= 0x40`, plus the veto's side effects.
- **RNG: reachable** [V path]: `0x731dc0 → 0x730fb0 → 0x71e1e0 → 0x89c110` (PickNext). `0x730fb0` calls `leg()` with a running counter (`0x7310e3`, `0x7313e8`, `0x731745`, `0x731b94` with `+2` steps). No constant bound of 12 shows in the listing (`q24a_730fb0_full`), so `k ≥ 12` is possible [V no cap; I that it happens].

(d) **Callers in the car step:** lane pass `0x734dda` only [V].

---

### 9.18 `0x71da90` leg check, `hasStopLeg(A)`

(a) Argument `(Agent* A)`, `ret 4`, `al`. `ecx` is not read [V `q24a_71da90`].

(b)
```c
for (i = 0; i < 12; i++) {                                                         // 0x71da94, 0x71daab..0x71dab2
    if (A.slot[i].b2 == 9) return 1;                                               // 0x71daa0..0x71daa3 → 0x71dab4
    if (A.slot[i].leg == -1) return 0;            /* int16 −1 */                   // 0x71daa5..0x71daa9 → 0x71dab9
}
return 1;                                         /* 12 legs, none empty */        // 0x71dab4..0x71dab6
```

(c) **Contract:** in: own leg slots. Out: 1 if a type-9 leg comes before the first empty slot, or if all 12 slots are full; 0 otherwise. Writes: none [V].
- Meaning [I]: "the path still reaches its stop, or is too long to tell". In C `0x7349e3`, 0 means the trip is cancelled (`vf_0x1ec`, then REMOVE; §6.1).

(d) **Callers in the car step:** C `0x7349e3` (BOXMOVE timeout branch), and `0x72e2c0` at `0x72e40d`. No others [V].

---

### 9.19 Summary

| Routine | Contract | Reads: own car | Reads: other car | Reads: junction | Reads: global / static | Writes | RNG |
|---|---|---|---|---|---|---|---|
| `0x720d90` juncLeg | first leg (0..11) ending at a junction, else −1 | legs `+0x9c` | — | tree map `geom+0x24` | node table `[veh+0xa4]+0x7c` | none | no |
| `0x6cbe20` turnType (+ `0x6cbd90`, `0x6c5a10`) | 3 right / 2 left·U / 1 other / 0 none | — | — | turn ids `geom+0x40`, turn table `+0xe4`; fallback: record axes, approach angles, node ring | graph `geom+0x148`, driving-side byte `[[0xfe1408]+0x15e]` | none | no |
| `0x6c7030` opposite | leg code of the same-axis approach at the far side, −1 | — | — | record axes, approaches | — | none | no |
| `0x6c7360` crossCtype | ctype of the first cross-axis approach, default 3 | — | — | record axes, approach ctypes | — | none | no |
| `0x6c7170` crossApproaches | appends the cross-axis approach leg codes (unbounded) | — | — | record axes, approaches | — | caller's `out[]` | no |
| `0x71f6e0` compatible | 1 no conflict / 0 conflict | (lane via caller) | B legs `+0x9c/+0xa0`, B lane (caller) | node ring | `[veh+0x110]` end nodes, masks `T[]+0x40` | none | no |
| `0x6c74a0` mustStop | 1 = stop (yield counter, all-way, light + pedestrian hold) | — | — | approach ctype, `cnt[0]`, group state / timer / green | `0xdfeb3c` 1.75, `0xdfedf4` 0.5 | none | no |
| `0x71e2a0` turnSpeed | `rec.vmax × {1, .55, .30, .15, .05}` by turn class | `rec[ti]+0x54` | — | tree map, approach angles | `veh+0x23c..+0x248` (ctor constants) | none | no |
| `0x6cb190` inMap40 | link has turn ids (special link) | — | — | hash map `geom+0x40` | — | none | no |
| `0x6c79b0` isJunction | node has a junction record | — | — | tree map `geom+0x24` | — | none | no |
| `0x720a60` laneOn | own lane mapped onto leg k+1, clamped to [0, 3] | `+0x1d2`, slot k+1 `b3`, legs k / k+1 | — | — | lane counts, `T[].b48` bit 3 | none | no (`k+1 ≤ 11`) |
| `0x71f7f0` crossed | pos strictly past the stop line | (args) | — | — | `T[link]` stop lines | none | no |
| `0x720e00` shiftLegs | box entry bookkeeping | legs `+0x9c/+0xa0` | — | tree map, approaches | node table | own `+0x1c8/+0x1ca`; **junction `cnt[1]` +1 on two entries** | no |
| `0x720e90` unshiftLegs | box exit bookkeeping | `+0x1c8/+0x1ca` | — | tree map, approaches | graph link flags | own flags b14, `+0x1c8/+0x1ca = −1`; **junction `cnt[1]` −1** | no |
| `0x722130` deliver | 1 accepted + handed over / 0 refused | path, flags | — | (via `0x720e90`) | sim buildings, waypoints | own flags b10/18/19, legs; junction `cnt[1]`; **reservations / pool (may allocate); sim and building state, even on refusal** | unknown (indirect calls not followed) |
| `0x7227d0` targetLane | 1 + `lc3`, or 0 | legs, kinds `b3`, types `b2`, `lane`, `lc` bit 1, path word | — | cross approaches (`0x6c7c00`) | lane counts, `T[].b48`, road-type sets `+0x25c/+0x27c`, type property `0x0f9b2e0f` | own `+0x1d3` only | no |
| `0x720ff0` / `0x721050` setters | lane ∓1 (cap [0, 3]), bit 12 / 13, curve | `+0x1d2`, `v`, vmax | — | — | road type width | own lanes `+0x1d0..+0x1d2`, flags b12/b13, curve `+0xdc..+0x130`, `+0x198` | no |
| `0x734ab0` leftTry | 1 = left change allowed | lane, `lc` | via veto: other cars' positions / horizons upstream, leaders | via veto | — | own `lc |= 0x40`; veto side effects (curve rebuild) | **yes, reachable** (veto → `0x730fb0` → `leg(k ≥ 12)`) |
| `0x71da90` hasStopLeg | type-9 leg before the end, or 12 legs | slots `+0x9c` (`b2`, leg) | — | — | — | none | no |

---

### 9.20 Surprises and contradictions with docs/re

1. **There is a turn-speed table** [V].
   - The walk's turn-speed point (`0x72ff67`, `0x73011e`) is `rec.vmax × f`, where `f` comes from the cartraffic constructor (`0x73324c..0x7332a8`): **0.55 / 0.30 / 0.15** by turn octant, **0.05** for a U-turn, 1.0 straight.
   - phase0 §27.5 says "There is no turn-speed constant". That line is about `0x71f530`'s zone speed; for the walk it is not true.
2. **The turn-type fallback condition** [V].
   - Map `geom+0x40` is keyed by **link**, not by node. `0x6c5a10` runs when `frLink` is **not** in that map, and then needs `nd` in the junction map. If `toLink` (or `nd`) is missing, the result is `frLink == toLink`.
   - Q23 §1.3 ("when the node map lookup fails") and §5.3 ("nodes absent from map `geom+0x40`") misstate this. The table path ignores `nd` entirely.
3. **`laneOn 0x720a60` is not "A's lane on leg k"** [V]. It is A's **current** lane mapped onto leg `k+1` through `slot[k+1].b3`. This corrects the Notation helper row.
4. **The box counter `cnt[1]` counts both the approach and the exit link** of every box car (`0x720e00` increments two entries) [V]. **`0x720e90` also clears b14** on every box exit [V `0x720e9c`]; that was not documented.
5. **`0x71f6e0` is reached only for bit-9 link cars and for box cars.** Bit-5 link cars go to the ticket test (§5.1 says "bit 5/9") [V `0x72c529..0x72c57a`].
6. **The stop query's extra branches** (§9.7): the state carries across entries; signal defaults are 1.75 / 1.75 when `link` is on no axis; the last axis wins.
7. **RNG:** `0x734ab0` reaches PickNext through the veto's look-ahead `0x730fb0`, which has no cap of 12 on `leg(k)` [V path; I frequency]. §7.1 lists `0x730fb0` under "No RNG [I]". No other routine here draws: `0x720a60` cannot reach `k ≥ 12`. `0x722130` is unknown.
8. **Global writes:**
   - `0x722130` → sim `0x5d6700` writes sim / building state **even when it returns 0**;
   - `0x7242d0` releases reservations and may allocate;
   - `0x720e00` / `0x720e90` write junction counters (`cnt[1]`), which are shared between cars within the sub-step.

No Ghidra cross-check was done in this pass. `0x6c5700`, `0x6c7c00`, `0x71f860`, `0x5d6700`, `0x5df580`, `0x7242d0` and `0x731dc0` are named, not expanded (all > 40 instructions).

## 10. Q24 / B: geometry and the look-ahead past the first leg

**Provenance.** Capstone 5.0.x only (Python, idle priority), over `image_mem.bin` (base `0x400000`, `.text` decrypted; the copy in `re_tools` is byte-identical to the scratch copy). **No Ghidra in this pass**, no Java, no process access, no build, no repo edit. Every statement is marked `[V]` (read at the address given) or `[I]` (inferred).

**Tools and listings** (all in `re_junction`):
- `q24b_fn.py` (CFG listing via `fn.py`) → `q24b_<addr>.txt` for `0x722cf0`, `0x6c68e0`, `0x6c6810`, `0x6c67f0`, `0x6c4f50`, `0x6c5060`, `0x6c6860`, `0x624b10`, `0x60a370`, `0x6243d0`, `0x730fb0`, `0x72b890`, `0x72ba90`, `0x723640`, `0x7336f0`, `0x71dfb0`, `0x6c93f0`, `0x6c7880`, `0x6264b0`, `0x6c79b0`, `0x6c64c0`, `0x6c8010`, `0x6c55b0`, `0x6c6b60`, `0x624d40`, `0x721460`.
- `q24b_stk.py` (the same listing with `esp` tracked through pushes, pops and callee `ret N`, every `[esp+x]` rewritten as `[F+y]`, `F` = `esp` after the prologue) → `q24b_<addr>_F.txt` for `0x722cf0`, `0x60a370`, `0x723640`, `0x730fb0` (vcall at `0x7317c5` given `ret 4`), `0x72b890`, `0x72ba90`, `0x731ec0`, `0x72e4e0`.
- `q24b_x21c.py` → `q24b_x21c_out.txt`: every `.text` read of `[reg+0x21c]` and any store through the loaded pointer within 60 instructions.
- `q24b_crt.py`: an attempt to name the CRT imports by export RVA (it failed, §10.2.4).
- `q24b_curve.py`: a float32 reference of §10.1 on synthetic geometry. It is a self-check of the reading, not game data.

**Notation.** As in PSEUDO_CAR_STEP (Notation): `A` = own agent, `e` = its 20-byte entry, `bN` = bit N of `A.flags`, `T[link] = [veh+0x21c] + link·0x4c`, `geom = [veh+0xdc]`, `G = [veh+0x2a4]`, `arc` / `arcC` / `toParam` / `toParamC` / `leg` / `laneOn`. New names:
- `graph = [veh+0xa4]`.
- `linkRec[i] = [veh+0x110] + i·0x38`.
- `rt[type] = [veh+0xa8] + type·32` (road type).
- `R32(x)` = round to float (an x87 `fstp` to a float slot).

`thiscall` callees pop their own arguments (`ret N`). `cdecl` is said where it applies.

---

### 10.1 Curves: Bézier, the 10-sample table, the arc functions, the link and box curves

#### 10.1.1 Bézier evaluation `0x6243d0(f32 out[3], const f32 bez[12], f32 t)`, **cdecl** (`ret`, the caller pops 0xc)

**Contract:** the cubic Bézier position at `t`. Layout SoA: `x0..x3 = bez[0..3]`, `y0..y3 = bez[4..7]`, `z0..z3 = bez[8..11]` [V].

```c
u  = 1.0f - t;                                   // 0x6243da, 0x6243ea   [V] 1.0 @0xd84cdc
t2 = t*t;  u2 = u*u;                             // 0x6243f5, 0x6243fc   [V]
B1 = (u2*t)*3;  B0 = u2*u;  B2 = (u*t2)*3;  B3 = t2*t;   // 0x624403..0x624413, 0x62441c   [V] 3.0 @0xcf8aa0
for c in x,y,z:  out[c] = ((p1*B1 + p3*B3) + p2*B2) + p0*B0;   // 0x624417..0x6244b3 (this sum order, SSE single)   [V]
```

The tangent `0x624b10(bez, t, outPos, outTan)` (cdecl, `ret`) returns the position and the derivative `dB/dt`. It does not call `0x6243d0`. It has its own power-form weights and its own sum orders, so its position can differ from `0x6243d0`'s in the last bits. Each step is one `f32` rounding [V `0x624b13..0x624c84`]:

```c
t2 = t*t;  t3 = t2*t;
b0 = ((1.0f - t*3) + t2*3) - t3;   b1 = (t*3 - t2*6) + t3*3;        b2 = t2*3 - t3*3;         b3 = t3;     /* position weights */
d0 = ((t*2)*3 - 3.0f) - t2*3;      d1 = (3.0f - (t*2)*6) + (t2*3)*3;  d2 = (t*2)*3 - (t2*3)*3;  d3 = t2*3;   /* derivative weights; (t2*3)*3 is two roundings */
outPos.x = ((x0*b0 + x1*b1) + x2*b2) + x3*b3;
outPos.y = ((y2*b2 + y1*b1) + y3*b3) + y0*b0;    /* z as y */
outTan   = the same three sum orders with d0..d3;  /* not normalised */
```

The start and end points of a box curve (10.1.5) are this function's position, so a port that takes them from `0x6243d0` gets curves that differ in the last bits (under 2 mm in a movement's length).

#### 10.1.2 Table builder `0x6c68e0(const f32 bez[12], f32 tbl[10])`, `thiscall(ecx unused)`, `ret 8`

**Contract:** `tbl[i]` = cumulative chord length of the Bézier at the parameters `t_1..t_10`. The parameters are float sums of 0.1, and the last is clamped to 1 [V].

```c
t = 0.0f;  P = eval(bez, 0.0f);  s = 0.0f;                       // 0x6c68e3..0x6c692b   [V]
for (i = 0; i < 10; i++) {                                        // 0x6c6931, 0x6c69d6   [V]
    t = t + 0.1f;  if (t > 1.0f) t = 1.0f;                        // 0x6c6946 (0.1 @0xd257d4), 0x6c6956/0x6c6961 (1.0 @0xd84cdc)   [V]
    Q = eval(bez, t);                                             // 0x6c6975   [V]
    d = P - Q;                                                    // 0x6c699a..0x6c69a9   [V]
    s = sqrtss((dz*dz + dy*dy) + dx*dx) + s;                      // 0x6c69a2..0x6c69c7 (this order)   [V]
    tbl[i] = s;  P = Q;                                           // 0x6c69cd, 0x6c69df..0x6c69eb   [V]
}
```

- **The sample parameters in float** [V by `q24b_curve.py` float32 arithmetic]: `0.1, 0.2, 0.30000001, 0.4, 0.5, 0.60000002, 0.70000005, 0.80000007, 0.90000010`, and `1.0000001 → clamped to 1.0`.
- `arcC` (§10.1.3) assumes the samples sit at `i·0.1` exactly. The mismatch is below 1e-7 in `t` [I: negligible, but a bit-exact port must use the float sums here].

#### 10.1.3 The arc functions

**`arcC(p, tbl, fromEnd)` = `0x6c4f50`**, `thiscall(ecx unused)`, `ret 0xc`, returns `st0` (loaded from a float). **Contract:** the arc length from the start (`fromEnd = 0`) or from the end (`fromEnd = 1`) to `p`, linear inside each table segment.

```c
if (tbl == 0) return 0.0f;                                        // 0x6c4f5d/0x6c4f5f   [V]
if (p >= 1.0f) return fromEnd == 0 ? tbl[9] : 0.0f;               // 0x6c4f73/0x6c4f76, 0x6c4f78..0x6c4f8f   [V]
if (p <= 0.0f) return fromEnd == 1 ? tbl[9] : 0.0f;               // 0x6c4f7f/0x6c4f82, 0x6c4f84..0x6c4f8f   [V]
i = cvttss2si(p*10.0f);                     /* no clamp to 9 */   // 0x6c4fa5..0x6c4fb4 (10 @0xd29da0)   [V]
f = (p - (float)i*0.1f) * 10.0f;                                  // 0x6c4fb8..0x6c4fc8 (0.1 @0xd257d4)   [V]
if (fromEnd == 0) return i == 0 ? tbl[0]*f                        // 0x6c4fd2..0x6c4fd6   [V]
                               : (tbl[i]-tbl[i-1])*f + tbl[i-1];  // 0x6c4fe6..0x6c4ff9   [V]
else              return i == 0 ? tbl[9] - tbl[0]*f               // 0x6c500d..0x6c501a   [V]
                               : (tbl[i]-tbl[i-1])*(1.0f-f) + (tbl[9]-tbl[i]);  // 0x6c502a..0x6c5049   [V]
```

**`toParamC(s, tbl, fromEnd, f32* p, f32* rest)` = `0x6c5060`**, `ret 0x14`. **Contract:** the inverse of `arcC`. `rest` is the distance beyond the curve's end. **For `s < 0` it is `−s`, a positive value** [V].

```c
*rest = 0.0f;                                                     // 0x6c506b   [V]
if (tbl == 0) { *p = (fromEnd == 0) ? 1.0f : 0.0f; return; }      // 0x6c506f..0x6c5094   [V]
if (s < 0.0f) { *p = (float)fromEnd; *rest = -s; return; }        // 0x6c509d..0x6c50b7   [V]
if (s > tbl[9]) { *p = fromEnd == 0 ? 1.0f : 0.0f; *rest = s - tbl[9]; return; } // 0x6c50be..0x6c50dc   [V]
if (fromEnd == 0) {
    *p = 1.0f;                                                    // 0x6c50ea..0x6c50f2   [V]
    for (i = 0; i < 10; i++) if (tbl[i] > s) break;               // 0x6c5100..0x6c510e   [V]
    if (i == 10) return;                          /* s == tbl[9]: p = 1 */ // 0x6c5110   [V]
    *p = i == 0 ? (s / tbl[0]) * 0.1f                             // 0x6c5117..0x6c5123   [V]
                : ((s - tbl[i-1]) / (tbl[i] - tbl[i-1])) * 0.1f + (float)i * 0.1f;  // 0x6c512a..0x6c5159   [V]
} else {
    *p = 0.0f;  prev = 0.0f;                                      // 0x6c5160..0x6c5169   [V]
    for (j = 8; j > -2; j--) {                                    // 0x6c516c, 0x6c51aa..0x6c51ae   [V]
        if (j == -1) { if (tbl[9] > s) *p = 0.1f - ((s - prev) / tbl[0]) * 0.1f; return; } // 0x6c5171..0x6c5193   [V]
        d = tbl[9] - tbl[j];                                      // 0x6c519a..0x6c519d   [V]
        if (d > s) { *p = (float)(j+2)*0.1f - ((s - prev) / (tbl[j+1] - tbl[j])) * 0.1f; return; } // 0x6c51a2/0x6c51a5, 0x6c51b3..0x6c51e2   [V]
        prev = d;                                                 // 0x6c51a7   [V]
    }
}
```

**Link wrappers:** these take `this = geom`, and `tbl(link) = [geom+0xa0] + link·0x50`.
- `arc(p, link, fromEnd)` = `0x6c6810`, `ret 0xc`: if `0 ≤ link < [geom+0x158]`, `arcC(p, tbl(link), fromEnd)`; else 0.0 [V `0x6c681d..0x6c6849`].
- `linkLen(link)` = `0x6c67f0`, `ret 4`: `tbl(link)[9]` (`+0x24`), with **no bounds check** [V `0x6c67f0..0x6c6804`].
- `toParam(s, link, fromEnd, p, rest)` = `0x6c6860`, `ret 0x14`: in range, `toParamC(s, tbl(link), fromEnd, p, rest)`. Out of range, `*p = fromEnd==0 ? 1 : 0` and `*rest = 0` [V `0x6c6864..0x6c68d1`].
- **`fromEnd` = the car's direction** at every car-code call [V call sites]. Direction 0 runs param 0→1. Direction 1 runs 1→0, and its arc is measured from end 1.

#### 10.1.4 Link curves: `0x60a370(link, f32 out[12])`, `thiscall(graph)`, `ret 8`; the link tables

**Contract:** the link's cubic Bézier, a Hermite curve from node 0 to node 1 [V].

```c
r  = [graph+0x7c] + link·0x1c;                    /* 7 dwords per link */          // 0x60a377..0x60a389   [V]
P0 = nodePos[r[0]];  P3 = nodePos[r[1]];          /* nodePos = [graph+0x20], 12 B */ // 0x60a38c..0x60a39c   [V]
v0 = 0 <= r[2] < [graph+0x44];  v1 = 0 <= r[3] < [graph+0x44];                   // 0x60a39f..0x60a3c1   [V]
h0 = v0 ? H[r[2]] : (P3 - P0);  h1 = v1 ? H[r[3]] : (P3 - P0);   /* H = [graph+0x48], 12 B */ // 0x60a3c3..0x60a450   [V]
out = { P0, P0 + h0·(1/3), P3 - h1·(1/3), P3 }  per component (SoA);              // 0x60a45e..0x60a50e (0.333333343 @0xd03068)   [V]
```

- **Link tables** are built in a network loop: `tbl(link) = buildCurve(0x60a370(link))` for every link whose flag `[graph+0x6c][link] & 1` is clear. The count is stored in `[geom+0x158]` [V `0x6ce395..0x6ce3e8`, and the same loop at `0x6d1300..0x6d1347`].
- When they run (network build and edit, not per frame) is [I]; phase0 §36.18 says the same.

#### 10.1.5 Box curve `boxPrep 0x722cf0(fromLink, fromDir, toLink, toDir, e, A, f32* out)`, `thiscall(veh)`, `ret 0x1c`

**Contract:** builds A's turn curve from the approach lane's stop point to the exit lane's start point. It writes `A+4..A+0x30` (`out == 0`) or `out[0..11]`. It reads no position or speed [V].

Frame `F` = `esp` after `sub 0xac` and 4 pushes. Arguments are at `F+0xc0..F+0xd8` [V `q24b_722cf0_F.txt`].

```c
side = [veh+0x1cc] ? -1.0f : 1.0f;                                   // 0x722cfb..0x722d17 (-1 @0xcf8d54, 1 @0xd84cdc) → F+0x2c   [V]
// ---- start point S on the approach ----
bezA = linkBezier_0x60a370(fromLink);                                // 0x722d4d (graph=[veh+0xa4]) → F+0x5c   [V]
tA   = T[fromLink][(fromDir^1)*4 + A.lane];      /* = stopP(fromLink, fromDir, A.lane) */ // 0x722d52..0x722d7f   [V]
(P0, T0) = 0x624b10(bezA, tA);                   /* position F+0x10, tangent F+0x20 */ // 0x722d83   [V]
inv0 = 1.0f / sqrtss(((-T0.x)*(-T0.x) + T0.y*T0.y) + 1e-8f);         // 0x722d8e..0x722dce (1e-8 @0xcf8cd0)   [V]
sA   = (float)(1 - 2*fromDir);                                       // 0x722d9e..0x722dee → F+0x4c   [V]
rtA  = rt[linkRec[fromLink].type /* +0x14 */];                       // 0x722d9b, 0x722dd9..0x722ddc   [V]
off0 = ((rtA.f8 * e.f8 + rtA.f10) * side) * sA;                      // 0x722de7..0x722e13   [V]
S = { P0.x + (T0.y*inv0)*off0,  P0.y + ((-T0.x)*inv0)*off0,  P0.z + (inv0*0.0f)*off0 };  // 0x722e17..0x722e51 (0 @0xcf7eec) → F+0x10/14/18   [V]
// ---- end point E on the exit ----
xl   = laneOn_0x720a60(A, e.transIdx, 0);                            // 0x722e42..0x722e6a → F+0x1c   [V]
bezB = linkBezier_0x60a370(toLink);                                  // 0x722eaa → F+0x8c   [V]
tB   = T[toLink][8 + toDir*4 + xl];              /* = startP(toLink, toDir, xl) */ // 0x722eb8..0x722ed3   [V]
(P1, T1) = 0x624b10(bezB, tB);                   /* F+0x40, F+0x34 */ // 0x722ed7   [V]
inv1 = 1.0f / sqrtss(((-T1.x)*(-T1.x) + T1.y*T1.y) + 1e-8f);         // 0x722efd..0x722f26   [V]
sB   = (float)(1 - 2*toDir);                                         // 0x722f2e..0x722f59 → F+0x30   [V]
rtB  = rt[linkRec[toLink].type];                                     // 0x722efa, 0x722f50..0x722f53   [V]
off1 = (((float)xl + A.f19c) * rtB.f8 + rtB.f10) * side * sB;        // 0x722f4a..0x722f7f   [V]
E = { P1.x + (T1.y*inv1)*off1,  P1.y + ((-T1.x)*inv1)*off1,  P1.z + (inv1*0.0f)*off1 }; // 0x722f84..0x722fb0   [V]
// ---- U-turn nudge ----
if (fromLink == toLink) {                                            // 0x722f9d/0x722fb5   [V]
    S.x += T0.y*1e-6f;  S.y += (-T0.x)*1e-6f;                        // 0x722fbb..0x723012 (1e-6 @0xd024d4)   [V]
    E.x += T1.y*1e-6f;  E.y += (-T1.x)*1e-6f;                        // 0x723024..0x72303a   [V]
}
// ---- handles ----
D  = sqrtss((dx*dx + dz*dz) + dy*dy);   /* d = E - S */              // 0x72303d..0x723080 → F+0x1c   [V]
r1 = D / sqrtss((T1.z² + T1.x²) + T1.y²);   if (r1 > 1) r1 = 1;      // 0x72308a..0x7230b6, 0x72313b..0x723146   [V]
r0 = D / sqrtss((T0.x² + T0.z²) + T0.y²);   if (r0 > 1) r0 = 1;      // 0x7230ba..0x7230f3, 0x7230ff..0x723104   [V]
a0 = (r0 * sA) * (1/3);   a1 = (r1 * sB) * (1/3);                    // 0x723107..0x72310d, 0x723149..0x72314f (0.333333343 @0xd03068)   [V]
C1 = S + T0*a0;   C2 = E - T1*a1;                                    // 0x72311b..0x72318a, 0x7231b6..0x7231e4   [V]
dst = out ? out : (A+4);                                             // 0x723193/0x723195   [V]
dst = { S.x, C1.x, C2.x, E.x,  S.y, C1.y, C2.y, E.y,  S.z, C1.z, C2.z, E.z };  // 0x723197..0x7231f7 / 0x723205..0x723264   [V]
```

- **A box curve** is one cubic Bézier `S → E`. Its handles lie along the link tangents at the two ends. Each handle has length `min(D, |T|)/3`, where `D = |E − S|` and `|T|` is the unnormalised link derivative [V].
- **The lateral offset** is along the horizontal normal `(T.y, −T.x, 0)`. `z` is unchanged [V].
  - The start is offset by `e.f8` lanes (`e+8`, the entry's lateral coordinate, = `lane + A.f19c` per JunctionEnter `0x7321ec..0x7321f8` and EnterLink `0x72e587..0x72e5a6`).
  - The end is offset by `xl + A.f19c` lanes.
- **Road-type fields:** `rt.f8` = lane width and `rt.f10` = base offset [I names; V use]. `rt.w4` = lane count [V `0x723a1e`, `0x7320f8`].
- `[veh+0x1cc]` = the drive side [I name; V use as ±1].

**The table** is `buildCurve(A+4, A+0x134)` = `0x6c68e0` (§10.1.2). It is called right after every `boxPrep` with `out == 0`. The call sites are:
- C: `0x733cd1`, `0x733eb0`, `0x73410b`, `0x73468e`, `0x7347f8`;
- the probe: `0x73163f`, `0x731d5e`, restore `0x73193a`;
- PSEUDO's other walkers `0x724390` and `0x727e50`, and B `0x72d830` (phase0 §36.18.3) [V for the C and probe sites in `a2_7339e0.txt` / `q24b_730fb0.txt`].

#### 10.1.6 Box-curve length

```
L_box = tbl[9] = Σ_{i=1..10} | Bz(t_i) − Bz(t_{i−1}) |,     t_i = float sums of 0.1, t_10 := 1      [V]
Bz    = cubic Bézier( S,  S + σa·min(D,|Ta|)/3 · T̂a,  E − σx·min(D,|Tx|)/3 · T̂x,  E )          [V]
S     = Pa(stopP(a, da, A.lane)) + n̂a · σa·side·(wa·e.f8 + ba)                                   [V]
E     = Px(startP(x, dx, xl))     + n̂x · σx·side·(wx·(xl + A.f19c) + bx)                         [V]
σ = 1 − 2·dir,  n̂ = (T.y, −T.x, 0)/sqrt(T.x² + T.y² + 1e-8),  D = |E − S|,  xl = laneOn(A, idx, 0)
```

- `Pa`/`Ta` and `Px`/`Tx` are the approach and exit link Béziers (§10.1.4) and their derivatives, at the lane-end parameters of §10.2.
- **Self-check** [V arithmetic, `q24b_curve.py`, synthetic links]:
  - a straight movement gives `L_box = D` exactly;
  - a 90° turn gives `L_box = 1.0859·D` (the Bézier with `D/3` handles, against `π/(2√2) = 1.1107` for a circular arc).
- The lateral offsets change `D` and so the length. With width 5, base 0 and `f19c` ≈ 0.5, one lane of offset on both ends of a 90° turn changes `D` by `√2·w` ≈ 7 m [I].

#### 10.1.7 Float constants (all [V] at the address)

| Address | Value | Where |
|---|---|---|
| `0xd84cdc` | 1.0 | everywhere (clamps, side +1, `1−t`) |
| `0xcf8d54` | −1.0 | side when `[veh+0x1cc] ≠ 0` (`0x722d05`); "no previous lane" sentinel in `0x723640` |
| `0xcf7eec` | 0.0 | normal `z` (`0x722e1b`, `0x722f3f`); compares |
| `0xcf8cd0` | 1e-8 | normalisation epsilon (`0x722db7`, `0x722f12`, `0x723a00`, `0x723be7`) |
| `0xd024d4` | 1e-6 | U-turn nudge (`0x722fc8`) |
| `0xd03068` | 0.333333343 | handle factor (`0x72310d`, `0x72314f`, `0x60a45e`) |
| `0xcf8cc0` | `0x80000000` mask | negate (`xorps`) |
| `0xcf8aa0` | 3.0 | Bézier weights (`0x6243e2`) |
| `0xd257d4` | 0.1 | table step (`0x6c6946`, `0x6c4fbc`, `0x6c511b` …) |
| `0xd29da0` | 10.0 | `p·10` in `arcC` (`0x6c4fa5`) |
| `0xd851a8` | 0.1 | angle margin in `0x723640` (`0x723a88`, `0x723c54`) |
| `0xe00fd0` | 1.5707964 (π/2) | `0x723a66`, `0x723c46` |
| `0xe00fd4` | 3.1415927 (π) | `0x723924`, `0x723a71`, `0x723c5c` |
| `0xdfeb50` | 1.5707964 | default leg angle in `0x6c7880` (`0x6c78da`) |
| `0xd852bc` | 0.5 | box-edge midpoint (`0x723979`) |
| `0xd2ac64` | 0.001 | lane-end fallback for a projection of exactly 0 (`0x723b4b`, `0x723d1f`); `0x6264b0` tolerance (`0x626564`) |
| `0xd07934` | 0.999 | lane-end fallback for a projection of exactly 1 (`0x723b7b`, `0x723d4f`) |
| `0xcf8ca0` | `0x7fffffff` mask | `fabs` (`0x723ac8`, `0x723c9c`) |
| `0xfe5ce8..0xfe5cf0` | (0, 0, 0) (`.data`, value at dump time) | initial P and Q in `0x723640` (`0x7238b7..0x7238c7`) |
| `0xd26ab0` | FLT_MAX | look-ahead "no leader" (`0x731855`, `0x731ab7`) |
| `0xe00fc4` / `0xe00fc8` | −1 / −1 (int pair) | "no lot key" sentinel in the look-ahead (`0x73179a..0x7317af`) |

---

### 10.2 Where `stopP` / `startP` come from

#### 10.2.1 The record `T[link] = [veh+0x21c] + link·0x4c` [V]

| Offset | Content | Read as |
|---|---|---|
| `+0x00 + e·0x10 + lane·4` | `Aend[e][lane]`, e = node end 0/1, lane 0..3 | **`stopP(link, dir, lane) = Aend[dir^1][lane]`** (`0x7313b0..0x7313ca`, `0x7322e8..0x73230a`, `0x722d6a..0x722d7c`, `0x71f801/0x71f806`) |
| `+0x20 + e·0x10 + lane·4` | `Bend[e][lane]` | **`startP(link, dir, lane) = Bend[dir][lane]`** (`0x73154f`, `0x731bb0`, `0x722ec4`) |
| `+0x40` | `u8[2][4]` turn masks | zeroed at `0x723681`, then filled by `0x721460(linkRec, T, e)` for e = 0, 1 (`0x723688..0x72369a`) [V call; body not expanded] |
| `+0x48` | flags byte | bits 0–3 from road properties `0xEE147FB` (bit 0), `0xDB62AAD` (bit 1), `0xDB74E1E` (bit 2), `0xF9B2E0F` (bit 3) (`0x7237d5..0x723806`) [V]; upper nibble kept |

Sentinels: `Aend[1][lane] == 1.0` (dir 0) or `Aend[0][lane] == 0.0` (dir 1) means **"no stop line at this end"**. Three places test it:
- the crossing test `0x71f7f0` returns 0 (`0x71f814..0x71f81f`, `0x71f836..0x71f841`) [V];
- the look-ahead treats the node as a plain joint (§10.3.4) [V];
- the stop-line branch exits (§10.3.6) [V].

#### 10.2.2 Who writes the record, and when

- **Constructor `0x71dfb0`** (`thiscall(record)`, `ret`): `Aend[e][*] = Bend[e][*] = (float)e`, `flags &= 0xf0` [V `0x71dfc0..0x71dfe7`].
- **Resize `0x7336f0`** = vtable slot index 52 at `0xd26b84 + 52·4` [V]. It resizes the vector at `veh+0x21c` [V `0x73372b`, `0x733731`; body not expanded].
- **Builder `0x723640(link)`** = vtable slot index 55 (`[0xd26c60] = 0x723640`, vtable base `0xd26b84`, RTTI locator `[0xd26b80]`) [V]. It is `thiscall(veh)`, `ret 4`. There is no direct `E8` caller in `0x401000..0x800000` [V scan]; it is reached only through the vtable [V].
- **No other writer** [V `q24b_x21c_out.txt`]: of the 98 `.text` reads of `[reg+0x21c]`, the only store through the loaded pointer is `0x723681` (inside `0x723640`). The `0x8f9af4` hit belongs to another class (a byte store at `+0`) [I]. The bulk stores of `0x723640` go through `ebx`/`ecx` cursors derived from `edi` [V].
- **So `stopP`/`startP` are static per network.** They are written at network build and edit only (slot 55 per link; phase0 §28.5 says "OnLink, network edits only") [V writer set; I trigger]. **No per-frame or per-car write exists** [V].

#### 10.2.3 `0x723640(link)`: the values [V unless marked]

Frame `F` = `esp` after the aligned prologue (`and esp,-16; sub 0xa4`; 3 pushes). `[ebp+8]` = link.

```c
0x83d720(link);                                                       // 0x723659 (ret 4)   [V call; not expanded]
lr = linkRec[link];  rec = T[link];  rec.masks = 0;                   // 0x72365e..0x723681   [V]
for (e = 0; e < 2; e++) 0x721460(lr, rec, e);                         // 0x723688..0x72369a   [V]
props → rec.flags low nibble (bit0 0xEE147FB, bit1 0xDB62AAD, bit2 0xDB74E1E, bit3 0xF9B2E0F = "oneway" [I]) // 0x7236d4..0x723806   [V]
rt = rt[lr.type];                                                     // 0x723809..0x723815   [V]
if (link invalid || [graph+0x6c][link] & 1) goto TAIL;                // 0x72381b..0x723841   [V]
bez = linkBezier_0x60a370(link);                                      // 0x723850   [V]
for (e = 0; e < 2; e++) {                                             // 0x723858, 0x723d6e..0x723d82   [V]
    Aend[e][0..3] = Bend[e][0..3] = (float)e;                         // 0x72386c..0x72388f   [V]
    node = lr.node[e];                        /* lr+0 / lr+4 */      // 0x723891..0x723895   [V]
    if (!hasJunction_0x6c79b0(geom, node)) continue;   /* map geom+0x24 */ // 0x7238a7..0x7238ae   [V]
    boxEdge_0x6c93f0(geom; node, link, &P, &Q);                       // 0x723909   [V]
    ang = legAngle_0x6c7880(geom; node, link, 1);  if (ang > π) ang -= π;  // 0x72391b..0x723940   [V]
    M = oneway ? P : (P - Q)*0.5f + Q;                                // 0x723946..0x7239c2   [V]
    u = normalize(Q - P)   /* ((dz²+dy²)+dx²)+1e-8 */;                // 0x7239c8..0x723a40 → F+0x60/64/68   [V]
    prev = -1.0f;                                                     // 0x723a2a, 0x723a46   [V]
    for (j = 0; j < rt.laneCount; j++) {                              // 0x723a1c..0x723a4c, 0x723b87..0x723b94   [V]
        k   = j + (ang < π/2 ? 1 : 0) + (oneway ? 1 : 0);             // 0x723a60..0x723a87   [V]
        off = (float)k * rt.f8 + rt.f10;                              // 0x723a88..0x723aa5   [V]
        if (π - 0.1f > ang && ang > 0.1f) off = fabs(off / (float)crt_0xa96bd0((double)ang)); // 0x723a9e..0x723ad0   [V; the function is I, §10.2.4]
        X = u*off + M;                                                // 0x723ad3..0x723b11   [V]
        t = closestParam_0x6264b0(bez, X);           /* cdecl, st0 */ // 0x723b1e   [V]
        v = (t == 0.0f) ? (prev != -1.0f ? prev : 0.001f)             // 0x723b2b..0x723b53   [V]
          : (t == 1.0f) ? (prev != -1.0f ? prev : 0.999f) : t;        // 0x723b55..0x723b7b   [V]
        Aend[e][j] = v;  prev = v;                                    // 0x723b83..0x723b8e   [V]
    }
    u2 = normalize(P - Q);                                            // 0x723b9a..0x723c27 → F+0x70/74/78   [V]
    prev = -1.0f;                                                     // 0x723c11, 0x723c2d   [V]
    for (j = 0; j < rt.laneCount; j++) {                              // 0x723c33..0x723d68   [V]
        k   = j + (ang > π/2 ? 1 : 0);                 /* no oneway term */ // 0x723c46..0x723c51   [V]
        off = (float)k * rt.f8 + rt.f10;  same |off / fn(ang)| rule;   // 0x723c54..0x723ca4   [V]
        X = u2*off + M;  t = closestParam(bez, X);  same 0 / 1 fallbacks;  Bend[e][j] = v;  prev = v; // 0x723ca7..0x723d62   [V]
    }
}
TAIL: route-pool notifications (vcall veh->vt[0xbc], 0x89f340(link)) // 0x723d8c..0x723df4   [V calls; not expanded]
```

- **`boxEdge_0x6c93f0`** looks up the junction record of `node` (map at `geom+0x24` via `0x9072c0`; record = `[geom+0x14] + idx·0xd4`). It finds the leg slot `i` (`rec+0x74`, 4 ints, link in `[rec+0] + slot·0x5c`, `>>1`) whose link is `link`. It then returns `P = corner[(i+3)&3]` and `Q = corner[i]`, with `corner[k] = rec+0x14 + 12·k` [V `0x6c64c0`].
  - If the record has no such leg, it falls back to `0x6c8010` [V call; body not expanded].
  - So **P and Q are the two box corners that bound this link's mouth** [V], and `M` is the midpoint of the mouth (or corner P on a road with flag bit 3) [V].
- **`legAngle_0x6c7880`**: π/2 when there is no record or no leg; otherwise `0x6c55b0(rec; leg, link)` [V shape; the angle's definition is I: the angle between the mouth edge and the link].
- **`closestParam_0x6264b0(bez, X)`** (cdecl, returns `st0`):
  - start guess = the projection of `X − P0` on the chord `P3 − P0`, clamped to [0, 1] [V `0x6264b4..0x62655e`];
  - then `0x624d40(bez, X, t0, 8, 0.001)` [V call; I: Newton-type refinement, 8 iterations, tolerance 0.001; not expanded].
- **So, in words** [V formula; I reading]:
  - the stop / start parameter of lane `j` at end `e` = the parameter of the link centre curve nearest to a point on the junction's mouth edge;
  - that point lies `(k·w + base)/|fn(ang)|` from the mouth midpoint;
  - arriving lanes (`Aend`) lie toward Q and leaving lanes (`Bend`) toward P;
  - `k` picks the lane's inner or outer edge by the sign of the skew (`ang` vs π/2).
  - On a square mouth (`ang = π/2`, `fn = sin` [I]) every lane gets the same parameter: the mouth's own parameter on the centre line [I].
  - Exact 0 or 1 is never stored for a junction end: the first lane falls back to 0.001 / 0.999 and later lanes copy their neighbour. This keeps the 0 / 1 sentinel unambiguous [V code; I purpose].

#### 10.2.4 The CRT function `0xa96bd0`

- It is an IAT thunk `jmp [0xcee3c4]` [V]. The import directory of the dump is not usable (RVA `0x9dc016`, size `0x28`) [V].
- Matching the IAT targets against `SysWOW64\msvcr100.dll` export RVAs gave no consistent base (3 of 9 matches, noise) [V `q24b_crt.py`]. The game's CRT is not that DLL [I].
- **[I] `sin`.**
  - It is called with `(double)ang`, guarded to `(0.1, π−0.1)`, and the code takes `|off / result|`. `off/sin(ang)` is the distance along a skewed edge that gives a lateral offset `off`. `tan` would make no geometric sense, and its pole at π/2 is not guarded.
  - The pose code also calls it with 0 next to `0xa96bca` (`0x72b385`, `0x72b39d`).
  - Confirm by one read-only look at the import's target or a symbol, if ever needed.

---

### 10.3 The look-ahead `0x730fb0(e, A, lane, link, dir, int* leaderIdx)`, `thiscall(veh)`, `ret 0x18`, returns `st0`

**Contract:**
- It walks A's path forward from A's position by the reach `R`, piece by piece: link → stop line → box curve → exit link …, or a lot curve.
- On each piece it asks one finder for the nearest car ahead in the piece's window.
- It returns the bound gap to that car's rear, or FLT_MAX.
- It writes `*leaderIdx` and may rewrite A's curve.

Frame `F` = `esp` after `sub 0x88` and 4 pushes [V `q24b_730fb0_F.txt`]. Arguments: `e` `F+0x9c`, `A` `F+0xa0`, `lane` `F+0xa4` (overwritten later), `link` `F+0xa8`, `dir` `F+0xac`, `leaderIdx` `F+0xb0`.

Locals [V]:

| Slot | Name | Holds |
|---|---|---|
| `F+0x13` | `onCurve` | |
| `F+0x14` | `rest` | |
| `F+0x18` | `acc` | the return value |
| `F+0x1c` | `reachU` | |
| `F+0x23` | `done` | |
| `F+0x24` | `R` | later `nd`, then the lot key `X` |
| `F+0x28` | `start` | |
| `F+0x2e` | `lotDone` | |
| `F+0x2f` | `built` | |
| `F+0x30` | `k` | the next leg index |
| `F+0x38` | `kLane` | |
| `F+0x3c` | `stopP` | |
| `F+0x44` | `uB` | |
| `F+0x50` | `rearB` | |
| `F+0x4c` | `xlane` | |
| `F+0x68..0x94` | saved `A+4..A+0x30` | |

Registers: `ebp` = current link, `edi` = current dir.

#### 10.3.1 Head (three starts) [V]

```c
R = A.H;  if ((A.flags & b2) && A.gap + G + A.len > R) R = A.gap + G + A.len;   // 0x730fc1..0x731001   [V]
k = 1;  onCurve = 0;  rest = 0;                                                  // 0x730fe9, 0x731011, 0x731016   [V]
if (A.flags & b10) {                                       /* box car (A′) */   // 0x73101c/0x73101f   [V]
    start = A.param;  onCurve = 1;                                               // 0x731021..0x73103e   [V]
    toParamC(R32(arcC(start, A.tbl, 0) + R), A.tbl, 0, &reachU, &rest);         // 0x731043..0x731063   [V]
    /* link, dir = the arguments = the approach */                               // 0x731068/0x73106f   [V]
} else if (A.flags & b17) {                                /* on a lane/lot curve */ // 0x73107b..0x731080   [V]
    toParamC(R32(arcC(A.param, A.tbl, 0) + R), A.tbl, 0, &reachU, &rest);       // 0x731086..0x7310bf   [V]
    if (rest > 0) {                                                              // 0x7310c4..0x7310d1   [V]
        r = leg(A, e.transIdx, 1);  link = r >> 1;  dir = r & 1;  k = 2;         // 0x7310d3..0x731107   [V]
        start = A.nextParam;                                                     // 0x7310e8..0x7310f0   [V]
        toParam(R32(arc(start, link, dir) + rest), link, dir, &reachU, &rest);   // 0x73110f..0x731184   [V]
    } else { start = reachU = A.nextParam; /* link, dir = the arguments */ }     // 0x73111a..0x73113c   [V]
} else {                                                   /* link car */
    start = e.pos;                                                               // 0x731153..0x731156   [V]
    toParam(R32(arc(start, link, dir) + R), link, dir, &reachU, &rest);          // 0x731165..0x731184   [V]
}
acc = -(G + A.len);                                                              // 0x731189..0x7311a4   [V]
save A+4..A+0x30 → F+0x68..F+0x94;  done = built = 0;  kLane = k - 1;            // 0x7311aa..0x73124b   [V]
```

The `b17` case with `rest ≤ 0` searches the argument link over the empty window `(nextParam, nextParam]`. So it finds nothing there and goes on to `NEXT` [V code; I meaning].

#### 10.3.2 The loop: one finder per piece [V]

```c
LOOP:                                                                            // 0x731270
uB = rearB = 0;                                                                  // 0x731275..0x73127e   [V]
if (onCurve) {                                                                   // 0x731284   [V]
    xlane = laneOn(A, e.transIdx, kLane);                                        // 0x73129d → F+0x4c   [V]
    nl    = leg(A, e.transIdx, k);                                               // 0x7312d5   [V]
    B = boxLeader_0x72ba90(e.transIdx, lane, xlane, link, dir, nl, start, reachU, &uB, &rearB); // 0x7312f7   [V]
    *leaderIdx = B;                                                              // 0x731303   [V]
    if (B != -1) { acc = R32((arcC(uB, A.tbl, 0) - arcC(start, A.tbl, 0)) + (rearB + acc)); goto OUT; } // 0x73130e..0x731356 (x87)   [V]
} else {
    B = linkLeader_0x72b890(e.transIdx, lane, link, dir, start, reachU, &uB, &rearB); // 0x73138e   [V]
    *leaderIdx = B;                                                              // 0x73139a   [V]
    if (B != -1) { acc = R32((arc(uB, link, dir) - arc(start, link, dir)) + (rearB + acc)); goto OUT; } // 0x731d79..0x731db9 (x87)   [V]
}
NEXT:                                                                            // 0x7313a5
if (done) goto OUT;                                                              // 0x7313a5/0x7313aa   [V]
stopP = T[link][(dir^1)*4 + lane];                                               // 0x7313b0..0x7313e2   [V]
r = leg(A, e.transIdx, k);  nd = r & 1;  nlk = r >> 1;                           // 0x7313e8..0x7313f6   [V]
if (nlk == -1) goto NONE;                                                        // 0x7313fa/0x7313fd   [V]
if (inMap40_0x6cb190(nlk) || rest == 0.0f || (reachU != 1.0f && reachU != 0.0f)) goto SPECIAL; // 0x73140a..0x731447   [V]
/* the window reached the end of the piece and `rest` is left: advance */
if (onCurve) { a0 = arcC(start, A.tbl, 0);  a1 = arcC(reachU, A.tbl, 0); }      // 0x73144d..0x73149c   [V]
else { a0 = arc(start, link, dir);
       a1 = arc((stopP != 0.0f && stopP != 1.0f) ? stopP : reachU, link, dir); } // 0x73149e..0x7314e9   [V]
acc = (R32(a1) - R32(a0)) + acc;                         /* SSE single */        // 0x7314f3..0x731509   [V]
if (onCurve) goto EXIT_CURVE;                                                    // 0x73150f   [V]
if ((dir == 0 && stopP == 1.0f) || (dir == 1 && stopP == 0.0f)) goto PLAIN;     // 0x73159b..0x7315b4, 0x731669..0x731683   [V]
goto CURVE;                                                    /* also dir ∉ {0,1} */ // 0x7315ba   [V]
```

#### 10.3.3 `CURVE`: from a link into its junction box (`0x7315ba..0x731664`) [V]

```c
built = 1;  onCurve = 1;  start = 0.0f;                                          // 0x7315cc..0x7315d6   [V]
rest = R32((arc(1.0f, link, 0) - arc(stopP, link, dir)) + rest);  /* x87 fsubr, fadd */ // 0x7315dc..0x731618   [V]
boxPrep_0x722cf0(link, dir, nlk, nd, e, A, 0);                                   // 0x731622   [V]
buildCurve_0x6c68e0(A+4, A+0x134);                                               // 0x73163f   [V]
toParamC(rest, A.tbl, 0, &reachU, &rest);                                        // 0x731644..0x73165f   [V]
goto LOOP_TOP;                         /* 0x731260: k and kLane unchanged */     // 0x731664   [V]
```

- `arc(1.0, link, 0)` = the link length. So the carried distance becomes "past the stop line" = (stop line → link end) + `rest` [V].
- `link`/`dir` stay the approach, which is the key of the box vector that `0x72ba90` walks [V].
- `lane` (`F+0xa4`) is **not** updated here [V].

#### 10.3.4 `PLAIN`: a node with no stop line (`0x731689..0x7316b8`) [V]

```c
dir = nd;  start = (float)nd;                                                    // 0x731689, 0x7316a7..0x7316ab   [V]
toParam(rest, nlk, nd, &reachU, &rest);       /* s = rest from the new link's start end */ // 0x73168d..0x7316b1   [V]
link = nlk;  k++; kLane++;  goto LOOP_TOP;                                       // 0x7316b6, 0x731251..0x731260   [V]
```

`lane` is not updated [V].

#### 10.3.5 `EXIT_CURVE`: from the box curve onto the exit link (`0x731515..0x731596`) [V]

```c
dir = nd;  link = nlk;  onCurve = 0;                                             // 0x731523, 0x731533, 0x731538   [V]
lane  = laneOn(A, e.transIdx, kLane);                    → F+0xa4                // 0x73153a, 0x731546   [V]
start = startP(nlk, nd, lane);                                                   // 0x73153f..0x731565   [V]
rest  = R32(arc(start, nlk, nd) + rest);                                         // 0x73156c..0x73157f   [V]
toParam(rest, nlk, nd, &reachU, &rest);                                          // 0x731591   [V]
k++; kLane++;  goto LOOP_TOP;                                                    // 0x731596 → 0x731251   [V]
```

Before this, `NEXT` added `arcC(1) − arcC(start)` (= `tbl[9] − arcC(start)`) to `acc` [V]. This matches SPEC_LEADER_PREDICT §3.2's hand-over formula [V].

#### 10.3.6 `SPECIAL`: the window ended inside a piece, or the next link is a lot link (`0x7316bd..`) [V]

```c
if (onCurve) goto NONE;                       /* window ends inside the box: no leader */ // 0x7316bd/0x7316c2   [V]
if (!inMap40(nlk) || rest == 0.0f) goto STOPLINE;                                // 0x7316cf..0x7316ed   [V]
goto LOT;                                                                        // 0x7316f3   [V]

STOPLINE:                                                                        // 0x731c05
/* the window ended on this link: did it pass the stop line? */
if (dir == 0) { if (stopP == 1.0f || !(reachU > stopP)) goto NONE; }             // 0x731c22..0x731c40, 0x731c61   [V]
else if (dir == 1) { if (stopP == 0.0f || !(stopP > reachU)) goto NONE; }        // 0x731c42..0x731c5c, 0x731c61   [V]
else goto NONE;                                                                  // 0x731c45   [V]
acc  = R32((arc(stopP, link, dir) - arc(start, link, dir)) + acc);              // 0x731c67..0x731ca9   [V]
built = 1;  onCurve = 1;  start = 0.0f;                                          // 0x731cad..0x731cbe   [V]
rest = R32((arc(reachU, link, dir) - arc(stopP, link, dir)) + rest);             // 0x731cc4..0x731d01   [V]
lane = laneOn(A, e.transIdx, k);              /* k, not kLane */  → F+0xa4       // 0x731d08, 0x731d17   [V]
r = leg(A, e.transIdx, k);                                                       // 0x731d27   [V]
boxPrep_0x722cf0(link, dir, r>>1, r&1, e, A, 0);                                 // 0x731d44   [V]
buildCurve_0x6c68e0(A+4, A+0x134);                                               // 0x731d5e   [V]
toParamC(rest, A.tbl, 0, &reachU, &rest);  goto LOOP_TOP;    /* via 0x731651 */  // 0x731d63..0x731d74 → 0x731651..0x731664   [V]
```

- **Two lane arguments differ by one index between `CURVE` and `STOPLINE`** [V]:
  - `CURVE` keeps the approach lane in `F+0xa4`;
  - `STOPLINE` puts `laneOn(A, idx, k)` there, where `EXIT_CURVE` uses `laneOn(A, idx, kLane = k−1)`.
  - `0x72ba90` compares `lane` with the box cars' approach lanes (`+0x1d2`/`+0x1d0`). So on the `STOPLINE` path the lane filter uses A's predicted lane one leg later than on the `CURVE` path.
  - Whether `laneOn(…, j)` means "the lane on leg j+1" is [I] (phase0 §28.5 calls index 0 the exit lane). If it does, the `STOPLINE` value is off by one leg [I].
- **When `STOPLINE` is reached** [V branch set; I that `rest > 0` implies a clamped `reachU`]: `STOPLINE` ⇔ not on a curve, and `rest == 0`, or the next link is not special and the window ended inside the link. Since `rest > 0` only when `toParam` clamped `reachU` to the end, this is in effect "the window ends on this link".

#### 10.3.7 `LOT`: a lot (special) link next, with `rest > 0` (`0x7316f3..0x731bfa`) [V; finder `0x729310` outlined]

```c
arc(start, link, dir); arc(stopP, link, dir);           /* both results discarded (fstp st0) */ // 0x731703, 0x73171a   [V]
start = 0.0f;                                                                    // 0x73173f   [V]
r2 = leg(A, e.transIdx, k + 1);                                                  // 0x731721..0x731745   [V]
geomLotPair_0x6cbd90(nlk, r2 >> 1, &L60, &L64);  X = 0x6c6570(L60, L64);         // 0x73175e, 0x731773 → F+0x24   [V]
0x6cc400(&L58, nlk);                                                             // 0x731788   [V]
if (X == -1 || L58 == (-1,-1)) goto NONE;                                        // 0x731791..0x7317af   [V]
P = vcall [veh+0x44]->vt[0x8c](&L58);  Q = 0x6d1a00(geom; P, *P, P.f2ac);  if (!Q) goto NONE; // 0x7317b5..0x7317e7   [V]
xlane = min(lane, rt[X].laneCount - 1);                                          // 0x7317e9..0x731807 → F+0x4c   [V]
Rv = 0x7302e0(veh+0x168; &L58);                                                  // 0x731819 → F+0x40   [V]
for (j = 0; j < (Q.fc8 - Q.fc4) >> 2; j++) if (Q.ad4[j].w0 == X) break;  else-if-none goto NONE; // 0x731822..0x731853   [V]
slot = Q.ad4[j].w1;  lotDone = 0;                                                // 0x73194e..0x731965   [V]
while (rest > 0) {                                                               // 0x731952..0x73196a, 0x731b1f..0x731b2b   [V]
    if (lotDone) break;                                                          // 0x731970/0x731975   [V]
    if (slot == -1) { lotDone = 1; continue; }                                   // 0x73197b..0x731985   [V]
    cv = [Q+0x108c] + slot*0x28;                                                 // 0x73198a..0x7319a0 → F+0x24   [V]
    toParamC(rest, cv, 0, &reachU, &rest);                                       // 0x7319b9   [V]
    if (count(Q.f70..f74) > count36(Rv)) 0x730440(Rv; count(Q.f70..f74));       /* grows a sim vector */ // 0x7319be..0x7319fa   [V]
    B = lotLeader_0x729310(Rv.begin + slot*0x24, cv, e.transIdx, xlane, 0, 0.0f, reachU, &uB, &rearB); // 0x731a3f   [V args; body not expanded]
    *leaderIdx = B;                                                              // 0x731a4b   [V]
    if (B != -1) { acc = R32((arcC(uB, cv, 0) - arcC(0, cv, 0)) + (rearB + acc)); done = 1; } // 0x731a52..0x731a9b   [V]
    else if (rest == 0.0f) { acc = FLT_MAX; done = 1; }                          // 0x731aa4..0x731ac5   [V]
    else { acc = R32((arcC(reachU, cv, 0) - arcC(0, cv, 0)) + acc);  slot = 0x60b2c0(Q+4; slot, 1); } // 0x731acc..0x731b1d   [V]
}
if (lotDone && rest != 0.0f) {                       /* lot curves exhausted */  // 0x731b31..0x731b43   [V]
    lane = 0x720c70(e.transIdx, A, P.fc, k);         → F+0xa4                    // 0x731b49..0x731b89   [V]
    k += 2;  kLane += 2;                                                         // 0x731b73..0x731b90   [V]
    r = leg(A, e.transIdx, k);  link = r >> 1;  dir = r & 1;                     // 0x731b94..0x731bac   [V]
    start = startP(link, dir, lane);                                             // 0x731ba5..0x731bbf   [V]
    toParam(R32(arc(start, link, dir) + rest), link, dir, &reachU, &rest);       // 0x731bc6..0x731be9   [V]
}
if (done) goto OUT;  else goto LOOP (0x731270);                                  // 0x731bee..0x731c00   [V]
```

Edge [V code; I meaning]:
- On `lotDone && rest == 0`, the code returns to `LOOP` with `onCurve = 0`, the old `link`/`dir`, `start = 0` and the `reachU` of the last lot curve. It then searches the approach link over that window.
- `rest > 0` at `0x731965` is always true here, because `LOT` needs `rest ≠ 0` and `rest ≥ 0`.

#### 10.3.8 Exits [V]

```c
NONE:  acc = FLT_MAX;                                                            // 0x731855..0x731864   [V]
OUT:   if (built && (A.flags & (b10|b22|b17))) {                                 // 0x73186a..0x731893   [V]
           A+4..A+0x30 = saved;  buildCurve_0x6c68e0(A+4, A+0x134);              // 0x731899..0x73193a   [V]
       }
       return acc;                                         /* fld [F+0x18] */    // 0x73193f..0x73194b   [V]
```

#### 10.3.9 What the probe returns, and its budget [V]

- **Budget.** There is **no per-leg budget**. One reach `R` (`max(A.H, A.gap + G + A.len)` under `b2`) is spent piece by piece. The unused part is carried as `rest`, the out-of-range output of `toParam`/`toParamC`:
  - link: from `start` to the stop line, or to the link end at a plain joint;
  - box curve: from parameter 0 to 1;
  - exit link: from `startP(exit, nd, lane)`;
  - plain joint: from the next link's start end;
  - lot: each lot curve in turn.
- **Pieces and legs.** There is no limit other than the path. `leg(A, idx, k)` reads `A+0x9c + 4k` for `k < 12`. For `k ≥ 12` it **calls the router** `0x89c110` from leg 11 onward (`0x71e1fc..0x71e28b`) [V]. A probe longer than 11 legs therefore reads dynamic route state [V code; I rare].
- **Returned gap** (`st0`), for the piece where leader B was found:

  ```
  gap = Σ_{pieces before} len_piece  −  (G + A.len)  +  (arc_piece(uB) − arc_piece(start))  +  rearB
  ```

  - `len_piece` is the arc from that piece's `start` to its stop line, curve end or link end. The partial link before a `STOPLINE` box is included.
  - `arc_piece` is `arc(·, link, dir)` on a link, `arcC(·, A.tbl)` on a box curve (A's table, at **B's parameter**), and `arcC(·, cv)` on a lot curve.
  - Each `acc` update is rounded to float (`fstp [F+0x18]`).
  - **FLT_MAX** is returned for: the path end; the window ending inside a box; the window ending on a link before its stop line, or at a node with no stop line; a lot with no match; or `rest == 0` on a lot curve.
- **Stores:**
  - `*leaderIdx` at `0x731303`, `0x73139a`, `0x731a4b`. **Every finder call writes it, also with −1.** The last call's result persists.
  - `A+4..+0x30` and `A+0x134..+0x15b` through `boxPrep`/`buildCurve` on `CURVE`/`STOPLINE`. These are restored only for `b10|b22|b17` (Q20: a plain link car keeps the last junction curve the probe built).
  - The lot vector `Rv` (`0x730440`) may grow.
  - **No other memory write** [V scan of the listing: register-based stores are exactly these].

#### 10.3.10 Candidate leaders per piece [V]

| Piece | Finder | Container walked | Filters (in order) | Window and outputs |
|---|---|---|---|---|
| First leg of a link car; exit link; link after a plain joint; next link of a `b17` car | `0x72b890(idx, lane, link, dir, start, reach, &uB, &rearB)`, `ret 0x20` | `linkRec[link] + 0x18 + dir·0x10` = the link's vehicle vector, 20-byte entries, **walked from the back** (`0x72b8ad..0x72b8bf`, `0x72ba6d`) | `e.pos` strictly ahead of `start` (dir 0 `>`, dir 1 `<`; `0x72b8e4..0x72b8f6`); `transIdx ≥ 0` and `≠ idx` (`0x72b8fc..0x72b90e`); `B.lane == lane` or `B.lane2 == lane` (`0x72b922..0x72b93a`); not (`B.b22` and `B.v > 0`) (`0x72b940..0x72b95a`) | `t = arc(e.pos) + B.rear`; `uRear = t > 0 ? toParam(t) : (float)dir`. Accept if the front `e.pos` or `uRear` lies in `(start, reach]` (dir 0) / `[reach, start)` (dir 1). `*uB = e.pos` (always); `*rearB = B.rear`, minus `t` if `t < 0` (`0x72b960..0x72ba56`) |
| Box curve (A′'s own curve; a box ahead of a link car) | `0x72ba90(idx, lane, xlane, link, dir, nl, start, reach, &uB, &rearB)`, `ret 0x28` | `[veh+0x22c] + (link·4 + dir)·16` = the box vector of the **approach** (link, dir), from the back | `transIdx ≥ 0`, `≠ idx`; `(short)B.nextLeg == nl`; `B.lane == lane` or `B.lane2 == lane` or `laneOn(B, idx_B, 0) == xlane` (`0x72bad6..0x72bb32`) | `s2 = arcC(B.param, B.tbl) + B.rear`; `uRear = s2 > 0 ? toParamC_B(s2) : —`. Accept if `B.param` or `uRear` lies in `(start, reach]`. `*uB = B.param`, **or 0.0 when `s2 ≤ 0`**; `*rearB = B.rear`, minus `s2` if `s2 < 0` (`0x72bb38..0x72bc25`) |
| Lot curve | `0x729310(Rv.begin + slot·0x24, cv, idx, xlane, 0, 0.0, reach, &uB, &rearB)` | the lot's per-slot vector in `veh+0x168` | not expanded | not expanded |

**Not candidates** [V by construction]:
- cars on another approach's box vector, even with the same exit;
- cars in the exit link's vector while the probe is still on the box curve (they become candidates on the exit-link piece);
- cars on links that `0x72acd0` skips (none here: the probe visits every leg);
- cars a finder walks past because an earlier one matched. The back-to-front walk returns the rearmost car in the window [V].

**Finder asymmetry** [V; consequence I]. Take a candidate whose rear lies before its piece start (`t < 0` or `s2 < 0`):
- the **link** finder returns `uB = front`, `rearB = −arc(front)`, so the gap term is `−arc(start)` (rear clamped to the piece start);
- the **box** finder returns `uB = 0`, `rearB = −arcC_B(front)`, so the gap term is `−arcC_A(start) − arcC_B(front)`. That is shorter by B's own arc position.

SPEC_LEADER_PREDICT §3.1 lists these outputs. It does not state the resulting term.

---

### 10.4 JunctionEnter: where the leftover is placed (PSEUDO §6 "B3")

**Contract:** turn the distance a car is past its stop line into a parameter on its box curve. If it is past the whole curve, put it on the exit link. If it is past the exit link too, hand it to the leftover walker.

`0x731ec0` frame `F` = `esp` after `sub 0x38` and 4 pushes. `e` `F+0x4c`, `A` `F+0x50`, `link` `F+0x54` (`ebp`), `dir` `F+0x58` (`ebx`), `newPos*` `F+0x5c`, `removed*` `F+0x60`, `out18*` `F+0x64`, `left` `F+0x68` [V `q24b_731ec0_F.txt`].

```c
sp  = T[link][(dir^1)*4 + A.lane];                     /* stopP */ → F+0x54       // 0x7322e8..0x732312   [V]
a1  = R32(arc(*newPos, link, dir));                    → F+0x50                   // 0x732316..0x732327   [V]
u0  = R32((a1 - arc(sp, link, dir)) + left);           /* x87 fsubr, fadd; fst */ // 0x73233a..0x732359   [V]
toParamC(u0, A+0x134, 0, newPos, &rest);               /* rest → F+0x58 */        // 0x73234f..0x732368   [V]
if (rest > 0) { enterLink_0x72e4e0(e, A, removed, out18, newPos, rest); return; } // 0x73236d..0x7323a0   [V]
A.param = *newPos;  e.pos = *newPos;  e.next = (float)dir;                       // 0x7323a3..0x7323c2   [V]
if (vecInsert_0x7270f0(box[link][dir], e, A, link)) { *out18 = A.curLeg; *removed = 1; } // 0x7323bc..0x7323ee   [V]
```

`enterLink_0x72e4e0` [V `q24b_72e4e0_F.txt`, frame `F` = after 4 pushes: `newPos*` `F+0x24`, `left` `F+0x28`]:

```c
nl = A.nextLeg >> 1;  nd = A.nextLeg & 1;                                       // 0x72e50c..0x72e521   [V]
s  = R32(arc(A.nextParam, nl, nd) + rest);                                       // 0x72e513..0x72e548   [V]
toParam(s, nl, nd, newPos, &left2);                    /* left2 → F+0x28 */      // 0x72e54b   [V]
... lane bytes and e+8/e+0xc (PSEUDO §6.4) ...
if (left2 > 0) { ShiftRefill; leftover_0x72acd0(e, A, removed, out18, newPos, nl, nd, left2); ... }   // 0x72e5ae.. (PSEUDO §6.4)   [V]
else { e.pos = (float)nd;  e.next = *newPos;  … vecInsert(link nl) … }          // 0x72e5f2.. (PSEUDO §6.4)   [V]
```

**The placement, in one formula** [V]. Let `a = approach (link, dir)`, `x = exit (nl, nd)`, `tbl = A+0x134`:

```
u0     = R32( R32(arc_a(newPos)) − arc_a(stopP_a(A.lane)) + left )
if u0 ≤ tbl[9] (and u0 ≥ 0):  param_box = toParamC(u0, tbl)                → in the box vector of a, C′ steps it next sub-step
else:                          s = R32( arc_x(A.nextParam) + (u0 − tbl[9]) ),  (p, left2) = toParam(s, x)
                               left2 ≤ 0 → on x at p (e.pos marker = nd);  left2 > 0 → 0x72acd0 walks the next legs
```

**What `newPos`/`left` are at each caller** [V callers; PSEUDO §2 / §5 / §6]:

| Caller | `newPos` | `left` | Before the call | So `u0` = |
|---|---|---|---|---|
| ordinary crossing `0x734826` | C's link move: `toParam(arc(e.pos) + ds)` | that call's overshoot | `crossed_0x71f7f0(link, dir, newPos, lane)` is true (strictly past `stopP`) (`0x734796`); `A.nextParam = startP(nl, nd, laneOn(A, idx, 0))` (`0x7347b2..0x7347d3`); `boxPrep` + `buildCurve` (`0x7347e2`/`0x7347f8`) | `arc(e.pos) + ds − arc(stopP)` (the distance past the stop line), up to the `toParam`→`arc` round trip [I] |
| all-way release `0x733f87`, signal release `0x734396` | `e.pos` (`0x733f2a`; SIGNAL `0x734151`) | 0.0 (`0x733f68`, `0x734373`) | `crossed(link, dir, e.pos, lane)` is true (`0x733f53`); the curve built at `0x733e9a` / `0x7340f5`; `A.nextParam` as last written (snap block `0x733c4c`) [V write sites; I that it is current] | `arc(e.pos) − arc(stopP)` > 0 |
| `b3\|b9`, next link special `0x734769` | link move | > 0 | `A.nextParam = (float)nd` (`0x73473d`); no `crossed` test | as the ordinary crossing |
| U-turn `0x7346c0` | link move | > 0 | `A.nextParam = (float)nd` (`0x734670`); `boxPrep` (`0x734678`). **After** the call, C runs `toParamC(left, A.tbl, 0, &newPos, &left)` (`0x7346e0`) [V, PSEUDO §2] | as the ordinary crossing |
| leftover walker `0x72ade8` | the caller's `newPos` (on its own piece) | the leftover after skipped links | `A.nextParam = (float)D` (`0x72add9`); the approach is the *previous* leg `pL, pD` | `arc_{pL}(newPos) − arc_{pL}(stopP) + left`. `newPos` belongs to another link when links were skipped [I edge, PSEUDO §6.5] |

**`u0 < 0`** [V]: `toParamC` returns `param = 0` **and `rest = −u0 > 0`**. JunctionEnter then takes the `rest > 0` branch and places the car on the exit link `|u0|` past `nextParam`. It does not place it at the curve start.
- Every caller either requires `crossed` (strictly past `stopP`) or `left > 0`, so `u0 ≥ 0` up to arc rounding [V tests; I rounding].
- `u0 == 0` exactly places the car at the curve start (`rest = 0`, `p = 0`) [V].

---

### 10.5 Contradictions and corrections to docs/re

1. **PSEUDO §6.6, the bullet "u₀ on the release paths … ≤ 0 or tiny [I], so it starts at the curve start".**
   - Half wrong. A release passes `crossed(link, dir, e.pos, lane)` first (`0x733f53`, `0x71f7f0`: strict `pos > stopP` / `<`), so `u₀ > 0` (tiny) [V].
   - If `u₀` were negative, `0x6c5060` gives `rest = −u₀ > 0` (`0x6c50a6..0x6c50b7`). The car would skip the box onto the exit link, not start at the curve start [V].
2. **phase0 §36.18.2 / l.3719 "`i` clamped to 9 against f32 rounding" for `0x6c4f50`.** There is no clamp in the code (`0x6c4fb4` `cvttss2si`, then direct indexing) [V]. For `p < 1`, `p·10 < 10` holds in float, so `i ≤ 9` anyway [I arithmetic].
3. **phase0 §28 (l.380ff) "resized by slot 53 (`0x7336f0`)".**
   - In the vtable at `0xd26b84`, `0x7336f0` sits at index 52 and `0x71dae0` at index 53 [V]. `0x723640` is index 55, which matches "slot 55".
   - So "slot 53" is off by one, or uses another count.
4. **phase0 §28 table "`+0x20 B[e][lane]` lane start; defaults A/B = 0.0 at e=0 and 1.0 at e=1".** Confirmed [V `0x71dfb0`, `0x72386c..0x72388f`]. Add:
   - computed values are never exactly 0/1 (the fallbacks 0.001 / 0.999, `0xd2ac64` / `0xd07934`);
   - 0 / 1 is the "no stop line" sentinel that `0x71f7f0` and the probe test.
5. **SPEC_LEADER_PREDICT §3.1, "the gap: `acc + arcC_F(out44) − arcC_F(0) + out50`".** Right for a link follower's freshly built curve (`start = 0`). For A′ it is `arcC_F(start = A.param)` [V `0x73130e..0x731344`]. Not a contradiction, a scope note.
6. **PSEUDO §6.2.1, "`B = linkTail_0x72b890(e.transIdx, lane?, link, dir, start, reachU, &uB, &rearB)` [arg roles I]".** Now [V]: the roles are exactly as written, `lane` = the arg-3 slot `F+0xa4` (§10.3.10).
7. **Q20 §3, "Start … offset sideways by `(e+8)·width + base`".** Confirmed. Complete form [V]: `((w·e8 + base)·side)·(1 − 2·dir)` along `(T.y, −T.x, 0)/√(T.x² + T.y² + 1e-8)`.

No other conflict found with §6, §7, Q14, Q15, Q20, Q21 or phase0 §27/§28.

---

### 10.6 Port state

Who owns each field or container that these routines read, and where it is built.

| Field / container | Owner | Read by | Built / written |
|---|---|---|---|
| `A.flags` b2, b10, b17, b22 | own car | probe head, OUT | car step (PSEUDO §1–§6) |
| `A.H` `+0x164`, `A.gap` `+0x174`, `A.len` `+0x16c` | own car | probe `R`, `acc` | pre-pass (H); A (gap); trip type table (len, Q21 §1.2) |
| `A.param` `+0x178`, `A.nextParam` `+0x17c` | own car | probe head, EnterLink | C / BOXMOVE (param); crossing `0x7347d3`, snap `0x733c4c`, special/U-turn (`(float)nd`) |
| `A+4..+0x30` (Bézier) and `A+0x134..+0x15b` (table) | own car | `arcC`/`toParamC` on A's curve, JunctionEnter, BOXMOVE | `boxPrep` + `buildCurve` in C (5 sites), in the probe (`CURVE`/`STOPLINE`, restore at OUT), and in the walkers `0x724390`/`0x727e50` and B `0x72d830`. **Per car step, overwritten by probes** |
| `A.lane` `+0x1d2`, `A.lane2` `+0x1d0`, `A.f19c` | own car | `boxPrep`, stopP index, JunctionEnter | lane changes (`0x720ff0`/`0x721050`), EnterLink `0x72e575`; `f19c` random at trip start (SPEC_LEADER_PREDICT §3.2) |
| `A.legs` `+0x9c + 4k` (k < 12), `A.nextLeg` `+0xa0`, `A.curLeg` `+0x9c` | own car | `leg()`, JunctionEnter, EnterLink | replans `0x7294b0` / `0x7295e0` / FillSlot `0x7289f0` |
| `laneOn(A, idx, j)` `0x720a60` | own car (path) | `boxPrep` (j = 0), probe | computed on call from the path [I, phase0 §28.5] |
| route for legs k ≥ 12 (`0x89c110`) | global (route pool) | `leg()` | per tick (congestion weights, phase0 §36.18) |
| `e.pos` `+0`, `e.f8` `+8`, `e.transIdx` `+0x10` | own car (entry) | probe start, `boxPrep` offset | commit E/E′; JunctionEnter / EnterLink markers |
| B: `e.pos` (entry `+0`), `transIdx` (`+0x10`) | other car | `0x72b890` | commit; vector inserts |
| B: `+0x1d2`, `+0x1d0`, `+0x170` rear, `+0x15c` v, flags b22 | other car | `0x72b890`, `0x72ba90` | as for A |
| B: `+0x178` param, `+0x134` table, `+0xa0` nextLeg, `laneOn(B, idx, 0)` | other car | `0x72ba90` | as for A |
| link vehicle vectors `linkRec[i]+0x18+dir·0x10` | link (dynamic) | `0x72b890` | every vector insert and remove; committed E |
| box vectors `[veh+0x22c] + (link·4 + dir)·16` | junction / approach (dynamic) | `0x72ba90` | JunctionEnter `0x7323d4`; removed at exit |
| lot vectors `[veh+0x168]` (`0x7302e0`), `Q = 0x6d1a00(...)` curves `+0x108c`, slot map `+0xd4`, counts `+0x70/+0x74`, `+0xc4/+0xc8` | lot (dynamic; can grow in the probe `0x730440`) | probe `LOT`, `0x729310` | lot code (not traced) |
| `T[link]` `[veh+0x21c] + link·0x4c` (`Aend`/`Bend`/masks/flags) | link (static) | stopP/startP everywhere, `0x71f7f0` | **network build/edit only**: ctor `0x71dfb0`, resize `0x7336f0` (vt index 52), builder `0x723640` (vt index 55) |
| link Bézier: graph `[veh+0xa4]` `+0x7c` (stride 0x1c: node0, node1, h0, h1, …, `+0x18`), `+0x20` node positions, `+0x48`/`+0x44` handles, `+0x6c` deleted flags | link (static) | `0x60a370` in `boxPrep` and `0x723640` | map data (network build) |
| link tables `[geom+0xa0] + link·0x50` (`tbl[0..9]`), count `[geom+0x158]` | link (static) | `arc`, `toParam`, `linkLen` | network loop `0x6ce3a0..0x6ce3e8` / `0x6d1300..0x6d1347` |
| link lengths `[[veh+0xa4]+0x90][L]` | link (static) | `0x72acd0` (§6.5) | map data [I] |
| road type `[veh+0xa8] + type·32`: `+4` lanes, `+8` width, `+0x10` base | global (static table) | `boxPrep`, `0x723640`, JunctionEnter lot clamp | data load [I] |
| `linkRec[i]` `[veh+0x110] + i·0x38`: `+0`/`+4` nodes, `+0x14` type | link (static part) | `boxPrep`, `0x723640` | network build [I] |
| junction records `[geom+0x14] + idx·0xd4` (corners `+0x14..+0x43`, leg slots `+0x74`), map `geom+0x24` | junction (static) | `0x723640` (via `0x6c79b0` / `0x6c93f0` / `0x6c7880`) | network build [I] |
| special-link map `geom+0x40` (`0x6cb190`) | link (static) | probe `NEXT`/`SPECIAL`, JunctionEnter, `0x72acd0` | network build [I] |
| `[veh+0x1cc]` drive side | global | `boxPrep`, `0x723640` (via `side`) | settings [I] |
| `G` `[veh+0x2a4]` | global | probe `R`, `acc` | constant 3.0 live (phase0 §27.4) |
| constants (§10.1.7) | global (`.rdata`) | all | image |

**For a reimplementation of these tables** [I]:
- The static rows can be computed with §10.1 and §10.2, or dumped once per network with read-only RPM. A dump is safer: §10.2 has two unexpanded helpers (`0x624d40` refinement, `0x6c55b0` angle) and one unnamed CRT function.
- The per-car curve must be rebuilt with exact float order (§10.1.2/§10.1.5) wherever the game rebuilds it, including the probe's overwrites. Otherwise later readers that trust `A+0x134` see a different table (Q20, SPEC_LEADER_PREDICT §3.2).

### 10.7 Not done here

- Bodies not expanded:
  - `0x624d40` (closest-point refinement), `0x6c55b0` / `0x6c6b60` (leg angle), `0x6c8010` (mouth fallback), `0x721460` (turn masks), `0x83d720`;
  - `0x729310` (lot finder), `0x720c70`, `0x730440`, `0x7302e0`.
- The name of the CRT function `0xa96bd0` (sin, [I]).
- Callers of vtable slot 55 (`0x723640`) were not enumerated (indirect `call [reg+0xdc]`).

## 11. Q24 / D: route refills, gridlock cull, trip timeout

**Provenance:** capstone only, on `image_mem.bin` (base `0x400000`, decrypted `.text`); no Ghidra in this pass; no process access. Listings: `q24d_*.txt` in the local scratch folder `re_junction` (not in the repo) (scripts `q24d_dis.py`, `q24d_disp.py`, `q24d_xref.py`). The RNG walk (`q24d_rngwalk.txt`) follows direct calls only, to depth 3–6; indirect calls were resolved by hand where named.
Legend: **[V]** read at the address given; **[I]** inferred.

**Notation** (as PSEUDO_CAR_STEP):
- `veh` = the cartraffic object (`this`, vtable `0xd26b84` [V: slot `0x98` = `0x83eda0`, slot `0x80` = `0x729160`]).
- `A` = agent (`0x728e30(&transIdx)` on the map at `veh+0x1d0`). `rec` = `[[veh+0xc]+0x14] + transIdx·0x5c` (rec92). `e` = 20-byte link entry `{pos, next, lane, lane2, transIdx}`.
- `sim` = `[veh+0x44]` (vtable `0xd20888`). `graph` = `[veh+0xa4]`. `geom` = `veh+0xdc`.
- `pool` = `veh->vt[0xf4](rec+0x30, 1)` = `0x733760` (the destination's routing pool).
- **Path slot** `i` (0..11): 4 bytes at `A+0x9c+4i` = `{i16 key = link·2|dir, u8 ctrl, u8 turn}`. Empty slot = `{-1, 3, 0}`.
- **There is no path index field.** Slot 0 is always the link the car is on; slot 1 (`A+0xa0`) is the next leg. ShiftRefill moves the array instead of advancing an index [V `0x7295e0`]. The only per-path state outside the 12 slots is `A+0x1d4` bit 0 ("U-turn pending", §11.1.6) and the mode bits 2 / 3 of the same byte (§11.1.7).

### 11.0 The two random generators (needed by all three items)

| Routine | Rule | Used on | Address |
|---|---|---|---|
| `LCGint(n)` `0x928fe0` | `__thiscall(u32* s; u32 n)`, `ret 4`. `t = (u64)s·0x41C64E6D + 0x3039`; `s = (u32)t`; return `((u32)(t >> 16) · (u64)n) >> 32`, i.e. an integer in `[0, n)` | `G` (`0xe7ad80`) in all car-step uses | [V `0x928fe0..0x929000`] |
| `LCGfloat()` `0x929010` | `__thiscall(u32* s)`, plain `ret`, result in `st0` (double). `if (s == 0) s = rdtsc_lo`; `s *= 0x278DDE6D`; `u = (float)(i32)s · 2^-32 + 0.5f` (float arithmetic), widened to double; `if (u >= 1.0) u = 0.0` | `G` (`0xe7ad80`) in PickNext; `J` (`0x1037954`) in `0xc27a70` and `0x71da20` | [V `0x929010..0x92905f`; `[0xd35688]` = 2^-32, `[0xd852bc]` = 0.5f, `[0xcfa2e8]` = 1.0] |

- **One state word, two update rules.** PickNext advances `G` with *both* rules (§11.1.6), the cull and the deliver helper with the integer rule. A port must keep one `u32 G` and apply whichever rule each call site uses [V].
- **`0x1037950` is not a generator.** It is a static float set to 1.0 at `0xccd3f3` (the tail of a vector initialiser `0x103794c..`) and has no other reference in the image [V]. The second generator is `J = 0x1037954`. `J` is also advanced with the *integer* rule inlined in non-car code (`0x617a81..0x617adb`, `0x61b31b`, `0x689c0e`, `0x7113c7` in `0x711340`, `0x83024e` in `0x830160` ← `0x7b8bb0`/`0x7b8ebf`) [V refs; I: those run outside the car sub-step]. So the car step does not own the `J` sequence.
- The SelectTurn generator (`[this+0x68]`, seed `0xDEADBEEF`, `*0x278DDE6D`) is a third, object-local state; none of the routines below touch it [V: no `+0x68` RNG use in any listing here].

---

### 11.1 Route refills: FillSlot, FullReplan, ShiftRefill, TruncRefill, PickNext

Addresses [V, E8 xrefs in `q24d_xrefs.txt`]: FillSlot `0x7289f0`, FullReplan `0x7294b0`, ShiftRefill `0x7295e0`, TruncRefill `0x7298b0`, PickNext `0x89c110`, `leg()` `0x71e1e0`.

#### 11.1.1 FillSlot `0x7289f0`: fill one slot from the previous one

`__thiscall(veh; A, int* ioKey, int* ioLink, int* ioDir, u8* ioAllowU, int idx, pool, e)`, `ret 0x20` [V]. Callers: FullReplan `0x72959c`, ShiftRefill `0x729840`, TruncRefill `0x7299c6` [V].

```c
allowU = *ioAllowU;                                                    // 0x7289f3
if (allowU) {                                                          // 0x728a07
    nd2 = graph.links[*ioLink].w[6];  obj = [veh+0x48]->vt[0x98](graph.nodes[nd2].id);   // 0x728a0b..0x728a3c
    if (obj.props has bool 0x0DB613DD) allowU = that value;            // 0x728a45..0x728a6c   [V code; I: a per-node "U-turn allowed" property]
}
oldLink = *ioLink;  oldDir = *ioDir;
nd = graph.links[oldLink].w[oldDir ^ 1];        /* [graph+0x7c] + (link·7 + (dir^1))·4: the node at the end of the leg */  // 0x728a70..0x728a99
if ([veh+0x30] == 0x6AFE622F) {                 /* another vehicle class [I] */            // 0x728a89
    A.b1d4 &= ~1;  u = 0;
    *ioKey = PickNext(graph, pool, &u, oldLink, oldDir, A=b1d4.bit3, allowU=0, B=b1d4.bit2);   // 0x728aef (site 0)
} else {
    u = A.b1d4 & 1;
    *ioKey = PickNext(graph, pool, &u, oldLink, oldDir, b1d4.bit3, allowU, b1d4.bit2);         // 0x728b3b (site 1)
    A.b1d4 = (A.b1d4 & ~1) | (u & 1);           /* U-turn pending carried to the next hop */ // 0x728b46..0x728b56
}
path[idx] = {-1, 3, 0};                                                // 0x728b5c..0x728b73
if (*ioKey == -1) return;                                              // 0x728b7b
path[idx].key = (i16)*ioKey;  *ioDir = key & 1;  *ioLink = key >> 1;   // 0x728b83..0x728ba2
path[idx].ctrl = 0x6c7940(geom; nd, oldLink, *ioLink);                 // 0x728bb1
if (*ioLink != -1 && (ctrl != 3 || idx == 0))
    0x727b80(A, rec, …, *ioLink, *ioDir);       /* stop reservations (phase0 §33); no RNG to depth 6 */ // 0x728c18
if (ctrl == 8 && 0x6cb190(geom; *ioLink)) {     /* ctrl 8 into a special (lot) link: pick again */ // 0x728c21..0x728c40
    *ioLink = oldLink;  *ioDir = oldDir;
    *ioKey = PickNext(…same arguments as above…);                     // 0x728ca1 (site 2) / 0x728cec (site 3)
    /* site 3: the uFlag output is dropped and b1d4 bit 0 is cleared (0x728cf6) */
    path[idx].key = key;  *ioDir = key & 1;  *ioLink = key >> 1;  path[idx].ctrl = 0x6c7940(geom; nd, oldLink, *ioLink);  // 0x728cfd..0x728d3a
}
path[idx].turn = 0x6cbe20(geom; nd, oldLink, *ioLink);                 // 0x728d55..0x728d5e
```

- Writes [V]: `path[idx]`, `*ioKey/*ioLink/*ioDir`, `A+0x1d4` bit 0; through `0x727b80` the stop reservations and `+0x1a0` (phase0 §28.3).
- The re-pick at sites 2/3 gets the same candidates as the first pick; it can only differ through the RNG or the U-turn flag [V inputs; I: in argmin mode with no tie it returns the same key, and the slot keeps ctrl 8].
- RNG: one or two PickNext calls [V].

#### 11.1.2 FullReplan `0x7294b0`: rebuild all 12 slots

`__thiscall(veh; A, rec, e, link, dir, allowU)`, `ret 0x18`; returns `al` = path still open at slot 11 [V].

```c
if (link < 0 || link >= graph.linkCount || (graph.linkFlags[link] & 1)) return false;  /* [graph+0x6c] bit 0 = deleted */ // 0x7294b9..0x7294e2
A.b1d4 &= ~1;                                    /* drop a pending U-turn */          // 0x7294f2
pool = veh->vt[0xf4](rec+0x30, 1);                                                    // 0x729509
key = link*2 | dir;  path[0] = {key, 3, 0};                                           // 0x72951a..0x729535
0x727b80(A, rec, e.transIdx, e.next /* +4 */, link, dir);                             // 0x729552
for (i = 1; i < 12; i++) {                                                            // 0x729566..0x7295bf
    if (key == -1) { path[i] = {-1, 3, 0}; continue; }
    FillSlot(A, &key, &link, &dir, &allowU, i, pool, e);                              // 0x72959c
    if (path[i].ctrl == 8) allowU = 0;                                                // 0x7295a1..0x7295ab
}
return key != -1;                                                                     // 0x7295c2..0x7295c7
```

- Writes [V]: all 12 slots, `A+0x1d4` bit 0, reservations via `0x727b80` / FillSlot. Not the lane bytes, flags `+0x40`, `e`, or the waypoint queue (phase0 §28.3, re-checked).
- RNG: 11 FillSlot calls at most, so 11–22 PickNext calls; the draws are those of PickNext (§11.1.6) [V].

#### 11.1.3 ShiftRefill `0x7295e0`: shift the path to the entered link, refill the tail

`__thiscall(veh; A, e, link, dir)`, `ret 0x10` [V]. `key = link·2|dir` is the link just entered.

```c
rec = recs + e.transIdx*0x5c;  key = link*2 | dir;  allowU = 1;                       // 0x7295e3..0x72960f
for (j = 1; j < 12 && path[j].key != key; j++) ;                                      // 0x729618..0x729631
if (j == 12) {                                   /* not found */                      // 0x729633 → 0x729765
    path[0..11] = {-1, 3, 0};
    FullReplan(A, rec, e, link, dir, 1);  return;                                     // 0x72979b
}
for (d = 0; d < 12; d++)                         /* unrolled ×4, 3 rounds */          // 0x729660..0x729752
    if (j + d < 12) { path[d] = path[j + d]; if (path[d].ctrl == 8) allowU = 0; }
    else            path[d] = {-1, 3, 0};
pool = veh->vt[0xf4](rec+0x30, 1);                                                    // 0x7297c0
cur = key;  curLink = link;  curDir = dir;
for (i = 0; i < 12; i++) {                                                            // 0x7297e4..0x72986e
    if (cur == -1)            { path[i].key = -1; continue; }   /* only the key word */ // 0x7297e9..0x7297eb
    if (path[i].key != -1)    { cur = path[i].key; curLink = cur >> 1; curDir = cur & 1; continue; }
    if (curLink invalid or deleted) { FullReplan(A, rec, e, link, dir, 1); return; }  // 0x729806..0x72981e → 0x729899
    FillSlot(A, &cur, &curLink, &curDir, &allowU, i, pool, e);                       // 0x729840
}
```

- Normally `j == 1` (the car entered the old `path[1]`), so only slot 11 is refilled: one FillSlot, 1–2 PickNext calls [V code; I "normally"]. An earlier dead end (`-1` in the tail) is also retried, from the last valid key.
- Writes [V]: the 12 slots; FillSlot's writes. It does **not** clear `A+0x1d4` bit 0 (FullReplan does) and calls `0x727b80` only through FillSlot for slots with `ctrl ≠ 3`.
- Fallback FullReplan at `0x72979b` (key not in slots 1..11) and `0x729899` (a refill predecessor link invalid or deleted) [V].

#### 11.1.4 TruncRefill `0x7298b0` (outline)

`__thiscall(veh; A, e, keep)`, `ret 0xc`; `keep ∈ 1..11` else no-op [V `0x7298bb..0x7298c6`]. Clears slots `keep..11` to `{-1,3,0}`, then refills them from `path[keep-1]` with FillSlot (`0x7299c6`, allowU starts 1), falling back to `FullReplan(…,1)` (`0x729a1b`) on an invalid link [V]. One caller, `0x72a296` in EnterRoadFromLot `0x729ed0` (slot 87) [V]; not reached from the car sub-step's integrator.

#### 11.1.5 Who calls the refills, and when

| Site | In | When | Routine, allowU | [ ] |
|---|---|---|---|---|
| `0x72e670` | EnterLink `0x72e4e0` | link entry, waypoint queue non-empty, no b17 | ShiftRefill | V |
| `0x72e5b9` | EnterLink | link entry with overshoot > 0, before `0x72acd0` | ShiftRefill | V |
| `0x72ae32` | AdvanceAlongPath `0x72acd0` | landing link after whole-link skips | ShiftRefill | V |
| `0x732295` | JunctionEnter `0x731ec0` | lot branch (special link) | ShiftRefill | V |
| `0x72e645` | EnterLink | link entry with b17, after `vt[0x14c]` | FullReplan, 1 | V |
| `0x72e663` | EnterLink | link entry, waypoint queue empty | FullReplan, 1 | V |
| `0x733ad1` | integrator `0x7339e0` | stuck timer `A+0x180` ran out (≤ 0; re-armed to 5.0), not b10/b17 | FullReplan, **0** | V |
| `0x733ba2` | integrator | snap block, b17 and `leg(k+1) == leg(k)` (PSEUDO §2) | FullReplan, 1 | V |
| `0x72acc2` | `0x72ac60` | destination key `rec+0x30` changed by `vt[0xc8]` (from `0x7349db` trip stage, §11.3; and `0x72e4cf` in the pre-pass horizon writer `0x72e2c0`) | FullReplan, 1 | V |
| `0x72edde` | lot departure `0x72e970` | departure | FullReplan | V (site) |
| `0x72ab9e` | CurbSpawn slot 44 `0x72a870` | spawn | FullReplan | V (site) |
| `0x72a0e1`, `0x72a3c0`, `0x72a4d0` | EnterRoadFromLot `0x729ed0` | lot exit | FullReplan | V (site) |
| `0x72979b`, `0x729899`, `0x729a1b` | ShiftRefill / TruncRefill | fallbacks | FullReplan, 1 | V |

FullReplan has exactly these 13 E8 callers [V]; phase0 §27.3's list names 12 and omits `0x733ba2`. ShiftRefill has the 4 listed [V].

#### 11.1.6 PickNext `0x89c110`: the choice rule

`cdecl(graph, pool, u8* uFlag, link, dir, A, allowU, B)`, plain `ret`, returns a key or −1 [V]. Locals: `keys[4]`, `cost[4]`, `w[4]`; successors `keys2[4]`, `cost2[4]`.

```c
n = pool->vt[0x1c](link, dir, keys, cost);        /* 0x89eed0 (phase0 §28.4): candidate next keys, cost = route cost to the destination; no RNG [V walk] */  // 0x89c152
flagL = ((u8*)[pool+0xec])[link*2 + 1];                                               // 0x89c154..0x89c162   [V; I meaning]
if (n == 0) return -1;   if (n == 1) return keys[0];                                  // 0x89c166..0x89c189
if (allowU && pool.endRec[dir^1][link].count > 0) *uFlag = 1;   /* [pool+0xac+(dir^1)·16] + link·20, dword 0 */ // 0x89c18a..0x89c1b4
nd = graph.links[link].w[dir ^ 1];
if (n == 2 && !flagL && !0x6c79b0(geom; nd))      /* end node is not a junction [I name] */  // 0x89c1be..0x89c1ec
    return the first keys[i] with keys[i]>>1 != link;                                 // 0x89c1ee..0x89c1f8 → 0x89c3f7
for (i = 0; i < n; i++) if (keys[i]>>1 == link) {      /* the U-turn candidate */      // 0x89c220..0x89c286
    if ((!B && !0x6c79e0(geom; nd, link)) || 0x6cb190(geom; link)) cost[i] = FLT_MAX;   // 0x89c24c..0x89c292
    break-if-set;    /* the loop exits after the first FLT_MAX write */
}
if (*uFlag) for (i = 0; i < n; i++)                                                   // 0x89c2a3..0x89c2de
    if (cost[i] != FLT_MAX && keys[i]>>1 == link) { *uFlag = 0; return keys[i]; }     // 0x89c2e0
/* ---- argmin with coin-flip ties ---- */
best = -1;  bc = 999999.0f;                                                           // 0x89c2fa..0x89c30f  [0xd2cc1c]
for (i = 0; i < n; i++) {                                                             // 0x89c330..0x89c3de
    if (!allowU && keys[i]>>1 == link) cost[i] = FLT_MAX;                              // 0x89c330..0x89c344
    c = cost[i];
    if (c > bc || c == FLT_MAX) continue;
    if (c != bc) { best = i; bc = c; continue; }
    x = clamp(LCGfloat(G) * 100.0, 0, 100);      /* exact tie: draw */                 // 0x89c367..0x89c3b2   [0xd0c3d0] = 100.0
    if (!(50.0f > (float)x)) { best = i; bc = c; }   /* P(take later) = P(u ≥ 0.5) */  // 0x89c3b6..0x89c3c7   [0xd851ac] = 50.0f
}
if (A && best != -1) return keys[best];                                               // 0x89c3e4..0x89c3f7
/* ---- weighted pick (A == 0, or no finite candidate) ---- */
sum = 0; cnt = 0;
for (j = 0; j < n; j++) {                                                             // 0x89c429..0x89c482
    if (j == best) ok = 1;
    else if (cost[j] == FLT_MAX) ok = 0;
    else {  m = pool->vt[0x1c](keys[j]>>1, keys[j]&1, keys2, cost2);                  // 0x89c6ae
            ok = any s < m: keys2[s]>>1 != keys[j]>>1 && cost[j] >= cost2[s]; }       // 0x89c6c0..0x89c774   (a forward successor no more costly)
    if (!ok) { w[j] = 999999.0f; continue; }
    w[j] = (cost[j] == 0.0f) ? 1.0f : cost[j];  cnt++;  sum += w[j];                  // 0x89c43d..0x89c477
}
if (cnt == 1) return the keys[j] with w[j] != 999999;                                 // 0x89c484..0x89c49e
tot = 0;  for each w[j] != 999999: { w[j] = sum - w[j]; tot += w[j]; }                // 0x89c4a9..0x89c586
          for each w[j] != 999999:   w[j] = w[j] / tot * 100.0f;                      // 0x89c588..0x89c640
r = (float)clamp(LCGfloat(G) * 100.0, 0, 100);                                        // 0x89c642..0x89c7af
acc = 0;  for (j…) if (w[j] != 999999) { acc += w[j]; if (acc >= r) return keys[j]; } // 0x89c7b3..0x89c7e2
idx = LCGint(G, flagL ? n : n - 1);              /* fallback, integer rule */        // 0x89c7e4..0x89c7f8
return the idx-th key with keys>>1 != link (or keys[count of such] if none matches); // 0x89c7fd..0x89c843
```

**Candidates** [V]: up to 4 next keys from the pool's successor query at `(link, dir)`, each with a route cost (phase0 §28.4: the destination pool's LPA* g plus the edge; [I] on the exact sum). The U-turn candidate is the one whose link is the current link.

**Weights** [V]: in argmin mode (A = 1) there are none: lowest cost wins, an exact tie is a coin flip. In weighted mode the candidate weight is `sum − cost` normalised to 100 (lower cost, higher weight), and only candidates that are the argmin or have a non-U-turn successor at no higher cost are eligible.

**A and B** [V `0x71e650`]: FillSlot and `leg()` pass `A = A+0x1d4 bit 3`, `B = bit 2`. `0x71e650` (run on a destination change, `0x72aca0`) packs the byte from properties of the destination's object (`[veh+0x48]->vt[0xbc](rec+0x30)`): bit 1 = `0x0D96AEC4`, bit 2 = `0x0E38C23F` (default 0), **bit 3 = `0x0E576BB5` (default 1)**, bit 5 = `0x0F692473`, bit 7 = `0x10808687`; bits 0/4/6 kept (`0x71e8a1..0x71e8e4`). The constructor initialises the byte to 8 (`0x725937`, `0x7261c9`). So the default mode is argmin [V], matching phase0 l.1292.

**RNG draws per call** [V]:

| Path | Draws on `G` |
|---|---|
| `n ≤ 1`; U-turn consume; `n == 2` non-junction shortcut | 0 |
| argmin | one `LCGfloat` per exact cost tie with the running best (including a cost of exactly 999999.0 against the start value) |
| A = 1 and a finite best | the tie draws only |
| weighted, `cnt == 1` | tie draws only |
| weighted, `cnt ≥ 2` | tie draws + 1 `LCGfloat`, + 1 `LCGint` if the cumulative walk does not reach `r` (`cnt == 0`, or float rounding) |

Writes [V]: `*uFlag` only (set to 1 at `0x89c1b4`, to 0 at `0x89c2e0`); the pool query writes nothing persistent per phase0 §28.4 [I beyond that].

#### 11.1.7 `leg(A, transIdx, k)` `0x71e1e0` and RNG outside the refills

- `k < 12`: returns `path[k].key` [V `0x71e1e4..0x71e1f9`].
- `k ≥ 12`: starts from `path[11]` and calls PickNext `k − 11` times with `allowU = 0`, `A/B` from `A+0x1d4`, and a **local copy** of bit 0 as `uFlag`, re-read from `A+0x1d4` on every iteration and never written back [V `0x71e240..0x71e28b`]. So `leg()` writes nothing in the car; its only side effect is the draws on `G`.
- `leg()` has **46** E8 call sites, 42 of them with a variable `k` (`q24d_leg_sites.txt`; constant `k` only at `0x72b6eb` = 1, `0x72daa9` = 0, `0x72db02` = 2, `0x7310e3` = 1) [V]. Whether each variable `k` can reach 12 is not bounded in this pass [open]. PSEUDO §5 lists only the A1 blocks (`0x733e12`, `0x734073`, `0x73417a`); the snap block's `k+1` call at `0x733b5d` and the lane / look-ahead / lot callers (`0x720a60`, `0x72bd10`, `0x730fb0`, `0x72f5f0`, `0x72fbc0`, `0x72d830`, `0x72acd0`, `0x724390`, `0x727b80`, `0x71f530`) can draw in the same way [V path; I frequency].

---

### 11.2 The gridlock cull `0x89daa0`

#### 11.2.1 Where and how often

Sub-step `0x736080`, pass E, per link (not per box) and per direction with a non-empty vector [V `0x7365f9..0x7366b0`]:

```c
for (link = 0; link < nLinks; link++) for (dir = 0; dir < 2; dir++) {                 // 0x7365f9, 0x736630..0x7366a4
    vec = &links[link].dirVec[dir];  if (vec.empty) continue;                          // 0x736632/0x736635
    if (!pose_0x72ae80(link, dir, &bezier, vec)) continue;                             // 0x736641/0x736648
    n = vec.size;                                       /* entries, including none dead (the gate saw none) */
    k = _ftol((float80)n * (float80)(u32)[veh+0x2b8] * 0.01f);   if (k == 0) k = 1;     // 0x73664a..0x736694   [0xd2de38] = 0.01f, _ftol = 0xa966f0 (truncates)
    cull_0x89daa0(vec, k);                              /* thiscall veh, ret 8; eax discarded */ // 0x736698
}
```

- Once per call of `0x736080` per qualifying link direction. The unmodded game calls the sub-step once per cartraffic update (phase0 §36.10–§36.11) [I], so once per frame. The box pass E′ (`0x736711`) ignores the gate result: **boxes are never culled** [V].
- A second caller `0x744534` belongs to another class (threshold `[this+0x220]` on the count, fraction `[this+0x224]` as float) [V site; I class]; not in the car step.

#### 11.2.2 The gate `0x72ae80` and the timer it reads

Gate, per entry of the vector [V `0x72aec1..0x72af2c`, `0x72b678`]:

```c
ok = 1;
for each entry e: {
    if (e.transIdx < 0) { ok = 0; continue; }                     /* a dead entry: this sub-step's leaver or a culled car */ // 0x72aef0..0x72aefe
    A = agent(e);
    if ([veh+0x2a8] > A.stoppedT /* +0x184 */ && !(A.flags40 & 2)) ok = 0;                   // 0x72af0f..0x72af2c
    … pose, commit +0 = +4 …
}
return ok;
```

Stopped time, in `0x71db30(veh; A, rec)` (called once per car per integrator step, `0x733ada`) [V]:

```c
rec.trip58 += h;                                                  /* trip clock, every step */     // 0x71db34..0x71db41
… v update …
if (A.v <= 0.0f && !(A.flags40 & 2)) { A.stuckT -= h;  A.stoppedT += h; }                       // 0x71db9f..0x71dbdd
else                                  { A.stuckT = 5.0f; A.stoppedT = 0.0f; }                    // 0x71dbe8..0x71dbf8   [0xd26ad0] = 5.0
```

#### 11.2.3 The cull body `0x89daa0`

`__thiscall(veh; vec*, int k)`, `ret 8`, returns cars delivered in `eax` [V].

```c
n = vec.size;  delivered = 0;                                                         // 0x89daad..0x89dacb
if (k <= 0) return 0;                                                                 // 0x89dacf → 0x89db35
do {
    r = LCGint(G, n);                                                                 // 0x89dae0..0x89dae6
    t = vec[r].transIdx;
    if (t != -1) {
        vec[r].transIdx = -1;                                                         // 0x89db01
        if (veh->vt[0x80](t) /* 0x729160 */) delivered++;                             // 0x89db11..0x89db17
        else vec[r].transIdx = t;                                 /* restore */       // 0x89db1d
    }                                                             /* a dead pick is not redrawn */
} while (--k);                                                                        // 0x89db20..0x89db25
return delivered;
```

#### 11.2.4 What happens to the culled car: deliver `0x729160`

`__thiscall(veh; transIdx)`, `ret 4`, returns `al` [V]. This is the "deliver now" slot `vt[0x80]` (also used by the spawn-queue trim and the pre-pass broken-path removal, phase0 §36.15.4).

```c
A = agent(transIdx);  rec = recs + transIdx*0x5c;
if (!A.b5c) return false;                       /* the agent may be delivered elsewhere [I] */ // 0x729188..0x729199
if (A.queue.begin == A.queue.end) {             /* +0xcc / +0xd0: no queued stop */    // 0x72919c..0x7291aa
    pool  = veh->vt[0xf4](rec+0x30, 1);
    cands = 0x7275a0(rec+0x30, pool);           /* reachable sink link-ends, cached in veh+0x138 */ // 0x7291cc
    if (cands.empty) return false;                                                    // 0x7291d8
    key = cands[LCGint(G, cands.size)];                                               // 0x7291e0..0x7291f2
    for each sink s of pool.endRec[key&1][key>>1] (8-byte {?, id}):                    // 0x729201..0x72929b
        cap = sim->vt[0x1f8](id);               /* 0x5e4a80 */
        if (cap.+0xc > 0 && cap.+4 != -1 && (node = veh.resMap/*+0x64*/.find(id)) && node.first.count < cap.+0xc) {
            node.first.count++;                                                       // 0x7292b2
            A.queue.push_back({id, key});        /* 0x818560, may allocate */          // 0x7292d9
            goto ARRIVE;
        }
    return false;                               /* draw already consumed */
}
ARRIVE: return arrive_0x722130(A, rec, transIdx);                                     // 0x7292ef
```

`arrive_0x722130(veh; A, rec, transIdx)` [V `q23_722130.txt`]: `s = sim->vt[0x1f8](A.queue.front.id)`; if `!sim->vt[0x1e0](transIdx, s+4, s+8)` (`0x5d6700`, capacity test) return false; else `veh->vt[0x14c](A, rec)` (`0x7242d0`, releases the queued reservations), `0x720e90(A)` if `A.flags40 & b10` (box release), `A.flags40 &= ~0x000C0400`, `sim->vt[0x1e4](transIdx, s+4, s+8)` (`0x5df580`, the arrival), return true.

So the culled car **arrives**: it leaves the road at once (its entry stays `−1` and is compacted at the start of the next sub-step, `0x71e920`) and its trip completes at its queued stop, or at a random reachable sink with capacity [V code; I "completes" = the sim's arrival path]. It is not a cancel.

Side effects on failure [V]: if `0x722130` refuses after a stop was reserved and pushed (no-queue branch), the reservation count and the queue push are **not** rolled back; the cull restores `transIdx` and the car drives on with that stop queued.

#### 11.2.5 Thresholds

| Knob | Value | Where | [ ] |
|---|---|---|---|
| Stopped-time threshold `[veh+0x2a8]` | default 30.0 (`[0xd2af54]`), overwritten by float property `0x0F1009F1` (type 0xd) | `0x7335c0..0x733607` | V; live 7.5 per phase0 §27.4 |
| Speed for "stopped" | `A.v <= 0.0` exactly, and `A.flags40` bit 1 clear (bit 1 set: counts as stopped in the gate regardless, but its timer is held at 0) | `0x71dba2..0x71dbb3`, `0x72af22..0x72af2a` | V |
| Queue length | none: the gate needs **every** entry of the direction alive and stopped; one car is enough | `0x72aef0..0x72af2c` | V |
| Share `[veh+0x2b8]` (percent, u32) | default 2, property `0x0F1102A6` (type 10) | `0x7336a1..0x7336de` | V; live value not read |
| Cars per cull call | `k = max(1, trunc(n · share · 0.01))`; with share 2, `k = 1` for `n < 50` | `0x73664a..0x736694` | V |

Unit of `h`/`+0x184`: dt units (phase0 §27.4: 7.5 dt units = 15 game minutes) [I from phase0].

RNG: `k` `LCGint` draws on `G` per call, always; plus one `LCGint` per attempted delivery of a car with an empty stop queue and a non-empty candidate list [V].

---

### 11.3 The trip "timeout" verdict `0xc27a70`

It is a **trip-stage scheduler**, not a distance test: the trip has a list of stages with random durations, and when the trip clock passes the current stage's end, this routine advances to the next stage and hands back the stage's destination ids [V code; I naming].

#### 11.3.1 The car-step site (integrator `TAIL`, `0x73498e`)

Runs once per stepped car per integrator call (passes C and C′), for every car that reaches `TAIL` without being removed: all non-removing branches of the step join `CHECK`/`TAIL` (`q24d_7339e0_full.txt`: 25 jumps to `0x734987`/`0x73498e` plus the fall-through at `0x73498c`; the only jumps to `continue` `0x734943` are the two head skips and the position store after `TAIL`) [V]. Entries skipped at the head (`e.pos != e.next`, `transIdx < 0`) do not reach it [V `0x733a2f`, `0x733a40`].

```c
if (rec.trip58 > rec.stageEnd /* +0 */) {                                             // 0x734992..0x73499a
    if (!cdecl_0xc27a70(e.transIdx, sim, rec, &cnt /*S+0x50*/, &ids /*S+0x4c*/)) goto REMOVE;  // 0x7349af, add esp,0x14
    A.wpCursor /* A+0x58 */ = 0;                                                      // 0x7349d4
    retarget_0x72ac60(rec, A, e, link, dir, 1);                                       // 0x7349db
    if (!pathOk_0x71da90(A)) { sim->vt[0x1ec](e.transIdx);  goto REMOVE; }            // 0x7349e3..0x7349fd
    if (removed) goto REMOVE;                                                         // 0x734a02
}
```

There is no distance threshold and no fixed game-time threshold at the site: the threshold is `rec+0`, set by this routine [V].

#### 11.3.2 Contract

`cdecl(int transIdx, sim*, rec*, int* outCount, int** outIds)`, plain `ret` (caller pops 0x14), returns `al` [V].

```c
X = sim->vt[0x34]();                            /* 0x64b130: [sim+0x10] */             // 0xc27a80
T = sim->vt[0x1d4](transIdx);                   /* 0x5e4a40: [sim+0x166c] + transIdx·0xc8 */ // 0xc27a97
P = X->vt[0xd0](T.+0x18);                       /* the trip plan */                    // 0xc27aa7
st = P.stages /* +0x84, 12-byte {i32 code, f32 lo, f32 hi} */;  n = st.size;
c = st[rec.cur /* +8 */].code;                                                         // 0xc27aca..0xc27ad9
if (c == 0) { sim->vt[0x1e8](transIdx); return false; }   /* 0x5db4f0 → 0x5db360(kind 1, transIdx, -1, -1) */ // 0xc27ae0..0xc27afa
if (c == 1) { sim->vt[0x1ec](transIdx); return false; }   /* 0x5db510 → 0x5db360(kind 2, …) = cancel */      // 0xc27afb..0xc27b18
if (c == 2) { rec.first /* +4 */ = 0; rec.cur = 0; }      /* loop the plan */          // 0xc27b19..0xc27b21
else          rec.first = rec.cur;                                                     // 0xc27b26
do rec.cur++; while (rec.cur < n && st[rec.cur].lo < 0.0f);                           // 0xc27b30..0xc27b44
if (rec.cur < n) rec.stageEnd += st.lo + LCGfloat(J) * (st.hi - st.lo);   /* J = 0x1037954 */ // 0xc27b4a..0xc27b77
else             rec.stageEnd  = FLT_MAX;                                              // 0xc27b7c..0xc27b84
rec.ids.clear();  reserve(rec.cur - rec.first);           /* vector rec+0xc..+0x14 */  // 0xc27b89..0xc27b9b
for (j = rec.first; j < rec.cur; j++) { id = X->vt[0xc0](st[j].code); if (id >= 0) rec.ids.push_back(id); }  /* 0x9371e0 may allocate */ // 0xc27bac..0xc27c02
*outIds = rec.ids.begin;  *outCount = rec.ids.size;  return true;                     // 0xc27c04..0xc27c1d
```

- `0x5db360` only appends a 24-byte event `{kind, transIdx, [sim+0x165c][transIdx], -1, -1, …}` to the vector at `sim+0x187c` (skipped when `sim+0x3f8` is set) [V]; the sim handles it later [I]. On a false return the car step only marks the entry dead (`REMOVE`: `rec.slot38 = out18; e.transIdx = -1`).
- **Writes** [V]: `rec+0` (stage end), `rec+4`, `rec+8`, `rec+0xc..+0x14` (id vector, may allocate), the sim event vector; `*outCount`, `*outIds` (the car step never reads them after the call).
- **RNG** [V]: exactly one `LCGfloat` on **`J` (`0x1037954`)** when a next stage exists; none on the `code 0/1` returns or when no stage is left. Not `G`.

#### 11.3.3 What follows in the car step

- `A+0x58 = 0` is the **waypoint cursor** of `vt[0xc8]` = `0x71ec50`, not the trip clock: `rec+0x58` is never reset here [V `0x7349d4` writes `[esi+0x58]` with `esi = A`; `0x71ec50` reads and writes `[A+0x58]` at `0x71ecf2`, `0x71ed58`, `0x71ed85`]. So the trip clock keeps counting and the next stage end is cumulative.
- `0x72ac60(rec, A, e, link, dir, 1)` [V `q24d_72ac60.txt`]: `veh->vt[0xc8](A, link, dir, rec)` = `0x71ec50` picks the first id in `rec.ids` whose pool reaches `(link, dir)` (finite g at `pool+0xcc+dir·16`; an infinite g first triggers `pool->vt[8](1000)` with `pool+0x105 = 1`) and, for ordered plans (`[veh+0x158] + rec+0x34·60 + 0x38` set), only from index `A+0x58` on; it writes `rec+0x30` and `A+0x58`. If `rec+0x30` changed: `0x71e650` (mode bits, §11.1.6) and, when `link != -1`, `FullReplan(A, rec, e, link, dir, 1)` (`0x72acc2`) → PickNext draws on `G` [V].
- `0x71da90(A)`: true if some slot has `ctrl == 9` before the first empty slot, or all 12 slots are filled; false if an empty slot comes first [V]. False → `sim->vt[0x1ec]` (cancel event, kind 2) and the entry dies.
- Total per stage change [V]: 1 draw on `J`; 0–22 PickNext calls' worth of draws on `G` if the destination changed.

#### 11.3.4 Other callers

`0xc27a70` has 8 E8 callers; in the car code only `0x7349af` (integrator) and `0x83bd47` in `0x83bd20(veh; transIdx)` [V]. `0x83bd20` calls it and then sets `rec+0x30` to the first returned id whose pool has `+0x30 > 0` [V `0x83bd53..0x83bd9d`]; its callers are `0x74e8d8`, `0x74eba0`, `0x74ed99` [V], outside the sub-step [I: trip start]. The other six (`0x714c5c`, `0x750820`, `0x75198b`, `0x756ecd`, `0x75995f`, `0x7611d9`) are in other modules [V sites; I other agent classes].

---

### 11.4 Corrections and additions to `docs/re`

1. **PickNext draws** (PSEUDO §5 l.715, phase0 l.301): only `0x89c367` is the tie coin. `0x89c642` is the weighted pick (`A == 0` or no finite best), and `0x89c7f3` is a fallback with the **integer** rule `0x928fe0`, which advances `G` differently from `0x929010` [V].
2. **`0xc27a70` draws on `J = 0x1037954`, not on the global `G`** (phase0 §36.15.4 "LCG `0x929010`" names the function, not the state; PSEUDO l.1234) [V `0xc27b57`].
3. **`0x1037950`** is a static float 1.0, not an LCG [V `0xccd3f3`].
4. **`0x7349d4` resets `A+0x58`** (the waypoint cursor), **not** the trip clock `rec+0x58` (Q22 C24 "reset the trip clock" is wrong; PSEUDO's `A.dw58 = 0` is right) [V].
5. **The "trip timeout" is a stage schedule**: the threshold `rec+0` grows by `U[lo, hi]` per stage, read from the trip plan; no distance test [V].
6. **The stopped-time gate bit** is `A+0x40` bit 1 in both `0x71db30` and `0x72ae80` (phase0 l.692/l.710 say `+0x1d4` bit 1) [V].
7. **FullReplan's 13th site** `0x733ba2` (snap block, allowU 1) is missing from phase0 §27.3's list [V].
8. **`leg()` RNG reach is wider than A1's three blocks**: 42 of 46 call sites pass a variable `k` (§11.1.7) [V sites; open bound].
9. **Boxes are never culled**; the cull gate fails for any direction holding a dead entry, so a direction from which a car left in this sub-step is not culled until the next one [V].
10. **A refused delivery after a reservation** leaves the stop reserved and queued (§11.2.4) [V].
11. **Mode bits**: `A+0x1d4` bit 3 = PickNext argmin mode from property `0x0E576BB5` (default 1), bit 2 = B from `0x0E38C23F` (default 0), packed by `0x71e650` [V].

### 11.5 Summary

| Routine | When it runs | RNG draws | State read | State written |
|---|---|---|---|---|
| PickNext `0x89c110` | from FillSlot (1–2 per slot) and `leg(k≥12)` (`k−11` per call) | `G`: 1 `LCGfloat` per exact tie; weighted mode +1 `LCGfloat`, +1 `LCGint` on fallthrough; 0 for `n ≤ 1`, U-turn consume, `n == 2` non-junction | pool successor query `vt[0x1c]` (`0x89eed0`) at the link and at each candidate, `pool+0xac/+0xbc` end records, `pool+0xec` byte, graph `+0x7c`, `0x6c79b0/0x6c79e0/0x6cb190` | `*uFlag` only |
| FillSlot `0x7289f0` | inside FullReplan / ShiftRefill / TruncRefill | PickNext ×1–2 | `A+0x1d4` bits 0/2/3, node property `0x0DB613DD`, `[veh+0x30]` class | `path[idx]`, io key/link/dir, `A+0x1d4` bit 0, reservations via `0x727b80` |
| FullReplan `0x7294b0` | 13 sites (§11.1.5): stuck re-plan, link entry with empty queue or b17, destination change, spawn, departure, fallbacks | PickNext ×11–22 | link validity `[graph+0x6c]`, `rec+0x30`, `e.next`, `e.transIdx` | all 12 slots, `A+0x1d4` bit 0, `0x727b80` (slot 0 and ctrl ≠ 3) |
| ShiftRefill `0x7295e0` | link entry (`0x72e670`, `0x72e5b9`), landing link (`0x72ae32`), lot branch (`0x732295`) | PickNext ×(refilled slots × 1–2), usually 1–2; or FullReplan's on fallback | slots, `rec+0x30` | slots shifted, emptied tail refilled; FillSlot writes |
| `leg()` `0x71e1e0` | 46 sites; RNG only for `k ≥ 12` | PickNext ×(k − 11) | slots, `A+0x1d4` | nothing in the car |
| Cull `0x89daa0` | per sub-step, per link direction whose every car is alive and stopped ≥ `[veh+0x2a8]` (or has `+0x40` bit 1) | `G`: `k` `LCGint` always, `k = max(1, ⌊n·[+0x2b8]·0.01⌋)`; +1 `LCGint` per delivery without a queued stop | `vec`, `A+0x184`, `A+0x40` (via gate), `+0x2a8`, `+0x2b8` | `vec[r].transIdx = -1` on success; via `0x729160`: reservation map `+0x64`, `A+0xcc` queue push, `0x722130` arrival (sim `vt[0x1e4]`, `vt[0x14c]`, box release, `A+0x40 &= ~0xC0400`) |
| Deliver `0x729160` (`vt[0x80]`) | cull, spawn trim, pre-pass broken path | `G`: 1 `LCGint` if no queued stop and candidates exist | `A+0x5c`, `A+0xcc/+0xd0`, `0x7275a0` candidates, sim sink capacity | see row above |
| Stage advance `0xc27a70` | integrator `TAIL` once per stepped car when `rec+0x58 > rec+0`; also `0x83bd20` (trip start [I]) | `J` (`0x1037954`): 1 `LCGfloat` if a next stage exists | trip plan `P+0x84` via sim `vt[0x34]/0x1d4` and `X->vt[0xd0]`, `rec+4/+8` | `rec+0`, `+4`, `+8`, ids `+0xc..+0x14`; sim event (kind 1 or 2) on codes 0/1 |
| …then `0x72ac60` + `0x71da90` | same site, on a true return | `G` via FullReplan if `rec+0x30` changed | `rec.ids`, pools' g, `A+0x58`, slots | `A+0x58`, `rec+0x30`, mode bits `A+0x1d4`, slots; cancel event if the path has no destination slot |
| Timers `0x71db30` | integrator, every stepped car (`0x733ada`) | none | `h = [veh+0x29c]`, `A+0x15c`, `A+0x40` bit 1 | `rec+0x58 += h`; `A+0x180`, `A+0x184` |

**Outlined only:** TruncRefill `0x7298b0` (no pseudo-code beyond §11.1.4); the meaning of `pool+0xec` byte 1, ctrl 8 / 9, and the vehicle class `0x6AFE622F`; `0x7275a0`'s candidate set; the sim's handling of the `0x5db360` events; whether each variable-`k` `leg()` caller can reach `k ≥ 12`.

## Coverage

- **Item 1 complete:** lookup → binding → brake block → slot write. The callees `0x71f170`, `0x730fb0`, `0x727e50`, `0x7250f0`, `0x731dc0` and `0x71f530` are named, not expanded.
- **Item 2 complete** for the path asked: entry test, `0x71db30`, snap, wait-bit block, move, crossing, position store. The all-way / yield / signal release blocks are outlined only. The trip-timeout and lot paths are one line each.
- **Item 3 complete.**
- **Item 4 complete.** The meaning of `nodeLegs` counts (1 / 2 / >2) and of `inMap40_0x6cb190` is [I]: the code reads a node leg list and a map at `geom+0x40`.
- **Open [I]:**
  - the `A.path[1] == (link, dir)` early accept in exitClear;
  - the bit 17 meaning ("on curve");
  - x87 precision control;
  - whether `rear` (`+0x170`) is 0 in live cars.
- **Q22 A1 (§5, 2026-12-04):** the all-way / yield / signal release blocks and the two-way path are now complete [V], every branch and call, with right-turn-on-red and gap-out. Control flow cross-checked with Ghidra 12.2: they agree on every branch, mask, constant and callee address in `0x733d97..0x734511`; disagreements are argument lists and stack slots only, capstone right (§5.6.2). New findings: two ALLWAY exits leave `newPos` at 0.0; the RTOR loop can release twice in one call; `leg(k+1)` at `k == 11` can reach PickNext (the only RNG in these blocks).
- **Q22 A3 (§7, 2026-12-04):** the lane pass `0x734b80`, the veto `0x731dc0`, the upstream search `0x72e6d0`, the conflict rule `0x72c660` and the box-queue test `0x72bc40` in full [V]. The upstream car Z blocks if `arc(Z.+0) + Z.H > arc(A.+0)` (A's committed reference point; no length, rear, G or speed term); the budget is 200 m minus `arc(A.+0)`, at most 4 legs, all-way approaches not followed. Ghidra 12.2 (one batch, six functions) agrees on all branches and field stores; its 13 disagreements are stack arguments, returns and types, capstone right (§7.9). The parts never cross-checked with Ghidra are listed at the top of §7.
- **Q22 A2 (§6, 2026-12-04):** BOXMOVE `0x734830..0x734986`, A′ / C′ (the frame calls A at `0x7361c8` and C at `0x736406` again on the box vectors; they differ only at bit-10 sites), JunctionEnter `0x731ec0`, EnterLink `0x72e4e0`, leftover `0x72acd0` [V]. A car whose overshoot is longer than the whole box curve goes straight to `0x72e4e0` and never enters the box vector. Ghidra 12.2 cross-check: capstone right in every disagreement; two (D6 BOXMOVE, D7 look-ahead) are control flow (§6.8). Corrections: §2's fourth argument at `0x734a41` is `&out18`, not `&left`; `phase0_notes` §28.1: JunctionEnter builds no curve (§6.9). The look-ahead walk past the box curve is outlined only; `0x7221d0`, `0x727b80`, ShiftRefill and FullReplan are named, not expanded.
- **Q22 A4 (§8, 2026-12-04):** departure `0x72e970`, lot drive `0x72d3d0`, arrival `0x7221d0`, the gate `0x72f9c0` in full, the intent lists (emptied by the pre-pass `0x735d90`, so rebuilt once per car step), and the controller `0x6c65b0` (light state once per frame) [V]. "At most one lot exit per link direction per step" has no flag or counter: the departed car is appended to the lane vector (`0x72a111`) and the next departure's room test `0x72b890` finds it; the limit is per connection point and lane and lasts game time. The departure's lateral jitter (second LCG `0x1037954`) is the one RNG draw. Ghidra 12.2 (one batch, 11 functions): capstone right in all nine disagreements, all stack slots / arguments (§8.6).
- **Q24 D (§11, 2026-12-04):** route refills FillSlot `0x7289f0`, FullReplan `0x7294b0`, ShiftRefill `0x7295e0`, `leg()` `0x71e1e0`, PickNext `0x89c110` (argmin with a coin-flip tie break, weighted fallback); the gridlock cull `0x89daa0` (gate: every car in the direction standing for `+0x2a8` = 30 or held; removes max(1, n·2 %); culled cars are delivered, trips not cancelled); `0xc27a70` is a trip-stage scheduler, not a timeout. RNG: `0xc27a70` and the cull's delivery draw; `0x1037950` is a constant, not an LCG (§11.0, §11.4). TruncRefill, `0x7275a0` and the trip-end handling are outlined only.
- **Q24 A (§9, 2026-12-04):** 20 small routines in full with one-line contracts (junction leg, turn type with the `0x6c5a10` fallback, opposing / cross approach and type, path conflict, stop query, turn speed, special-link map, is-junction, lane on the next link, crossed, box counters, deliver `0x722130`, route lane, lane setters, veto wrapper, leg check). Corrections (§9.20): `0x71e2a0` has a turn-speed table (vmax × 0.55 / 0.30 / 0.15 by octant, ×0.05 U-turn, ×1.0 straight; set at `0x73324c..0x7332a8`), against phase0 §27.5; map `geom+0x40` is keyed by link (Q23 §1.3 and §5.3 misstate the fallback); `0x720a60` maps the lane onto leg k+1; `0x734ab0` can reach PickNext through `0x730fb0` (§7.1 said no RNG). Not expanded: `0x6c5700`, `0x6c7c00`, `0x71f860`, `0x7242d0`, the sim virtuals `0x5d6700` / `0x5df580`.
- **Q24 B (§10, 2026-12-04):** Bézier curves and the 10-sample arc table, the four arc functions, the link and box-curve builders (`0x722cf0`, `0x6c68e0`) with every constant; stopP / startP come only from the static builder `0x723640` (vtable slot 55), never per frame; the look-ahead `0x730fb0` past the first leg (no per-leg budget; one reach carried as the overshoot); JunctionEnter's placement `u0 = R32(R32(arc(newPos)) − arc(stopP) + left)`. Box-curve length = the 10-chord sum of a Bézier from the shifted approach stop point to the shifted exit start point (straight = D, 90° = 1.086 D). Corrections: §6.6's u₀ ≤ 0 note; phase0's arcC clamp and resize slot (§10 end). Outlined only: `0x624d40`, `0x6c55b0`, `0x729310`, lot vector helpers, CRT `0xa96bd0`.
