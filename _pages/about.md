---
permalink: /
title: "About me"
excerpt: "About me"
author_profile: true
classes: wide
redirect_from: 
  - /about/
  - /about.html
  - /publications/
---

I am a final-year Ph.D. candidate in Electrical and Computer Engineering at Cornell University ([Computer Systems Lab](https://www.csl.cornell.edu/)), advised by Prof. [Zhiru Zhang](https://www.csl.cornell.edu/~zhiruz/index.html). I work on **performance engineering for AI and scientific workloads on accelerators**.

**Expertise:** AI Accelerators (GPU/NPU Kernels), ML Compilers, Agentic Systems, LLM Inference, Scientific Computing

My work spans hand-optimized kernels on GPUs and NPUs, the compilers that generate them, and, most recently, agentic systems that automate this performance engineering. I have interned at AMD Research, ByteDance Seed, and NVIDIA. During my undergraduate studies, I have been fortunate to do research with Prof. [Jason Cong](https://vast.cs.ucla.edu/people/faculty/jason-cong) at UCLA and Prof. [Yu Wang](https://nicsefc.ee.tsinghua.edu.cn/people/YuWang) at Tsinghua University.

**I am seeking full-time industry positions starting in 2027.** &nbsp;[[CV]({{ '/files/CV_JiajieLi.pdf' | relative_url }})]


<style>
/* Widen the page container and reclaim the reserved right-sidebar space. */
#main { max-width: 1400px; }
article.page { padding-right: 24px !important; }
.page__inner-wrap, .page__content { width: 100% !important; }

.exp-entry {
  display: flex;
  align-items: flex-start;
  gap: 1.5em;
  margin-bottom: 1.8em;
}
.exp-entry .exp-text {
  flex: 1 1 0;
  min-width: 0;
}
.exp-entry .exp-text > p:first-child { margin-top: 0; }
.exp-entry .exp-text > *:last-child { margin-bottom: 0; }
.exp-entry .exp-text ul { margin-top: 0.4em; margin-bottom: 0; padding-left: 1.2em; }
.exp-entry .exp-text li { font-size: 0.92em; line-height: 1.55; margin-bottom: 0.3em; }
.exp-entry .exp-text > p { margin-bottom: 0.5em; }
.exp-entry .exp-text > p:first-child em { color: #6b7280; font-size: 0.95em; }
.exp-entry .exp-text .exp-project { display: inline-block; margin-top: 0.35em; font-weight: 600; color: #1f2937; }
.exp-entry .exp-text ul + p { margin-top: 0.9em; }
.exp-entry .exp-text > p + p { margin-bottom: 0; }
.exp-entry .exp-logo {
  width: 110px;
  flex: 0 0 110px;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding-top: 0.3em;
}
.exp-entry .exp-logo img {
  max-width: 100%;
  max-height: 80px;
  width: auto;
  height: auto;
  object-fit: contain;
}
@media (max-width: 600px) {
  .exp-entry { gap: 1em; }
  .exp-entry .exp-logo { width: 70px; flex-basis: 70px; }
  .exp-entry .exp-logo img { max-height: 56px; }
}
.other-pubs { margin: 1.2em 0 2em; }
.other-pubs summary { cursor: pointer; font-weight: 600; color: #1f2937; }
.other-pubs summary:hover { color: #52adc8; }
.other-pubs > div { margin-top: 1em; }
</style>

Education
------

<div class="exp-entry">
<div class="exp-text" markdown="1">
**Cornell University** &nbsp;·&nbsp; *Sep. 2021 – Present*  
*Ph.D. candidate in Electrical and Computer Engineering (M.S., Dec. 2025)*  
*Advisor: [Prof. Zhiru Zhang](https://www.csl.cornell.edu/~zhiruz/index.html)*
</div>
<div class="exp-logo"><img src="{{ '/images/logos/cornell.svg' | relative_url }}" alt="Cornell University"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**Tsinghua University** &nbsp;·&nbsp; *Sep. 2016 – Jun. 2020*  
*B.E. in Electronic Engineering*
</div>
<div class="exp-logo"><img src="{{ '/images/logos/tsinghua.svg' | relative_url }}" alt="Tsinghua University"></div>
</div>

Industry Experience
------

<div class="exp-entry">
<div class="exp-text" markdown="1">
**AMD Research and Advanced Development** &nbsp;·&nbsp; *Jan 2026 – Dec 2026*  
*Ph.D. Research Associate, AMD RAD*  
*Mentors: [Erwei Wang](https://www.linkedin.com/in/erweiwang/), [Samuel Bayliss](https://www.linkedin.com/in/samuel-bayliss-38790614/)*  
<span class="exp-project">NPUPilot: An Agentic System for Efficient LLM Deployment on AIE NPUs</span>

- Built NPUPilot, an agentic system around the [MLIR-based compiler stack](https://github.com/Xilinx/mlir-air) that deploys LLM inference on AMD XDNA&trade; 2 NPUs. Accepted to FPGA'27; an early version appeared at MLArchSys (co-located with ISCA 2026).
- Enabled fast, autonomous deployment of new LLMs with single-token decode megakernels and DFlash speculative decoding, achieving 1.7–2.2× decode speedups over FastFlowLM, a production NPU inference engine.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/amd.svg' | relative_url }}" alt="AMD"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**ByteDance Seed** &nbsp;·&nbsp; *Aug 2024 – Dec 2024*  
*Research Scientist Intern, Machine Learning System team*  
*Mentors: [Wenlei Bao](https://www.linkedin.com/in/wenlei-bao-95064b58/), [Li-Wen Chang](https://lchang20.github.io/)*  
<span class="exp-project">High-Performance LLM Kernels on NVIDIA GPUs</span>

- Benchmarked GEMM and grouped GEMM across cuBLAS, Triton, and CUTLASS on Hopper GPUs, analyzing how warp specialization and TMA drive peak performance.
- Worked on communication–computation overlap kernels that fuse tensor-parallel communication into GEMM for multi-GPU LLM inference, prototyping new data-type support in CUTLASS.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/bytedance.svg' | relative_url }}" alt="ByteDance"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**NVIDIA** &nbsp;·&nbsp; *May 2024 – Aug 2024*  
*Deep Learning Training Performance Intern, End-to-End Training Performance team* (working on [MLPerf-Training](https://mlcommons.org/benchmarks/training/))  
*Mentors: [Rachit Garg](https://www.linkedin.com/in/rachitgarg91/), [Burc Eryilmaz](https://www.linkedin.com/in/%C5%9F-bur%C3%A7-eryilmaz-75ab9919/)*  
<span class="exp-project">Performance Tooling for Large-Scale LLM Training</span>

- Built a memory profiler for LLM training that pinpoints peak-memory usage and leaks, integrated into [NeMo](https://github.com/NVIDIA-NeMo/NeMo) and the MLPerf Training pipeline; it helped the team debug memory issues with CUDA Graphs.
- Built an autotuner that searches the parallelism space (TP, PP, CP, and TP communication overlap) for a given model and hardware, beating the heavily hand-tuned MLPerf submission configuration by 1.1% end to end.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/nvidia.svg' | relative_url }}" alt="NVIDIA"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**Alibaba DAMO Academy** &nbsp;·&nbsp; *Jul. 2020 – Jan. 2021*  
*Research Intern, [Computing Technology Lab](https://damo.alibaba.com/research-areas?language=en)*  
*Mentor: [Yuanwei Fang](https://www.linkedin.com/in/yuanwei-fang-1066493a/)*  
<span class="exp-project">ML-Guided Program Sampling for Fast Microarchitecture Simulation</span>

- Contributed to Neural Program Sampling (NPS), which uses a GNN to learn execution embeddings from code structure and runtime state and selects representative program intervals for simulation, outperforming SimPoint by up to 63%.
- Built the gem5-based evaluation testbed, extending gem5 to report detailed-simulation statistics at chosen instruction intervals for fast evaluation of sampling accuracy.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/alibaba.svg' | relative_url }}" alt="Alibaba"></div>
</div>

Academic Research
------

<div class="exp-entry">
<div class="exp-text" markdown="1">
**Cornell University** &nbsp;·&nbsp; *Sep. 2021 – Present*  
*Ph.D. candidate, [Zhang Research Group](https://zhang.ece.cornell.edu/index.html), [Computer Systems Lab](https://www.csl.cornell.edu/)*  
*Advisor: [Prof. Zhiru Zhang](https://www.csl.cornell.edu/~zhiruz/index.html)*

<span class="exp-project">HeuriGym: An Agentic Benchmark for LLM-Crafted Heuristics in Combinatorial Optimization</span>

- Co-developed HeuriGym (ICLR'26, core contributor), an open-source benchmark in which LLM agents iteratively write, run, and refine heuristics for nine combinatorial optimization problems, with a [public leaderboard](https://cornell-zhang.github.io/heurigym/).
- Contributed the technology-mapping problem from electronic design automation (EDA), including its formalization and expert solution; it is among the hardest problems in the suite for frontier models.

<span class="exp-project">Rapid GPU-Based Pangenome Graph Layout</span>

- Developed the first GPU implementation of path-guided SGD for [pangenome graph](https://doi.org/10.1038/s41586-023-05896-x) layout, cutting layout time for 24 human whole-chromosome pangenomes from hours to minutes (57.3× average speedup on an NVIDIA A100 over a 32-thread CPU) without quality loss. Published at SC'24 and integrated into the [ODGI](https://github.com/pangenome/odgi) toolkit.
- Made an irregular, memory-bound algorithm run efficiently on GPUs through low-level CUDA optimizations (memory coalescing, cache-friendly data layout, warp-level divergence reduction), and proposed sampled path stress, a layout-quality metric that cuts evaluation cost from quadratic to linear time.

<span class="exp-project">Analysis and Optimization of GNN-Based Recommender Systems on Persistent Memory</span>

- Showed that Intel Optane persistent memory enables single-machine training of GNN-based recommenders on billion-edge graphs, outperforming distributed training by over 30× for deep GNN models at less than half the memory cost.
- Built and tuned the distributed-training baseline with DistDGL on a six-server CPU cluster, running NGCF and LightGCN on graphs with up to one billion edges.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/cornell.svg' | relative_url }}" alt="Cornell University"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**UCLA** &nbsp;·&nbsp; *Jun. 2019 – Sep. 2019*  
*Research Intern, [VAST Lab](https://vast.cs.ucla.edu/)*  
*Advisor: [Prof. Jason Cong](https://vast.cs.ucla.edu/people/faculty/jason-cong)*  
<span class="exp-project">HeteroHalide: An End-to-End Compilation System from Image Processing DSL to Efficient FPGA Acceleration</span>

- Built HeteroHalide (FPGA'20, first author), an end-to-end compiler from the [Halide](https://halide-lang.org/) image-processing DSL to FPGA accelerators, with a C++ code generator to HeteroCL and scheduling extensions that lower to spatial-architecture primitives.
- The generated accelerators outperform a 28-core CPU (4.15× speedup, 11.7× energy efficiency) and the prior state-of-the-art Halide-to-FPGA compiler (2–4× throughput), with only moderate changes to Halide schedules.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/ucla.svg' | relative_url }}" alt="UCLA"></div>
</div>

<div class="exp-entry">
<div class="exp-text" markdown="1">
**Tsinghua University** &nbsp;·&nbsp; *Nov. 2018 – Jun. 2019*  
*Research Assistant, [NICS-EFC Lab](http://nicsefc.ee.tsinghua.edu.cn) (Energy Efficient Computing Group)*  
*Advisor: [Prof. Yu Wang](https://nicsefc.ee.tsinghua.edu.cn/people/YuWang)*  
<span class="exp-project">Hardware-Friendly Neural Network Compression</span>

- Evaluated low-bit quantization, pruning, and knowledge distillation for hardware-efficient model deployment, quantifying the trade-off between model size and accuracy.
</div>
<div class="exp-logo"><img src="{{ '/images/logos/tsinghua.svg' | relative_url }}" alt="Tsinghua University"></div>
</div>


Selected Publications
-----
NPUPilot: An Agentic System for Efficient LLM Deployment on AIE NPUs [<i class="fab fa-github fa-lg"></i>](https://github.com/Xilinx/mlir-air) \
**Jiajie Li**, Erwei Wang, Zhiru Zhang, Samuel Bayliss. \
**[FPGA'27]** (to appear). _35th ACM/SIGDA International Symposium on Field-Programmable Gate Arrays, 2027_.

From Human Guidance to Autonomy: Agent Skill System for End-to-End LLM Deployment on Spatial NPUs [<i class="fas fa-file-pdf fa-lg"></i>](https://arxiv.org/pdf/2606.07586) [<i class="fab fa-github fa-lg"></i>](https://github.com/Xilinx/mlir-air) \
**Jiajie Li**, Erwei Wang, Zhiru Zhang, Samuel Bayliss. \
**[MLArchSys'26]**. Workshop on ML for Computer Architecture and Systems, co-located with ISCA 2026.

HeuriGym: An Agentic Benchmark for LLM-Crafted Heuristics in Combinatorial Optimization [<i class="fas fa-file-pdf fa-lg"></i>](https://arxiv.org/pdf/2506.07972) [<i class="fab fa-github fa-lg"></i>](https://github.com/cornell-zhang/heurigym) \
Hongzheng Chen\*, Yingheng Wang\*, Yaohui Cai\*, Hins Hu\*, **Jiajie Li**\*, Shirley Huang, Chenhui Deng, Rongjian Liang, Shufeng Kong, Haoxing Ren, Samitha Samaranayake, Carla P. Gomes, Zhiru Zhang. (\*core contributors) \
**[ICLR'26]**. The International Conference on Learning Representations, 2026.

Rapid GPU-Based Pangenome Graph Layout [<i class="fas fa-file-pdf fa-lg"></i>](https://dl-acm-org.proxy.library.cornell.edu/doi/pdf/10.1109/SC41406.2024.00035) [<i class="fab fa-github fa-lg"></i>](https://github.com/pangenome/odgi) \
**Jiajie Li**, Jan-Niklas Schmelzle, Yixiao Du, Simon Heumos, Andrea Guarracino, Giulia Guidi, Pjotr Prins, Erik Garrison, Zhiru Zhang. \
**[SC'24]**. The International Conference for High Performance
Computing, Networking, Storage, and Analysis, 2024.

HeteroHalide: From Image Processing DSL to Efficient FPGA Acceleration [<i class="fas fa-file-pdf fa-lg"></i>](https://dl.acm.org/doi/pdf/10.1145/3373087.3375320) [<i class="fab fa-github fa-lg"></i>](https://github.com/UCLA-VAST/heterohalide)\
**Jiajie Li**, Yuze Chi, Jason Cong. \
**[FPGA'20]**. _28th ACM/SIGDA International Symposium on Field-Programmable Gate Arrays, 2020_.

<details class="other-pubs">
<summary>Other Publications</summary>
<div>
<p>Programming AMD XDNA NPUs with Open-source Compiler Tools: A FlashAttention Case Study <a href="https://arxiv.org/pdf/2609.21264"><i class="fas fa-file-pdf fa-lg"></i></a><br>
Erwei Wang, Ephrem Wu, Victor J. B. Jung, <strong>Jiajie Li</strong>, Andre Rosti, Joseph Melber, Samuel Bayliss.<br>
<strong>[FPGA'27]</strong> Poster (to appear). <em>35th ACM/SIGDA International Symposium on Field-Programmable Gate Arrays, 2027</em>.</p>
<p>Deploying SmolVLA Model on an AMD XDNA NPU <a href="https://ieeexplore.ieee.org/abstract/document/11552718"><i class="fas fa-file-pdf fa-lg"></i></a><br>
Xiaoyu Liang, Elaine Cao, Chun-Ning Kao, David Lin, <strong>Jiajie Li</strong>, Zhiru Zhang.<br>
<strong>[FCCM'26]</strong>. The International Symposium on Field-Programmable Custom Computing Machines, 2026.</p>
<p>Pangenome graph layout by Path-Guided Stochastic Gradient Descent <a href="https://doi.org/10.1093/bioinformatics/btae363"><i class="fas fa-file-pdf fa-lg"></i></a> <a href="https://github.com/pangenome/odgi"><i class="fab fa-github fa-lg"></i></a><br>
Simon Heumos, Andrea Guarracino, Jan-Niklas M Schmelzle, <strong>Jiajie Li</strong>, Zhiru Zhang, Jörg Hagmann, Sven Nahnsen, Pjotr Prins, Erik Garrison.<br>
<strong>[Bioinformatics]</strong>. Volume 40, Issue 7, July 2024.</p>
<p>Dato: A Task-Based Programming Model for Dataflow Accelerators <a href="https://arxiv.org/pdf/2509.06794"><i class="fas fa-file-pdf fa-lg"></i></a><br>
Shihan Fang, Hongzheng Chen, Niansong Zhang, <strong>Jiajie Li</strong>, Han Meng, Adrian Liu, Zhiru Zhang.<br>
arXiv:2509.06794, 2025.</p>
<p>NPS: A Framework for Accurate Program Sampling Using Graph Neural Network <a href="https://arxiv.org/pdf/2304.08880.pdf"><i class="fas fa-file-pdf fa-lg"></i></a><br>
Yuanwei Fang, Zihao Liu, Yanheng Lu, Jiawei Liu, <strong>Jiajie Li</strong>, Yi Jin, Jian Chen, Yenkuang Chen, Hongzhong Zheng, Yuan Xie.<br>
arXiv:2304.08880, 2023.</p>
<p>Analysis and Optimization of GNN-Based Recommender Systems on Persistent Memory <a href="https://arxiv.org/pdf/2207.11918.pdf"><i class="fas fa-file-pdf fa-lg"></i></a><br>
Yuwei Hu, <strong>Jiajie Li</strong>, Zhongming Yu, Zhiru Zhang.<br>
arXiv:2207.11918, 2022.</p>
</div>
</details>

Awards & Honors
-----
2nd Place, Reconfigurable Computing Challenge (RCC), FCCM 2026 &nbsp;·&nbsp; *2026*  
DAC'23 Young Fellow &nbsp;·&nbsp; *2023*  
Tsinghua – Zheng Geru Scholarship (awarded to 8 Tsinghua undergraduates for academic excellence) &nbsp;·&nbsp; *2019*


Teaching & Services
-----
**Cornell University** &nbsp;·&nbsp; *Aug. 2023 – Dec. 2023*  
*Teaching Assistant, ECE 2300 Digital Logic and Computer Organization*

Reviewer: IEEE TCAD (2025); MLArchSys @ ISCA 2026; MATH-AI @ NeurIPS 2025, 2026; RCC @ FCCM 2026  
Student Volunteer at [FCCM'22](https://www.fccm.org/past/2022/volunteer-2022/)

<hr style="margin-top: 3em; border: none; border-top: 1px solid #eee;">
<p style="text-align: center; color: #888; font-size: 0.85em; margin-top: 1em;"><em>Last updated: {{ site.time | date: "%B %Y" }}</em></p>
