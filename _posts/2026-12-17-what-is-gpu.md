---
title: "GPU Architecture Explained: How Graphics Processing Units Work"
date: 2026-12-17 00:00:00 +0530
categories: 
  - "linux"
image:
  path: /assets/img/posts/distrobox-the-linux-tool-everyone-should-know.webp
---
# GPU Architecture Explained: How Graphics Processing Units Work

## 1. What Is a GPU?

A **GPU (Graphics Processing Unit)** is a specialized processor designed to perform a large number of computations in parallel. Unlike a traditional CPU, which is optimized for handling a wide variety of tasks with complex logic and sequential dependencies, a GPU is designed to execute thousands of similar operations simultaneously.

GPUs were originally developed to accelerate graphics rendering. When displaying an image or rendering a 3D scene, millions of pixels and vertices need to be processed. Many of these operations can be performed independently, making graphics processing an ideal workload for parallel computing.

Over time, researchers and developers realized that the same architecture could accelerate many other computational workloads, including:

- Artificial Intelligence (AI) and Machine Learning (ML)
- Scientific simulations
- Video encoding and decoding
- Data analytics
- Cryptocurrency mining
- High-performance computing (HPC)

This led to the development of **General-Purpose GPU Computing (GPGPU)**, which allows developers to use GPUs for workloads beyond traditional graphics processing.

Today, GPUs are fundamental components of modern computing systems, particularly in AI infrastructure, scientific research, gaming, and data centers.

## 2. Why Do We Need a GPU When We Already Have a CPU?

A common question is: If CPUs are already powerful processors, why do we need GPUs?

The answer lies in how these processors are designed.

A **CPU (Central Processing Unit)** is optimized for low-latency processing and handling complex instructions. A **GPU**, on the other hand, is optimized for high-throughput processing by executing many operations concurrently.

Consider the following comparison:

| Characteristic | CPU | GPU |
|---|---|---|
| Primary design | Low-latency processing | High-throughput processing |
| Processing approach | Parallelism with a smaller number of powerful cores | Massive parallelism with many processing units |
| Core complexity | Complex and powerful cores | Many relatively simpler processing lanes |
| Control logic | Sophisticated branching and instruction handling | Optimized for executing many similar operations |
| Memory system | Large caches and low-latency access | High-bandwidth memory and specialized caches |
| Typical workloads | Operating systems, applications, databases | Graphics, AI, simulations, parallel computing |

### A Practical Example: Image Processing

Imagine you need to brighten a 4K image.

A 4K image contains approximately 8.3 million pixels. Each pixel needs to have its brightness value adjusted.

This operation is highly parallel because the brightness of one pixel can be calculated independently of another.

A CPU can process these pixels using its multiple cores, SIMD instructions, and other parallel execution capabilities. However, a GPU can distribute the workload across thousands of execution lanes and process large groups of pixels simultaneously.

Although individual GPU execution units are generally less sophisticated than CPU cores, their combined processing capacity can deliver significantly higher throughput for suitable workloads.

### What About Artificial Intelligence?

AI workloads provide another excellent example.

Training neural networks involves enormous numbers of mathematical operations, particularly matrix multiplications and multiply-accumulate operations.

These operations can be distributed across many processing units because large portions of the calculations can be performed independently.

Modern GPUs include specialized hardware, such as Tensor Cores in NVIDIA GPUs, to accelerate these matrix operations.

This is one of the primary reasons GPUs have become essential for modern AI infrastructure.

**Important:** GPUs do not replace CPUs. Both processors complement each other. CPUs handle operating systems, application logic, scheduling, and general-purpose processing, while GPUs accelerate computationally intensive parallel workloads.

## 3. How Does a GPU Work?

A GPU typically works alongside a CPU. In GPU programming, the CPU is commonly referred to as the **host**, while the GPU is referred to as the **device**.

Let's understand the typical execution flow.

### Step 1: The CPU Prepares the Workload

