# PGC-3: Synchronization Techniques in Parallel Computing

## Project Overview

Synchronization plays an important role in parallel programming because multiple threads may access and modify shared resources simultaneously.

This experiment explores different synchronization techniques used in shared-memory parallel applications. The implementations include unsynchronized execution, OpenMP critical sections, atomic operations, barriers, OpenMP locks and POSIX semaphores.

The main focus is to study how these mechanisms affect program correctness, execution time and performance when multiple threads compete for a shared counter.

A workload of **10,000,000 shared counter increments** is used to evaluate performance across different thread configurations.

---

## 1. Objectives

The experiment aims to:

- Understand synchronization requirements in multithreaded applications.
- Demonstrate race conditions through concurrent counter updates.
- Implement mutual exclusion using critical sections.
- Explore atomic operations for safe shared-variable updates.
- Study barrier synchronization between threads.
- Implement synchronization using POSIX semaphores.
- Compare different synchronization mechanisms.
- Measure execution time and computational throughput.
- Analyse performance degradation under increasing thread contention.

## 2. Synchronization Techniques Studied

The following mechanisms are implemented and evaluated.

### 2.1 Unsynchronized Execution (Race Condition)

This implementation allows multiple threads to update a shared counter without synchronization.

When multiple threads perform read-modify-write operations simultaneously, some updates may be lost.

**Observation:** The final counter value can become incorrect because of concurrent memory access.

### 2.2 Critical Section

OpenMP critical sections ensure that only one thread executes a protected section of code at a time.

Implementation directive:

```c
#pragma omp critical
```

This prevents simultaneous updates to the shared counter and maintains correctness.

However, threads must wait for access to the protected section, which can increase execution time.

### 2.3 Atomic Operations

Atomic operations ensure that a shared-variable update is performed as one indivisible operation.

Implementation directive:

```c
#pragma omp atomic
```

Unlike a general critical section, atomic operations are designed for specific shared-memory operations and can reduce synchronization overhead.

### 2.4 Barrier Synchronization

A barrier provides a synchronization point for a group of threads.

Implementation directive:

```c
#pragma omp barrier
```

Every thread must reach the barrier before any thread can proceed beyond it.

This is useful when a parallel program contains multiple execution phases.

### 2.5 OpenMP Locks

OpenMP locks provide explicit control over mutual exclusion.

Important functions:

- `omp_init_lock()`
- `omp_set_lock()`
- `omp_unset_lock()`
- `omp_destroy_lock()`

Locks prevent multiple threads from modifying protected shared data simultaneously.

### 2.6 POSIX Semaphores

POSIX semaphores provide synchronization through a counter-based mechanism.

Important functions:

- `sem_init()`
- `sem_wait()`
- `sem_post()`
- `sem_destroy()`

The experiment uses semaphore synchronization to maintain correctness during concurrent counter updates.

---

## 3. Implementation Summary

| Program | Source file | Purpose |
|---|---|---|
| Program 1 | `race.c` | Demonstrates unsynchronized counter updates |
| Program 2 | `critical.c` | Implements OpenMP critical sections |
| Program 3 | `atomic.c` | Uses atomic operations |
| Program 4 | `barrier.c` | Demonstrates phased thread synchronization |
| Program 5 | `semaphore.c` | Implements POSIX semaphore synchronization |
| Program 6 | `compare_sync.c` | Compares synchronization performance |
| Build configuration | `Makefile` | Automates compilation |

All implementation files are maintained inside the `src/` directory.

The laboratory manual is maintained separately inside `docs/`.

## 4. Experimental Configuration

The comparison benchmark performs ten million shared counter increments.

| Parameter | Configuration |
|---|---|
| Total increments | 10,000,000 |
| Thread configurations | 1, 2, 4, 8 |
| Programming language | C |
| Parallel framework | OpenMP |
| Synchronization library | POSIX Semaphores |
| Compiler | GCC |
| Development environment | WSL Ubuntu |
| Expected benchmark counter | 10,000,000 |

The semaphore demonstration uses a separate workload of 200,000 increments.

## 5. Experimental Performance Results

The following measurements were obtained from the `compare_sync` benchmark.

### 5.1 Execution Time and Correctness

