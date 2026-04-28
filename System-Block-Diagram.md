# System Block Diagram Overview

## High-Level Architecture

This design implements a **hardware-accelerated matrix multiplication system** on FPGA, integrated with a RISC-V soft processor and monitored using an AXI Performance Monitor (APM).

The system combines:
- A **MicroBlaze RISC-V processor** for control and software execution
- A **custom hardware accelerator** for matrix multiplication
- **DMA engines** for high-speed data movement
- **DDR memory** for storing matrices
- An **AXI Performance Monitor (APM)** for measuring latency and throughput

---

## Full System Diagram

<img width="1032" height="437" alt="Screenshot 2026-04-24 220515" src="https://github.com/user-attachments/assets/226659dd-142f-4831-946e-6dff2b193567" />


---

## Data Flow Overview

The system operates in the following sequence:

1. **Processor (RISC-V)** prepares input matrices in DDR memory
2. **DMA Engines** stream matrix data to the accelerator
3. **Accelerator IP** performs matrix multiplication
4. Results are streamed back to DDR via DMA
5. **Processor computes trace + classification**
6. **APM monitors AXI traffic** during execution

---

## Component Breakdown

###  Processor (MicroBlaze RISC-V)

- Acts as the **control unit**
- Runs C code to:
  - Load matrices
  - Start accelerator
  - Read results
  - Compute trace + classification

>  **Image Suggestion:** Zoom-in of RISC-V block  
> Highlight:
> - Instruction/data memory
> - AXI connections

---

###  Local Memory (BRAM)

- Stores:
  - Program (`.text`)
  - Startup code
- Provides **fast instruction access**

>  **Image Suggestion:** Close-up of LMB + BRAM subsystem  
> Label:
> - ILMB/DLMB
> - BRAM controller

---

###  DDR Memory

- Stores:
  - Input matrices
  - Output matrices
- Used for **large data buffers**

>  **Image Suggestion:** Highlight DDR + memory path  
> Show connection to SmartConnect

---

###  SmartConnect (AXI Interconnect)

- Routes AXI traffic between:
  - Processor
  - DMA engines
  - Accelerator
  - DDR

>  **Image Suggestion:** Highlight SmartConnect block  
> Label master/slave directions

---

###  DMA Engines (3x AXI DMA)

- DMA A → sends matrix A
- DMA B → sends matrix B
- DMA C → receives matrix C

- Enables **high-throughput streaming without CPU overhead**

>  **Image Suggestion:** Zoom-in of DMA blocks  
> Show arrows:
> - Memory → Accelerator
> - Accelerator → Memory

---

###  Custom Accelerator (Matrix Multiply IP)

- Performs:
  \[
  $C = A \cdot B$
  \]

- Designed as a **streaming systolic array**
- Uses AXI-Stream interfaces for high-speed data movement

>  **Image Suggestion:** Highlight accelerator block  
> Add label: "Custom IP"

---

### AXI Performance Monitor (APM)

- Measures:
  - AXI cycles
  - Bytes transferred
  - Throughput

- Connected to **AXI-Stream output of accelerator**

>  **Image Suggestion:** Highlight APM block  
> Show connection to output stream

---

### UART

- Used for:
  - Debug output
  - Printing results (latency, bandwidth, classification)

---

## Key Design Idea

> The processor orchestrates execution, while the accelerator performs compute-heavy operations, and the APM measures system performance.

## Conclusions

### Future Improvements
