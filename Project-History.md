# The UniDisk 3.5 co-processor: a project history

This page follows the project from the first memory dump of the UniDisk 3.5
to the asynchronous multi-drive demos of UNIDEMO 2. For each step it gives
the firmware feature that made it possible and how the technique works.

```
MDump      →  DEMO1, DEMO2  →  UNIDEMO  →  UNIDEMO 2
(2013-14)     (2015)          (2024-26)    (2026)
```

Target: an **Apple IIc**, or any **Apple II with a LIRON** 3.5 controller
card, with one or more real UniDisk 3.5 drives.

> Only firmware addresses and their meaning are given. No ROM image, ROM
> bytes or disassembly listing are published.

| Period | Step |
|--------|------|
| 2013–2014 | MDump: reading the drive's memory |
| 2015 | Integer and floating-point co-processor: DEMO1, DEMO2 |
| 2024–2025 | Memory map, shared kernel, UNIDEMO menu |
| 2026 | 512-byte channel, Macintosh disks, study of the firmware, UNIDEMO 2 |

---

## 1. The hardware

The UniDisk 3.5 controller is a small computer:

| Part | Detail |
|------|--------|
| CPU | 65C02 at 2 MHz |
| RAM | 2 KB, `$0000-$07FF` |
| ROM | 8 KB firmware, `$E000-$FFFF` |
| I/O | Gate Array `$0800-$0802`, IWM `$0A00-$0A0F` |

The Apple II reaches it through the **SmartPort** (the Protocol Converter in
the IIc ROM or on the LIRON card), with command, data and response packets on
the disk cable. Apple's documentation lists three UniDisk-specific Control
calls (Set Download Address, Download, Execute) intended for copy-protection
work, and notes that the firmware offers a way to set RAM but not to read it.
The project starts from that gap.

## 2. Development environment

- **2013–2014:** written and assembled on the IIc with Merlin-8.
- **2015:** Eclipse with WUDSN IDE and Merlin32 on a PC, ADTPro for transfers;
  sources moved to GitHub.
- **2024–2026:** VS Code, Merlin32 and Cadius on a modern Mac; a serial loader
  and Python test scripts drive the IIc. Every payload is checked first in an
  internal emulator (chapter 8); the real IIc is the final reference.

---

## 3. MDump (2013–2014): reading the drive's memory

**Disk:** `MDump.po` · **Sources:** `AppleII/Memory-dump/`

MDump locates the Protocol Converter, reads the Device Information Block
(Status 3), ejects the disk (Control 4) and dumps the drive's memory. The dump
uses the three UniDisk calls as a **call gate**:

| Call | Code | Drive action |
|------|------|--------------|
| Set Download Address | Control 6 | stores the target address (the project uses `$0505`) |
| Download | Control 7 | writes the routine into RAM |
| Execute | Control 5 | loads `A, X, Y, P` from a 6-byte list, jumps to `PC`, saves the registers on return |
| Read results | Status 5 | returns the zero-page window `$56-$5D` |

An 11-byte routine loads the byte addressed by X/Y into A. The IIc loops
Execute → Status 5 over every address. The Status 5 window:

| Byte | Address | Content | Data? |
|-----:|---------|---------|-------|
| 0 | `$56` | firmware work byte | no |
| 1 | `$57` | last error code | no |
| 2 | `$58` | retry counter | no |
| 3 | `$59` | **A** | **yes** |
| 4 | `$5A` | **X** | **yes** |
| 5 | `$5B` | **Y** | **yes** |
| 6 | `$5C` | **P** | no |
| 7 | `$5D` | firmware work byte | no |

A payload therefore returns **at most three bytes** per Execute + Status.
Downloaded code stays in RAM until power-off. Every later technique builds on
this cycle: download, execute, read the registers.

![Classic memory dump](images/unidemo-classic-dump.png)

*UNIDEMO `[M]`, MDump's successor: the end of the drive's stack page read through Status 5 (emulator capture).*

---

## 4. DEMO1 and DEMO2 (2015): the drive as a co-processor

**Disks:** `DEMO1.dsk`, `DEMO2.dsk` · **Sources:** `AppleII/Integer-*`, `AppleII/FP-*`

### Integer arithmetic (DEMO1)

- **1-byte add:** operands in X and Y, sum returned in A.
- **2-byte add:** 16-bit operands patched into the routine before download.
- **Sum of 1..N:** the loop runs entirely in the drive; the first case where
  the drive does more work than the transfer.

![Two-byte integer sum](images/unidemo-integer-2-byte.png)

*The 2-byte sum as it runs in UNIDEMO, with overflow detection (emulator capture).*

### Floating point (DEMO2)

