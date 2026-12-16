<div align="center">

# ![Awesome On-Device Inference](assets/banner.svg)

**Mobile LLM inference** on Apple Silicon, Qualcomm Hexagon and other edge processors.

**[Start here](#start-here) · [Engine matrix](#engines-and-runtimes) · [Reading paths](#reading-paths) · [Tag guide](#how-to-read-the-index) · [Contribute](#contributing)**

</div>

## Contents

| System question | Reading list |
| :--- | :--- |
| **Where should each phase run?** | [GPU + NPU](#heterogeneous-npu-and-gpu-co-execution) · [Adaptive decoding](#speculative-decoding-and-adaptive-execution) |
| **What fits in memory?** | [KV cache and offloading](#memory-wall-offloading-and-kv-state) · [Low-bit kernels](#low-bit-kernels-and-quantization) |
| **What runs on a phone?** | [Architectures](#mobile-native-model-architectures) · [Engines](#engines-and-runtimes) · [Energy and benchmarks](#characterization-energy-and-benchmarks) |

Last verified: 2026-12-14 · [License](#license)

<details>
<summary><b>View the inference stack and hardware constraints</b></summary>

<p align="center">
  <img src="assets/hero.svg" alt="The on-device LLM stack and four constraints that shape inference systems" width="100%">
</p>

</details>

## Start here

For the core thesis of GPU + NPU co-execution, read these in order:

1. [Fast On-device LLM Inference with NPUs](https://doi.org/10.1145/3669940.3707239) shows how fixed-shape NPU graphs can be split into reusable prompt chunks while outliers and unsupported work move to other processors.
2. [Characterizing Mobile SoC for Accelerating Heterogeneous LLM Inference](https://doi.org/10.1145/3731569.3764808) studies when a mobile SoC can execute LLM work across GPU and NPU and when the transfer or synchronization cost defeats the split.
3. [Is Your NPU Ready for LLMs?](https://arxiv.org/abs/2607.05475) tracks the gap between peak NPU arithmetic and sustained LLM inference through cache capacity, memory bandwidth, dispatch, DVFS, and synchronization.

The common lesson is that heterogeneous execution is a scheduling and data-movement problem, not an arithmetic-only problem. A useful result must identify which unit owns each phase, what crosses the shared-memory boundary, and what happens when thermal or power state changes.

## How to read the index

Each entry records the highest available publication status. `arXiv` means the public record is a preprint. `ACM`, `IEEE`, and named venues refer to peer-reviewed records when a DOI is available.

<details>
<summary><b>Hardware, bottleneck and system tags</b></summary>

Hardware tags describe the units exercised by the work:

| Tag | Meaning |
| --- | --- |
| `[ANE]` | Apple Neural Engine or a Core ML to ANE path |
| `[Hexagon]` | Qualcomm Hexagon NPU |
| `[Mobile-GPU]` | Adreno, Mali, Apple GPU, or another mobile GPU |
| `[ARM-CPU]` | ARM application processors |
| `[NPU]` | NPU when the public record does not name a specific vendor unit |
| `[FPGA]` | FPGA or programmable edge fabric |
| `[PIM]` | Processing in or near memory |

Bottleneck tags describe the primary constraint:

| Tag | Meaning |
| --- | --- |
| `[Prefill]` | Prompt processing or the prefill phase |
| `[Decode]` | Token generation or the decode phase |
| `[KV]` | KV cache creation, transfer, reuse, or eviction |
| `[Offload]` | Weights or state move between DRAM, flash, and accelerators |
| `[Quant]` | Low-bit representation or activation range control |
| `[Schedule]` | Cross-unit partitioning, timing, or dispatch |
| `[Energy]` | Power or sustained-performance behavior |
| `[Char]` | Measurement, profiling, or benchmarking |

System tags describe the kind of contribution:

| Tag | Meaning |
| --- | --- |
| `[Architecture]` | Model structure changes persistent state or execution cost |
| `[Engine]` | End-to-end runtime or deployment system |
| `[Flash]` | Weight or state streams from external storage |
| `[Mobile]` | Mobile-class device when a more specific unit tag is unavailable |
| `[Edge]` | Edge deployment when a more specific processor tag is unavailable |
| `[MoE]` | Expert routing or expert residency is central |
| `[OS]` | Operating-system memory or resource policy is central |

</details>

## Heterogeneous NPU and GPU co-execution

[Operator placement and graph partitioning](#operator-placement-and-graph-partitioning) · [Prefill and decode scheduling](#prefill-and-decode-scheduling) · [Resource isolation and device constraints](#resource-isolation-and-device-constraints) · [Distributed inference](#distributed-inference)

#### Operator placement and graph partitioning

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [Optimizing LLM Inference on Heterogeneous Edge SoCs with Operator-Level Controls](https://arxiv.org/abs/2612.05714) |Hanzhang Ma|-|Technical University of Munich; Huawei Hilbert Research Center; Paderborn University| arXiv 2026 | Places matrix multiplications at operator granularity across CPU and NPU based on tensor shape, accelerator configuration, and addressable-memory limits. | `[ARM-CPU]` `[NPU]` `[Prefill]` `[Decode]` `[Schedule]` |
| [HELIX: HEterogeneous LLM Inference with FleXible and Fine-Grained Partitioning](https://arxiv.org/abs/2611.06513) |Victoria Clerico|Victoria Clerico|IBM Research–Zurich; TU Dresden; IBM Research–Silicon Valley| arXiv 2026 | Discovers and dispatches operator-level partitions across heterogeneous accelerators instead of fixing entire phases to one unit. | `[Mobile-GPU]` `[NPU]` `[Prefill]` `[Decode]` `[Schedule]` |
| [Fast On-device LLM Inference with NPUs](https://doi.org/10.1145/3669940.3707239) |-|-|-| ASPLOS 2025 | Splits prompt work into reusable NPU graph chunks and offloads unsupported or outlier-sensitive work to CPU or GPU components. | `[Hexagon]` `[Mobile-GPU]` `[Prefill]` `[Schedule]` |
| [Characterizing Mobile SoC for Accelerating Heterogeneous LLM Inference](https://doi.org/10.1145/3731569.3764808) |-|-|-| SOSP 2025 | Connects mobile SoC measurements to GPU + NPU partitioning decisions and identifies the cost of moving intermediate tensors. | `[Mobile-GPU]` `[NPU]` `[Schedule]` `[Char]` |
| [CoDL](https://doi.org/10.1145/3498361.3538932) |-|-|-| MobiSys 2022 | Provides an early mobile CPU + GPU co-execution design using hybrid partitioning and synchronization-aware cost modeling. | `[ARM-CPU]` `[Mobile-GPU]` `[Prefill]` `[Schedule]` |
| [HeteroMosaic: Exposing and Exploiting Heterogeneous Execution Opportunities for Energy-Efficient Edge LLM Inference](https://arxiv.org/abs/2607.12839) |-|-|-| arXiv 2026 | Searches for concurrent work across heterogeneous edge processors instead of mapping each phase to one fixed unit. | `[ARM-CPU]` `[Mobile-GPU]` `[NPU]` `[Schedule]` `[Energy]` |

#### Prefill and decode scheduling

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [Scaling LLM Test-Time Compute with Mobile NPU on Smartphones](https://doi.org/10.1145/3767295.3769382) |-|-|-| EuroSys 2026 | Uses the mobile NPU for parallel test-time compute and studies the system support needed for multi-path sampling and verification. | `[NPU]` `[Decode]` `[Schedule]` `[Energy]` |
| [Hybe: GPU-NPU Hybrid System for Efficient LLM Inference with Million-Token Context Window](https://doi.org/10.1145/3695053.3731051) |-|-|-| ISCA 2025 | Organizes long-context LLM work across GPU and NPU to keep attention useful at million-token scale. | `[Mobile-GPU]` `[NPU]` `[KV]` `[Schedule]` |
| [HAWK: Heterogeneity-Aware KV Cache Transfer for Efficient GPU-NPU Phase-Disaggregated LLM Inference](https://arxiv.org/abs/2610.29873) |-|-|-| arXiv 2026 | Treats KV transfer as a first-class cost in phase-disaggregated GPU + NPU inference. | `[Mobile-GPU]` `[NPU]` `[KV]` `[Schedule]` |
| [When NPUs Are Not Always Faster: A Stage-Level Analysis of Mobile LLM Inference](https://arxiv.org/abs/2605.27435) |-|-|-| arXiv 2026 | Separates prefill, decode, and transfer stages to explain why the nominally faster NPU can lose end to end. | `[NPU]` `[Prefill]` `[Decode]` `[Char]` |
| [EStream: Fast and Memory-Efficient MoE Prefill through Expert Virtualization on Mobile NPUs](https://arxiv.org/abs/2609.06551) |-|-|-| arXiv 2026 | Virtualizes MoE experts to reduce prefill memory demand on mobile NPUs. | `[NPU]` `[MoE]` `[Prefill]` `[Offload]` |

#### Resource isolation and device constraints

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [PowerInfer-2](https://arxiv.org/abs/2406.06282) |-|-|-| MobiSys 2024 | Runs a large sparse LLM on a smartphone through neuron-cluster scheduling, external-storage prefetch, and accelerator-specific placement. | `[ARM-CPU]` `[NPU]` `[Decode]` `[Offload]` |
| [YODA: Engine-Level Design for Energy-Efficient LLM Inference on Mobile Devices](https://doi.org/10.1109/tmc.2026.3751036) |-|-|-| IEEE TMC 2026 | Optimizes the engine and runtime path around mobile energy behavior rather than arithmetic throughput alone. | `[NPU]` `[Energy]` `[Schedule]` |
| [RS-Infer: A Fast and Secure LLM Inference System for Mobile Devices with Recallable Resource Isolation](https://doi.org/10.1145/3828523.3857080) |-|-|-| ATC 2026 | Adds recallable resource isolation so mobile LLM inference can retain performance while limiting interference and exposure. | `[Mobile-GPU]` `[NPU]` `[Schedule]` |
| [EdgePace: Deadline- and Freshness-Aware LLM Scheduling on Unified-Memory Platforms](https://arxiv.org/abs/2610.37307) |-|-|-| arXiv 2026 | Protects foreground sensor-processing deadlines from LLM memory-bandwidth contention on unified-memory edge systems. | `[ARM-CPU]` `[Mobile-GPU]` `[NPU]` `[Schedule]` `[Energy]` |
| [EdgeALM: An Efficient and Unified Edge Accelerator for Large Audio Language Models via Full-Stack Hardware-Software Co-Design and Agent-Driven Recursive Optimization](https://arxiv.org/abs/2611.30216) |Chenglin Yang|Xinpeng Xing; Dihu Chen|Sun Yat-sen University| arXiv 2026 | Co-designs quantization, vocabulary pruning, a disaggregated matrix-convolution architecture, and recursive Agent optimization for edge audio-language models. | `[FPGA]` `[Quant]` `[Schedule]` `[Engine]` |

#### Distributed inference

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [EdgeVisor: Breaking the Optimization Deadlock in Collaborative LLM Inference across Mobile Devices](https://arxiv.org/abs/2612.08632) |Yanhui Bian|-|Beijing Jiaotong University; Beijing University of Posts and Telecommunications; MBZUAI; University of Electronic Science and Technology of China| arXiv 2026 | Coordinates dynamic partitioning and migration for collaborative mobile inference under transient hardware and wireless-network conditions. | `[Mobile]` `[Schedule]` `[KV]` `[Energy]` |
| [HyCoInfer: Cloud-Edge Collaborative Inference for Large Language Models on Heterogeneous GPU-FPGA Architectures](https://arxiv.org/abs/2611.22086) |Zewen Huang|-|Tsinghua University| arXiv 2026 | Assigns prefill to cloud GPUs and disaggregated decoding across cloud GPUs and edge FPGAs while managing capacity and KV transfer over wide-area links. | `[Mobile-GPU]` `[FPGA]` `[KV]` `[Prefill]` `[Decode]` `[Schedule]` |

[↑ Back to index](#contents)

## Memory wall, offloading, and KV state

[Expert residency](#expert-residency) · [Weight streaming](#weight-streaming) · [KV placement and reuse](#kv-placement-and-reuse) · [KV compression](#kv-compression) · [Shared memory and operating systems](#shared-memory-and-operating-systems)

#### Expert residency

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [Myla: Maximizing Yield on Lean Hardware for Resource-Constrained MoE Inference](https://arxiv.org/abs/2612.13878) |Sanjali Yadav|-|University of Maryland, College Park| arXiv 2026 | Treats the CPU as a first-class engine on lean CPU-GPU systems and keeps expert weights stationary during decode to avoid repeated PCIe transfers. | `[MoE]` `[Offload]` `[Schedule]` `[Decode]` |
| [MoEWeaver: Efficient and Accurate MoE Inference on Resource-Constrained Devices](https://arxiv.org/abs/2612.13719) |Xiangwen Zhuge|-|Tsinghua University| arXiv 2026 | Splits experts into shared GPU-resident Bases and CPU-resident Deltas to retain accuracy without giving up throughput on resource-constrained devices. | `[MoE]` `[Offload]` `[Schedule]` |
| [EdgeMoE: Empowering Sparse Large Language Models on Mobile Devices](https://arxiv.org/abs/2308.14352) |-|-|-| arXiv 2024 | Keeps routing state resident while moving selected MoE experts between storage and compute. | `[ARM-CPU]` `[Offload]` `[MoE]` |
| [D²MoE: Dual Routing and Dynamic Scheduling for Efficient On-Device MoE-based LLM Serving](https://arxiv.org/abs/2504.15299) |-|-|-| arXiv 2025 | Couples expert routing with dynamic scheduling to control memory residency and compute placement for local MoE serving. | `[MoE]` `[Offload]` `[Schedule]` |

#### Weight streaming

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [LLM in a flash: Efficient Large Language Model Inference with Limited Memory](https://arxiv.org/abs/2312.11514) |-|-|-| ACL 2024 | Streams weights from flash and changes memory access shape to run models larger than available DRAM. | `[Flash]` `[Decode]` `[Offload]` |
| [STI: Turbocharge NLP Inference at the Edge via Elastic Pipelining](https://doi.org/10.1145/3575693.3575698) |-|-|-| ASPLOS 2023 | Pipelines bit-layer weight loading with computation to hide flash latency during bandwidth-bound transformer inference. | `[ARM-CPU]` `[Offload]` `[Decode]` |
| [FlexInfer: Breaking Memory Constraint via Flexible and Efficient Offloading for On-Device LLM Inference](https://arxiv.org/abs/2503.03777) |-|-|-| arXiv 2025 | Schedules tensor offloading around on-device memory limits and reuse opportunities. | `[Offload]` `[Decode]` |
| [Layer-wise CPU-GPU Scheduling for LLM Inference on Memory-Limited Consumer GPUs](https://arxiv.org/abs/2611.01393) |Naoto Sugiura|-|Keio University| arXiv 2026 | Runs selected decode layers on the CPU while asynchronously transferring weights to hide the transfer path for models larger than GPU memory. | `[ARM-CPU]` `[Mobile-GPU]` `[Decode]` `[Offload]` |

#### KV placement and reuse

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [NPUGen: NPU as KV Generator for Stable Long-Context Mobile LLM Inference](https://doi.org/10.1145/3795866.3844480) |-|-|-| MobiCom 2026 | Uses the NPU specifically for KV generation and examines how that placement changes long-context stability and movement cost. | `[NPU]` `[KV]` `[Prefill]` `[Decode]` |
| [Dynamic Flow, Static Graph: KV Cache Reuse for Efficient LLM Serving on Mobile NPUs](https://arxiv.org/abs/2609.34727) |-|-|-| arXiv 2026 | Reuses KV state around the static graph constraints imposed by mobile NPU runtimes. | `[NPU]` `[KV]` `[Decode]` |
| [TierKV: Long-Context On-Device LLMs via Predictive Multi-Tier KV Caching](https://arxiv.org/abs/2609.21172) |-|-|-| arXiv 2026 | Predicts KV placement across memory tiers to retain long-context state within on-device capacity. | `[Mobile]` `[KV]` `[Decode]` `[Offload]` |

#### KV compression

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [GAAC: Lossless KV Compression for Bandwidth-Efficient LLM Inference on Personal Devices](https://arxiv.org/abs/2610.38210) |-|-|-| arXiv 2026 | Compresses KV state without changing model outputs to reduce the decode-time memory-bandwidth cost on personal devices. | `[Mobile]` `[KV]` `[Decode]` |
| [CarrierKV: An Edge LLM Accelerator with Positional Carrier Decomposition for Low-Bit KV Cache](https://arxiv.org/abs/2611.26857) |Junyi Luo|-|Brown University; Google Research| arXiv 2026 | Separates the RoPE positional carrier from the content component so low-bit KV formats retain signal quality while reducing DRAM traffic. | `[Mobile]` `[KV]` `[Quant]` `[Decode]` |
| [FOSCAR: Accelerating Decode Attention over 2- and 4-Bit KV Caches through Affine Folding](https://arxiv.org/abs/2611.09722) |Donglin Zhuang|Donglin Zhuang|Together AI; University of Sydney| arXiv 2026 | Folds KV quantization scale and offset into the other attention operand or output to reduce instruction overhead in low-bit decode attention. | `[Mobile-GPU]` `[KV]` `[Quant]` `[Decode]` |

#### Shared memory and operating systems

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [ExoMem: OS-Governed Memory for Local Large-LLM Inference on Mobile Edge Devices](https://doi.org/10.1145/3795866.3844471) |-|-|-| MobiCom 2026 | Makes the operating system an actor in deciding how local LLM weights, KV state, and page traffic occupy memory. | `[OS]` `[KV]` `[Offload]` |
| [Rethinking Unified Memory for NPU-PIM Systems: Dual-View Memory for Dynamic Inference of LLM](https://arxiv.org/abs/2608.06989) |-|-|-| arXiv 2026 | Revisits unified memory for systems that combine NPU compute with near-memory processing. | `[NPU]` `[PIM]` `[KV]` `[Offload]` |
| [PhaseGate: Phase-Aware CPU Retrieval Scheduling for On-Device LLMs on Unified Memory](https://arxiv.org/abs/2610.04537) |-|-|-| arXiv 2026 | Schedules CPU-side retrieval around inference phases on unified-memory devices. | `[ARM-CPU]` `[KV]` `[Decode]` `[Schedule]` |

[↑ Back to index](#contents)

## Speculative decoding and adaptive execution

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [ELIAS: Efficient LLM Inference via Adaptive Speculative Decoding in the Collaborative Edge-Cloud Continuum](https://arxiv.org/abs/2612.13901) |Songyuan Li|Songyuan Li|Aston University; Queen Mary University of London| arXiv 2026 | Adapts edge draft-model placement and speculative length to query and device behavior so edge-cloud speculative decoding keeps cloud-level output quality. | `[Edge]` `[Decode]` `[Schedule]` |
| [SpecRelay: Amortize or Avoid the Round Trip in Edge-Cloud Speculative Decoding](https://arxiv.org/abs/2611.18963) |Jai Jain|Yingyan (Celine) Lin; Hyesoon Kim|Georgia Institute of Technology; Apple| arXiv 2026 | Reduces synchronous edge-cloud draft-verify stalls by amortizing verification round trips or avoiding cloud verification when local reasoning suffices. | `[Mobile]` `[Decode]` `[Schedule]` |
| [MobiInfer: Accelerating On-Device GUI Agents with Workload-Aware Inference](https://arxiv.org/abs/2611.08496) |Siming Chen|-|Tsinghua University; Shanghai Jiao Tong University| arXiv 2026 | Built on MNN, it reuses trajectory prefixes, specializes output vocabulary by phase, and uses schema-guided speculative decoding for GUI-agent loops. | `[Mobile]` `[Prefill]` `[Decode]` `[KV]` `[Schedule]` |
| [LLMCad: Fast and Scalable On-device Large Language Model Inference](https://arxiv.org/abs/2309.04255) |-|-|-| arXiv 2023 | Uses a small draft model and tree-shaped verification to trade extra on-device compute for fewer bandwidth-bound decode steps. | `[Mobile]` `[Decode]` `[Schedule]` |
| [AHASD: Asynchronous Heterogeneous Architecture for LLM Adaptive Drafting Speculative Decoding on Mobile Devices](https://arxiv.org/abs/2604.25326) |-|-|-| arXiv 2026 | Runs adaptive drafting and verifier work asynchronously across different mobile processors. | `[Mobile-GPU]` `[NPU]` `[Decode]` `[Schedule]` |

[↑ Back to index](#contents)

## Low-bit kernels and quantization

[Lookup tables on CPUs](#lookup-tables-on-cpus) · [Precision selection and outliers](#precision-selection-and-outliers) · [Accelerator data paths](#accelerator-data-paths)

#### Lookup tables on CPUs

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [RegLUT: Register-Blocked Lookup for Batched Ternary LLM Inference on Edge CPUs](https://arxiv.org/abs/2612.08817) |Bao Q. Tran|-|VinUniversity| arXiv 2026 | Keeps LUT partial sums in vector registers so batched ternary prefill on edge CPUs beats multiply kernels while staying bit-exact. | `[ARM-CPU]` `[Quant]` `[Prefill]` |
| [T-MAC: CPU Renaissance via Table Lookup for Low-Bit LLM Deployment on Edge](https://doi.org/10.1145/3689031.3696099) |-|-|-| EuroSys 2025 | Replaces unpack-and-multiply low-bit GEMV with table lookups tuned for edge CPUs. | `[ARM-CPU]` `[Quant]` `[Decode]` |

#### Precision selection and outliers

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [ACSeL: Adaptive Configuration Search for Hardware-Constrained LLM Inference](https://arxiv.org/abs/2611.07570) |Bokun Wang|-|University of Texas at Austin| arXiv 2026 | Searches model size, batch size, quantization algorithm, and mixed-precision recipes under explicit memory and latency constraints. | `[Quant]` `[Schedule]` `[Energy]` |
| [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://arxiv.org/abs/2306.00978) |-|-|-| MLSys 2024 | Protects salient weight channels using activation statistics and targets efficient low-bit inference kernels. | `[Quant]` `[Decode]` |
| [SpinQuant: LLM quantization with learned rotations](https://arxiv.org/abs/2405.16406) |-|-|-| ICLR 2025 | Learns rotations that reduce activation outliers before low-bit execution. | `[Quant]` `[NPU]` |
| [QuaRot: Outlier-Free 4-Bit Inference in Rotated LLMs](https://arxiv.org/abs/2404.00456) |-|-|-| NeurIPS 2024 | Applies computational invariance and rotation to move difficult activation distributions toward fixed-point execution. | `[Quant]` `[NPU]` |
| [FlatQuant: Flatness Matters for LLM Quantization](https://arxiv.org/abs/2410.09426) |-|-|-| arXiv 2024 | Optimizes transforms for flatter weight and activation ranges while considering deployment overhead. | `[Quant]` `[NPU]` |

#### Accelerator data paths

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [Quant.npu: Enabling Efficient Mobile NPU Inference for on-device LLMs via Fully Static Quantization](https://arxiv.org/abs/2605.20295) |-|-|-| arXiv 2026 | Converts dynamic LLM behavior into an NPU-executable static quantization contract and measures the resulting constraints. | `[NPU]` `[Quant]` `[Schedule]` |
| [High-Throughput Non-uniformly Quantized 3-bit LLM Inference](https://doi.org/10.1145/3774934.3786423) |-|-|-| PPoPP 2026 | Designs inference support for non-uniform 3-bit representations instead of assuming uniform integer formats. | `[Quant]` `[Decode]` |
| [BitLLM: Efficient Low-Bit, Conversion-Hiding LLM Decoding on Mobile GPUs](https://arxiv.org/abs/2611.00547) |Hangyu Zheng|-|University of Arizona; University of Georgia; Western Digital Research| arXiv 2026 | Hides quantized-to-floating conversion and regularizes memory access for low-bit decoding on mobile GPUs. | `[Mobile-GPU]` `[Quant]` `[KV]` `[Decode]` |
| [SPARTA: A Sparse Ternary LLM Accelerator with Adaptive Attention and Unified Datapath for Long-Context Edge Inference](https://arxiv.org/abs/2610.34824) |-|-|-| arXiv 2026 | Uses a unified ternary linear and attention datapath with phase-aware sparse dataflow for long-context edge inference. | `[Edge]` `[Quant]` `[KV]` `[Prefill]` `[Decode]` |

[↑ Back to index](#contents)

## Engines and runtimes

The support matrix is a starting point, not a conformance claim. Check the linked engine documentation before selecting a backend. `Delegate` means the engine exposes an extension point whose usable hardware path depends on the vendor runtime and device.

| Engine | Owner | CPU | Mobile GPU | NPU | Notes |
| --- | --- | --- | --- | --- | --- |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Community | Yes | Metal, Vulkan | No stable cross-vendor path | Portable C/C++ runtime and GGUF weight format |
| [MLX](https://github.com/ml-explore/mlx) | Apple | Yes | Metal | No direct ANE path | Apple unified-memory array framework |
| [MLX-LM](https://github.com/ml-explore/mlx-lm) | Apple | Yes | Metal | No direct ANE path | LLM tooling built on MLX |
| [ExecuTorch](https://github.com/pytorch/executorch) | PyTorch | Yes | Delegate | Delegate | PyTorch export and mobile runtime with vendor backends |
| [MLC-LLM](https://github.com/mlc-ai/mlc-llm) | Community | Yes | Metal, Vulkan, OpenCL | Runtime-dependent | TVM-based compilation and portable deployment |
| [MNN](https://github.com/alibaba/MNN) | Alibaba | Yes | OpenCL, Vulkan | Delegate | Mobile runtime with CPU and vendor-specific paths |
| [LiteRT](https://github.com/google-ai-edge/LiteRT) | Google | Yes | GPU delegate | NPU delegate | Successor to the TensorFlow Lite runtime path |
| [BitNet.cpp](https://github.com/microsoft/BitNet) | Microsoft | Yes | No primary claim | No primary claim | CPU-focused ternary and low-bit inference |
| [MNN-LLM paper](https://doi.org/10.1145/3700410.3702126) | Alibaba | Yes | Yes | Runtime-dependent | System design behind the MNN mobile LLM path |
| [anemll](https://github.com/Anemll/Anemll) | Community | Yes | Metal | ANE through Core ML | Community ANE project. It is not an Apple-supported API. |
| [ANEForge](https://github.com/sbryngelson/ANEForge) | Community | Yes | Metal | ANE through Core ML | Community experiments with Apple Neural Engine execution |

### Deployment and enablement systems

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [LLMXray: Automated Reconstruction of On-Device Foundation Models from Mobile Applications](https://arxiv.org/abs/2612.08650) |Mohammed Al Duniawi|-|Florida International University; University of Illinois Urbana-Champaign; The University of Texas at Arlington| arXiv 2026 | Reconstructs executable on-device LLM deployments from Android apps by correlating static evidence with runtime observations across heterogeneous runtimes. | `[Mobile]` `[Engine]` |
| [EngineTailor: Minimal Complete Inference Engines for Agent-Driven Optimization](https://arxiv.org/abs/2611.37129) |Haiyan Qin|Yu Wang; Wang Kang|Beihang University; Fudan University; Infinigence AI; Shanghai Jiao Tong University; Tsinghua University| DAI '26 | Gives each model-device-workload target a minimal complete engine and admits Agent changes only after independent correctness and target-specific performance verification. | `[Mobile]` `[Engine]` `[Schedule]` |
| [Building Fully On-Device GUI Agents with Mobile NPUs](https://arxiv.org/abs/2611.20772) |Zhe Dong|-|Beijing Institute of Technology; Tsinghua University| arXiv 2026 | Redesigns iterative GUI-agent inference around its long-input, short-output workload to run fully on a mobile NPU. | `[NPU]` `[Mobile]` `[Prefill]` `[Decode]` `[Engine]` |
| [EngineAgent: Agentizing On-Device LLM Inference Engines with Inference Stack Hierarchy Awareness and Hardware Abilities](https://arxiv.org/abs/2611.14356) |Zhengxiang Huang|Chaoyue Niu|Alibaba Group; Shanghai Jiao Tong University| arXiv 2026 | Separates reusable engine and hardware knowledge from model-specific changes to automate model enablement across conversion, graphs, operators, and backends. | `[Mobile]` `[Engine]` `[Schedule]` |

[↑ Back to index](#contents)

## Mobile-native model architectures

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [MobileLLM: Optimizing Sub-billion Parameter Language Models for On-Device Use Cases](https://arxiv.org/abs/2402.14905) |-|-|-| ICML 2024 | Studies depth, width, embedding sharing, and grouped attention for sub-billion-parameter on-device models. | `[Architecture]` `[Decode]` |
| [Apple Intelligence Foundation Language Models](https://arxiv.org/abs/2407.21075) |-|-|-| arXiv 2024 | Describes a device-side foundation-model stack with task adapters and deployment constraints. | `[ANE]` `[Architecture]` `[Quant]` |
| [Apple Intelligence Foundation Language Models: Tech Report 2025](https://arxiv.org/abs/2507.13575) |-|-|-| arXiv 2025 | Updates the public account of Apple's device and server model architecture and adaptation path. | `[ANE]` `[Architecture]` |
| [Griffin: Mixing Gated Linear Recurrences with Local Attention for Efficient Language Models](https://arxiv.org/abs/2402.19427) |-|-|-| arXiv 2024 | Combines recurrent layers with local attention to reduce the persistent state needed by full attention. | `[Architecture]` `[KV]` |
| [Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality](https://arxiv.org/abs/2405.21060) |-|-|-| ICML 2024 | Connects attention and state-space models through structured matrices and efficient block algorithms. | `[Architecture]` `[Prefill]` `[Decode]` |
| [Gated Delta Networks: Improving Mamba2 with Delta Rule](https://arxiv.org/abs/2412.06464) |-|-|-| ICLR 2025 | Adds a gated delta update to linear recurrent state and targets efficient sequence modeling. | `[Architecture]` `[KV]` `[Decode]` |
| [Empowering Hybrid Attention Models on NPUs](https://arxiv.org/abs/2609.32114) |-|-|-| arXiv 2026 | Adapts hybrid attention execution to NPU graph and operator constraints. | `[NPU]` `[Architecture]` `[Prefill]` `[Decode]` |

Mamba-family and hybrid recurrent models reduce attention KV growth, but they still carry fixed recurrent state. Evaluate their memory benefit and numerical behavior on the target device path rather than assuming zero state cost.

[↑ Back to index](#contents)

## Characterization, energy, and benchmarks

| Work | First author | Corresponding author | Affiliation | Venue | Why it matters | Tags |
| --- | --- | --- | --- | --- | --- | --- |
| [EdgeEnergyBench Technical Report: Power-Trace Alignment and Energy-Efficiency Analysis for Heterogeneous Mobile SoCs](https://arxiv.org/abs/2612.13725) |Huan Yang|Deyu Zhang|Central South University| arXiv 2026 | Aligns power traces with framework, backend, and device events to explain energy differences across heterogeneous mobile SoCs. | `[Mobile]` `[NPU]` `[Energy]` `[Char]` |
| [MELTing Point: Mobile Evaluation of Language Transformers](https://doi.org/10.1145/3636534.3690668) |-|-|-| MobiCom 2024 | Evaluates language transformers on mobile devices and records sustained runtime behavior rather than peak throughput. | `[Mobile]` `[Char]` `[Energy]` |
| [Is Your NPU Ready for LLMs? Dissecting the Hidden Efficiency Bottlenecks in Mobile LLM Inference](https://arxiv.org/abs/2607.05475) |-|-|-| arXiv 2026 | Breaks NPU efficiency into cache, bandwidth, dispatch, synchronization, DVFS, and framework costs. | `[NPU]` `[Char]` `[Energy]` |
| [LLM Inference at the Edge: Mobile, NPU, and GPU Performance Efficiency Trade-offs Under Sustained Load](https://arxiv.org/abs/2603.23640) |-|-|-| arXiv 2026 | Compares edge processors under sustained load and makes thermal and power drift part of the result. | `[NPU]` `[Mobile-GPU]` `[Char]` `[Energy]` |
| [EnerInfer: Energy-Aware On-Device LLM Inference](https://arxiv.org/abs/2606.23001) |-|-|-| arXiv 2026 | Places energy behavior in the inference scheduling loop instead of reporting it after the fact. | `[Mobile]` `[Energy]` `[Schedule]` |
| [Efficient On-Device Diffusion LLM Inference with Mobile NPU](https://arxiv.org/abs/2606.13740) |-|-|-| arXiv 2026 | Studies diffusion-style LLM execution through a mobile NPU path. | `[NPU]` `[Decode]` `[Char]` |
| [When NPUs Are Not Always Faster: A Stage-Level Analysis of Mobile LLM Inference](https://arxiv.org/abs/2605.27435) |-|-|-| arXiv 2026 | Attributes end-to-end outcomes to stage-specific compute, transfer, and scheduling behavior. | `[NPU]` `[Char]` |
| [MNN-LLM: A Generic Inference Engine for Fast Large Language Model Deployment on Mobile Devices](https://doi.org/10.1145/3700410.3702126) |-|-|-| ACM Multimedia Asia Workshops 2024 | Documents the MNN mobile LLM engine, including device deployment and runtime optimizations. | `[ARM-CPU]` `[Mobile-GPU]` `[Engine]` |
| [Evaluating the Applicability of LLM Inference Optimizations on Apple Silicon](https://arxiv.org/abs/2610.31479) |-|-|-| arXiv 2026 | Compares KV pruning, speculative decoding, ported GPU kernels, and post-training quantization on Apple Silicon under a common decode workload. | `[ARM-CPU]` `[Mobile-GPU]` `[Char]` |
| [EdgeKernelBench: Unified LLM-Driven Kernel Generation for Edge Backends](https://arxiv.org/abs/2610.24648) |-|-|-| arXiv 2026 | Connects a unified IR and hierarchical benchmark across fragmented edge hardware backends to evaluate LLM-generated edge kernels. | `[Edge]` `[Engine]` `[Char]` |

[↑ Back to index](#contents)

## Reading paths

### Apple Silicon and ANE systems

Read [Apple Intelligence Foundation Language Models](https://arxiv.org/abs/2407.21075), [Is Your NPU Ready for LLMs?](https://arxiv.org/abs/2607.05475), and [Dynamic Flow, Static Graph](https://arxiv.org/abs/2609.34727). Then inspect the community [anemll](https://github.com/Anemll/Anemll) and [ANEForge](https://github.com/sbryngelson/ANEForge) projects for execution constraints exposed by Core ML.

### Heterogeneous co-execution

Read [Fast On-device LLM Inference with NPUs](https://doi.org/10.1145/3669940.3707239), [Characterizing Mobile SoC for Accelerating Heterogeneous LLM Inference](https://doi.org/10.1145/3731569.3764808), and [HeteroMosaic](https://arxiv.org/abs/2607.12839). Pay attention to transfer volume, synchronization frequency, graph switching, and ownership of KV state.

### Memory wall and long context

Read [LLM in a Flash](https://arxiv.org/abs/2312.11514), [STI](https://doi.org/10.1145/3575693.3575698), [NPUGen](https://doi.org/10.1145/3795866.3844480), and [ExoMem](https://doi.org/10.1145/3795866.3844471). Separate weight residency, KV residency, page traffic, and operating-system policy in the comparison.

### NPU-friendly low-bit inference

Read [T-MAC](https://doi.org/10.1145/3689031.3696099), [AWQ](https://arxiv.org/abs/2306.00978), [SpinQuant](https://arxiv.org/abs/2405.16406), and [Quant.npu](https://arxiv.org/abs/2605.20295). Record the weight and activation formats separately. A `W4A16` kernel does not demonstrate `W4A4` NPU execution.

## Contributing

Send a pull request when a paper, engine, or measurement changes how an on-device inference system handles compute placement, memory movement, synchronization, or sustained energy. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the evidence requirements and entry format.

Corrections are welcome. Open an issue when a venue, link, backend claim, or entry description is wrong.

## License

[MIT](LICENSE)
