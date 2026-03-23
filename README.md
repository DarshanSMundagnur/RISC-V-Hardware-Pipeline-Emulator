# RISC-V-Hardware-Pipeline-Emulator
This project is a physical implementation of a 3-stage instruction pipeline using an ESP32 and 74HC-series discrete logic ICs. By bridging high-level computer architecture with low-level circuitry, this emulator visualizes the internal "heartbeat" of a CPU—moving data through the Fetch, Decode, and Execute stages in real-time.
# RISC-V Hardware Pipeline Emulator

A hardware-level implementation of a 3-stage instruction pipeline architecture using an ESP32 microcontroller and 74HC-series discrete logic Integrated Circuits. This project demonstrates the physical transition of data through the Fetch, Decode, and Execute stages of a processor.

## 📌 Project Overview
The goal of this project is to move beyond software simulation and manifest the core principles of Computer Organization in physical hardware. By utilizing an ESP32 to drive a custom synchronous bus, the system emulates how a RISC-V core manages data flow, pipeline registers, and clock synchronization.

## 🏗️ System Architecture
The pipeline is divided into three distinct hardware stages, synchronized by a global 4Hz to 1kHz clock:

### Stage 1: Fetch (Instruction Memory)
* **Hardware:** ESP32 Internal Registers.
* **Function:** The ESP32 acts as the program counter and instruction memory, placing 4-bit instruction patterns onto the physical GPIO bus (Pins 12–15).

### Stage 2: Decode (Pipeline Register)
* **Hardware:** 74HC374 Octal D-Type Flip-Flop.
* **Function:** Acts as the primary pipeline register. It latches the 4-bit data from the Fetch stage on the rising edge of the clock, isolating the instruction for stable processing.

### Stage 3: Execute (Write-Back/Output)
* **Hardware:** 74HC595 8-Bit Shift Register.
* **Function:** Emulates the execution result. It receives serial data from the "decoded" instruction and manifests the final state on a dedicated LED output array.

### Feedback Loop: Input Buffer
* **Hardware:** 74HC165 Parallel-to-Serial Converter.
* **Function:** Allows for real-time button input, simulating branch conditions or external interrupts that affect the pipeline flow.

## 💻 Technical Implementation
To achieve cycle-accurate timing and bypass the overhead of standard HAL libraries, the core logic is implemented using **Inline Xtensa Assembly (__asm__)**. 

### Key Implementation Details:
* **Direct Register Access:** Utilizing `S32I` (Store 32-bit Immediate) instructions to manipulate GPIO SET/CLEAR registers (`0x3ff44008` / `0x3ff4400c`) in a single clock cycle.
* **Bit-Banging Protocols:** Manual implementation of SPI-like serial protocols to communicate with the 595 and 165 ICs.
* **Signal Integrity Management:** Handled real-world hardware constraints including 3.3V logic level sagging, bus contention, and floating-pin interference.

## 🛠️ Components Used
* **Microcontroller:** ESP32 DevKit V1
* **IC 1:** 74HC374 (Octal D-Flip-Flop)
* **IC 2:** 74HC595 (8-Bit Shift Register)
* **IC 3:** 74HC165 (8-Bit Parallel-In/Serial-Out)
* **Peripherals:** Tactile Buttons, LED Logic Probes, 10kΩ Pull-down Resistors.

## 🧠 Learning Outcomes
* **Low-Level Assembly:** Deep understanding of the Xtensa ISA and register-level programming.
* **Processor Design:** Practical experience with data hazards, latching, and synchronous bus timing.
* **Hardware Debugging:** Experience using multimeters and logic probes to diagnose power distribution issues (LDO sagging) and parasitic capacitance on breadboards.

---
Developed by Darshan S Mundagnur