The CPU executes the application and prepares the data that needs to be processed by the GPU.

For example, an application might need to process one million data elements.

### Step 2: Data Is Made Available to the GPU

The application makes the required data available in GPU-accessible memory.

For a discrete GPU, this commonly involves transferring data from system RAM to dedicated GPU memory (VRAM) through an interconnect such as PCIe.

Some systems support technologies such as NVIDIA NVLink, which provide additional high-bandwidth connectivity.

Integrated GPUs and systems with unified memory architectures may access shared physical memory instead of requiring the same type of explicit transfer.

### Step 3: The CPU Launches a GPU Kernel

The CPU launches a small program called a **kernel**.

A kernel defines the operation that the GPU must perform on the input data.

For example, a kernel might calculate the brightness of every pixel in an image.

The application specifies how many threads should execute the kernel.

### Step 4: The GPU Distributes the Workload

The GPU distributes the workload across its available processing resources.

Threads are organized into groups. On NVIDIA GPUs, a group of 32 threads is called a **warp**.

AMD GPUs use a similar concept called a wavefront, whose size depends on the architecture.

These groups execute instructions using an execution model commonly known as:

**SIMT (Single Instruction, Multiple Threads)**

This means multiple threads execute the same instruction on different data elements, although execution can diverge when threads follow different branches.

### Step 5: The GPU Executes the Instructions

The GPU executes the instructions using its processing units.

When one group of threads is waiting for data from memory, the scheduler can switch to another eligible group of threads.

This technique helps hide memory access latency and keeps the processing units busy.

### Step 6: Results Are Returned

After processing is complete, the results can be:

- Copied back to system memory for CPU processing.
- Used by another GPU kernel.
- Passed to another GPU processing stage.
- Sent to the graphics pipeline for display.

Keeping intermediate data on the GPU can improve performance by reducing unnecessary transfers between system memory and GPU memory.

## 4. Understanding GPU Architecture

To understand how GPUs achieve massive parallelism, we need to look at their internal architecture.

![GPU basics and architecture](/assets/img/posts/GPU-basics-and-architecture.png)

Let's use NVIDIA GPU terminology as an example. AMD and Intel GPUs use different architectural names and organizational structures, but many underlying concepts are similar.

A modern GPU consists of several major components:

### 4.1 Streaming Multiprocessors (SMs)

In NVIDIA architecture, the GPU contains multiple **Streaming Multiprocessors (SMs)**.

![Streaming Multiprocessors GPU basics and architecture](/assets/img/posts/assets/img/posts/Streaming-Multiprocessors-GPU-basics-and-architecture.png)

These are among the most important building blocks of an NVIDIA GPU.

Each SM contains several processing and scheduling resources, including:

- CUDA Cores
- Tensor Cores (on supported GPUs)
- Warp schedulers
- Register files
- Shared memory
- L1 cache

When a GPU kernel is launched, the workload is divided into thread blocks, which are assigned to available SMs for execution.

Multiple thread blocks can execute on the same SM, depending on resource availability.

### 4.2 CUDA Cores

CUDA Cores are NVIDIA's processing units used for general-purpose arithmetic operations.

They execute instructions such as floating-point and integer calculations.

A GPU contains many CUDA Cores distributed across its SMs.

It is important to understand that CUDA Cores are not directly equivalent to CPU cores. Their architecture, capabilities, and role in instruction execution are different.

### 4.3 Tensor Cores

Tensor Cores are specialized processing units designed to accelerate matrix operations.

They are particularly useful for AI and machine learning workloads, where large matrix multiplications are common.

Tensor Cores support specific numerical formats and operations depending on the GPU generation.

They significantly accelerate workloads such as:

- Neural network training
- AI inference
- Deep learning
- Matrix multiplication

### 4.4 RT Cores

RT Cores are specialized NVIDIA processing units designed to accelerate ray tracing operations.

Ray tracing simulates how light interacts with objects in a virtual environment.

