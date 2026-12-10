# System Integration — SWD


Goal is **host-visible integration only** (LiteX SoC, OpenOCD, GDB). Target-side SWD
RTL (`SwdPhy` / `SwdDp` / `SwdDmiGateway`) is Phase **2A–2C** and is not re-defined here.

---

**Code repositories**

| Piece | Where | Status |
| --- | --- | --- |
| SWD DTM (`DebugTransportModuleSwd`) + `DebugModuleFiber.withSwdTransport()` | SpinalHDL [#1956](https://github.com/SpinalHDL/SpinalHDL/pull/1956) | merged 2026-09-08 |
| `spinal.lib.com.swd` split (`Swd` / `SwdPhy` / `SwdDp`) | SpinalHDL [#1966](https://github.com/SpinalHDL/SpinalHDL/pull/1966) | merged 2026-09-19 |
| VexRiscv SMP cluster `--swd` | VexRiscv [#483](https://github.com/SpinalHDL/VexRiscv/pull/483), [#499](https://github.com/SpinalHDL/VexRiscv/pull/499) | merged 2026-09-08 / 09-19 |
| VexiiRiscv LiteX SoC `--with-swd` + MicroSoc `--swd` | VexiiRiscv [#184](https://github.com/SpinalHDL/VexiiRiscv/pull/184) | merged 2026-09-23 |
| VexiiRiscv CPU-embedded debug plugin (`EmbeddedRiscvJtag`) over SWD, `--debug-swd` | VexiiRiscv [#188](https://github.com/SpinalHDL/VexiiRiscv/pull/188) | merged 2026-09-28 (`19b41a7`) |
| VexRiscv CPU-embedded debug plugin (`EmbeddedRiscvJtag`) over SWD | VexRiscv [#500](https://github.com/SpinalHDL/VexRiscv/pull/500) | merged 2026-09-27 (`aefc0e0`) |
| `DebugModule` hart selection: nonexistent-hart commands, `ackhavereset`, `dmstatus` `all*` | SpinalHDL [#1972](https://github.com/SpinalHDL/SpinalHDL/pull/1972) | merged 2026-10-06 (`58837d37` on `dev`; PR head `2952ac3ec`). See [dm.md](dm.md) |
| `DebugModule` System Bus Access: `sbautoincrement`, `sbdata0` after writes, bus and alignment errors, `sbaddress0` writes while `sberror` is set, `sbbusyerror` on reads | SpinalHDL [#1977](https://github.com/SpinalHDL/SpinalHDL/pull/1977) | merged 2026-10-13 (`8ae0019178ba` on `dev`; PR head `cd6ad5eb5`). See [dm.md](dm.md) |
| ElemRV / nafarr: `DebugTransport` (`Jtag` default / `Swd`) on the VexiiRiscv `realtime` and `performance` presets | elements-nafarr [#72](https://github.com/aesc-silicon/elements-nafarr/pull/72) | merged 2026-09-29 (`54406843`). VexiiRiscv pin `19b41a7` is [#74](https://github.com/aesc-silicon/elements-nafarr/pull/74) (`b7a1257`) |
| ElemRV / zibal: `debugTransport` on the Hydrogen / Carbon / Nitrogen platforms → `io_plat.jtag` or `io_plat.swd` | elements-zibal [#62](https://github.com/aesc-silicon/elements-zibal/pull/62) | merged 2026-10-01 (`754cba41`, head `d78489b`). `main` is `d5f004ff`, which also adds the option on Oxygen, Phosphorus, and Sulfur (`d7c7b09`) |
| pythondata-cpu-vexriscv_smp submodule pins (SpinalHDL `90b7d8eee`, VexRiscv `aefc0e0`) | litex-hub [#11](https://github.com/litex-hub/pythondata-cpu-vexriscv_smp/pull/11) | merged 2026-10-09 (`d1eff1f`, head `d3ce12e`). Those gitlinks are unchanged on current `master` (`c24439b`). The pin includes neither #502 nor SpinalHDL#1972/#1977 |
| LiteX SMP generator enables `CounterPlugin` so `utime` is driven | VexRiscv [#502](https://github.com/SpinalHDL/VexRiscv/pull/502) | merged 2026-10-13 (`03dc61d` on `dev`; PR head `5f3c9872`). Not yet in the pythondata VexRiscv gitlink (`aefc0e07`) |
| `Ram_1w_1rs` accepts `rdLatency` and `rd_dataEn` | pythondata-cpu-vexriscv_smp [#12](https://github.com/litex-hub/pythondata-cpu-vexriscv_smp/pull/12) | merged 2026-10-12 (`c24439b`, current `master`; PR head `0398c87`) |
| JTAG on Xilinx USER chains (`add_cpu_jtag_debug`, `--with-cpu-jtag-debug`) | LiteX [#2572](https://github.com/enjoy-digital/litex/pull/2572) + linux-on-litex-vexriscv [#459](https://github.com/litex-hub/linux-on-litex-vexriscv/pull/459) | merged 2026-09-10 |
| LiteX: `--with-swd-debug` for `vexriscv_smp` (`VexRiscvSMP.with_swd`, `add_swd()`), `swdremote` sim module, `litex_sim --with-swdremote` | LiteX [#2669](https://github.com/enjoy-digital/litex/pull/2669) — `disdi:vexriscv-smp-swd` | merged 2026-10-12 (`9e76f9ae0`, head `e0ace9f19`). `litex_repos.py` still pins pythondata-cpu-vexriscv_smp to `217d23d`. The pin can move once a pythondata commit gitlinks VexRiscv at #502 (`03dc61d`); `c24439b` still leaves `utime` undriven |
| LiteX: `--with-swd-debug` for `vexiiriscv` (`add_swd()`, recommended revision `0dc189e1`) | LiteX [#2839](https://github.com/enjoy-digital/litex/pull/2839) — `disdi:vexiiriscv-swd` | open 2026-12-10 (head `db38c03c9` on `210fd9608`). Same wiring as local `383308bb4`. Recommended revision moves `235753e` → `0dc189e1` ([#184](https://github.com/SpinalHDL/VexiiRiscv/pull/184) and [#188](https://github.com/SpinalHDL/VexiiRiscv/pull/188)). CI `build (4)` fails `test_cpu[vexiiriscv]`: that pin's `TestbenchServer.scala` imports `UnixDomainSocketAddress` (since `85087b35`) and the job is Java 11. The other five jobs passed. |
| linux-on-litex-vexriscv: SWD pads on Arty Pmod JB (`add_cpu_swd_debug`) | linux-on-litex-vexriscv [#469](https://github.com/litex-hub/linux-on-litex-vexriscv/pull/469) — `disdi:swd-arty` | open since 2026-10-11 (head `aff2e62`, one commit, mergeable). CI has not run (`action_required`). Hardware-verified on the Arty A7-35T and A7-100T. `VexRiscvSMP.with_swd` is on LiteX master since #2669 |
| OpenOCD (Vexriscv fork) | <https://github.com/disdi/openocd/tree/vexriscv-gateway> | branch; Gerrit [9786](https://review.openocd.org/c/openocd/+/9786) + gateway backend |
| Black Magic Debug: DMI gateway AP support (no OpenOCD) | blackmagic [#2322](https://codeberg.org/blackmagic-debug/blackmagic/pulls/2322) — `disdi:feature/riscv-swd-dmi-gateway` | merged 2026-10-02 (`c8e59464` on `main`) — see [Black Magic Probe](#black-magic-probe-no-openocd) |


**OpenOCD (host ONLY)** — :

| Lane | Build | Role |
| --- | --- | --- |
| raw-AP smoke | OpenOCD **master** (stock OK for SWD `remote_bitbang`) | DPIDR + `dap apreg` → `dmstatus`; **no** GDB |
| **Vexriscv fork** (`riscv` + GDB) | [disdi/openocd `vexriscv-gateway`](https://github.com/disdi/openocd/tree/vexriscv-gateway) — OpenOCD **master** + [Gerrit 9786](https://review.openocd.org/c/openocd/+/9786) + designer-AP / VexRiscv DTM backend | examine + halt/resume/regs + GDB :3333 |

Stock master is enough for smoke. Full `riscv` attach needs the published
[`vexriscv-gateway`](https://github.com/disdi/openocd/tree/vexriscv-gateway) branch:
9786 (DTM + Mem-AP DMI backend), two fixes to 9786 itself, and a second **designer-AP /
VexRiscv gateway** backend for the Phase 2C `DMI_ADDR` / `DMI_DATA` map. No RTL change.

Upstream’s stock `riscv` target **rejects `-dap`** at argument parsing, so Tcl-only
`dap apreg` helpers cannot drive a GDB session — that is why the 9786 + gateway path exists.

---

The operator workflows are on their own pages:

- [Simulation (Verilator)](./sys_int_sim.md)
- [Hardware (Arty)](./sys_int_arty.md)

## VexiiRiscv over SWD

The same SWD transport and `DebugModule` now also serve **VexiiRiscv**
[VexiiRiscv#184](https://github.com/SpinalHDL/VexiiRiscv/pull/184). No new
transport RTL was needed. VexiiRiscv builds its debug logic from SpinalHDL's
`DebugModuleSocFiber`, and the SWD DTM is added in that fiber's body with
`dm.withSwdTransport()`. `SwdPhy` / `SwdDp` / `SwdPhyDp` in the generated netlist are
byte-identical to the VexRiscv SMP cluster's, so everything on the host side (probe, OpenOCD fork,
configs) is reused unchanged. The SWD transport is the same SpinalHDL code in both CPUs, and the generated Verilog confirms it.


| SoC | Option | Top-level ports |
| --- | --- | --- |
| LiteX SoC (`vexiiriscv.soc.litex.SocGen`) | `--with-swd` | `debug_swd_swd_swclk`, `debug_swd_swd_swdio_{read,write,writeEnable}` |
| MicroSoc (`vexiiriscv.soc.micro.MicroSocGen`) | `--jtag-tap=false --swd=true` | `socCtrl_debugModule_swd_swd_*` |

- One DTM at a time (RISC-V Debug Spec Ch. 6): `--with-swd` together with `--with-jtag-tap` /
  `--with-jtag-instruction` is refused at elaboration.
- SWDIO is three wires (`read` / `write` / `writeEnable`); the tristate belongs to the integrator.
- A `--with-jtag-tap` netlist is unchanged by #184.

**LiteX `cpu/vexiiriscv`.** `--with-swd-debug` is [LiteX#2839](https://github.com/enjoy-digital/litex/pull/2839) (`disdi:vexiiriscv-swd`, head `db38c03c9`, opened 2026-12-10 on `master` `210fd9608`). The wiring matches local `383308bb4` (`swd-on-master`, 2026-10-12; the same change as `0d319d515` on `swd`, 2026-09-20): it forwards `--with-swd` to `SocGen`, binds `debug_swd_swd_swclk` and `debug_swd_swd_swdio_{read,write,writeEnable}` to `swd_clk` / `swdio_i` / `swdio_o` / `swdio_oe`, adds `add_swd()`, and wires `debugReset` and the `ndmreset` SoC reset for SWD as well as JTAG. It is refused together with `--with-jtag-tap` / `--with-jtag-instruction`. The recommended revision moves from `235753e` to `0dc189e1`, which contains [#184](https://github.com/SpinalHDL/VexiiRiscv/pull/184) and [#188](https://github.com/SpinalHDL/VexiiRiscv/pull/188). `235753e` has no `--with-swd`. The local commit was sim-checked (RV32 `linux`, 1 hart) and is what the Arty results below were built with.

### Hardware results

Same MCU-Link, wiring and OpenOCD fork as the VexRiscv lane above.

| Configuration | Board | Build | Result |
| --- | --- | --- | --- |
| RV32 `linux` (RV32IMA + S/U), 1 hart | Arty A7-35T, 100 MHz | WNS 0.233 ns, 41.6 % LUT | DPIDR `0x0ba11aab`, AP_IDR `0x74726976`, `misa=0x40141101`; halt / step / resume; GDB `load` (67 KB/s), `break main` / `help`, `stepi`, `bt` |
| RV64 `debian` (RV64IMAFDC + S/U), 1 hart | Arty A7-35T, 100 MHz | WNS 0.131 ns, 75 % LUT / 86 % BRAM | `XLEN=64`, `misa=0x800000000014112d`; halt / step / resume; GDB (`set arch riscv:rv64`): `load`, breakpoints, 64-bit register write / read-back, FPU registers (`fcsr`, `ft0`), `bt` |
| RV64 `debian`, **2 harts** | **Arty A7-100T, 80 MHz** | WNS 0.532 ns, 44 % LUT | both harts on one DTM; **independent** halt / step / resume per hart; GDB sees one thread per hart |

Two harts of the RV64 variant do not fit the A7-35T (estimated ~128 % LUT, ~126 % BRAM), hence A7-100T at 80 MHz is used which meets timing.

Log lines that are expected on VexiiRiscv:

- `Found 0 triggers` — LiteX's default VexiiRiscv configuration has no hardware triggers (same
  over JTAG); software breakpoints in RAM work.
- `Failed to read memory (addr=0x3ffffffc)` — GDB peeks at the word before `_start`, which is
  unmapped; the DM correctly reports the bus error.
- `Core N could not be made part of halt group 1` (two harts) — this DM implements no halt
  groups, which the spec allows; OpenOCD halts the harts one after the other.

### Two harts: OpenOCD configuration

One `riscv` target per hart, all on the **same** DTM (DMI is shared by every hart behind the DM;
the hart is chosen by `-coreid`, i.e. `hartsel`). Source it in place of
`vexriscv_swd_riscv_master.cfg`, after `openocd_arty_swd.cfg` and `vexriscv_swd.cfg`.

For GDB, one thread per hart:

```tcl
dtm create vexriscv.dtm -type vexriscv-gateway -dap vexriscv.dap -ap-num 0

target create vexriscv.rv0 riscv -dtm vexriscv.dtm -coreid 0 -rtos hwthread
target create vexriscv.rv1 riscv -dtm vexriscv.dtm -coreid 1 -rtos hwthread
target smp vexriscv.rv0 vexriscv.rv1

riscv set_command_timeout_sec 120
vexriscv.rv0 configure -event gdb-attach halt
```

```gdb
set arch riscv:rv64
target extended-remote localhost:3333
info threads
#  * 1  Thread 1 "vexriscv.rv0" ...
#    2  Thread 2 "vexriscv.rv1" ... 0x00000000000000a4 in ?? ()
thread 2
p/x $mhartid        # 0x1
```

For independent per-hart control, drop `-rtos hwthread` and `target smp`, then select a hart with
`targets vexriscv.rv0` / `targets vexriscv.rv1`. Halting hart 1 leaves hart 0 running
(`vexriscv.rv0 curstate` → `running`, `vexriscv.rv1 curstate` → `halted`), and each hart steps and
resumes on its own.

---

### DMI gateway vs Mem-AP (the RP2350 approach)

The closest production precedent is the Raspberry Pi **RP2350**: SWD pins, an ARM SW-DP, and a
RISC-V Debug Module behind it
([RP2350 datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) §3.5, §3.8).
Both designs are the same up to one layer. They differ only in the **access port** between the DP
and the DM:

| | RP2350 | This design (VexRiscv / VexiiRiscv) |
| --- | --- | --- |
| AP type | standard CoreSight **APB Mem-AP**, at `0x0a000` in the debug address space | custom 4-register **designer AP** — `AP_IDR` / `DMI_ADDR` / `DMI_DATA` / `POSTED_READ` ([Phase 2C](./Phase2C.md)) |
| Reaching DM register `n` | memory-mapped at `n × 4`: write the address to `TAR`, then access `DRW` (or `BD0`–`BD3`) | write `n` to `DMI_ADDR`, then read / write `DMI_DATA` |
| SWD packets per DM access | 1–4, depending on the access pattern | 1–2, depending on the access pattern |
| DP architecture | ADIv6 (`SELECT` holds the AP base address) | ADIv5 (`APSEL` field) |
| DP state at power-up | Dormant (needs the selection-alert wake-up sequence) | active |
| Standing in the RISC-V Debug Spec | **custom DTM** (Ch. 6) | **custom DTM** (Ch. 6) — the same |

**Why this design keeps the gateway.** What a Mem-AP would buy is abillity to speak Mem-AP lingo from ARM world which on the wire it is not cheap.

#### Speed

Both designs are an **address register plus a data register** — `TAR` + `DRW` on a Mem-AP, `DMI_ADDR` + `DMI_DATA` on the gateway However, the real difference is the Mem-AP's **banked window**. Host side tooling like OpenOCD's Mem-AP layer  reads through `BD0`–`BD3`: `TAR` is set to a 16-byte-aligned address, and the four words of that window are then reached without touching `TAR` again. But `BD0`–`BD3` sit in a different AP register bank from `TAR`, so moving to a new window costs a DP `SELECT` write, the `TAR` write, and a `SELECT` write back. 

The gateway keeps all its registers in bank 0 and never writes `SELECT`.

This is explained below for SWD packets per DM access for both the two backends:

| Access | Gateway | Mem-AP (`BD` path) |
| --- | --- | --- |
| Same register as the previous access | 1 | 1 |
| Another register in the same 4-register window | 2 | **1** |
| Register in a different window | **2** | 4 (`SELECT` + `TAR` + `SELECT` + `BD`) |
| End of a batch that read something | + 1 (`RDBUFF`) | + 1 (`RDBUFF`) |

Also RISC-V DM's registers cluster in those windows — `dmcontrol` / `dmstatus`, `abstractcs` /
`command`, and `data0`–`data3` each share one — so for real operations:

| Operation | Gateway | Mem-AP |
| --- | --- | --- |
| Halt: write `dmcontrol`, poll `dmstatus` N times | 2 + 2 + (N − 1) | 4 + N |
| Read a GPR, RV32: write `command`, poll `abstractcs`, read `data0` | 7 | 10 |
| Read a GPR, RV64: also read `data1` | 9 | 11 |
| Poll the same register | 1 each | 1 each |

So on the wire. the gateway is a few packets ahead.

#### Area

In **area** the gateway is clearly smaller. Its AP is a 7-bit address register plus one
DebugBus request path; the whole SWD DTM (PHY, DP, gateway, clock crossing) is 216 LUTs on an
Artix-7. The SWD DTM breaks down as:

| Part of `DebugTransportModuleSwd` | LUTs | FFs | Also needed with a Mem-AP? |
| --- | --- | --- | --- |
| `SwdPhy` — wire protocol | 95 | 130 | yes, same DP |
| `SwdDp` — DP registers | 25 | 50 | yes |
| Response clock crossing (`FlowCCByToggle`) | 34 | 70 | yes — any AP needs a crossing to the DM (Hazard3 uses an async APB bridge) |
| **Gateway AP + command clock crossing** | **60** | **115** | **no — this is the part a Mem-AP would replace** |
| Total | 216 | 409 | |

So the gateway costs at most 60 LUTs / 115 FFs, and part of that is the command-side clock crossing
a Mem-AP would need too. A Mem-AP in its place needs at least a 32-bit `TAR`, a `CSW` register
(access size, auto-increment, protection), the banked `BD` decode, an address incrementer and an
APB manager — roughly 100–150 LUTs by estimate (not synthesised).

#### Context - Mixed Architecture vs Pure RISC-V

RP2350 is a dual-architecture part: each core
slot holds an Arm Cortex-M33 and a Hazard3, selected at boot. Its debug complex is Arm CoreSight
around **one** SW-DP, with two AHB5 Mem-APs (debug address space `0x02000` / `0x04000`) for the two
Cortex-M33s, the APB Mem-AP at `0x0a000` for the RISC-V DM, and RP-AP for chip-level control
([datasheet](https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf) §3.5.2–3.5.3, Figure
6). The SW-DP and the Mem-AP infrastructure are there for the Arm cores anyway. And the Hazard3 DM
already exposes a byte-addressed APB port, as shown above. Connecting it through one more APB
Mem-AP therefore costs almost nothing extra, needs no new transport RTL, and makes the RISC-V
cores reachable through the same port, the same way, as the Arm ones.

This design starts from the opposite position: there is no Arm debug IP to reuse. The SW-DP is
written from scratch in SpinalHDL, and the SpinalHDL DM exposes a word-addressed `DebugBus(7)`, not
APB. Building a Mem-AP would add a CoreSight-shaped register set and an APB manager only to reach a
DM that doesn't speak APB; the gateway reaches `DebugBus` directly. The one thing the Mem-AP shape
would buy is support in tools that only speak Mem-AP — and that is a host-side problem, solved here
by the `vexriscv-gateway` OpenOCD backend without touching the RTL.

| | Mem-AP fits when | Gateway fits when |
| --- | --- | --- |
| Debug IP already on chip | an Arm CoreSight DAP is present (e.g. for Arm cores on the same die) | the DP is your own RTL |
| DM port | APB, byte-addressed (Hazard3) | word-addressed bus (`DebugBus`) |
| Host tooling | must work with tools that only drive Mem-APs | you control the host side (OpenOCD backend) |
| Area | the AP is already paid for | the smallest AP that does the job |

#### RISC-V-only chips: why the gateway is usually the better choice

Take the Arm cores away and RP2350's main reason for a Mem-AP disappears: there is no CoreSight
debug IP on the die to reuse. For a SoC or MCU whose only processors are RISC-V, the gateway is
usually the better fit:

- **No CoreSight IP to reuse.** The SW-DP has to be built anyway (here it is SpinalHDL). A Mem-AP
  on top of it adds `TAR`, `CSW`, the banked `BD` decode and an APB manager, with no functional
  gain: the DM is the only thing behind the AP.
- **The DM has a simple word-addressed port.** SpinalHDL's `DebugModule` speaks `DebugBus(7)`;
  the gateway connects to it directly, whereas a Mem-AP would first need an APB front end on the
  DM.
- **It is the smaller AP,** and on the wire it is even or slightly ahead (see the tables above) —
  by tens of LUTs and a few packets per operation, so a tie-breaker rather than the main reason.

---

## CPU-embedded debug plugin (`EmbeddedRiscvJtag`) over SWD

Both CPUs also have a plugin, `EmbeddedRiscvJtag`, that builds the Debug Module and its transport
**inside a single-hart CPU**. It is meant for small SoCs that instantiate the CPU directly. Examples are
VexiiRiscv's standalone `Generate` (`--debug-jtag-*`), VexRiscv's `GenFullWithOfficialRiscvDebug` and
`Briey`, and third-party SoCs such as aesc-silicon's nafarr / ElemRV. The plugin's SWD mode reuses
the same `DebugTransportModuleSwd` as the SMP cluster and the SoC-level debug fiber:

| PR | Option | Hardware check |
| --- | --- | --- |
| VexiiRiscv [#188](https://github.com/SpinalHDL/VexiiRiscv/pull/188) — merged 2026-09-28 (`19b41a7`) | `withSwd` on the plugin, `--debug-swd` | Arty A7-100T, RV32, Black Magic Probe: load, software and single-step lane identical to the MCU-Link values |
| VexRiscv [#500](https://github.com/SpinalHDL/VexRiscv/pull/500) — merged 2026-09-27 (`aefc0e0`) | `withSwd` on the plugin | Arty A7-35T, LiteX "standard" core + official debug: MCU-Link (65 KB/s load, software + hardware breakpoints, `ndmreset`) and Black Magic Probe, identical results |

On both merges the existing JTAG configurations generate netlists identical to `dev`, and the SWD blocks are
byte-identical to the SMP cluster's. The host side (probe, OpenOCD fork, configs) is unchanged. The plugin
supports one hart; multi-hart designs use the SoC-level paths above.

### ElemRV

[elements-nafarr#72](https://github.com/aesc-silicon/elements-nafarr/pull/72)  adds SWD debug transport to ElemRV using EmbeddedRiscvJtag.

[elements-zibal#62](https://github.com/aesc-silicon/elements-zibal/pull/62), merged 2026-10-01 (`754cba41`), passes it through the zibal platforms: a board sets `debugTransport = DebugTransport.Swd` in `Hydrogen.Parameter` (or Carbon / Nitrogen) and wires two pads, `swclk` and `swdio`, instead of four JTAG pads. `main` (`d5f004ff`) also adds that option on Oxygen, Phosphorus, and Sulfur.

---

## Black Magic Probe (OpenOCD alternative)

A [Black Magic Probe](https://black-magic.org/) (BMP) runs the GDB server **on the probe**: GDB
connects straight to its USB serial port, with no OpenOCD in between. Stock BMP firmware reads
this design's SW-DP but cannot use the DMI gateway AP. Support landed in
**blackmagic [#2322](https://codeberg.org/blackmagic-debug/blackmagic/pulls/2322)**,
merged 2026-10-02 as `c8e59464`
(`riscv_adi_dtm: support the SpinalHDL SWD "DMI gateway" AP`). No RTL change was needed.

### Wiring (BMP v2.3, same Arty Pmod JB harness)

| BMP 10-pin | Signal | Arty |
| --- | --- | --- |
| 1 | VTref (sets the probe's I/O level) | JB12 (3.3 V) |
| 2 | SWDIO | JB7 |
| 4 | SWCLK | JB3 |
| 3 / 5 / 9 | GND | JB11, plus the second ground JP2.3 → JB5 |

### Hardware results

| Board / image | Result |
| --- | --- |
| **Arty A7-35T**, VexRiscv SMP (RV32IMA), golden image | `rv32ima (exts 00141101)`. `load demo.elf` (6552 B), `break main` `0x4000069c`, `stepi` → `0x400006b0`, `break help` `0x40000644`, `bt` `#0 help` / `#1 0x400006cc main` — **identical to the OpenOCD + MCU-Link lane**; `compare-sections` matches |
| **Arty A7-100T**, VexiiRiscv RV64 × 2 harts | DM v0.13, **both harts** found as two targets; attach, registers, single step, resume/halt per hart |


### Use

```sh
# Probe firmware (BMP v2.x), from blackmagic main (#2322 is c8e59464):
meson setup build-fw --cross-file cross-file/bmp-v1-v2-riscv.ini && ninja -C build-fw
dfu-util -d 1d50:6018,:6017 -s 0x08002000:leave -D build-fw/blackmagic_bmp_v1_v2_firmware.bin

# GDB, straight to the probe (no OpenOCD):
riscv64-unknown-elf-gdb -ex 'set arch riscv:rv32' -ex 'set mem inaccessible-by-default off' \
  -ex 'target extended-remote /dev/ttyACM0' -ex 'monitor swdp_scan' -ex 'attach 1' demo/demo.elf
(gdb) load
(gdb) break main
(gdb) continue
```