| Mechanism | Threads | Final Counter | Execution Time (s) |
|---|---:|---:|---:|
| Race | 1 | 10,000,000 | 0.0898 |
| Race | 2 | 4,757,077 | 0.8628 |
| Race | 4 | 2,407,346 | 0.0871 |
| Race | 8 | 1,524,653 | 0.1044 |
| Atomic | 1 | 10,000,000 | 0.0262 |
| Atomic | 2 | 10,000,000 | 0.1178 |
| Atomic | 4 | 10,000,000 | 0.1362 |
| Atomic | 8 | 10,000,000 | 0.1867 |
| Critical | 1 | 10,000,000 | 0.0715 |
| Critical | 2 | 10,000,000 | 0.3884 |
| Critical | 4 | 10,000,000 | 0.8596 |
| Critical | 8 | 10,000,000 | 1.4656 |
| OpenMP Lock | 1 | 10,000,000 | 0.0774 |
| OpenMP Lock | 2 | 10,000,000 | 0.5356 |
| OpenMP Lock | 4 | 10,000,000 | 1.2421 |
| OpenMP Lock | 8 | 10,000,000 | 2.4512 |

### 5.2 Performance Overhead

| Mechanism | Threads | Overhead |
|---|---:|---:|
| Race | 1 | 1.00× |
| Race | 2 | 9.61× |
| Race | 4 | 0.97× |
| Race | 8 | 1.16× |
| Atomic | 1 | 1.00× |
| Atomic | 2 | 4.50× |
| Atomic | 4 | 5.20× |
| Atomic | 8 | 7.13× |
| Critical | 1 | 1.00× |
| Critical | 2 | 5.43× |
| Critical | 4 | 12.02× |
| Critical | 8 | 20.50× |
| OpenMP Lock | 1 | 1.00× |
| OpenMP Lock | 2 | 6.92× |
| OpenMP Lock | 4 | 16.05× |
| OpenMP Lock | 8 | 31.67× |

Overhead is calculated as:

\[
Overhead=\frac{T_P}{T_1}
\]

where \(T_P\) is the execution time with P threads and \(T_1\) is the single-thread execution time for the same mechanism.

### 5.3 Computational Throughput

Throughput measures the number of operations completed per second.

\[
Throughput=\frac{N}{T_P\times10^6}
\]

The unit used is Mops/s (million operations per second).

| Mechanism | Threads | Throughput (Mops/s) |
|---|---:|---:|
| Race | 1 | 111.36 |
| Race | 2 | 11.59 |
| Race | 4 | 114.81 |
| Race | 8 | 95.79 |
| Atomic | 1 | 381.68 |
| Atomic | 2 | 84.89 |
| Atomic | 4 | 73.42 |
| Atomic | 8 | 53.56 |
| Critical | 1 | 139.86 |
| Critical | 2 | 25.75 |
| Critical | 4 | 11.63 |
| Critical | 8 | 6.82 |
| OpenMP Lock | 1 | 129.20 |
| OpenMP Lock | 2 | 18.67 |
| OpenMP Lock | 4 | 8.05 |
| OpenMP Lock | 8 | 4.08 |

## 6. Analysis of Experimental Findings

### Atomic Operations

Atomic operations provided the best performance among the synchronization methods in the eight-thread comparison.

The measured execution time was 0.1867 seconds, with a throughput of 53.56 Mops/s.

At eight threads, atomic operations were approximately:

- 7.85× faster than critical sections.
- 13.13× faster than OpenMP locks.

They also maintained the expected counter value of 10,000,000.

### Race Conditions

The unsynchronized implementation produced incorrect counter values as the number of threads increased.

Recorded data loss:

| Threads | Final Counter | Lost Updates |
|---:|---:|---:|
| 2 | 4,757,077 | 52.43% |
| 4 | 2,407,346 | 75.93% |
| 8 | 1,524,653 | 84.75% |

The standalone race condition program also recorded a final counter value of 1,039,283 out of 10,000,000 increments, corresponding to 89.61% data loss.

This demonstrates why synchronization is essential when multiple threads modify shared variables.

### Critical Sections

Critical sections maintain correctness by allowing only one thread to execute the protected operation at a time.

However, increasing thread contention results in longer waiting times.

At eight threads, execution time increased from 0.0715 seconds to 1.4656 seconds, representing a 20.50× overhead.

### OpenMP Locks

OpenMP locks also ensure mutual exclusion, but their measured overhead increased considerably with additional threads.