These cores help accelerate operations such as ray-triangle intersection and bounding volume hierarchy traversal, improving performance in supported graphics applications.

### 4.5 Warp Schedulers

A warp scheduler determines which eligible warp should execute instructions on an SM.

Since GPUs can maintain many active warps, schedulers can select another ready warp when one is waiting for memory or other dependencies.

This helps maximize hardware utilization.

### 4.6 Register File

Registers are small, extremely fast storage locations located close to the execution units.

Each thread uses registers to store temporary values, variables, and intermediate calculation results.

The register file allows GPUs to maintain the execution state of a large number of threads without constantly accessing external memory.

Register availability is also an important factor in determining how many threads can be active on an SM simultaneously.

### 4.7 Shared Memory and L1 Cache

Shared memory is a fast on-chip memory space that can be explicitly managed by GPU programs.

Threads within the same thread block can use shared memory to exchange data and reuse intermediate results.

L1 cache provides another level of fast data access and is closely associated with the SM.

On many NVIDIA architectures, shared memory and L1 cache use a configurable portion of the same physical on-chip storage resources.

### 4.8 L2 Cache

L2 cache is a larger cache shared across the GPU's SMs.

It helps reduce the number of accesses to external GPU memory.

By keeping frequently accessed data closer to the processing units, the GPU can improve performance and reduce memory latency.

### 4.9 GPU Memory (VRAM)

GPU memory, commonly called VRAM, stores the data required by the GPU.

This includes:

- Textures and graphics assets
- Model parameters and AI datasets
- Input and output buffers
- Intermediate computation results

Modern GPUs use high-bandwidth memory technologies such as:

- GDDR6
- GDDR6X
- GDDR7
- HBM (High Bandwidth Memory)

Consumer graphics cards commonly use GDDR memory, while many data center accelerators use HBM.

HBM provides very high memory bandwidth and is particularly useful for memory-intensive AI and HPC workloads.

### 4.10 GPU Interconnects

A GPU needs to communicate with the CPU, system memory, and sometimes other GPUs.

Common interconnect technologies include:

- **PCIe:** A widely used interface for connecting discrete GPUs to the host system.
- **NVIDIA NVLink:** A high-bandwidth interconnect used in supported NVIDIA GPU platforms.
- **AMD Infinity Fabric:** AMD's interconnect technology used in different parts of its processor and GPU ecosystem.

In multi-GPU systems, interconnect bandwidth and latency can significantly influence application performance.

## 5. GPU Architecture: A Top-Down View

The following is a simplified representation of an NVIDIA GPU architecture.

```text
GPU CHIP
│
├── Command Processing / Front-End
│
├── Graphics Processing Clusters (GPCs)
│   │
│   └── Streaming Multiprocessors (SMs)
│       │
│       ├── Warp Schedulers
│       ├── CUDA Cores
│       ├── Tensor Cores
│       ├── RT Cores
│       ├── Register Files
│       └── L1 Cache / Shared Memory
│
├── L2 Cache (Shared)
│
├── Memory Controllers
│
├── GPU Memory (VRAM)
│
└── Host and GPU Interconnects
    ├── PCIe
    └── NVLink (supported platforms)
```

This diagram represents a conceptual organization rather than a universal layout. Actual GPU architectures differ across generations and product families.

## 6. How Does a Computer Decide Whether the CPU or GPU Handles a Task?

One common misconception is that a computer automatically decides whether a particular task should run on the CPU or GPU.

In most cases, **the application or software framework determines which processor handles the workload.**

By default, general-purpose application code typically executes on the CPU. The GPU executes workloads when software explicitly uses a graphics or compute API to submit work to it.

Let's look at how this happens.

### 6.1 Graphics Applications

Graphics applications use APIs such as:

- DirectX
- Vulkan
- OpenGL
- Metal

These APIs allow applications to submit graphics commands to the GPU.

