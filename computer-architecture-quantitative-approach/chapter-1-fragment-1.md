# Chapter 1: Fundamentals of Quantitative Design and Analysis

## Introduction & Classes of Computing
**Computer architecture** encompasses the design of a computer system at the interface between hardware and software, optimizing for performance, energy efficiency, cost, and dependability across five major classes:
- **Personal Mobile Devices (PMD)**: Battery-operated, cost-sensitive, emphasize energy efficiency
- **Desktop Computing**: Performance and graphics-focused, price-performance optimization
- **Servers**: Availability, scalability, throughput-oriented, support large-scale services
- **Clusters/Warehouse-Scale Computers**: Massive parallelism, focus on price-performance and power efficiency
- **Embedded Computers**: Application-specific, wide performance range, cost and power constraints

## Defining Computer Architecture
**Instruction Set Architecture (ISA)**: The programmer-visible interface defining instructions, registers, memory model, and I/O. Modern ISAs (x86, ARM, RISC-V) serve as contracts between software and hardware.

**Computer Organization**: Implementation details including pipeline depth, cache sizes, and instruction-level parallelism—transparent to programmers but critical for performance.

## Technology Trends
**Moore's Law Evolution**: Transistor density doubles ~2 years, but Dennard scaling ended (~2006), leading to power wall. Single-thread performance improvement slowed from 52%/year (1986-2003) to ~3%/year post-2015.

**Key Technology Drivers**:
- **Integrated Circuits**: Logic transistors scale but wire delay dominates
- **DRAM**: 40%/year density improvement, bandwidth lags processor speed (memory wall)
- **Storage**: Flash replacing HDDs for performance-critical applications
- **Network**: Bandwidth improving faster than latency

## Power and Energy
**Dynamic Power**: P = ½ × Capacitive load × Voltage² × Frequency
- Voltage scaling limited by threshold voltage and reliability
- Power wall: Cannot dissipate heat from higher frequencies

**Static Power**: Leakage current increases with smaller transistors
**Energy Efficiency**: Energy = Power × Time; optimize for energy-delay product

## Cost Economics
**Cost Factors**:
- Die cost = Wafer cost / (Dies per wafer × Yield)
- Yield decreases with larger die area (exponentially with defects)
- Volume manufacturing reduces cost through learning curve
- Total cost includes NRE, direct costs, and gross margin

## Dependability
**Reliability Metrics**:
- **MTTF** (Mean Time To Failure): Average operational time before failure
- **MTTR** (Mean Time To Repair): Average repair time
- **MTBF** = MTTF + MTTR
- **Availability** = MTTF / (MTTF + MTTR)
- **FIT** (Failures In Time): Failures per billion hours

## Performance Measurement
**Execution Time**: Primary metric for individual programs
- CPU Time = Instruction Count × CPI × Clock Period
- **CPI** (Cycles Per Instruction): Average cycles per instruction

**Throughput**: Tasks completed per unit time (servers/embedded systems)

**Benchmarks**: 
- SPEC CPU for general-purpose computing
- TPC for transaction processing
- Domain-specific suites for specialized workloads

## Quantitative Design Principles
1. **Make the Common Case Fast** (Amdahl's Law):
   - Speedup = 1 / [(1-F) + F/S], where F = fraction enhanced, S = speedup of enhancement
   - Diminishing returns from optimizing small portions of execution

2. **Focus on Parallelism**: Instruction-level, data-level, thread-level, request-level
   - Strong scaling vs. weak scaling considerations

3. **Principle of Locality**: 
   - Temporal: Recently accessed items likely reaccessed
   - Spatial: Nearby items likely accessed together

4. **Performance via Prediction**: Branch prediction, prefetching, speculation

## Fallacies and Pitfalls
- **Fallacy**: Performance tracks clock frequency linearly (ignores CPI, memory stalls)
- **Fallacy**: Benchmarks remain valid indefinitely (workloads evolve)
- **Pitfall**: MIPS as performance metric (varies with instruction mix)
- **Pitfall**: Ignoring Amdahl's Law implications for parallel systems
- **Fallacy**: Hardware enhancements alone determine performance (software critical)

## Key Takeaway
Modern computer architecture requires balancing multiple constraints—performance, power, cost, and dependability—using quantitative analysis. The end of Dennard scaling and slowing Moore's Law demand innovative approaches: specialized architectures (GPUs, TPUs), aggressive parallelism, and hardware-software co-design. Success requires understanding both technology trends and fundamental design principles to make informed trade-offs.
