# Hardware based workflow using Arty

Part of [Phase 3](./sys_int.md). The repository table and the OpenOCD lanes stay on that page.

Reference manual: <https://digilent.com/reference/programmable-logic/arty-a7/reference-manual>


| | |
| --- | --- |
| Device | `xc7a35ticsg324-1L` (`a7-35` variant) |
| System clock | `clk100`, 100 MHz |
| USB | On-board FTDI FT2232HQ — **USB-JTAG (programming) + USB-UART (console)** on one cable |
| Programmer | OpenOCD via `openocd_xc7_ft2232.cfg` + `bscan_spi_xc7a35t.bit` |
| PMOD connectors | JA/JB/JC/JD → `pmoda`/`pmodb`/`pmodc`/`pmodd` |
| SWD probe | External CMSIS-DAP (MCU-Link) on **Pmod JB** — not the on-board FTDI |


## JTAG on Arty — end-to-end workflow

Official stack only (`--with-privileged-debug`).

`--with-privileged-debug` alone is **not enough** on hardware. Without `--jtag-tap` the DTM is
tunneled, and its `debugPort_*` signals need a vendor boundary-scan primitive (`BSCANE2` on a
Xilinx USER chain). That binding is now upstream as an explicit second flag,
**`--with-cpu-jtag-debug`** — LiteX [#2572](https://github.com/enjoy-digital/litex/pull/2572)
(`LiteXSoC.add_cpu_jtag_debug()`, default USER4, IR `0x23`) and linux-on-litex-vexriscv
[#459](https://github.com/litex-hub/linux-on-litex-vexriscv/pull/459). USER1 stays free for
`jtagbone`. It replaces the original
[#458](https://github.com/litex-hub/linux-on-litex-vexriscv/pull/458), which was closed unmerged;
the hardware results below were taken with #458's `BSCANE2` instance, the same USER4 / IR `0x23`
binding.

**Prerequisites**

- Arty
- OpenOCD master with standard RISC-V target
- `riscv64-unknown-elf-gdb`

**Configs**

| File | Role |
| --- | --- |
| `openocd_arty_bscan.cfg` | Fits on-board FT2232 into the Xilinx TAP |
| `openocd_arty_official.cfg` | JTAG on Arty hardware. Composes `openocd_arty_bscan.cfg` (adapter + Xilinx TAP) with `riscv_jtag_tunneled.tcl` (the `riscv` target + `use_bscan_tunnel`). |


Terminal 1 — Build and Flash on Arty

```bash
# Stock LiteX + linux-on-litex-vexriscv master (litex#2572 / linux-on-litex-vexriscv#459)
./make.py --board=arty --cpu-count=1 --with-privileged-debug --with-cpu-jtag-debug --build --load
```

Expected in OpenOCD: `Examined RISC-V core; found 1 harts` and `XLEN=32, misa=0x40141101`.

Terminal 2 — OpenOCD (after Terminal 1 is up)

```bash
openocd -f litex/litex/tools/debug/openocd_arty_official.cfg
```

Terminal 3 — GDB (after OpenOCD is ready)



```bash
riscv64-unknown-elf-gdb -ex "set arch riscv:rv32"   -ex "target extended-remote localhost:3333"   linux-on-litex-vexriscv/build/arty/software/bios/bios.elf
```

---

## SWD on Arty — end-to-end workflow

Official stack only (`--with-swd-debug`; that flag implies `--with-privileged-debug`).
One transport per bitstream — do not combine with `--jtag-tap`.

`--with-swd-debug` alone is **not enough** on hardware. Unlike JTAG (which reuses the on-board FT2232 as a tunneled TAP), SWD needs an **external CMSIS-DAP probe** and two **user I/O** pins. Pinout lives in
[`soc_linux.py`](https://github.com/disdi/linux-on-litex-vexriscv/blob/swd-arty/soc_linux.py)
(`_swd_pmod_io` / `add_cpu_swd_debug`) on
<https://github.com/disdi/linux-on-litex-vexriscv/tree/swd-arty>, proposed upstream as
linux-on-litex-vexriscv [#469](https://github.com/litex-hub/linux-on-litex-vexriscv/pull/469).
The LiteX side (`--with-swd-debug`, `VexRiscvSMP.with_swd`) landed in LiteX
[#2669](https://github.com/enjoy-digital/litex/pull/2669) (`9e76f9ae0`). #469 is still open.

**Prerequisites**

- Arty
- CMSIS-DAP probe (MCU-Link is the verified one) + jumper wires
- OpenOCD **master** for the raw-AP smoke; the **Vexriscv fork**
  ([disdi/openocd `vexriscv-gateway`](https://github.com/disdi/openocd/tree/vexriscv-gateway)) for GDB support.
- `riscv64-unknown-elf-gdb`

**Hardware connection**

Two USB cables to the host. The FTDI does **not** carry SWD.

```text
Host PC
 ├─ USB ── FT2232 (Arty J10) ── bitstream load + UART console
 └─ USB ── MCU-Link (CMSIS-DAP)
              SWCLK ──► JB3 ──► cluster swd_clk ──► SwdPhy
              SWDIO ◄─► JB7 ── IOBUF (swdio_i / o / oe)
                                 └── SwdPhy → SwdDp → DMI gateway → DebugModule
```

`--with-swd-debug` brings SWCLK / SWDIO out on **Pmod JB** (high-speed header: no 200 Ω series resistors, which matters for bidirectional SWDIO turnaround). Do **not** use JA or JD.

| Signal | LiteX pin | Pmod JB | FPGA ball | Notes |
| --- | --- | --- | --- | --- |
| **SWCLK** | `pmodb:2` | **JB3** | `D15` | Probe-driven, gated clock |
| **SWDIO** | `pmodb:4` | **JB7** | `J17` | Bidirectional; FPGA `PULLUP TRUE` (ADI) |
| **GND** | — | **JB11** | — | Common ground (required) |
| **GND (2nd)** | — | **JB5** | — | **Required** — second ground return, see below |
| **3.3 V (VTref)** | — | **JB12** | — | **Required for the MCU-Link** — see below |

Looking into the 12-pin Pmod:

```text
JB1        JB2  JB3=SWCLK  JB4   JB5=GND(2nd)  JB6=3V3
JB7=SWDIO  JB8  JB9        JB10  JB11=GND      JB12=3V3 (VTref)
```

MCU-Link 10-pin Cortex debug header → Arty:

```text
MCU-Link pin 4 (SWCLK)    → Arty JB3
MCU-Link pin 2 (SWDIO)    → Arty JB7
MCU-Link pin 3 (GND)      → Arty JB11
MCU-Link pin 5 (GND)      → Arty JB5    (second ground, required)
MCU-Link pin 1 (VTref)    → Arty JB12   (required on the MCU-Link)
```

**Configs**

| File | Role |
| --- | --- |
| `openocd_arty_swd.cfg` | CMSIS-DAP adapter. Hardware sibling of `openocd_swd_remote.cfg` — same DAP/DMI helpers, `remote_bitbang` swapped for `cmsis-dap` + `usb_bulk`. |
| `vexriscv_swd.cfg` | SW-DP + DAP + `vexriscv_dmi_read/write` + `vexriscv_swd_smoke` — **reused from sim, unchanged** |
| `vexriscv_swd_riscv_master.cfg` | Vexriscv fork: `dtm create -type vexriscv-gateway` + `riscv` + `gdb-attach halt` — **reused from sim, unchanged** |

Terminal 1 — Build and Flash on Arty

```bash
#   Needs linux-on-litex-vexriscv#469 (https://github.com/disdi/linux-on-litex-vexriscv/tree/swd-arty)
#   and LiteX#2669 (https://github.com/disdi/litex/tree/vexriscv-smp-swd)
./make.py --board=arty --cpu-count=1 --with-swd-debug --build --load
```

The first SWD build regenerates the cluster via sbt (no `_Swd` netlist ships prebuilt).
Expected name: `VexRiscvLitexSmpCluster_Cc1_…_Ood_Pd_Hb1_Swd`.

Terminal 2 — raw-AP smoke (stock master; no GDB)

```bash
openocd -s tcl \
  -f litex/litex/tools/debug/openocd_arty_swd.cfg \
  -f litex/litex/tools/debug/vexriscv_swd.cfg \
  -c init -c vexriscv_swd_smoke -c shutdown
```

Success indicators:

```text
Info : SWD DPIDR 0x0ba11aab
AP_IDR   = 0x74726976
dmstatus = 0x004c0c82 (version=2 authenticated=1 allrunning=1 allhalted=0)
PASS: SWD -> SW-DP -> DMI gateway -> DebugModule
```

`dmstatus` is bit-identical to the sim value.

Terminal 2 — `riscv` target + GDB server (Vexriscv fork: [disdi/openocd `vexriscv-gateway`](https://github.com/disdi/openocd/tree/vexriscv-gateway))

```bash
# Use the openocd binary built from:
#   https://github.com/disdi/openocd/tree/vexriscv-gateway
openocd -s tcl \
  -f litex/litex/tools/debug/openocd_arty_swd.cfg \
  -f litex/litex/tools/debug/vexriscv_swd.cfg \
  -f litex/litex/tools/debug/vexriscv_swd_riscv_master.cfg
```

Success indicators:

```text
Info : SWD DPIDR 0x0ba11aab
Info : [vexriscv.rv] Examined RISC-V core
Info : [vexriscv.rv]  XLEN=32, misa=0x40141101
```

`misa=0x40141101` = RV32 I+M+A+S+U.

Terminal 3 — GDB (after OpenOCD is ready)

```bash
riscv64-unknown-elf-gdb -ex "set arch riscv:rv32"   -ex "target extended-remote localhost:3333"   linux-on-litex-vexriscv/build/arty/software/bios/bios.elf
```

Hardware is not limited the way the [simulation](./sys_int_sim.md) is: GDB `load` and `stepi` both work (CMSIS-DAP at
1 MHz vs `swdremote` pacing). Debug `demo.elf` (linked at `0x40000000`):

```gdb
monitor halt
load demo/demo.elf
set $pc = 0x40000000
break main
continue
bt
```

Expected: stop at `main` (typically around `0x4000069c`); `bt` shows `#0  main ()`.