The drive ROM has no arithmetic, so the project downloads the 1976
floating-point routines of R. Rankin and S. Wozniak (reference 6), referred
to below as the **6502 FP routines**; their 4-byte number format, as used
in the drive, is called **UniDisk FP**. DEMO2
provides FP add, multiply, `f(x)` evaluation and a hi-res parabola computed
point by point by the drive. A paraboloid y = x² + z² was planned as the next
step; 3D arrived only with UNIDEMO 2.

![Floating-point addition](images/unidemo-fp-add.png)

*A floating-point addition computed by the drive (UNIDEMO `[F]`, emulator capture).*

### The two formats

Applesoft BASIC, Microsoft's 6502 BASIC adapted for the Apple II, holds a
number in two forms: unpacked in the **FAC** (floating-point accumulator,
`$9D-$A2`; the second operand uses ARG, `$A5-$AA`) and **packed** in BASIC
variables. The drive uses UniDisk FP (6502 FP routines, reference 6).

| | Applesoft FAC | Applesoft packed | UniDisk FP (6502 FP routines) |
|---|---|---|---|
| Size | 6 bytes | 5 bytes | 4 bytes (+ extension byte `E`) |
| Exponent | bias `$80` | bias `$80` | bias `$80` |
| Mantissa | 4 bytes, `0.1mmm…` | 4 bytes, top bit = sign | 3 bytes, two's complement, `s1.mmm…` |
| Sign | separate byte `$00`/`$FF` | bit 7 of mantissa | in the mantissa |
| Precision | 32 bits (~9 digits) | 32 bits | 23 bits + sign (~7 digits) |

| Number | FAC (exp · mantissa · sign) | Packed | UniDisk FP (exp · mantissa) |
|-------:|-----------------------------|--------|-------------------------|
| 3 | `$82` · `C0 00 00 00` · `$00` | `82 40 00 00 00` | `81` · `60 00 00` |
| −3 | `$82` · `C0 00 00 00` · `$FF` | `82 C0 00 00 00` | `81` · `A0 00 00` |
| 4 | `$83` · `80 00 00 00` · `$00` | `83 00 00 00 00` | `82` · `40 00 00` |
| −4 | `$83` · `80 00 00 00` · `$FF` | `83 80 00 00 00` | `81` · `80 00 00` |
| 10 | `$84` · `A0 00 00 00` · `$00` | `84 20 00 00 00` | `83` · `50 00 00` |
| −10 | `$84` · `A0 00 00 00` · `$FF` | `84 A0 00 00 00` | `83` · `B0 00 00` |
| 20 | `$85` · `A0 00 00 00` · `$00` | `85 20 00 00 00` | `84` · `50 00 00` |

Bit-level comparison (first mantissa byte; the others are `00`):

```
            Applesoft                          UniDisk FP
            exponent    mantissa (1st byte)    exponent    mantissa (1st byte)
            2^(e-$80)   0.mmm mmmm             2^(e-$80)   s1.mm mmmm (two's complement)

  10        $84         1010 0000 = $A0        $83         0101 0000 = $50
            0.625 x 2^4 = 10                   1.25 x 2^3 = 10
            packed: sign bit 0 -> $20

 -10        $84         1010 0000 = $A0        $83         1011 0000 = $B0
            packed: sign bit 1 -> $A0          (two's complement, not $50 + sign)

   3        $82         1100 0000 = $C0        $81         0110 0000 = $60
            0.75 x 2^2 = 3                     1.5 x 2^1 = 3
            packed: sign bit 0 -> $40

  -3        $82         packed -> $C0          $81         1010 0000 = $A0
```

Applesoft normalizes the mantissa to [0.5, 1) and stores the sign in place
of the implicit top bit. UniDisk FP normalizes to [1, 2) with the sign
in the two top bits (`01` positive, `10` negative). Conversion: **exponent − 1,
mantissa shifted right one bit, two's complement if negative**; the reverse
for the way back.

| Step | Files | Change |
|------|-------|--------|
| 1 | `BtoFAC`, `FACtoB` | BASIC variable ↔ FAC ↔ drive, via Applesoft `FRMNUM`/`MOVFM` |
| 2 | `Conv`, `Conv3` | both directions in one module |
| 3 | `Conv3p` | second operand; result written back with `PTRGET` + `MOVMF` |
| 4 | `Conv4p`, `Conv5p` (2026) | negative numbers and low byte handled correctly |

Constraints:

- **Zero page.** Applesoft uses FAC `$9D-$A2` and ARG `$A5-$AA`; the 6502 FP
  routines use `$F3-$FF` (FP2 `$F4-$F7`, FP1 `$F8-$FB`, `E`), which overlaps
  Applesoft. Accumulators were relocated (e.g. FP1 to `$FA`, `E` to `$FE`).
