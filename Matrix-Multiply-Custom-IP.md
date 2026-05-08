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

<p align="center">
  <img width="787" height="557" alt="Systolic Array Setup" src="https://github.com/user-attachments/assets/71c10431-d448-414c-af03-0ff948dc3f07" />
  <br>
  <em>Figure 1: Systolic Array</em>
</p>

<img width="519" height="467" alt="image" src="https://github.com/user-attachments/assets/771cecd3-8371-4fab-8eec-6c0df0c32540" />


<p align="center">
  <img width="344" height="255" alt="Processing Element" src="https://github.com/user-attachments/assets/f2445c1b-f71d-443a-a63e-64bfa3aa337e" />
  <br>
  <em>Figure 2: Processing Element (PE)</em>
</p>

<p align="center">
  <sub>
    Images adapted from A. Peiris, “Ashan’s Blog: Digital design of systolic array architecture for matrix multiplication,” Ashan’s Blog, Aug. 01, 2015. https://ashanpeiris.blogspot.com/2015/08/digital-design-of-systolic-array.html. 
  </sub>
</p>


---

## Step 2: Add AXI Interfaces

The design was wrapped with:

- **AXI-Stream interfaces**
  - For matrix inputs/outputs

<p align="center">
  <img width="778" height="603" alt="AXI Stream Interfaces" src="https://github.com/user-attachments/assets/1f558c71-cdfc-443f-b252-72721490016d" />
  <br>
  <em>Figure 3: AXI-Stream Interfaces</em>
</p>

- **AXI-Lite interface**
  - For control registers:
    - `start`
    - `done`
    - `N` (matrix size)

<p align="center">
  <img width="781" height="602" alt="AXI Lite Interfaces" src="https://github.com/user-attachments/assets/6d66a96a-40e9-4db5-a054-49552842e526" />
  <br>
  <em>Figure 4: AXI-Lite Interface</em>
</p>

---

## Step 3: Package as Custom IP

Using Vivado:

1. Tools → *Create and Package New IP*
2. Select existing RTL
3. Define:
   - AXI interfaces
   - Register map
4. Generate IP

<p align="center">
  <img width="1123" height="634" alt="IP Packaging Wizard" src="https://github.com/user-attachments/assets/665652b9-3f1b-4e7e-9144-0411c706c32b" />
  <br>
  <em>Figure 5: IP Packaging Wizard</em>
</p>

---

## Step 4: Add to Block Design

- Import IP into project
- Connect:
  - AXI-Stream to DMA
  - AXI-Lite to processor
  - Clock/reset signals

<p align="center">
  <img width="1054" height="752" alt="Accelerator IP Connections" src="https://github.com/user-attachments/assets/860c5316-a82a-4385-93a7-f5440f10e2a5" />
  <br>
  <em>Figure 6: Accelerator IP Connections in Block Design</em>
</p>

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