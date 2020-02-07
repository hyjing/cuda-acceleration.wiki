Welcome to the cuda-acceleration wiki!

## Topic

Using FPGA/OpenCL to accelerate blockchain applications (bitcoin mining) and compare the cost-benefit/performance with GPU-based solutions.

## Problem

Since bitcoin mining requires a large amount of computing, we want to use FPGA/OpenCL to accelerate the application to see if it is applicable to have FPGA/OpenCL helping in this situation. We think the related algorithms have been well developed for bitcoin mining, specifically the SHA-256 Cryptographic Hash Algorithm, also there is a lot of resources in using FPGA to accelerate the application for us to make reference to. We also want to compare the cost-benefit/performance with GPU-based solutions (SHA-256 written in CUDA)

## System Architecture

For FPGA/OpenCL the system architecture is FPGA architecture.T he FPGA Architecture consists of three major components: Programmable Logic Block, Programmable Routing and I/O blocks.
For GPU the system architecture is MIMD (SPMD), SIMD, SIMT The GPU architecture is based on the von Neumann architecture, but have a lot of ALU compared with CPU, GPU has high throughput on parallel tasks and a great data parallelism

## Platform

We plan to use the same platform/equipment we used in assignment1.
VCL ("CSC456: DE1SoC OpenCL Toolchain" image)
	With VCL, we do not need to install the toolchain on the board or our own computers.
DE1-SoC Board
NVIDIA GPU Platform that we can write the SHA-256 in CUDA
With this equipment setup, we will be able to compare the performance of the FPGA and GPU to accelerate blockchain applications (bitcoin mining).

## Milestones

- We will find a JavaScript version Bitcoin encryption algorithm online
- Write an FPGA/OpenCL version Bitcoin encryption algorithm based on the JavaScript version.
- Write a GPU version Bitcoin encryption algorithm based on the JavaScript version.
- Run these two versions of the algorithm 
- Compare the numbers of valid finished calculations of the algorithm with two different implementations.
- Analysis of the results 