- **Precision.** Each round trip keeps ~7 digits; `E` is not transferred.
  Results computed entirely in the drive are more accurate than chained
  round trips. Speed-critical UNIDEMO 2 demos use fixed point instead.

### Two loads and two Executes

The 2015 FP payload (`Unidrive4p`) was **308 bytes**: loaded at `$0500`, it
extended to `$0633`, an area used by the firmware only during disk I/O.
Operands FP1/FP2 (8 bytes) sat at `$062D`.

- **Two binaries.** `Unidrive4p` downloads the full payload once;
  `Unidrive4p2`, loaded at the same Apple address, sends only the 8 operand
  bytes and executes the resident code.
- **Two Executes.** A UniDisk FP result (4 bytes) does not fit the 3-byte window:

| Call | Execute address | Returned |
|------|-----------------|----------|
| 1st | `$0500` | compute; exponent + 2 mantissa bytes in A, X, Y |
| 2nd | `$053C` | last mantissa byte in A |

Both ideas, a resident payload with only operands in transit and explicit
re-selection of the entry point, carry through the whole project.

### Floating point in the published demos

| Where | Operations |
|-------|------------|
| UNIDEMO `[F]` (`Conv3p`) | add, multiply, square root (`USQRT`) |
| UNIDEMO `[P]` | parabola y = x², point by point |
| UNIDEMO RW menu (`UFPMATH`, `Conv4p`) | add, subtract, multiply, divide, FIX, FLOAT, parabola in one batch |

Transcendental functions are an experiment, not part of the published disks (chapter 13).

---

## 5. UNIDEMO (2024–2026): one disk, one kernel, two channels

**Disk:** `UNIDEMO.po` (release `unidemo-v1.1`) · **Sources:** `AppleII/UNIDEMO/`

### SPKERN

A shared kernel at `$6000` handles Protocol Converter discovery, chain scan,
dispatch and per-unit result buffers; modules load at `$8000` and call it
through a jump table (chapter 10.4). It reloads its zero-page pointers before
every call, because ProDOS and Applesoft overwrite them.

### Classic menu