At eight threads, the execution time reached 2.4512 seconds, corresponding to a 31.67× overhead.

### Barrier Synchronization

The barrier experiment demonstrates phased execution.

All participating threads must reach the synchronization point before proceeding to the next phase.

This ensures proper coordination when different stages of a parallel computation depend on one another.

### POSIX Semaphores

The semaphore implementation successfully maintained the expected counter value of 200,000.

Semaphores provide a general-purpose synchronization mechanism that can also be used in producer-consumer and resource-management problems.

## 7. Graphical Performance Analysis

The experiment includes generated graphs to make the benchmark comparisons easier to understand.

The `graphs/` directory contains:

- Performance comparison dashboard.
- Execution time comparison.
- Thread contention overhead analysis.
- Throughput and data-loss visualisations.

### Performance Dashboard

The combined dashboard presents the measured behaviour of the synchronization mechanisms across different thread configurations.

It helps identify the relationship between execution time, throughput, synchronization overhead and lost updates.

The contention analysis further illustrates how critical sections and locks become expensive when many threads compete for the same resource.

## 8. Repository Organisation

```text
PGC-3/
│
├── README.md
├── .gitignore
│
├── docs/
│   └── Exp_3_Synchronization_Mechanisms.pdf
│
├── graphs/
│   └── Performance charts and dashboards
│
├── images/
│   └── Terminal execution screenshots
│
├── scripts/
│   └── generate_charts.py
│
└── src/
    ├── race.c
    ├── critical.c
    ├── atomic.c
    ├── barrier.c
    ├── semaphore.c
    ├── compare_sync.c
    └── Makefile
```

## 9. Compilation and Execution

The programs can be compiled in a Linux environment using GCC with OpenMP and POSIX thread support.

### Compile using Makefile

Navigate to the source directory:

```bash
cd src
```

Compile the programs:

```bash
make
```

### Individual Compilation

Race condition:

```bash
gcc -Wall -O2 -fopenmp race.c -o race
./race
```

Critical section:

```bash
gcc -Wall -O2 -fopenmp critical.c -o critical
./critical
```

Atomic operation:

```bash
gcc -Wall -O2 -fopenmp atomic.c -o atomic
./atomic
```

Barrier:

```bash
gcc -Wall -O2 -fopenmp barrier.c -o barrier
./barrier
```

POSIX semaphore:

```bash
gcc -Wall -O2 -fopenmp -pthread semaphore.c -o semaphore
./semaphore
```

Comparison benchmark:

```bash
gcc -Wall -O2 -fopenmp compare_sync.c -o compare_sync
./compare_sync
```

### Generate Graphs

From the repository root:

```bash
python3 scripts/generate_charts.py
```

## 10. Important Observations

The experiment demonstrates several important principles of concurrent programming:

1. Shared variables must be protected when multiple threads update them.
2. Race conditions can result in significant data loss.
3. Atomic operations provide efficient protection for simple shared-variable updates.
4. Critical sections guarantee mutual exclusion but can introduce waiting time.
5. OpenMP locks provide explicit control over access to shared resources.
6. Barriers coordinate multiple stages of parallel execution.
7. POSIX semaphores support synchronization through counter-based resource management.
8. Performance depends on the synchronization method and the amount of thread contention.

## 11. Conclusion

This experiment provided a practical comparison of different synchronization techniques used in parallel applications.

Race conditions demonstrated the problems caused by simultaneous unsynchronized updates. Critical sections, atomic operations, locks and semaphores were implemented to maintain correct access to shared resources.

The benchmark results showed that atomic operations achieved the best performance among the tested synchronization methods for the shared counter workload.

Critical sections and OpenMP locks maintained correctness but experienced considerable execution-time overhead under high contention.

The barrier experiment also demonstrated how threads can be coordinated across multiple execution phases.

Overall, the experiment improved the understanding of data races, mutual exclusion, synchronization and performance trade-offs in parallel programming.

---

**Course:** Parallel and GPU Computing Lab

**Experiment:** 3 – Synchronization Mechanisms in Parallel Programs

**Programming Language:** C

**Parallel Framework:** OpenMP

**Synchronization Technologies:** Atomic Operations, Critical Sections, Locks, Barriers and POSIX Semaphores

**Benchmark Workload:** 10,000,000 Shared Counter Increments