The graphics driver translates and manages these commands so the GPU can execute the required rendering operations.

For example, when a game renders a 3D environment, the GPU performs tasks such as geometry processing, shading, rasterization, and other graphics operations.

### 6.2 GPU Compute Applications

Developers can use several programming frameworks and APIs to execute general-purpose computations on GPUs.

Some common examples include:

- CUDA
- ROCm
- OpenCL
- SYCL
- Metal Compute

For example, in PyTorch, a developer can move a model and its tensors to a CUDA-enabled GPU:

```python
import torch

device = torch.device(
    "cuda" if torch.cuda.is_available() else "cpu"
)

model = model.to(device)
```

The framework and its underlying GPU libraries handle much of the work involved in executing supported operations on the GPU.

### 6.3 Hybrid Laptops: Integrated and Discrete GPUs

Modern laptops often contain two types of GPUs:

- **Integrated GPU (iGPU):** Built into the CPU package or processor.
- **Discrete GPU (dGPU):** A separate graphics processor with dedicated resources.

For example, a laptop might use an integrated GPU for everyday desktop activities and switch to a discrete NVIDIA GPU for gaming or GPU-intensive applications.

Technologies such as NVIDIA Optimus and operating system graphics preferences help manage GPU selection.

This is one of the situations where the operating system and driver make application-level GPU selection decisions.

### 6.4 Media Applications

Video players and editing applications can use dedicated GPU hardware for video decoding and encoding.

For example, NVIDIA GPUs provide NVDEC for hardware video decoding and NVENC for hardware video encoding.

Applications can use these capabilities when supported by the GPU, driver, and media software.

## 7. When Should a Workload Run on a GPU?

Not every workload benefits from GPU acceleration.

Before moving a workload to the GPU, developers generally consider the following factors.

**1. Is the workload highly parallel?**

If the same operation needs to be performed on thousands or millions of independent data elements, a GPU may be a good candidate.

**2. Is the workload large enough?**

Moving data between system memory and GPU memory introduces overhead.

For small workloads, the time required to transfer data and launch GPU kernels may outweigh the performance benefits.

**3. Does the workload involve complex branching?**

Workloads with many unpredictable conditional branches can reduce GPU execution efficiency because threads within the same warp or execution group may follow different paths.

**4. Is the workload computationally intensive?**

Applications that perform many calculations on each byte of data can benefit from GPU processing.

This is commonly described as high arithmetic intensity.

**5. Can the data remain on the GPU?**

Applications that perform multiple processing stages on GPU-resident data can avoid repeated memory transfers and achieve better performance.

## 8. CPU vs. GPU: How They Work Together

Rather than thinking of CPUs and GPUs as competing processors, it is more useful to understand them as complementary components.

A typical GPU-accelerated application follows this pattern:

```text
             APPLICATION
                  │
                  ▼
             CPU (HOST)
                  │
          Prepares the workload
                  │
          Allocates GPU resources
                  │
          Launches GPU kernels
                  │
                  ▼
             GPU (DEVICE)
                  │
          Parallel Processing
                  │
          Executes thousands of
             GPU threads
                  │
                  ▼
           Processing Results
                  │
                  ▼
             CPU (HOST)
                  │
          Uses the final results
```

The CPU handles application control, task coordination, and general-purpose processing, while the GPU accelerates parallel computations.

This combination is the foundation of modern GPU-accelerated computing.

## 9. Conclusion

GPUs have evolved from specialized graphics processors into powerful parallel computing platforms.

Their architecture, which combines thousands of execution units, specialized processing hardware, high-bandwidth memory, and sophisticated scheduling mechanisms, makes them particularly effective for workloads that can be processed in parallel.

From gaming and scientific simulations to artificial intelligence and large-scale data center infrastructure, GPUs are now an essential part of modern computing.

Understanding GPU architecture is an important first step toward understanding how modern AI systems, high-performance computing environments, and accelerated data center platforms operate.
