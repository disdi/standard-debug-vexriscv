# Testing

### Phase 4: Verification and Testing

Host-visible **sim** paths that already pass are tracked under [Simulation (Verilator)](./sys_int_sim.md)
(raw-AP smoke, `riscv` examine, GDB attach/regs, demo break/continue). This chapter is
the broader regression matrix — much of it still open, especially on hardware.

---

#### Done in sim (via Phase 3)

- [x] SWD-DTM → `DebugBus` → DM path at sbt (Phases 2A–2C) and LiteX Verilator SoC
- [x] OpenOCD master smoke: DPIDR + `dap apreg` → `dmstatus`
- [x] OpenOCD `riscv` examine + halt/resume/register access over SWD (patched builds)
- [x] GDB attach / registers / memory R/W over SWD
- [x] GDB `break main` / `continue` / backtrace on preloaded demo (no GDB `load`)

#### Decided

- [x] `dmstatus.version` claim is 3 (1.0) on upstream `dev`. [SpinalHDL#2017](https://github.com/SpinalHDL/SpinalHDL/pull/2017) (merged `398ca6ed`, 2026-12-06, head `72d651620`) sets `DebugModuleFiber` to version 3, leaves `dtmcs.version` at 1, and rejects a `version` other than 3 before the module is built.

---