`INT/`, `FP/`, `DUMP/`, `LISSA/` use download/Execute/Status 5 with an
**auto-init flag**: the payload is sent once per unit, then only operands are
patched. Additions: `USQRT` (Newton's method) and a Lissajous demo comparing
the IIc alone with the drive.

![UNIDEMO main menu](images/unidemo-main-menu.png)

*UNIDEMO v1.1 main menu (emulator capture).*

![UNIDEMO RW menu](images/unidemo-rw-menu.png)

*The RW submenu (`[R]` of the main menu): the 512-byte channel modules, CPE demo and Macintosh disk tool (emulator capture).*

### The hook table

Every major disk routine is reached through a 3-byte `JMP` in zero page,
which a payload can redirect:

| Hook | Routine | Project use |
|------|---------|-------------|
| `$0072` | RdAddr | |
| `$0075` | ReadData | 512-byte channel (output) |
| `$0078` | WriteData | 512-byte channel (input), CPE write block |
| `$007B` | Seek | |
| `$007E` | Format | |
| `$0081` | WriteTrk | |
| `$0084` | Verify | |
| `$0087` | Command dispatch | custom commands `$06`/`$07` (UNIDEMO 2) |

The table is rebuilt at power-on and on reset, so every patch is temporary.

### The 512-byte channel (RW menu)

READ and WRITE share one firmware handler that branches to the `$0075` or
`$0078` hook, with no verification afterwards.

- **Input:** `WRITEBLOCK` places 512 bytes in the drive buffer; the `$0078`
  hook chains to WriteData and sets a flag.
- **Output:** `READBLOCK` calls the `$0075` hook, which runs the normal read
  and de-nibblize, **processes the 512 bytes in place**, then adjusts the
  return address so the firmware resumes normally.

One WRITE plus one READ moves 512 bytes each way; `UDUMPRW` returns 256 bytes
per READ instead of one per round trip. A disk must be inserted.

Processing on the write side was abandoned: WriteData must start within about
**100 cycles** of the address field (about 370 already corrupt the sector),
while the ROM nibblizer (`$EF9E`) needs about **5000**, and its first GCR
buffer shares page 1 with the stack. The final design (v14) leaves write
timing to the firmware and does all work on the read side.

![Dump through the 512-byte channel](images/unidemo-rw-dump.png)

*Memory dump through the 512-byte channel (emulator capture).*

Modules: `UNIIO`, `UADD`, `UADD2`, `UNADDN`, `UFPMATH`, `UDUMPRW`, `UDIB`,
`UWPCHK`, `UCPE`.

### Copy Protection Engineering (UCPE)

`UCPE` implements the techniques of Apple's copy-protection notes using the
hook table and the **mark table**:

| Zero page | Marks | Default |
|-----------|-------|---------|
| `$008E` | data marks | `$AD, $AA, $D5` |
| `$0091` | data-sync marks | `$FF, $FC, $F3, $CF, $3F, $FF` |
| `$0097` | bit-slip marks | `$FF, $AA, $DE` |
| `$009F` | address marks | `$96, $AA, $D5` |

(Values as printed by Apple; stored in reverse disk order.)

- **Write block:** `$0078` → `RTS`; WRITE reports success, nothing is written.
- **Custom marks:** sectors written with modified data marks are readable
  only by a loader that knows them.
- **Signature:** mode 8 writes a signature block, mode 9 verifies it.

### Macintosh disks (UMACDK)

Following Technical Note UniDisk 3.5 #4 (reference 2):

- **Character READ/WRITE (`$08`/`$09`)** transfer 524-byte blocks (12 tag + 512 data).
- **Interleave and sides** are in zero page (`$0062`, `$0063`); a small
  downloaded patch switches between UniDisk format (4:1, double-sided) and
  Macintosh 400K/800K (2:1).

`UMACDK` formats MFS disks, creates files and lists the catalog. `MACWRITE`,
with the `mac-image-writer` script on macOS, writes an 800K Macintosh disk
image received over the serial port.

---

## 6. The 2 KB of RAM

Apple documents two guarantees: the firmware never uses page 5
(`$0500-$05FF`) or the top of zero page (`$00C0-$00FF`). Dumps and tests
completed the picture.

**Address map**

| Range | Content |
|-------|---------|
| `$0000-$07FF` | 2 KB static RAM |
| `$0800-$0802` | Gate Array |
| `$0A00-$0A0F` | IWM |
| `$0C00-$7FFF` | RAM mirror every `$0800` (e.g. `$3000`, `$6000` = zero page) |
| `$E000-$FFFF` | 8 KB ROM |
| `$0803-$09FF`, `$0A10-$0BFF`, `$8000-$DFFF` | open bus (unimplemented) |

**Usage**

| Area | Idle / bus only | During disk READ/WRITE |
|------|-----------------|------------------------|
| `$0000-$00BF` | firmware zero page, hook and mark tables | same |
| `$00C0-$00FF` | free | free |
| `$0100-$01AF` | stack page (low part) | GCR buffer 1, shared with the stack |
| `$0200-$040B` | host communication buffer: packets, Execute list (524 bytes) | 12 tag + 512 data bytes |
| `$040C-$04FF` | format sector buffer II (244 bytes) | same |
| `$0500-$063F` | free | free |
| `$0640-$06EF` | free | GCR buffer 2 |
| `$06F0-$0740` | free | free |
| `$0741-$07EF` | free | GCR buffer 3 |
| `$07F0-$07FF` | free | free |

A payload that does not use the disk has about 760 bytes (`$0505-$07FF`).

**Programs: memory allocation**

Code and data of each published program in the drive (range end as listed
in the original documentation of the project):

| Program | Source | Size | Drive RAM |
|---------|--------|-----:|-----------|
| Memory dump | `Uniprox.s` | 11 bytes | `$0505-$0510` |
| Memory dump, zero page | `Uniproz.s` | 11 bytes | `$0505-$0510` |
| Integer add, 1 byte | `Unicalc.s` | 9 bytes | `$0505-$050E` |
| Integer add, 2 bytes | `Unidrive2.s` | 26 bytes | `$0505-$051F` |
| Sum of 1..N, 2 bytes | `Unidrive3.s` | 74 bytes | `$0505-$054F` |
| FP add | `Unidrive4.s` | 308 bytes | `$0500-$0634` |
| FP operations | `Unidrive4p.s` | 308 bytes | `$0500-$0634` |
| FP operands only (slim) | `Unidrive4p2.s` | 8 bytes | `$062D-$0635` |

**Techniques**

| Technique | Use | Result |
|-----------|-----|--------|
| Code in page 5, variables in `$C0-$FF` | all classic modules | safe baseline |
| Resident payload, operands only | 2015 FP, auto-init, auto-rearm | download once per power cycle |
| Payload up to `$07FF` | custom-command and async payloads | valid while the disk is idle |
| Tables in GCR buffer 2 (`$0600`) | Lissajous sine table | valid for bus-only commands |
| GCR area backup/restore | `UFPMATH` | FP code survives disk I/O |
| RAM test in async session | `RAMTEST`, 12/12 with 3 drives | nine areas confirmed stable |
| Separate downloads for tables | cube demos (`$0400`) | more room for code |
| Payload swap at run time | FP overlays | several programs on one drive |
| Work split across drives | multi-drive demos | each drive adds 2 KB |
| Gate Array/IWM as data path, DMA | evaluated | not possible: SmartPort is the only path |

---

## 7. Study of the firmware (2026)

Following each SmartPort transaction on both sides of the cable, using the
project's study of the drive firmware and the Protocol Converter listing in
Apple's *IIc Programmer's Guide to the 3.5 ROM* (reference 3), established
four facts:

- **Execute is a call gate.** The list lands at `$0200-$0205`, the drive jumps
  through `$0204`, results are saved at `$59-$5C`; the response carries no
  data, hence the separate Status 5.
- **All input uses one receive routine**; only the destination differs.
- **The dispatcher is hookable** through `$0087`. Command codes `$06`/`$07`
  (Open/Close) are unused by the UniDisk but still forwarded by the IIc.
- **The idle loop** is receive → dispatch → respond; idle time is spent in
  the receive routine.

## 8. Development emulator

An internal emulator of the drive and the IIc was built for the project's
development. All results are confirmed on the real IIc.

---

## 9. UNIDEMO 2 (2026): custom commands and asynchronous computing

**Disk:** `UNIDEMO2.po` (release `unidemo-v2.0`) · **Sources:** `AppleII/UNIDEMO2/`

![UNIDEMO 2 main menu](images/unidemo2-main-menu.png)

*The UNIDEMO 2 main menu with three UniDisk drives detected (emulator capture).*

### Custom commands

The payload redirects the dispatch hook (`$0088/$0089`):

```
on every command packet:
    if command = $06 or $07 → handle here, answer in the response packet
    otherwise               → normal dispatcher
```

The result returns **in the command's own response**, in one round trip,
without disk access. Parameter byte `$50` is forwarded by the Protocol
Converter, so one `$07` can carry an input (e.g. an angle) and return the
output. Payloads expose a fixed vector at `$0505` (chapter 10.4).

### Asynchronous computing

The IWM handshake bit for host bus enable (`$0A0E`, bit 7) is held for the
**whole** transaction. A payload can therefore run its own loop, poll that
bit, and serve incoming commands through the firmware's receive and response
routines without missing one. The heartbeat test `[H]` shows a 24-bit counter
advancing between two readings with no host activity.

### Multi-drive rendering

```
kick drive 1, 2, 3        (each returns immediately)
IIc draws the previous frame
read slice 1, 2, 3        (one READ each, up to 512 bytes)
```

| Entry | Demo |
|-------|------|
| `[P]` | Lissajous knot, 128 points |
| `[B]` | rotating cube cloud, 8-bit |
| `[D]` | dense cube, 252 points, 16-bit |
| `[F]` | cube with filled faces, 216 points |
| `[T]` | torus, 256 points |
| `[M]` | Mandelbrot set, fixed point 4.12 |

Each demo starts with the IIc alone (phase 0) and adds one drive per step;
with three drives, phase 4 also gives the IIc a share. Auto-rearm, page
flipping and incremental point generation keep the drives busy.

![Lissajous knot](images/unidemo2-lissajous-knot.png)

*`[P]`: Lissajous knot, two drives (emulator capture).*

![Dense cube](images/unidemo2-dense-cube.png)

*`[D]`: dense cube, 252 points, three drives (emulator capture).*

![Filled cube](images/unidemo2-filled-cube.png)

*`[F]`: cube with filled faces, three drives (emulator capture).*

![Mandelbrot set](images/unidemo2-mandelbrot-3-drives.png)

*`[M]`: Mandelbrot set in bands on three drives (emulator capture).*

![Torus](images/unidemo2-torus.png)

*`[T]`: torus, points computed by the drives (emulator capture).*

### Bus timing

The Protocol Converter retries an unanswered command for about three seconds,
blocking the IIc. Long computations therefore run **in slices**, with a bus
check between slices, and a "ready?" sub-code (`$FE`) lets the IIc read a
result only when it is available. Cost: about 10% more drive cycles; the IIc
never blocks.

### Measurements (real IIc, three UniDisks)

| Measure | Result |
|---------|--------|
| `STATUS` (DIB) from Applesoft | ~12.2 ms |
| Custom `$06`, 4-byte answer | ~16.3 ms |
| `[F]`, 100 frames, speed-up vs IIc alone | 1.87× (1 drive), 3.04× (2), 3.76× (3) |
| `[M]` after band rebalancing (18+10+18) | phases 3–4 about 30% faster |

The release disk was tested with three and four drives and runs correctly on
the real IIc.

---

## 10. Entry-point tables

Sources: Apple's guides, the study of the firmware, and tests on the real
drive. Addresses and meanings only.

### 10.1 From Apple's guides

**Protocol Converter signature**

| Address | Value | Meaning |
|---------|-------|---------|
| `$Cn01` | `$20` | ProDOS block device |
| `$Cn03` | `$00` | ProDOS block device |
| `$Cn05` | `$03` | ProDOS block device |
| `$Cn07` | `$00` | SmartPort |
| `$CnFF` | lo byte | ProDOS entry; SmartPort entry = +3 |

Call: `JSR entry`, command byte, 2-byte parameter pointer; carry = error.

**SmartPort commands used**

| Cmd | Name | Use |
|-----|------|-----|
| `$00` | STATUS | 0 general, 3 DIB, **5 UniDisk registers** |
| `$01` | READBLOCK | 512-byte channel output |
| `$02` | WRITEBLOCK | 512-byte channel input |
| `$04` | CONTROL | 0 reset, 4 eject, **5 Execute, 6 Set Download Address, 7 Download** |
| `$05` | INIT | assigns unit IDs |
| `$06`/`$07` | OPEN/CLOSE | unused by the UniDisk; custom commands |
| `$08`/`$09` | READ/WRITE (char) | 524-byte Macintosh blocks |

**UniDisk-specific control lists**

| Call | Data | Drive side |
|------|------|------------|
| Control 6 | count, address | `$64/$65` |
| Control 7 | count, code | stored from `$64/$65` |
| Control 5 | count, `A X Y P PC-lo PC-hi` | `$0200-$0205`, jump through `$0204` |
| Status 5 | – | `$56-$5D`; `A X Y P` at `$59-$5C` |

Macintosh formats: `$0062` interleave (`$04` UniDisk, `$02` Macintosh),
`$0063` sides (`$80` double, `$00` single).

### 10.2 From the study of the firmware

| Address | Role | Used by |
|---------|------|---------|
| `$E79C` | main loop | async STOP returns here |
| `$EA1D` | receive packet | async loop |
| `$EAF0` | read byte with timeout | async loop |
| `$EB08` | send response | custom commands, async loop |
| `$E825` | command dispatcher (`$0087` target) | custom-command handlers |
| `$E916` | READ/WRITE common handler | 512-byte channel |
| `$E203` | ReadData (`$0075` target) | read hook |
| `$F0CF` | de-nibblize | read hook |
| `$E931/$E932` | resume point after read | read hook stack fix |
| `$EF03` | WriteData (`$0078` target) | write hook |
| `$EF9E` | nibblizer (~5000 cycles) | evaluated, not used |
| `$ED0F` | Control 5, Execute | all payloads |
| `$ED31`, `$ED38` | Control 7, Control 6 | all payloads |
| `$ED01` | common receive-data entry | – |
| `$ED46`, `$ED96` | Status, Status 5 | results |

| Zero page | Meaning |
|-----------|---------|
| `$4C` | command code |
| `$50` | first parameter byte (custom sub-code) |
| `$13` | drive index for the response |
| `$5E` | response status (`$80` = OK) |
| `$3F/$40` | response length |
| `$25/$26` | response data pointer |
| `$64/$65` | download address |
| `$0088/$0089` | dispatch hook target |

| I/O | Meaning |
|-----|---------|
| `$0A0C`–`$0A0F` | IWM status, data, handshake, control; `$0A0E` bit 7 = host bus enable (level) |
| `$0800` | Gate Array; read bit 4 = last drive on chain |
| `$0801` | Gate Array sensing |
| `$0802` | Gate Array motor, eject, head |

### 10.3 From tests on the real drive

| Finding | Consequence |
|---------|-------------|
| RAM mirror, GCR areas, async-safe areas | chapter 6 |
| ~100 cycles before WriteData safe, ~370 corrupt silently | no processing on the write path |
| Status byte `$F8` online, `$FC` write-protected, `$E8` no disk | menu messages |
| DIB type `$01`/subtype `$00` = UniDisk 3.5, `$C0` = Apple 3.5 Drive | custom commands sent only to UniDisks |
| ProDOS maps units 3–4 to slot 2 | maximum 4 drives under ProDOS 8 |
| Equal response time at every chain position | even work split |
| Applesoft overwrites `$F8/$F9`; `BLOAD` overwrites `$06/$07`, `$F0/$F1` | SPKERN reloads its pointers |

### 10.4 Project entry points

**SPKERN** (`$6000`)

| Address | Entry | Function |
|---------|-------|----------|
| `$6000` | SP_INIT | find the Protocol Converter |
| `$6003` | SP_DISPATCH | SmartPort call |
| `$6006` | SP_INITDEV | eject, set download address `$0505` |
| `$6009` | SP_READREG | Status 5 into the unit buffer |
| `$600C` | SP_SCAN | enumerate units 1–7 |
| `$600F` | SP_DIB | DIB into `$6150` |
| `$6012` | SP_WPCHK | write-protect check |
| `$610A`/`$610B` | data | unit count / current unit |
| `$610C-$610F` | data | last `A X Y P` |
| `$6110 + 9·(n−1)` | data | result buffer of unit *n* |

**Payload vector** (UNIDEMO 2)

| Address | Entry |
|---------|-------|
| `$0505` | Install (hook `$0087`) |
| `$0508` | Restore |
| `$050B` | SetParams (`A X Y` via Execute) |
| `$050E` | self-test (some payloads) |

**Async protocol**

| Command | Meaning | Answer |
|---------|---------|--------|
| `$06` (firmware mode) | signature test | 4 bytes |
| `$07` (firmware mode) | enter async loop | `$A5` |
| `$07` + angle/chunk | start a computation | `$A5` |
| `$06` (async mode) | read the slice, re-arm | up to 512 bytes |
| `$07` + `$FF` | stop, back to main loop | `$5B` |

---

## 11. Summary

| Discovery | Firmware element | Feature |
|-----------|------------------|---------|
| Code can be downloaded and run | Control 6/7/5 | everything |
| Registers readable after Execute | Status 5, `$56-$5D` | MDump, classic co-processor |
| RAM persists until power-off | – | two binaries, auto-init, auto-rearm |
| Free page 5 and `$C0-$FF` | memory map | every payload |
| Disk routines go through RAM vectors | hook table `$0072-$0087` | all hooks |
| READ and WRITE share one handler | `$0075`/`$0078` | 512-byte channel |
| Marks in zero page | `$008E-$00A1` | UCPE |
| Interleave and sides in zero page | `$0062`/`$0063` | Macintosh disks |
| Dispatch through RAM, `$06`/`$07` unused | hook `$0087` | custom commands |
| Bus enable is a level | IWM handshake | asynchronous, multi-drive |
| ~100-cycle margin before data field | WriteData timing | processing on the read side |
| IIc blocks on unanswered commands | Protocol Converter retries | slices, "ready?" |

## 12. Lessons learned

- **Latency, not CPU speed, sets the limit.** A round trip costs 12–16 ms;
  the drive pays off only with batched or background work.
- **Keep code and data resident.** Send the payload once and only operands
  afterwards; for floating point this also avoids repeated rounding.
- **Extend the firmware through its vectors.** Hooks, the dispatcher and the
  Execute gate let the firmware keep disk timing and bus protocol while the
  payload adds only new behaviour.
- **Respect the disk's real-time path.** About 100 cycles are available
  around a data field; processing belongs before a WRITE or after a READ.
- **Balance multi-drive work by cost, not by size.** The slowest drive sets
  the frame rate.

## 13. The files of the original project

Everything in `AppleII/` dates from 2014–2017 (the folder layout and file
extensions were reorganized in 2020). Most folders hold successive attempts
at the same goal; the later files supersede the earlier ones, and all are
kept as a record of the work. Each `.S` is a Merlin source with its `_Output.txt` listing,
and the `.bas` files are the Applesoft drivers.

| Folder | Files | Purpose and status |
|--------|-------|--------------------|
| `Memory-dump` | `Uniprox.S`, `Uniproz.S`, `UNIPROX.bas` | 11-byte dump payload at `$0505`; `Uniprox` reads the upper part of the drive's address space, `Uniproz` the zero page. Published as MDump. |
| `Integer-adc-1-Byte` | `Unicalc.S`, `UNIFUN.bas` | 1-byte add. Operands in X/Y, result through Status 5 (DEMO1). |
| `Integer-adc-2-Byte` | `Unidrive2.S`, `UNIFUN2.bas`, `SUMN.bas` | 2-byte add; operands patched into the payload before download (DEMO1). |
| | `UnidriveU.S` | **Experiment:** the same payload downloaded and executed at `$0A10`, in the unimplemented area between IWM and ROM. Result: no memory or register answers there, which confirmed the address map of chapter 6. |
| `N-integer-adc-2-Byte` | `Unidrive3.S`, `SUM1N.bas`, `UNIDFUN3.bas` | sum 1..N in a drive-side loop (DEMO1). |
| `FP-ADD` | `Unidrive4.S` | first FP payload: the 6502 FP routines with the add driver, loaded at `$8000` on the Apple side (DEMO2). |
| `FP-converter` | `BtoFAC.S`, `FACtoB.S`, `BtoFAC2.S`, `FACtoB2.S`, `Conv.S`, `Conv3.S`, `Conv3p.S` | the converter series of chapter 4: first the half-converters (`BtoFAC`, `FACtoB`) and their second versions at `$0300` with revised sign and shift handling, then the combined `Conv`, `Conv3` and the final `Conv3p`. |
| `FP-operations` | `Unidrive4.S`, `UnidirveG.S`, `Unidrive4p.S`, `Unidrive4p2.S`, `UniFP2.S`, `Conv3p.S`, `PARABOLA.bas`, `SQUAREN.bas`, `UNI4.bas` | FP square and parabola. `UnidirveG.S` is a copy of `Unidrive4.S`; `UniFP2.S` and `UNI4.bas` are an early variant with the payload and the converter loaded in the Apple's page 3 (`CALL 768`, `821`, `841`); `Unidrive4p`/`4p2` are the final two-binary pair. |
| `FP-MUL` | `Unidrive4p.S`, `Unidrive4p2.S`, `Conv3p.S`, `UNI5.bas`, `unix.bas` | the two-binary multiply and the parabola loop (`UNI5.bas`). Same sources as in `FP-operations`. |
| `FP-MUL-new` | `UniFP1.S`, `UniFP2.S`, `Conv3p.S`, `UNIMULG.bas`, `unix.bas` | 2017 rework: the result is left in Apple zero page (`$1D/$1E`, read with `PEEK`) instead of a 3-byte return call, and the operand addresses were moved. |
| `FP-f(x)` | `FPMain.S`, `FPConv.S`, `FPData.S`, `UNI5.bas`, `unix.bas` | **Experiment:** the same engine split into three files (main, converter, data) so that `f(x)` could be changed by replacing only the data part. Not carried forward: the two-binary pair of `FP-MUL` was kept. |
| root | `Chksum.S` | **Debug tool:** XOR checksum of a payload, used in March 2015 while debugging a payload. |
| `src` | `TESTBIN.s`, `TESTBAS` | test copy of the 1-byte add (a test folder with its own README). |
| `Build` | `MDump.po`, `DEMO1.dsk`, `DEMO2.dsk` | the published disk images. |

### Transcendental functions: an experiment

The 1976 routines include the natural logarithm (`LOG`), the base-10
logarithm (`LOG10`) and the exponential (`EXP`). They were brought into the
drive in 2026 as an experiment:

- The routines are used as published, with the author's erratum for
  arguments below 1, and two safety changes: a drive-side `BRK` would hang the
  SmartPort chain, so `LOG` of a non-positive number returns 0 and `EXP`
  overflow returns without changing the result.
- Code, `LOG` and `EXP` do not fit together in the roughly 760 bytes of one
  payload, so each lives in its own **overlay**, swapped at run time with
  Restore → Download → Install. The 7 (`LOG`) or 6 (`EXP`) polynomial
  constants travel with the argument in the same transfer and are read from
  `$0304-$031F`.
- On the real IIc with three drives, `LOG(2)`, `LOG(0.5)`, `LOG10(100)`,
  `EXP(1)` and `EXP(-1)` matched the reference values bit for bit, including
  the overlay swap. A variant kept `LOG` on one drive and `EXP` on another, with
  no download between operations.

The experiment is not part of the published disks.

## Where to find everything

| What | Where |
|------|-------|
| MDump, DEMO1, DEMO2 | release `demo-v1.0`; `AppleII/Memory-dump`, `AppleII/Integer-*`, `AppleII/FP-*` |
| UNIDEMO | release `unidemo-v1.1`; `AppleII/UNIDEMO/` |
| Mac Image Writer | `AppleII/UNIDEMO/mac-image-writer-macos/` |
| UNIDEMO 2 | release `unidemo-v2.0`; `AppleII/UNIDEMO2/` |

## References

1. Apple Computer, *Apple IIGS Firmware Reference*, Addison-Wesley, 1987.
2. Apple Computer, *Apple II Technical Notes — UniDisk 3.5*, #1–#5.
3. Apple Computer, *Apple IIc Programmer's Guide to the 3.5 ROM*.
4. Apple Computer, *Apple IIc Technical Reference Manual*, Addison-Wesley.
5. Apple Computer, *UniDisk 3.5 schematic*.
6. R. Rankin and S. Wozniak, "Floating Point Routines for the 6502",
   *Dr. Dobb's Journal*, August 1976.
7. Apple Computer, *Apple UniDisk 3.5 Owner's Manual*.

## Acknowledgements

Thanks to the Apple II community for its documentation, answers and projects.

## License

Project, sources and demo disks: Riccardo Greco, 2013–2026, GNU GPL v3
(`SPDX-License-Identifier: GPL-3.0-or-later`). The text and images of this
page are released under the same license. The firmware was studied only to make
programs work with the drive; no part of it is published.
