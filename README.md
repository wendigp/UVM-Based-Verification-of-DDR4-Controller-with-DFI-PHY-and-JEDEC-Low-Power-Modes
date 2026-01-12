# UVM-Based Verification of DDR4 Controller with DFI PHY and JEDEC Low-Power Modes

🚧 **Work in Progress**

## Overview
This repository documents the development of a **UVM-based verification environment** for a **DDR4 memory controller**, with a primary focus on validating the **DFI (DDR PHY Interface)** and **JEDEC-compliant low-power modes**.

The goal of this project is to build a **power-aware, protocol-correct verification framework** that reflects **industry-style DDR subsystem verification**, emphasizing controller–PHY interaction rather than analog PHY implementation.

---

## Project Objectives
- Verify functional correctness of a DDR4 memory controller
- Validate **DFI protocol handshakes** between controller and PHY
- Verify **JEDEC low-power modes**, including:
  - Power-Down
  - Self-Refresh
- Ensure safe **power state entry and exit sequencing**
- Implement **power-aware assertions (SVA)** and **functional coverage**
- Develop a **scalable and modular UVM testbench**

---

## Verification Scope

### In Scope
- DDR4 controller digital logic (behavioral RTL)
- DFI-compliant PHY **behavioral model**
- Controller–PHY interaction and synchronization
- Low-power mode control and timing validation
- SystemVerilog UVM-based verification environment
- Assertions and functional coverage

### Out of Scope
- Analog PHY modeling
- DDR calibration and training algorithms
- IO timing closure and signal integrity analysis
- Performance benchmarking

---

## Planned Verification Environment
- **UVM Testbench**
  - DFI Agent (Driver, Monitor, Sequencer)
  - Scoreboard for end-to-end data checking
  - Power-aware protocol assertions
  - Functional coverage for power states and transitions
- **Test Scenarios**
  - Directed and constrained-random read/write traffic
  - Power-Down entry and exit during idle conditions
  - Self-Refresh entry/exit with data integrity checks
  - Illegal access prevention during low-power states

---

## Project Status
- [x] Project definition and scope finalized  
- [x] Repository initialized  
- [ ] Block diagram and architecture documentation  
- [ ] DFI signal definition  
- [ ] DDR4 controller RTL (behavioral)  
- [ ] UVM environment implementation  
- [ ] Power-aware assertions and coverage  
- [ ] Regression and coverage closure  

---

## Tools & Technologies
- **Language**: SystemVerilog  
- **Methodology**: UVM  
- **Simulation**: QuestaSim / Synopsys VCS  
- **Standards Referenced**: DDR4, DFI, JEDEC Low-Power Specifications  

---

## Notes
This project is intentionally developed **incrementally**, following a realistic verification workflow:
architecture → planning → implementation → coverage closure.

The repository will be updated continuously as features are implemented and verified.

---

## Author
Shiva Bind  
(Verification Engineer – DV / UVM)
