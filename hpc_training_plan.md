# 6-Month HPC Internship Training Plan
## Benchmarking, Profiling & Application Porting Focus

**Target Audience:** 6 Fresh Computer Science Graduates  
**Domain Focus:** HPC Benchmarking (AMD vs Intel CPU, GPU/AI/ML on Native vs Cloud)  
**Manager Domain:** Benchmarking, Profiling, Application Porting

---

## Month 1: HPC Fundamentals & Environment Setup

### Week 1-2: HPC Basics & Infrastructure
**Training Topics:**
- Introduction to High-Performance Computing concepts
- CPU architecture fundamentals (x86-64, instruction sets, cache hierarchies)
- Memory hierarchy and bandwidth concepts
- Parallel computing paradigms (shared memory, distributed memory)
- Introduction to Linux command line and shell scripting
- HPC cluster architecture and job schedulers (SLURM, PBS)

**Hands-on Activities:**
- Set up access to HPC cluster/systems
- Basic Linux commands and bash scripting exercises
- Submit simple jobs using SLURM/PBS
- Explore system topology using `lstopo`, `lscpu`, `numactl`

**Assignment 1:**
Write a bash script that:
- Collects system information (CPU model, core count, memory, cache sizes)
- Compares specifications between AMD and Intel nodes
- Generates a comparison report in CSV format

### Week 3-4: Programming for HPC
**Training Topics:**
- C/C++ optimization techniques
- Introduction to OpenMP for shared memory parallelism
- Basic MPI concepts for distributed computing
- Compiler flags and optimization levels (GCC, Clang, Intel ICC, AMD AOCC)
- Understanding compiler vectorization reports

**Hands-on Activities:**
- Implement matrix multiplication with optimization techniques
- Parallelize code using OpenMP directives
- Compile same code with different compilers and flags
- Compare performance across compilers

**Assignment 2:**
- Implement a compute-intensive application (e.g., N-body simulation, Monte Carlo)
- Create 3 versions: serial, OpenMP, and MPI
- Benchmark all versions on both AMD and Intel systems
- Document performance differences

---

## Month 2: Benchmarking Fundamentals

### Week 1-2: Standard HPC Benchmarks
**Training Topics:**
- Overview of standard benchmarks (SPEC CPU, HPL, HPCG, STREAM)
- Understanding benchmark metrics (FLOPS, bandwidth, latency)
- Installation and configuration of benchmark suites
- Result interpretation and statistical significance
- Performance counters and hardware monitoring

**Hands-on Activities:**
- Install and run STREAM benchmark
- Run HPL (High-Performance Linpack)
- Execute SPEC CPU benchmarks
- Use `perf`, `likwid`, or AMD μProf for hardware counters

**Assignment 3:**
- Run STREAM and HPL on AMD EPYC vs Intel Xeon systems
- Collect at least 5 runs for statistical validity
- Analyze memory bandwidth and compute performance
- Create presentation comparing results with vendor specifications

### Week 3-4: Profiling Tools Introduction
**Training Topics:**
- Introduction to profiling concepts (time, call graph, hardware events)
- gprof and basic profiling
- Intel VTune Profiler basics
- AMD μProf (uProf) basics
- Perf and flamegraphs
- Identifying hotspots and bottlenecks

**Hands-on Activities:**
- Profile sample applications with multiple tools
- Generate and interpret flamegraphs
- Compare profiling results across tools
- Identify optimization opportunities

**Assignment 4:**
- Profile a provided scientific application
- Identify top 3 performance bottlenecks
- Propose optimization strategies
- Implement one optimization and measure improvement

---

## Month 3: Advanced Profiling & Application Porting

### Week 1-2: Deep Dive into Profiling
**Training Topics:**
- Advanced VTune analysis (microarchitecture exploration)
- Advanced AMD μProf features
- Memory profiling and NUMA effects
- Cache miss analysis
- Roofline model for performance analysis
- PMU (Performance Monitoring Unit) events

**Hands-on Activities:**
- Perform roofline analysis on benchmark applications
- Analyze NUMA effects on multi-socket systems
- Study cache behavior using hardware counters
- Compare profiling data between AMD and Intel architectures

**Assignment 5:**
- Select 2 HPC applications (one memory-bound, one compute-bound)
- Perform comprehensive profiling on both AMD and Intel systems
- Create roofline plots for both platforms
- Write detailed analysis report explaining architectural differences

