# Documentation

### Phase 5: Documentation & Developer Interface

---

#### Done

- [x] Phase 2A–2C architecture chapters in this book (`SwdPhy` / `SwdDp` / `SwdDmiGateway`)
- [x] Operator how-to for **sim** three-terminal attach (JTAG and SWD) — [Simulation (Verilator)](./sys_int_sim.md)
- [x] Operator how-to for **Arty hardware** (JTAG via BSCANE2 USER4; SWD via MCU-Link CMSIS-DAP on Pmod JB) — [Hardware (Arty)](./sys_int_arty.md)
- [x] Document placeholder `DPIDR`, `AP_IDR`, and Phase 2C `DMI_ADDR` / `DMI_DATA` / `POSTED_READ` map (see [Phase 2C](./Phase2C.md))
- [x] Published OpenOCD Vexriscv fork: [disdi/openocd `vexriscv-gateway`](https://github.com/disdi/openocd/tree/vexriscv-gateway) (9786 + fixes + gateway; still unmerged upstream)

#### Still open

- [ ] Broader user-facing guide beyond this stack (probe-rs, multi-probe notes)
- [ ] Finalize published identification constants once IDs leave placeholder status
- [ ] Document which optional RISC-V debug-spec features are implemented vs stubbed
  (`dmstatus.version`, abstract commands surface, triggers, SBA)

---
