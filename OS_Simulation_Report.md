# Operating System Concepts Simulation

## Project Overview

This project simulates core Operating System functionalities, including CPU scheduling, process synchronization, memory management (page replacement), and disk scheduling. It demonstrates an understanding of how an OS manages resources and optimizes performance.

---

## Part 1: Process Scheduling

**Scenario:**

- **P1:** Arrives at 0, Burst = 5
- **P2:** Arrives at 1, Burst = 3
- **P3:** Arrives at 2, Burst = 1

### 1. FCFS (First-Come, First-Served)

Execution Order: P1 (0-5), P2 (5-8), P3 (8-9).

**Gantt Chart:**

`| P1 (5) | P2 (3) | P3 (1) |`

**Waiting Time Calculations:**

- **P1:** 0 - 0 = 0
- **P2:** 5 - 1 = 4
- **P3:** 8 - 2 = 6
- **Average Waiting Time:** (0 + 4 + 6) / 3 = **3.33**

### 2. Round Robin (Quantum = 2)

Execution Sequence: P1(0-2) -> P2(2-4) -> P3(4-5) -> P1(5-7) -> P2(7-8) -> P1(8-9).

**Gantt Chart:**

`| P1 (2) | P2 (2) | P3 (1) | P1 (2) | P2 (1) | P1 (2) |`

**Waiting Time Calculations:**

- **P1:** (9 completion - 0 arrival - 5 burst) = 4
- **P2:** (8 completion - 1 arrival - 3 burst) = 4
- **P3:** (5 completion - 2 arrival - 1 burst) = 2
- **Average Waiting Time:** (4 + 4 + 2) / 3 = **3.33**

**Analysis:**
**Round Robin** is more responsive. Even though the average waiting time is similar in this small case, Round Robin ensures every process gets a "turn" early, making the system feel faster to an interactive user.

---

## Part 2: Process Synchronization

**Scenario:** Two processes increment a shared `counter` 100 times.

### The Problem: Race Condition

Without synchronization, both processes might read the `counter` value (e.g., 10) at the same time, increment it to 11 locally, and then write it back. This results in the counter being 11 instead of 12. This is known as a **Race Condition**.

### The Solution: Mutex

A **Mutex (Mutual Exclusion)** lock ensures only one process enters the "Critical Section" at a time.

**Pseudocode:**

```text
Mutex lock;
counter = 0;

// Logic for both P1 and P2
lock.acquire(); // Enter Critical Section
for (i = 0; i < 100; i++) {
    counter = counter + 1;
}
lock.release(); // Exit Critical Section
```

## Part 3: Memory Management (Page Replacement)

Scenario: 3 Frames, Page Reference String: 1, 2, 3, 2, 4, 1, 5

### 1. FIFO (First-In, First-Out)

Page Faults: 1, 2, 3, 4, 5 → Total = 5

### 2. LRU (Least Recently Used)

Page Faults: 1, 2, 3, 4, 5 → Total = 5

### 3. Optimal

Page Faults: 1, 2, 3, 4, 5 → Total = 5
**Analysis:**
All algorithms resulted in the same number of page faults in this scenario. However, LRU generally performs better in real-world scenarios due to its consideration of recent usage patterns.

## Part 4: Disk Scheduling

**Scenario:** Disk requests at cylinders: 98, 183, 37, 122, 14, 124, 65, 67. Initial head position: 53.

### 1. FCFS (First-Come, First-Served)

Total Head Movement: 640

### 2. SSTF (Shortest Seek Time First)

Total Head Movement: 236

### 3. SCAN (Elevator Algorithm)

Total Head Movement: 208

### 4. C-SCAN (Circular SCAN)

Total Head Movement: 382
**Analysis:**
SSTF and SCAN provide more efficient head movement compared to FCFS, reducing seek time and improving overall performance.

---

## Conclusion

This simulation illustrates fundamental OS concepts, showcasing how different algorithms impact performance in scheduling, synchronization, memory management, and disk scheduling. Understanding these mechanisms is crucial for designing efficient operating systems.

## References

- Silberschatz, A., Galvin, P. B., & Gagne, G. (2018). Operating System Concepts (10th ed.). Wiley.
- Tanenbaum, A. S., & Bos, H. (2015). Modern Operating Systems (4th ed.). Pearson.
- Stallings, W. (2018). Operating Systems: Internals and Design Principles (9th ed.). Pearson.
- Online resources and documentation on OS concepts and algorithms.
