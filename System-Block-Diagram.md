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

---

###  Local Memory (BRAM)

- Stores:
  - Program (`.text`)
  - Startup code
- Provides **fast instruction access**

---

###  DDR Memory

- Stores:
  - Input matrices
  - Output matrices
- Used for **large data buffers**

---

###  SmartConnect (AXI Interconnect)

- Routes AXI traffic between:
  - Processor
  - DMA engines
  - Accelerator
  - DDR

---

###  DMA Engines (3x AXI DMA)

- DMA A → sends matrix A
- DMA B → sends matrix B
- DMA C → receives matrix C

- Enables **high-throughput streaming without CPU overhead**

---

###  Custom Accelerator SoC (Matrix Multiply IP)

- Performs:
  \[
  $C = A \cdot B$
  \]

- Designed as a **streaming systolic array**
- Uses AXI-Stream interfaces for high-speed data movement

---

### AXI Performance Monitor (APM)

- Measures:
  - AXI cycles
  - Bytes transferred
  - Throughput

- Connected to **AXI-Stream output of accelerator**

---

### UART

- Used for:
  - Debug output
  - Printing results (latency, bandwidth, classification)

---

## Key Design Idea

> The processor orchestrates execution, while the accelerator performs compute-heavy operations, and the APM measures system performance.

## Conclusions

The implemented system successfully analyzes custom accelerator-based block diagrams as intended. By integrating the custom accelerator within a system-on-chip (SoC) and utilizing tools such as the APM, MicroBlaze V processor, and Vivado design suite, key performance metrics including latency, bandwidth, and resource utilization were measured and evaluated. Experimental results show approximately a 3× reduction in latency when the accelerator is properly integrated and utilized, demonstrating the significant performance benefits that specialized hardware accelerators can provide.

Furthermore, the overall design framework is flexible and can be adapted to evaluate a wide range of accelerators or system configurations. By following the same design and analysis methodology, this platform can serve as a foundation for future work exploring the performance impact of various hardware acceleration strategies.

### Future Improvements

Several areas for improvement have been identified for future development. First, the accelerator control logic can be enhanced by automating the start signal, eliminating the need for manual setting and resetting of the start pulse, this way the hardware can automatically reset the signal to 0. This would improve usability and enable smoother system integration.

Additionally, further optimization of resource utilization is desirable. While resource efficiency was not a primary focus of this project, reducing logic usage could provide insight into tradeoffs between area, latency, and overall performance.

Finally, introducing pipelining into the accelerator design would allow multiple matrix operations to be processed concurrently, rather than sequentially. This enhancement has the potential to significantly improve throughput and further reduce effective latency.

As for measurments, we would liek to add another APM to the system which is in control of cache measurments such as hits and misses. We have a working prototype of how this APM would connect and follow the cache but we are lacking the implementation into our final project. This along with a standard throughput measurment is very desirable to add to our project.
