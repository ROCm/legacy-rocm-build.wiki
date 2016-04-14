## Are you ready to ROCK!
The ROCm Platform delivers on the vision of the  Boltzmann Initiative, bringing new opportunities in GPU Computing Research.

On November 16th, 2015, the Radeon Technology Group rolled out Boltzmann Initiative with three core foundation elements:

* New Linux(R) Driver and Runtime Stack optimized for HPC & Ultra scale class computing,
* Heterogeneous C and C++ compiler which best address the whole system not just a single device
* HIP acknowledging the need for platform choice when utilizing GPU computing API

Using our knowledge of the HSA Standards and, more importantly, the HSA 1.0 Runtime we have been able to successfully extended support to the dGPU with critical features for NUMA class acceleration. As a result, the ROCK driver is composed of several components based on our efforts to develop the Heterogeneous System Architecture for APUs, including the new AMDGPU driver, the Kernel Fusion Driver (KFD), the HSA+ Runtime and an LLVM based compilation stack for the building of key language support. This support starts with AMD’s FIJI Family of dGPU, but support is planned to expand in the future to include future ASICS.

### The Latest ROCm Platform - ROCm 1.0
The latest tested version of the drivers, tools, libraries and source code for the ROCm platform have been released and are available under the roc-1.0 branch of the following GitHub repositories:

* [ROCK-Kernel-Driver](https://github.com/RadeonOpenCompute/ROCK-Kernel-Driver/tree/dev)
* [ROCR-Runtime](https://github.com/RadeonOpenCompute/ROCR-Runtime/tree/dev)
* [ROCT-Thunk-Interface](https://github.com/RadeonOpenCompute/ROCT-Thunk-Interface/tree/dev)
* [HCC compiler](https://github.com/RadeonOpenCompute/hcc/tree/roc-1.0)
* [LLVM-AMDGPU-Assembler-Extra](https://github.com/RadeonOpenCompute/LLVM-AMDGPU-Assembler-Extra/tree/master)
* [ROCnRDMA](https://github.com/RadeonOpenCompute/ROCnRDMA/tree/dev)

In addition the following mirror repositories that support the HCC compiler are also available on GitHub, and frozen for the roc-1.0 release:

* [llvm](https://github.com/RadeonOpenCompute/llvm/tree/roc-1.0)
* [clang](https://github.com/RadeonOpenCompute/clang/tree/roc-1.0)

### Getting ROCm code
Source code can be cloned from each of the GitHub repositories using git, or users can use the repo command and the manifest file available at [https://github.com/RadeonOpenCompute/ROCm/tree/roc-1.0](https://github.com/RadeonOpenCompute/ROCm/tree/roc-1.0) to download the entire ROCm 1.0 source code.

<code>mkdir ROCm && cd ROCm</code>

<code>repo init -u https://github.com/RadeonOpenCompute/ROCm.git -b roc-1.0</code>

<code>repo sync</code>

This will pull all of the open source code associated with the ROCm 1.0 release.

### Building the open source binaries

### Installing from the ROCm repositories


### Closed source components
The ROCm platform relies on a few closed source components to provide legacy functionality like HSAIL finalization and debugging/profiling support. These components are only available through the ROCm repositories, and will either be deprecated or become open source components in the future. These components are made available in the following packages:

*  hsa-ext-rocm-dev