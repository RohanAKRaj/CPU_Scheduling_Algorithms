# 🖥️ CPU Scheduling Algorithms in C++

[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/) [![Make](https://img.shields.io/badge/Build-Make-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)](https://www.gnu.org/software/make/) [![Algorithms](https://img.shields.io/badge/Algorithms-8-6366F1?style=for-the-badge)](#-scheduling-algorithms) [![License](https://img.shields.io/badge/License-MIT-2E8B57?style=for-the-badge)](#)

---

## 📖 Project Overview

Operating systems must decide, at every instant, which of several competing processes gets the CPU next — a decision that directly affects **waiting time, turnaround time, and system throughput**. This project implements and simulates **eight classic CPU scheduling algorithms** in C++, letting you feed in a custom workload and see exactly how each policy behaves.

The simulator supports both a **trace mode** (a instant-by-instant timeline of what's running) and a **stats mode** (aggregate waiting/turnaround statistics per process), so you can both visualize scheduling decisions and quantitatively compare policies.

---

## 🎯 Project Objectives

- Simulate classic CPU scheduling policies from a simple text-based input format.
- Compare **preemptive vs. non-preemptive** scheduling behavior on the same workload.
- Demonstrate how **priority aging** solves starvation in priority-based schedulers.
- Provide instant-by-instant timelines (trace) and aggregate statistics (stats) for analysis.
- Build a lightweight, dependency-free simulator that compiles with just `g++` and `make`.

---

## ✨ Key Features

- 🕐 First Come First Serve (FCFS) simulation
- 🔁 Round Robin (RR) with a variable time quantum
- 📏 Shortest Process Next (SPN) — non-preemptive shortest-job-first
- ⏱️ Shortest Remaining Time (SRT) — preemptive shortest-job-first
- 📈 Highest Response Ratio Next (HRRN) — starvation-resistant, non-preemptive
- 🌀 Feedback (FB) and Feedback with varying quantum (FBV) — multi-level queues
- 📊 Aging — priority-based scheduling with starvation prevention
- 🧾 Trace mode (timeline) and stats mode (waiting/turnaround averages)
- 🧪 Ready-to-run testcases included

---

# 🛠️ Tech Stack

| Category                | Technologies       |
| ------------------------ | ------------------ |
| Programming Language     | C++                |
| Build System              | Make, g++           |
| Simulation Style          | Discrete-event, instant-by-instant |
| Version Control           | Git & GitHub        |

---

# 📂 Project Structure

```
CPU-Scheduling-Algorithms/
│
├── src/
│   ├── main.cpp
│   ├── process.h / process.cpp
│   ├── scheduler.h / scheduler.cpp
│   └── ...
│
├── testcases/
│   ├── testcase1.txt
│   ├── testcase2.txt
│   └── ...
│
├── Makefile
├── README.md
└── LICENSE
```

---

# 🔄 Scheduling Workflow

Every algorithm follows the same overall simulation loop — read the workload, advance the simulation clock instant by instant, apply the policy's selection rule, and record either a trace or aggregate statistics.

```mermaid
flowchart LR
    A[Read input: mode, policies, processes] --> B[Initialize ready queue<br/>at time = 0]
    B --> C{Advance simulation<br/>clock by 1 instant}
    C --> D[Admit newly arrived<br/>processes into ready queue]
    D --> E[Apply policy's selection rule<br/>FCFS / RR / SPN / SRT / HRRN / FB / Aging]
    E --> F[Run selected process<br/>for this instant]
    F --> G{All processes<br/>complete?}
    G -->|No| C
    G -->|Yes| H[Output trace timeline<br/>or stats summary]
```

---

# 🤖 Scheduling Algorithms

| # | Algorithm | Type | Purpose |
| --- | --- | --- | --- |
| 1 | 🕐 FCFS | Non-preemptive | Simplest baseline — runs processes strictly in arrival order |
| 2 | 🔁 Round Robin (RR) | Preemptive | Time-shares the CPU fairly using a configurable quantum |
| 3 | 📏 SPN | Non-preemptive | Minimizes waiting time by running the shortest job first |
| 4 | ⏱️ SRT | Preemptive | Preemptive version of SPN — reacts to newly arrived shorter jobs |
| 5 | 📈 HRRN | Non-preemptive | Balances short-job priority with fairness via response ratio |
| 6 | 🌀 FB-1 | Preemptive | Multi-level feedback queues, all with quantum = 1 |
| 7 | 🌀 FB-2i | Preemptive | Multi-level feedback queues, quantum doubles per level |
| 8 | 📊 Aging | Preemptive | Increments waiting-process priority each tick to prevent starvation |

### Evaluation Considerations

Each policy is evaluated on the same kind of criteria used to compare real OS schedulers:

- **Waiting Time** – time a process spends ready but not running.
- **Turnaround Time** – total time from arrival to completion.
- **Response Time** – time from arrival to first execution (most relevant for RR/FB).
- **Starvation Resistance** – whether long-waiting processes are guaranteed to eventually run (HRRN, Aging).

---

# 📈 Algorithm Behavior Comparison

| Algorithm | Preemptive? | Needs Burst Time Upfront? | Starvation Risk |
| --- | --- | --- | --- |
| FCFS | ❌ No | ✅ Yes | Low (simple order) |
| Round Robin | ✅ Yes | ❌ No | None |
| SPN | ❌ No | ✅ Yes | High for long jobs |
| SRT | ✅ Yes | ✅ Yes | High for long jobs |
| HRRN | ❌ No | ✅ Yes | 🏆 None (response ratio grows with wait) |
| Feedback (FB/FBV) | ✅ Yes | ❌ No | Moderate |
| Aging | ✅ Yes | ❌ No (uses priority) | 🏆 None (priority grows with wait) |

> **🏆 Best for starvation resistance:** HRRN and Aging both guarantee that a process's scheduling priority increases the longer it waits, so no process is starved indefinitely.

---

# 📷 Visual Reference

## 🕐 FCFS Execution Timeline

Three processes arriving at t = 0, 1, 2 with burst times 5, 3, 2 — FCFS runs them strictly in arrival order:

```mermaid
gantt
    title FCFS Execution Order
    dateFormat X
    axisFormat %s
    section CPU
    P1 (burst 5) :done, p1, 0, 5
    P2 (burst 3) :active, p2, 5, 3
    P3 (burst 2) :         p3, 8, 2
```

## 🌀 Feedback Multi-Level Queues

```mermaid
flowchart TB
    Q0["Queue 0 (highest priority, q=1)"] -->|quantum expires| Q1["Queue 1 (q=2)"]
    Q1 -->|quantum expires| Q2["Queue 2 (q=4)"]
    Q2 -->|quantum expires| Q3["Queue 3 (lowest priority)"]
    New([New process]) --> Q0
    Q0 -->|finishes| Done([Complete])
    Q1 -->|finishes| Done
    Q2 -->|finishes| Done
    Q3 -->|finishes| Done
```

## 📊 Aging Priority Update Cycle

```mermaid
flowchart LR
    A[Scheduler invoked] --> B[Reset current process<br/>to its initial priority]
    B --> C[Increment priority of every<br/>other ready process by 1]
    C --> D[Select highest-priority<br/>eligible process to run]
    D --> A
```

---

# 🚀 Installation

```bash
git clone https://github.com/yousefkotp/CPU-Scheduling-Algorithms.git

cd CPU-Scheduling-Algorithms

sudo apt-get install g++ make

make

./scheduler < testcases/testcase1.txt
```

---

# 📥 Input Format

| Line | Content |
| --- | --- |
| 1 | `trace` or `stats` |
| 2 | Comma-separated list of policies to run, with parameters where applicable |
| 3 | Last instant to simulate (used for the timeline) |
| 4 | Number of processes to simulate |
| 5+ | One process description per line |

**Policy codes:**

| Code | Algorithm |
| --- | --- |
| 1 | FCFS |
| 2-`q` | Round Robin, quantum `q` |
| 3 | SPN |
| 4 | SRT |
| 5 | HRRN |
| 6 | FB-1 |
| 7 | FB-2i |
| 8-`q` | Aging, quantum `q` |

For example, `2-4` means Round Robin with `q=4`, and `8-1` means Aging with `q=1`.

**Process line format:**

- Algorithms 1–7: `name, arrival_time, service_time`
- Algorithm 8 (Aging): `name, arrival_time, priority`

> **Note:** Processes are assumed sorted by arrival time. If two processes share the same arrival time, the one with lower priority is assumed to arrive first.

Check the [testcases](https://github.com/yousefkotp/CPU-Scheduling-Algorithms/tree/main/testcases) directory for concrete examples.

---

# 🚀 Future Enhancements

- Interactive web-based visualization of the simulation timeline
- Support for multi-core / multi-CPU scheduling
- Additional policies (e.g., Multilevel Queue with fixed classes, EDF)
- Automated waiting/turnaround-time benchmarking across policies
- Export trace output to CSV or JSON for external analysis

---

# 📌 Applications

- Operating Systems coursework and teaching demos
- Benchmarking scheduling policy trade-offs
- Prototyping custom scheduling heuristics
- Visualizing preemption and starvation behavior

---

# 👨‍💻 Contributors

**Yousef Kotp**
🐙 GitHub: [github.com/yousefkotp](https://github.com/yousefkotp)

**Adham Mohammed**
🐙 GitHub: [github.com/adhammohamed1](https://github.com/adhammohamed1)
