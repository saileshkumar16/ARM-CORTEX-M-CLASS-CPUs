# ARM-CORTEX-M-CLASS-CPUs

This repository contains my personal notes, explanations, and examples related to **ARM Cortex-M class CPUs**.  
The aim is to create a structured reference for understanding core concepts of Cortex-M microcontrollers, ranging from low-level register details to system-level boot flows and bare-metal programming.

---

## 📘 Topics Covered

- **Register Model**  
  Overview of Cortex-M registers (R0–R15, special registers like MSP, PSP, CONTROL, etc.) and their role in execution.

- **Interrupts and Exceptions**  
  NVIC, vector table, exception priorities, context saving/restoring, and fault handling.

- **Boot Flow**  
  Step-by-step details of how Cortex-M processors boot, from reset to running application code.

- **Bootloader**  
  Notes on implementing custom bootloaders, memory layout, and startup sequences.

- **Bare-Metal Systems (Without OS)**  
  Direct hardware programming, startup code, linker scripts, and peripheral control without an operating system.

- **Bare-Metal Systems (With OS/Kernel)**  
  Basics of running a lightweight RTOS/kernel on Cortex-M, context switching, and scheduler involvement.

---

## 🎯 Purpose

- To serve as a **quick reference** for students, engineers, and enthusiasts working on Cortex-M microcontrollers.  
- To consolidate my **learning journey** in embedded systems.  
- To provide **clear explanations** and **examples** for interview prep and project work.

---

## 🛠️ Target Audience

- Embedded Systems Students  
- Firmware Developers  
- Engineers preparing for **embedded interviews**  
- Anyone exploring **ARM Cortex-M architectures**

---

## ⚡ Future Additions

- Memory protection unit (MPU) and privilege levels  
- Power management features  
- Debugging and trace support  
- Example codes (startup files, linker scripts, bare-metal drivers)

---

## 📄 License

This repo is for **educational and reference purposes**.  
Feel free to use and share with proper attribution.

