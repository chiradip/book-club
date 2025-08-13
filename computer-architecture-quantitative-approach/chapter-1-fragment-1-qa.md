# Study Group Q&A: Chapter 1 - Fundamentals of Quantitative Design and Analysis

## Basic Concepts

**Q1: Can someone explain the difference between ISA and microarchitecture? I keep mixing them up.**

A: Think of ISA as the "contract" between software and hardware - it's what the programmer sees (instructions, registers, memory model). Microarchitecture is HOW you implement that contract - like whether you use a 5-stage or 10-stage pipeline, cache sizes, branch predictors. Multiple microarchitectures can implement the same ISA. For example, Intel's Core i7 and AMD's Ryzen both implement x86-64 ISA but with very different internal designs.

**Q2: What exactly ended around 2006 with Dennard scaling? Why is this such a big deal?**

A: Dennard scaling meant that as transistors got smaller, they used less power at the same rate - so you could increase frequency without increasing power density. This ended because:
- Voltage couldn't scale down anymore (hit threshold voltage limits)
- Leakage current increased dramatically with smaller transistors
- Result: Power density now increases with more transistors, creating the "power wall"
This forced the shift from frequency scaling to multicore processors.

## Performance Calculations

**Q3: I'm stuck on this problem: A program runs in 10 seconds on Computer A with a 2.5 GHz clock. We want to design Computer B to run it in 6 seconds with a 3 GHz clock. If Computer A has CPI of 2.0, what CPI does Computer B need?**

A: Let's use the performance equation: CPU Time = IC × CPI × Clock Period
- Computer A: 10 = IC × 2.0 × (1/2.5×10⁹)
- So IC = 10 × 2.5×10⁹ / 2.0 = 12.5×10⁹ instructions
- Computer B: 6 = 12.5×10⁹ × CPI_B × (1/3×10⁹)
- CPI_B = 6 × 3×10⁹ / 12.5×10⁹ = 1.44

**Q4: How do you actually use Amdahl's Law? Like if 70% of a program can be parallelized and we have 4 cores?**

A: Amdahl's Law: Speedup = 1 / [(1-F) + F/S]
- F = 0.7 (fraction that can be parallelized)
- S = 4 (speedup of that fraction with 4 cores)
- Speedup = 1 / [(1-0.7) + 0.7/4] = 1 / [0.3 + 0.175] = 1/0.475 = 2.1×
Note: We can't get 4× speedup even with 4 cores because 30% is still sequential!

## Power and Energy

**Q5: The dynamic power equation has voltage squared - why? And why can't we just keep lowering voltage?**

A: Voltage appears squared because:
- Power = Current × Voltage
- Current is proportional to Voltage (for switching)
- So Power ∝ V²

We can't keep lowering voltage because:
1. Threshold voltage sets a minimum (transistors won't switch reliably below it)
2. Lower voltage = slower transistors (affects frequency)
3. Noise margins decrease (reliability issues)

**Q6: What's the difference between power and energy optimization? When do we care about each?**

A: 
- **Power** = Rate of energy consumption (Watts) - Critical for cooling, power delivery
- **Energy** = Power × Time (Joules) - Critical for battery life, operating costs

Example: Mobile devices care about energy (battery life). Servers care about both - power for cooling costs, energy for electricity bills. Sometimes lower power but longer execution time means MORE total energy!

## Cost and Yield

**Q7: How does die size affect cost so dramatically?**

A: It's a double whammy:
1. **Fewer dies per wafer**: Wafers are circular, dies are rectangular - larger dies waste more edge space
2. **Yield decreases**: Yield = (1 + (Defects per area × Die area)/α)^(-α)
   
Example: If defects/cm² = 0.4, α = 4:
- 1 cm² die: Yield = 88%
- 4 cm² die: Yield = 55%
Combined with fewer dies per wafer, cost can increase 5-10× for 4× area!

## Dependability

**Q8: I don't get the difference between MTTF and MTBF. Aren't they basically the same?**

A: Not quite:
- **MTTF** = Mean Time To Failure (just the operational time)
- **MTTR** = Mean Time To Repair
- **MTBF** = MTTF + MTTR (includes repair time)

Example: If a server runs 1000 hours before failing (MTTF) and takes 10 hours to repair (MTTR), then MTBF = 1010 hours. Availability = 1000/1010 = 99.01%

## Benchmarking

**Q9: Why can't we just use MIPS (millions of instructions per second) to compare processors?**

A: MIPS is misleading because:
1. Different ISAs have different instruction capabilities (RISC vs CISC)
2. Compiler optimizations change instruction count
3. MIPS = Clock frequency / (CPI × 10⁶), but CPI varies with program

Example: Computer A at 1000 MIPS might be slower than Computer B at 800 MIPS if B's instructions do more work per instruction!

## Design Principles

**Q10: What's a real-world example of "Make the Common Case Fast"?**

A: Cache memory! Studies show ~90% of memory accesses hit in cache (locality principle). So we:
- Make cache access 1-2 cycles (fast!)
- Main memory access 100+ cycles (slow but rare)
- Result: Average memory access ≈ 0.9×1 + 0.1×100 = 10.9 cycles
Much better than making all memory accesses 50 cycles!

## Current Trends

**Q11: Why are GPUs and specialized processors (TPUs, etc.) becoming so important now?**

A: Several reasons converging:
1. End of Dennard scaling - can't just increase frequency
2. Dark silicon - can't power all transistors simultaneously
3. Domain-specific optimization - 10-100× efficiency gains possible
4. Parallelizable workloads (ML, graphics) are increasingly important

GPUs exploit data-level parallelism, TPUs optimize for matrix operations - both much more efficient than general-purpose CPUs for their domains.

**Q12: The book mentions "dark silicon" - what is that?**

A: Dark silicon refers to the portion of a chip that must be powered off at any time due to power constraints. Even though Moore's Law gives us more transistors, we can't power them all simultaneously without exceeding thermal limits. Typical modern chips can only power 20-30% of transistors at once, leading to specialized cores that are activated only when needed.

## Tricky Concepts

**Q13: In the performance equation, why does improving CPI sometimes make things worse overall?**

A: Because changes interact! Example:
- Original: IC = 1000, CPI = 2, Clock = 2 GHz → Time = 1 μs
- "Improvement": Complex branch predictor reduces mispredictions
  - New: IC = 1000, CPI = 1.8, but Clock = 1.5 GHz (longer critical path)
  - Time = 1000 × 1.8 / 1.5×10⁹ = 1.2 μs (SLOWER!)

Always consider all three factors: IC, CPI, and clock period.

**Q14: How do you know when to optimize for latency vs. throughput?**

A: Depends on the workload:
- **Latency**: Single-thread performance, interactive applications, gaming
- **Throughput**: Servers, batch processing, rendering farms

Example: A web server cares more about handling 10,000 requests/second (throughput) than making one request 10% faster (latency). A game cares more about frame time (latency) than total frames rendered per day (throughput).

## Practice Problem

**Q15: A data center has 10,000 servers. Each has MTTF of 3 years. How many failures per day should we expect?**

A: 
- MTTF = 3 years = 3 × 365 = 1095 days
- Failure rate per server = 1/1095 per day
- Expected failures = 10,000 × (1/1095) = 9.13 failures/day

This is why data centers need robust redundancy and quick repair procedures!
