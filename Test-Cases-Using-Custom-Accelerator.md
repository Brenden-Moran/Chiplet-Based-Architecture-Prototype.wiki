# Test Code Overview

## Purpose
This test application demonstrates an FPGA-based image recognition flow using an 8x8 matrix representation of handwritten-style digits. The design compares an input digit matrix against 10 pre-set digit templates for the numbers 0 through 9.

The project reports:
- CPU latency in cycles

## Image Recognition Algorithm
The image recognition algorithm works by having the user input a number `0-9` that is represented as an **8x8 matrix**. This matrix is then compared against 10 stored 8x8 matrices, one for each number `0-9`.

For each template:
1. The template is transposed in software.
2. The accelerator computes:
   \[
   C = X \cdot T^T
   \]
   where:
   - `X` is the input digit matrix
   - `T` is the template matrix
3. The software computes the **trace** of the result matrix.
4. The trace is normalized by the total template energy.
5. The highest normalized score determines the predicted digit.

## Code Walkthrough

### 1. Input and Template Storage
The test code stores:
- one input test digit as an 8x8 matrix
- ten template matrices for digits `0-9`

### 2. Template Transpose
Each template is transposed in software before being sent to the accelerator. This allows the hardware to perform a standard matrix multiplication.

### 3. DDR Buffer Setup
Three DDR buffers are used:
- Buffer A: input matrix
- Buffer B: transposed template
- Buffer C: output matrix

### 4. DMA Transfers
Three AXI DMA blocks are used:
- DMA A sends the input matrix into the accelerator
- DMA B sends the transposed template into the accelerator
- DMA C receives the output matrix back into DDR

### 5. Accelerator Control
The software configures the accelerator over AXI-Lite by writing:
- the matrix size
- a start pulse

The accelerator then performs the matrix multiplication in hardware.

### 6. Result Processing
After the hardware finishes:
- the result matrix is read from DDR
- the trace is computed in software
- the normalized score is computed
- the best digit match is selected

## Performance Measurements

### CPU Latency
CPU latency is measured using the MicroBlaze RISC-V cycle counter. This gives the full end-to-end runtime of the hardware classification process from the software point of view.

Reported values:
- CPU cycles
- CPU latency in microseconds

## Results
The output of the test code reports:
- predicted digit
- normalized score
- CPU latency

Our test with the designed matrix multiplication IP ended with an end-to-end latency of 0.041s and when the same algorithm is performed only in software on the MicroBlaze V processor we receieved a latency of 0.12s. Displaying an improvement in latency of around 3x when the accelerator is used properly.

## Summary
This test demonstrates a hardware/software co-design flow where:
- software manages templates, control, and final scoring
- hardware accelerates matrix multiplication
- APM measures AXI-side transfer performance

The result is a compact FPGA-based image recognition example with measurable latency and bandwidth metrics.