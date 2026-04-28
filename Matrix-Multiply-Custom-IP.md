# Custom Accelerator IP Creation

## Overview

The matrix multiplication accelerator was implemented as a **custom IP block** and integrated into the system using AXI interfaces.

The goal was to:
- Offload compute-heavy matrix multiplication
- Enable streaming data flow via DMA
- Integrate seamlessly with the AXI ecosystem

---

## Step 1: RTL Design (SystemVerilog)

The accelerator was first written in SystemVerilog:

- Top module:
  - Accepts matrix data streams
  - Controls computation
  - Outputs result matrix

- Internal structure:
  - Systolic array
  - Processing Elements (PEs)
  - Control logic

>  **Image Suggestion:** Block diagram of accelerator RTL  
> Show:
> - A input stream
> - B input stream
> - C output stream

---

## Step 2: Add AXI Interfaces

The design was wrapped with:

- **AXI-Stream interfaces**
  - For matrix inputs/outputs
- **AXI-Lite interface**
  - For control registers:
    - `start`
    - `done`
    - `N` (matrix size)

>  **Image Suggestion:** Interface diagram  
> Show:
> - AXIS in/out
> - AXI-Lite control

---

## Step 3: Package as Custom IP

Using Vivado:

1. Tools → *Create and Package New IP*
2. Select existing RTL
3. Define:
   - AXI interfaces
   - Register map
4. Generate IP

>  **Image Suggestion:** Screenshot of IP packaging wizard

---

## Step 4: Add to Block Design

- Import IP into project
- Connect:
  - AXI-Stream to DMA
  - AXI-Lite to processor
  - Clock/reset signals

>  **Image Suggestion:** Highlight accelerator connections in BD

---

## Step 5: Software Integration

### Data Movement

In C code:

- Write to AXI-Lite registers:
  ```c
  accel_write(REG_N, 8);
  accel_write(REG_CONTROL, 1);

- Write to AXI-Stream through DMAs

  ```c
  // Send matrix A to accelerator
  XAxiDma_SimpleTransfer(
      &DmaA,
      (UINTPTR)DDR_A_BASE,
      MAT_BYTES(N_DIGIT),
      XAXIDMA_DMA_TO_DEVICE
  );

  // Send matrix B to accelerator
  XAxiDma_SimpleTransfer(
      &DmaB,
      (UINTPTR)DDR_B_BASE,
      MAT_BYTES(N_DIGIT),
      XAXIDMA_DMA_TO_DEVICE
  );

  // Receive result matrix C from accelerator
  XAxiDma_SimpleTransfer(
      &DmaC,
      (UINTPTR)DDR_C_BASE,
      MAT_BYTES(N_DIGIT),
      XAXIDMA_DEVICE_TO_DMA
  );

---

### Software Flow

- Loads input matrices into DDR memory  
- Starts DMA transfers for matrix A and matrix B  
- Triggers the accelerator using AXI-Lite control  
- Waits for computation to complete  
- Reads result matrix from DDR  

---

## What the Hardware Computes

The accelerator performs matrix multiplication:

\[
$C = A \cdot B$
\]

Then software computes:

\[
$\text{trace}(C)$
\]

This trace is used for digit classification.

---

## Key Advantages of Custom IP

- Parallel computation via systolic array  
- High throughput using AXI-Stream  
- Offloads CPU from heavy computation  
- Easily reusable and scalable design  

---

## Hardware/Software Partitioning

### Hardware

- Matrix multiplication  
- Data streaming (AXI-Stream)  
- High-speed parallel computation  

### Software

- Control signals (`start`, `N`)  
- Data preparation (loading matrices into DDR)  
- DMA orchestration  
- Result processing (trace + classification)  

---

## Summary

The custom accelerator enables a **hardware/software co-design** approach:

- Hardware performs fast matrix operations  
- Software handles control and decision logic  
- AXI infrastructure connects all components efficiently  

This results in both **performance gains** and **design flexibility**.