### Week 3-4: Application Porting Basics
**Training Topics:**
- Code portability principles
- Architecture-specific optimizations (AVX, AVX-512, AMD Zen optimizations)
- Auto-vectorization and compiler intrinsics
- Porting strategies for different workload types
- Version control with Git for code management

**Hands-on Activities:**
- Port a sample application to optimize for both AMD and Intel
- Experiment with SIMD intrinsics
- Use compiler auto-vectorization
- Manage code versions with Git

**Assignment 6:**
- Take a legacy scientific code
- Port and optimize for modern AMD EPYC and Intel Xeon processors
- Document portability issues encountered
- Measure performance improvements
- Create before/after performance comparison

---

## Month 4: GPU Computing & AI/ML Benchmarking

### Week 1-2: GPU Computing Fundamentals
**Training Topics:**
- GPU architecture basics (NVIDIA CUDA cores, AMD compute units)
- Introduction to CUDA programming
- Introduction to ROCm and HIP
- GPU memory hierarchy
- CPU-GPU data transfer optimization
- GPU profiling tools (Nsight, rocprof)

**Hands-on Activities:**
- Write basic CUDA kernels
- Port CUDA code to HIP
- Profile GPU applications
- Analyze GPU utilization and memory bandwidth

**Assignment 7:**
- Implement a parallel algorithm in CUDA (e.g., vector addition, reduction)
- Port to HIP for AMD GPUs
- Profile both implementations
- Compare performance on NVIDIA vs AMD GPUs

### Week 3-4: AI/ML Benchmarking
**Training Topics:**
- AI/ML workload characteristics
- Deep learning frameworks (TensorFlow, PyTorch)
- MLPerf benchmark suite
- AI inference vs training benchmarks
- GPU optimization for AI workloads
- Mixed precision training (FP16, INT8)

**Hands-on Activities:**
- Install and configure TensorFlow/PyTorch
- Run MLPerf training and inference benchmarks
- Test different batch sizes and precision modes
- Profile AI workloads on GPUs

**Assignment 8:**
- Run MLPerf inference benchmark on available GPU systems
- Test ResNet-50 and BERT models
- Compare throughput and latency across different GPUs
- Analyze power consumption and performance-per-watt
- Create comprehensive benchmark report

---

## Month 5: Cloud vs Native Performance & Advanced Topics

### Week 1-2: Cloud HPC Benchmarking
**Training Topics:**
- Cloud computing fundamentals (AWS, Azure, Google Cloud)
- HPC on cloud: EC2 HPC instances, Azure HPC VMs
- Virtual vs bare-metal performance
- Network performance in cloud (EFA, InfiniBand equivalent)
- Cost-performance analysis
- Cloud-specific profiling challenges

**Hands-on Activities:**
- Set up HPC instances on cloud platform
- Run same benchmarks on cloud and on-premises
- Measure network latency and bandwidth
- Analyze virtualization overhead

**Assignment 9:**
- Design a benchmark suite comparing native vs cloud performance
- Run CPU and GPU benchmarks on both platforms
- Include network-intensive applications (MPI benchmarks)
- Perform cost-performance analysis
- Present findings on when cloud is advantageous vs on-premises

### Week 3-4: Advanced Benchmarking & Reporting
**Training Topics:**
- Statistical analysis of benchmark results
- Variance analysis and confidence intervals
- Automated benchmarking frameworks
- Continuous performance testing
- Professional report writing
- Data visualization for performance data

**Hands-on Activities:**
- Develop automated benchmark scripts
- Create performance dashboards
- Use Python/R for statistical analysis
- Generate professional visualizations (matplotlib, seaborn)

**Assignment 10:**
- Create an automated benchmark framework
- Include statistical analysis of results
- Generate automated reports with visualizations
- Document the framework for team use
- Present to the team

---

## Month 6: Real-World Projects & Knowledge Transfer

### Week 1-3: Capstone Project
**Project Options (interns choose one or work in pairs):**

**Project 1: Comprehensive AMD vs Intel Datacenter Benchmark**
- Design complete benchmark suite
- Cover CPU, memory, storage, and network
- Test multiple workload types (HPC, database, web serving)
- Produce publication-quality report

**Project 2: GPU AI/ML Performance Study**
- Benchmark multiple AI/ML frameworks
- Test on NVIDIA and AMD GPUs
- Include both training and inference
- Native vs cloud comparison
- Cost-performance analysis

**Project 3: Application Optimization Case Study**
- Select a real scientific application used by the team
- Profile and identify bottlenecks
- Implement optimizations
- Demonstrate performance improvements
- Create porting guide for similar applications

**Project 4: Performance Monitoring Dashboard**
- Develop automated performance monitoring system
- Integrate multiple benchmark tools
- Create web-based visualization dashboard
- Include historical trend analysis
- Deploy for team use

### Week 4: Final Presentations & Documentation

**Deliverables:**
- 30-minute presentation of capstone project
- Comprehensive technical report
- Code repository with documentation
- Lessons learned document
- Recommendations for future work

**Knowledge Transfer Activities:**
- Present findings to the broader team
- Create wiki pages or documentation
- Conduct training session for new team members
- Peer review of other interns' work

---

## Ongoing Activities (Throughout 6 Months)

### Weekly Activities:
- **Team Meetings:** 1-hour weekly sync with manager
- **Intern Sync:** 30-minute peer discussion session
- **Learning Log:** Document daily learning and challenges
- **Code Review:** Peer review each other's code/scripts

### Monthly Activities:
- **Progress Review:** One-on-one with manager
- **Technical Presentation:** 15-minute presentation on monthly learning
- **Rotation:** Shadow different team members' work

### Resources & Reading:
- Research papers on HPC architectures
- Vendor documentation (AMD, Intel, NVIDIA)
- Online courses (Coursera HPC, Udacity GPU computing)
- Technical blogs and whitepapers

---

## Evaluation Criteria

### Technical Skills (50%)
- Understanding of HPC concepts
- Proficiency with benchmarking tools
- Profiling and optimization abilities
- Programming and scripting skills
- Problem-solving approach

### Assignments & Projects (30%)
- Quality of deliverables
- Thoroughness of analysis
- Documentation quality
- Presentation skills

### Professional Development (20%)
- Initiative and curiosity
- Collaboration with team
- Communication skills
- Time management
- Contribution to team knowledge base

---

## Tools & Software Checklist

### Essential Tools:
- [ ] Linux command line proficiency
- [ ] Git version control
- [ ] SLURM/PBS job scheduler
- [ ] GCC, Clang, Intel ICC, AMD AOCC compilers
- [ ] gprof, perf
- [ ] Intel VTune Profiler
- [ ] AMD μProf
- [ ] STREAM, HPL, HPCG benchmarks
- [ ] SPEC CPU suite
- [ ] Python (NumPy, Pandas, Matplotlib)

### GPU & AI Tools:
- [ ] CUDA Toolkit
- [ ] ROCm/HIP
- [ ] NVIDIA Nsight
- [ ] rocprof
- [ ] TensorFlow/PyTorch
- [ ] MLPerf benchmarks

### Cloud Platforms (as available):
- [ ] AWS EC2 (HPC instances)
- [ ] Azure (HPC VMs)
- [ ] Google Cloud Platform

---

## Success Metrics

By the end of 6 months, interns should be able to:
1. Independently run and analyze standard HPC benchmarks
2. Profile applications and identify performance bottlenecks
3. Make informed recommendations for AMD vs Intel hardware selection
4. Optimize code for different architectures
5. Conduct GPU/AI benchmarking studies
6. Compare native vs cloud HPC performance
7. Produce professional technical reports
8. Contribute to team projects

---

## Manager's Monthly Checklist

- [ ] Review previous month's assignments
- [ ] Conduct one-on-one meetings
- [ ] Provide access to necessary resources
- [ ] Arrange knowledge sharing sessions with team members
- [ ] Monitor progress and adjust plan as needed
- [ ] Provide feedback on presentations
- [ ] Ensure interns have challenging but achievable work
- [ ] Foster collaboration among interns

---

## Notes & Customization

This plan is designed to be flexible. Adjust based on:
- Intern's prior knowledge and skills
- Available hardware and software resources
- Current team priorities and projects
- Emerging technologies and benchmarks
- Intern interests and career goals

**Important:** Ensure all interns have proper access to systems, documentation, and support channels from day one.
