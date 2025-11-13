# RT-Audit & HCBS Integration: Design Document

**Date:** 2025-11-13
**Status:** Draft
**Authors:** Juri Lelli, Claude Code

---

## Executive Summary

This document outlines the design for a unified **real-time scheduling testing framework** that combines the strengths of **[rt-audit](https://github.com/jlelli/rt-audit)** (taskset generation, schedulability analysis, log analysis) and **[HCBS-Test-Suite](https://github.com/Yurand2000/HCBS-Test-Suite)** (kernel stress testing, cgroup integration, comprehensive regression testing). While initially focused on **SCHED_DEADLINE/EDF**, the framework is designed to be extensible to other real-time scheduling algorithms (e.g., Rate Monotonic with SCHED_FIFO/RR). The goal is to create a cohesive, well-structured toolkit that serves both research/analysis needs and kernel validation requirements.

**Key Design Decisions:**
- **Primary Focus: SCHED_DEADLINE/EDF** with extensibility for other RT algorithms (RM, DM, etc.)
- **HCBS as Core Functionality:** Hierarchical scheduling support fully integrated from the start, not as an optional extension
- **Hybrid Language Approach:** Python for task generation and analysis, Rust test suite preserved for kernel validation
- **Reuse Existing HCBS Tests:** Maintain and extend the battle-tested Rust test suite rather than rewriting in Python
- **Algorithm Abstraction:** Design core library to support multiple scheduling policies

---

## 1. Background

### 1.1 Current State

#### RT-Audit ([GitHub](https://github.com/jlelli/rt-audit))
- **Language:** Python 3.6+
- **Focus:** Taskset generation, schedulability analysis, performance analysis
- **Strengths:**
  - UUniFast algorithm for realistic task generation
  - Dual schedulability tests (GFB + BCL)
  - rt-app integration for workload execution
  - Log analysis with deadline miss detection
  - Simple human-friendly taskset specifications (YAML/CSV)
  - Well-documented academic foundations
- **Limitations:**
  - No stress testing or kernel regression validation
  - No cgroup integration
  - Limited to global EDF analysis
  - No hierarchical scheduling support

#### HCBS-Test-Suite ([GitHub](https://github.com/Yurand2000/HCBS-Test-Suite))
- **Language:** Rust (nightly)
- **Focus:** HCBS kernel patch validation, stress testing, cgroup integration
- **Strengths:**
  - Comprehensive test categories (constraints, regression, stress, time)
  - Native cgroup v1/v2 support
  - Race condition detection through stress tests
  - RAII-based resource management
  - QoL tools for system setup
  - Periodic task execution with external C binaries
- **Limitations:**
  - Closed-source taskset generation/analysis
  - HCBS-specific (not general SCHED_DEADLINE)
  - Less theoretical analysis depth
  - More complex build system (Rust + static linking)

### 1.2 Common Ground

Both tools target **SCHED_DEADLINE** testing with shared concepts:
- Periodic/sporadic task model (WCET, Period, Deadline)
- Real-time parameter validation
- Integration with rt-app or equivalent task generators
- Bandwidth/utilization management
- Performance metric collection

---

## 2. Design Goals

### 2.1 Primary Objectives

1. **Unified Interface:** Single coherent toolkit with clear, consistent command-line interfaces
2. **Comprehensive Coverage:** Combine theoretical analysis with practical kernel validation
3. **HCBS Integration:** First-class support for both global EDF and hierarchical scheduling (HCBS)
4. **Maintainability:** Well-organized codebase with clear separation of concerns
5. **Accessibility:** Support both expert users (kernel developers) and researchers
6. **Reuse Battle-Tested Code:** Preserve existing HCBS Rust test suite while enhancing Python analysis tools

### 2.2 Non-Goals (Out of Scope)

- GUI development
- Real-time operating systems beyond Linux
- Non-real-time schedulers (CFS, SCHED_NORMAL, etc.)
- Production deployment tooling
- Hard real-time guarantees in userspace (kernel testing only)

---

## 3. Proposed Architecture

### 3.1 High-Level Structure

```
rt-audit/
├── core/                    # Core Python library
│   ├── taskgen/            # Task generation (UUniFast, etc.)
│   │   ├── base.py        # Base task/taskset classes
│   │   ├── periodic.py    # Periodic task generation
│   │   └── hierarchical.py # Hierarchical taskset generation
│   ├── analysis/           # Schedulability analysis
│   │   ├── base.py        # Abstract schedulability test interface
│   │   ├── edf/           # EDF-based algorithms
│   │   │   ├── global_edf.py  # Global EDF (GFB, BCL)
│   │   │   └── hierarchical.py # HCBS schedulability
│   │   └── fixed_priority/ # Fixed-priority algorithms (future)
│   │       ├── rm.py      # Rate Monotonic analysis
│   │       └── dm.py      # Deadline Monotonic analysis
│   ├── parsing/            # Log parsing and metrics
│   ├── cgroup/             # Cgroup v1/v2 abstraction (from HCBS concepts)
│   └── utils/              # Common utilities
│
├── tools/                   # Command-line tools (Python)
│   ├── generate            # Taskset generation (flat & hierarchical)
│   ├── validate            # Schedulability checking (global & HCBS)
│   ├── analyze             # Log analysis
│   ├── setup               # System setup (cgroups, rt-throttling)
│   ├── convert             # Format conversion (YAML/CSV to rt-app JSON)
│   └── test                # Test suite runner (orchestrates Rust tests)
│
├── test_suite_rs/          # Rust test suite (from HCBS-Test-Suite)
│   ├── src/
│   │   ├── lib.rs          # Shared library (cgroup, process, utils)
│   │   └── bin/            # Test binaries
│   │       ├── regression/ # Kernel regression tests
│   │       ├── stress/     # Stress tests
│   │       ├── constraints/# Constraint validation
│   │       ├── time/       # Timing benchmarks
│   │       ├── taskset/    # Generated taskset execution
│   │       └── tools/      # System utilities
│   └── Cargo.toml
│
├── tests/                   # Python unit/integration tests
│   ├── unit/               # Unit tests for core library
│   └── integration/        # Integration tests (Python + Rust)
│
├── docs/                   # Documentation
│   ├── api/               # API documentation
│   ├── tutorials/         # User guides
│   └── theory/            # Theoretical background (GFB, BCL, HCBS)
│
├── contrib/                # External integrations
│   ├── rt-app/            # rt-app wrapper/integration
│   └── periodic-task/     # Periodic task C binaries (from HCBS)
│
├── scripts/                # Build/deployment scripts
│   ├── build_rust.sh      # Build Rust test suite
│   └── install.sh         # Installation script
│
└── Makefile                # Unified build system
```

### 3.2 Component Breakdown

#### 3.2.1 Core Library (`core/`)

**Language:** Python 3.8+
**Rationale:**
- Excellent for scientific computing (NumPy, pandas for analysis)
- Rapid development and prototyping
- Better readability for algorithm implementation
- Rich ecosystem for data analysis and visualization
- Lower barrier to entry for researchers

**Key Modules:**

1. **taskgen:** Task generation algorithms
   - UUniFast (from rt-audit)
   - Period generation (harmonic, uniform, log-uniform)
   - WCET assignment strategies
   - System overhead modeling
   - Support for sporadic and periodic tasks

2. **analysis:** Schedulability analysis
   - GFB test (Goossens-Funk-Baruah)
   - BCL test (Bertogna-Cirinei-Lipari)
   - Density-based tests
   - Utilization bound analysis
   - Response time analysis (future)

3. **parsing:** Log parsing and metric extraction
   - rt-app log format
   - ftrace integration (future)
   - Deadline miss detection
   - Slack time analysis
   - Latency distribution

4. **cgroup:** Cgroup abstraction layer
   - Unified API for v1 and v2
   - Context managers for safe resource cleanup
   - Bandwidth configuration
   - Process migration
   - Hierarchy management

5. **utils:** Common utilities
   - Kernel version detection
   - Dependency checking
   - Configuration management
   - Error handling

#### 3.2.2 Command-Line Tools (`tools/`)

**Unified CLI Design:**
```bash
rt-audit <command> [options]
```

**Commands:**

1. **generate** - Generate tasksets (flat or hierarchical)
   ```bash
   # Global EDF taskset
   rt-audit generate --cpus 4 --tasks 8 --max-util 0.8 -o taskset.json

   # Hierarchical (HCBS) taskset
   rt-audit generate --hierarchical --cpus 4 --cgroups 3 --tasks 8 -o hcbs_taskset.json

   # From configuration file
   rt-audit generate --config taskset.yaml -o taskset.json

   # Create example templates
   rt-audit generate --examples   # Creates YAML/CSV examples
   ```

2. **validate** - Check schedulability (global or hierarchical)
   ```bash
   # Global EDF validation
   rt-audit validate taskset.json
   rt-audit validate taskset.json --test bcl
   rt-audit validate taskset.json --test all --verbose

   # HCBS validation
   rt-audit validate hcbs_taskset.json --hierarchical
   ```

3. **analyze** - Analyze execution logs
   ```bash
   rt-audit analyze rt-app-*.log
   rt-audit analyze --task task_0 --metrics slack,latency
   rt-audit analyze --export-csv results.csv
   ```

4. **setup** - System configuration
   ```bash
   rt-audit setup check-deps        # Check dependencies
   rt-audit setup mount-cgroups     # Mount cgroup filesystem
   rt-audit setup rt-throttle 950   # Configure rt_runtime_us
   rt-audit setup migrate-rt-tasks  # Move RT tasks to root cgroup
   ```

5. **convert** - Format conversion
   ```bash
   rt-audit convert design.yaml taskset.json
   rt-audit convert design.csv taskset.json
   ```

6. **run** - Execute tasksets (integration with rt-app)
   ```bash
   rt-audit run taskset.json --duration 60
   rt-audit run taskset.json --cgroup /test/deadline --duration 30
   ```

7. **test** - Run test suites
   ```bash
   rt-audit test regression           # Kernel regression tests
   rt-audit test stress --duration 60 # Stress tests
   rt-audit test constraints          # Constraint validation
   rt-audit test all                  # All tests
   ```

#### 3.2.3 Test Suites (`test_suite_rs/` - Rust)

**Preserved from HCBS-Test-Suite, with enhancements:**

1. **regression/** - Backward compatibility tests
   - SCHED_DEADLINE basic functionality
   - SCHED_FIFO/RR coexistence
   - Fair servers compatibility (`fair_server.rs`)
   - CPU affinity changes
   - Migration across CPUs

2. **stress/** - Race condition detection
   - Rapid policy changes (`switch_class.rs`)
   - Cgroup creation/destruction (`cgroup_make_destroy.rs`)
   - Runtime parameter modifications (`change_cgroup_runtime.rs`)
   - CPU affinity toggling (`change_pinning.rs`)
   - Process migration storms (`migrate.rs`)
   - Priority changes (`change_priority.rs`)

3. **constraints/** - Schedulability boundaries
   - Admission control validation
   - Bandwidth limit enforcement
   - Cgroup setup constraints (`cgroup_setup.rs`)
   - Overload scenarios

4. **time/** - Performance validation
   - Bandwidth consumption tests (`many_tasks.rs`)
   - Deadline miss detection
   - HCBS bandwidth accounting

5. **taskset/** - Generated taskset execution
   - Execute Python-generated tasksets
   - Validate theoretical analysis against real execution
   - HCBS hierarchy testing

6. **tools/** - System utilities
   - CPU hog (`tools/hog`)
   - Cgroup mounting (`tools/mount-cgroup-fs`)
   - RT bandwidth configuration (`tools/rt-bw-change`)
   - RT task migration (`tools/move-to-root`)
   - HRTICK control (`tools/hrtick`)
   - SCHED_DEADLINE setter (`tools/chrt`)

**Implementation Language:** Rust (preserve existing, well-tested code)
**Integration:** Called from Python CLI via `rt-audit test <suite>`
**Output Format:** JSON results for Python analysis

#### 3.2.4 HCBS Core Integration

**HCBS fully integrated in core library:**

**Components:**

1. **Hierarchical Analysis** (`core/analysis/hierarchical.py`)
   - HCBS schedulability tests
   - Bandwidth accounting for cgroup hierarchies
   - Hierarchical task generation algorithms

2. **Hierarchical Tasksets** (`core/taskgen/hierarchical.py`)
   - Generate cgroup hierarchies with bandwidth requirements
   - Assign tasks to cgroups
   - Calculate per-cgroup bandwidth allocations

3. **Cgroup Management** (`core/cgroup/`)
   - Unified v1/v2 interface (Python version of HCBS Rust abstractions)
   - Hierarchical cgroup creation
   - Bandwidth configuration at each level
   - Process assignment and migration

4. **Test Integration** (`test_suite_rs/`)
   - All existing HCBS tests preserved
   - Enhanced with Python-generated hierarchical tasksets
   - Validation of theoretical HCBS analysis

**Design Principle:** Global EDF and HCBS coexist naturally. Commands accept `--hierarchical` flag when needed.

#### 3.2.5 Multi-Algorithm Support

**Abstraction for Scheduling Policies:**

The framework is designed with an abstract interface to support multiple scheduling algorithms:

**Phase 1 (Current):**
- SCHED_DEADLINE (EDF-based)
  - Global EDF with GFB/BCL tests
  - Hierarchical EDF (HCBS)

**Phase 2+ (Future Extensions):**
- SCHED_FIFO/SCHED_RR (Fixed-priority)
  - Rate Monotonic (RM) schedulability analysis
  - Deadline Monotonic (DM) schedulability analysis
  - Response Time Analysis (RTA)
  - Partitioned and global fixed-priority scheduling

**Common Interface:**

```python
# core/analysis/base.py
from abc import ABC, abstractmethod

class SchedulabilityTest(ABC):
    """Abstract base class for schedulability tests."""

    @abstractmethod
    def is_schedulable(self, taskset: Taskset) -> bool:
        """Check if taskset is schedulable."""
        pass

    @abstractmethod
    def get_bound(self, taskset: Taskset) -> float:
        """Get schedulability bound for this test."""
        pass

# Implementations
class GFBTest(SchedulabilityTest):
    """Global EDF - Goossens-Funk-Baruah test."""
    def is_schedulable(self, taskset):
        return taskset.total_utilization <= (
            taskset.cpus - (taskset.cpus - 1) * taskset.max_utilization
        )

class RMTest(SchedulabilityTest):
    """Rate Monotonic - Liu & Layland bound."""
    def is_schedulable(self, taskset):
        if taskset.cpus > 1:
            # Use partitioned RM or global response time analysis
            return self._partitioned_rm(taskset)
        else:
            # Uniprocessor: U <= n(2^(1/n) - 1)
            n = len(taskset.tasks)
            bound = n * (2 ** (1/n) - 1)
            return taskset.total_utilization <= bound
```

**CLI Integration:**

```bash
# EDF (default for SCHED_DEADLINE)
rt-audit generate --policy edf --cpus 4 --tasks 8 -o taskset.json
rt-audit validate taskset.json --policy edf

# Rate Monotonic (SCHED_FIFO)
rt-audit generate --policy rm --cpus 4 --tasks 8 -o taskset_rm.json
rt-audit validate taskset_rm.json --policy rm

# Automatic detection based on scheduler field in JSON
rt-audit validate taskset.json  # detects policy from file
```

**Task Model Extensions:**

```python
@dataclass
class Task:
    name: str
    wcet_us: int
    period_us: int
    deadline_us: int

    # Scheduling policy
    policy: str = "edf"  # "edf", "rm", "dm", "fifo", "rr"
    priority: int = None  # For fixed-priority schedulers

    # Optional fields
    cpu_affinity: List[int] = None
    cgroup: str = None
```

**Migration Path:**
1. Keep current focus on EDF/DEADLINE
2. Design abstractions that don't preclude RM/DM support
3. Add fixed-priority support in later phases
4. Reuse HCBS test infrastructure for SCHED_FIFO hierarchies

---

## 4. Key Design Decisions

### 4.1 Language Choice - Hybrid Approach

**Primary: Python (Analysis & Generation)**
- Core library, CLI orchestration
- Task generation (UUniFast, hierarchical)
- Schedulability analysis (GFB, BCL, HCBS algorithms)
- Log parsing and statistical analysis
- **Rationale:** Scientific computing ecosystem (pandas, numpy), productivity, accessibility for researchers

**Secondary: Rust (Kernel Testing)**
- **Preserve existing HCBS test suite** (`test_suite_rs/`)
- Regression tests, stress tests, constraint validation
- Cgroup manipulation, process management
- Low-level kernel interaction
- **Rationale:** Already battle-tested, memory safety for concurrent tests, RAII for resource cleanup

**Tertiary: C (Task Execution)**
- `periodic_task` / `periodic_thread` binaries (from HCBS)
- Deterministic real-time execution
- **Rationale:** Minimal overhead, precise timing

**Integration Strategy:**
- Python CLI calls Rust test binaries as subprocesses
- Shared configuration format (JSON/YAML)
- Rust tests export results in JSON for Python analysis
- Python can generate tasksets for Rust tests to execute

### 4.2 Cgroup Abstraction

**Design Pattern:** Context managers for safe cleanup

```python
from rt_audit.core.cgroup import Cgroup

with Cgroup('/test/deadline', version='v2') as cg:
    cg.set_bandwidth(runtime_us=900000, period_us=1000000)
    cg.add_process(pid)
    # ... test logic ...
# Automatic cleanup on exit
```

**Features:**
- Auto-detection of cgroup v1 vs v2
- Unified API across versions
- RAII-style resource management
- Error recovery

### 4.3 Configuration Format

**Primary:** YAML (human-friendly)
```yaml
system:
  cpus: 4
  overhead: 0.03

tasks:
  - name: task_0
    wcet: 10ms
    period: 100ms
    deadline: 100ms
  - name: task_1
    wcet: 20ms
    period: 200ms
    deadline: 200ms
```

**Secondary:** CSV (spreadsheet-friendly)
```csv
name,wcet_ms,period_ms,deadline_ms
task_0,10,100,100
task_1,20,200,200
```

**Output:** rt-app JSON (for execution)

**Conversion:** Bidirectional via `rt-audit convert`

### 4.4 Test Framework Integration

**Python unittest/pytest for test suite**
- Familiar to Python developers
- Rich assertion library
- Good reporting
- CI/CD friendly

**Test Organization:**
```python
# tests/regression/test_deadline_basic.py
import unittest
from rt_audit.core.taskgen import generate_taskset
from rt_audit.core.analysis import check_schedulability
from rt_audit.tools.run import execute_taskset

class TestDeadlineBasic(unittest.TestCase):
    def test_single_task_no_miss(self):
        taskset = generate_taskset(cpus=1, tasks=1, max_util=0.5)
        self.assertTrue(check_schedulability(taskset))
        results = execute_taskset(taskset, duration=10)
        self.assertEqual(results.deadline_misses, 0)
```

### 4.5 Extensibility Mechanism

**Plugin Architecture (future):**
```python
# extensions/hcbs/plugin.py
from rt_audit.core.plugin import Plugin

class HCBSPlugin(Plugin):
    name = "hcbs"

    def register_commands(self):
        return {
            'hcbs-validate': self.validate_hierarchical,
            'hcbs-generate': self.generate_hierarchical,
        }
```

---

## 5. Migration Strategy

### 5.1 Phase 1: Repository Integration (Weeks 1-2)

**Goals:** Merge HCBS-Test-Suite into rt-audit repository structure

**Tasks:**
1. Import `test_suite_rs/` from HCBS-Test-Suite into rt-audit
2. Import `contrib/periodic-task/` C binaries
3. Import `scripts/` build scripts
4. Create unified Makefile (Python + Rust builds)
5. Set up directory structure for Python core library
6. Preserve HCBS `run_tests.sh` orchestration script

**Deliverables:**
- Unified repository with both codebases
- Working Rust test suite builds (both cgroup v1 and v2)
- Integrated build system

### 5.2 Phase 2: Python Core Library (Weeks 3-4)

**Goals:** Refactor rt-audit Python code and add HCBS analysis

**Tasks:**
1. Refactor existing Python code into `core/` modules
2. Implement Python cgroup abstraction (inspired by Rust version)
3. Add hierarchical taskset generation (`core/taskgen/hierarchical.py`)
4. Implement HCBS schedulability tests (`core/analysis/hierarchical.py`)
5. Create unified CLI skeleton (`tools/`)

**Deliverables:**
- Working `rt-audit generate` (flat and hierarchical)
- Working `rt-audit validate` (GFB, BCL, HCBS)
- Working `rt-audit analyze` (existing log parsing)
- Python cgroup management library

### 5.3 Phase 3: CLI Integration (Weeks 5-6)

**Goals:** Unified CLI that orchestrates both Python and Rust components

**Tasks:**
1. Implement `rt-audit setup` (call Rust tools or Python equivalents)
2. Implement `rt-audit test` (orchestrate Rust test binaries)
3. Implement `rt-audit run` (execute tasksets with rt-app or periodic_task)
4. Add JSON output from Rust tests for Python parsing
5. Create integration tests (Python generates, Rust executes)

**Deliverables:**
- Complete CLI with all subcommands
- Python ↔ Rust integration working
- Test runner for Rust test suite
- Taskset execution framework

### 5.4 Phase 4: Enhanced Testing & Validation (Weeks 7-8)

**Goals:** Close the loop - Python analysis validates Rust execution

**Tasks:**
1. Generate hierarchical tasksets with Python
2. Execute with Rust `taskset` test binary
3. Analyze results and compare with theoretical predictions
4. Add Python unit tests for core library
5. Enhance Rust tests to consume Python-generated configs
6. Add end-to-end validation workflow

**Deliverables:**
- Complete workflow: generate → validate → execute → analyze
- Python unit test suite (pytest)
- Integration test suite
- Validation that theory matches practice

### 5.5 Phase 5: Documentation & Distribution (Weeks 9-10)

**Goals:** Comprehensive documentation and easy installation

**Tasks:**
1. API documentation (Sphinx) for Python library
2. User tutorials (common workflows)
3. Theoretical background (GFB, BCL, HCBS algorithms)
4. Update README with new unified structure
5. CI/CD setup (GitHub Actions - build both Python and Rust)
6. Package Python library (PyPI or local install)

**Deliverables:**
- Complete documentation site
- Automated CI/CD pipeline
- Installation script (`make install` or `pip install`)
- User guide and examples

---

## 6. Interface Specifications

### 6.1 Taskset Format (Internal Representation)

**Python dataclass:**
```python
from dataclasses import dataclass
from typing import List

@dataclass
class Task:
    name: str
    wcet_us: int        # Worst-case execution time (microseconds)
    period_us: int      # Period (microseconds)
    deadline_us: int    # Relative deadline (microseconds)
    cpu_affinity: List[int] = None  # Optional CPU pinning

    @property
    def utilization(self) -> float:
        return self.wcet_us / self.period_us

@dataclass
class Taskset:
    tasks: List[Task]
    cpus: int
    system_overhead: float = 0.02  # 2% default

    @property
    def total_utilization(self) -> float:
        return sum(t.utilization for t in self.tasks)
```

### 6.2 Taskset Output Formats

The framework supports multiple formats for taskset representation, enabling interoperability with different tools and workflows.

#### 6.2.1 rt-app JSON Format

**Primary execution format - maintains compatibility with existing rt-app:**

```json
{
  "tasks": {
    "task_0": {
      "policy": "SCHED_DEADLINE",
      "dl-runtime": 10000,
      "dl-period": 100000,
      "dl-deadline": 100000,
      "loop": 1,
      "phases": {
        "phase_0": {
          "runtime": 9700,
          "timer": {"ref": "task_0", "period": 100000}
        }
      }
    },
    "task_1": {
      "policy": "SCHED_DEADLINE",
      "dl-runtime": 20000,
      "dl-period": 200000,
      "dl-deadline": 200000,
      "loop": 1,
      "phases": {
        "phase_0": {
          "runtime": 19400,
          "timer": {"ref": "task_1", "period": 200000}
        }
      }
    }
  },
  "global": {
    "duration": -1,
    "calibration": "CPU0"
  }
}
```

**Usage:**
```bash
rt-audit generate --cpus 4 --tasks 8 -o taskset.json
rt-app taskset.json
```

#### 6.2.2 CSV Format (Taskset Specification)

**Simple, human-editable format for taskset definition:**

**Flat Taskset CSV:**
```csv
name,wcet_ms,period_ms,deadline_ms,policy,priority,cpu_affinity
task_0,10,100,100,edf,,0;1;2;3
task_1,20,200,200,edf,,0;1;2;3
task_2,15,150,150,edf,,
task_3,5,50,50,rm,10,0;1
```

**Hierarchical Taskset CSV (with cgroup assignments):**
```csv
name,wcet_ms,period_ms,deadline_ms,policy,cgroup,cpu_affinity
task_0,10,100,100,edf,/test/cg1,0;1;2;3
task_1,20,200,200,edf,/test/cg1,0;1;2;3
task_2,15,150,150,edf,/test/cg2,0;1;2;3
task_3,5,50,50,edf,/test/cg2,0;1;2;3
```

**Cgroup Configuration CSV:**
```csv
cgroup_path,runtime_ms,period_ms,parent
/test/cg1,500,1000,/test
/test/cg2,400,1000,/test
```

**Usage:**
```bash
# Create taskset from CSV
rt-audit convert taskset.csv taskset.json

# Generate and export to CSV
rt-audit generate --cpus 4 --tasks 8 --format csv -o taskset.csv

# Edit CSV in spreadsheet, then convert to rt-app JSON
rt-audit convert taskset.csv taskset.json
```

#### 6.2.3 YAML Format (Human-Friendly)

**Readable format for manual taskset design:**

```yaml
system:
  cpus: 4
  overhead: 0.03

tasks:
  - name: task_0
    wcet: 10ms
    period: 100ms
    deadline: 100ms
    policy: edf
    cpu_affinity: [0, 1, 2, 3]

  - name: task_1
    wcet: 20ms
    period: 200ms
    deadline: 200ms
    policy: edf

cgroups:  # Optional - for hierarchical tasksets
  - path: /test/cg1
    runtime: 500ms
    period: 1000ms
    tasks: [task_0, task_1]
```

**Usage:**
```bash
rt-audit convert taskset.yaml taskset.json
rt-audit generate --config taskset.yaml -o taskset.json
```

#### 6.2.4 Internal JSON Format (Extended)

**Rich format with metadata, used internally:**

```json
{
  "version": "1.0",
  "type": "hierarchical",
  "timestamp": "2025-11-13T10:30:00Z",
  "system": {
    "cpus": 4,
    "overhead": 0.03,
    "cgroup_version": "v2"
  },
  "tasks": [
    {
      "name": "task_0",
      "wcet_us": 10000,
      "period_us": 100000,
      "deadline_us": 100000,
      "policy": "edf",
      "priority": null,
      "cpu_affinity": [0, 1, 2, 3],
      "cgroup": "/test/cg1"
    },
    {
      "name": "task_1",
      "wcet_us": 20000,
      "period_us": 200000,
      "deadline_us": 200000,
      "policy": "edf",
      "priority": null,
      "cpu_affinity": [0, 1, 2, 3],
      "cgroup": "/test/cg1"
    }
  ],
  "cgroups": [
    {
      "path": "/test/cg1",
      "runtime_us": 500000,
      "period_us": 1000000
    }
  ]
}
```

#### 6.2.5 Format Conversion Pipeline

**Bidirectional conversion between formats:**

```
     CSV/YAML                Internal JSON              rt-app JSON
  (Human Input)           (Python Processing)         (Execution)
        │                          │                        │
        ├──────────────────────────▶                        │
        │      rt-audit convert     │                        │
        │                           │                        │
        │                           ├────────────────────────▶
        │                           │   rt-audit convert     │
        │                           │                        │
        ◀──────────────────────────┤                        │
              --format csv          │                        │
                                    │                        │
                                    ◀────────────────────────┤
                                        (not typical)        │
```

**Python API:**

```python
from rt_audit.core.taskgen import generate_taskset
from rt_audit.core.output import export_taskset
from rt_audit.core.parsing import import_taskset

# Generate taskset
taskset = generate_taskset(cpus=4, tasks=8, max_util=0.8)

# Export to different formats
export_taskset(taskset, 'taskset.json', format='rtapp')
export_taskset(taskset, 'taskset.csv', format='csv')
export_taskset(taskset, 'taskset.yaml', format='yaml')
export_taskset(taskset, 'taskset_internal.json', format='json')

# Import from any format
taskset = import_taskset('taskset.csv')
taskset = import_taskset('taskset.yaml')
taskset = import_taskset('taskset.json', format='rtapp')
```

**CLI Examples:**

```bash
# CSV → rt-app JSON
rt-audit convert taskset.csv taskset.json

# YAML → rt-app JSON
rt-audit convert taskset.yaml taskset.json

# Generate and output multiple formats
rt-audit generate --cpus 4 --tasks 8 \
  --format rtapp -o taskset.json \
  --format csv -o taskset.csv \
  --format yaml -o taskset.yaml

# Auto-detect input format
rt-audit convert input.csv output.json
rt-audit convert input.yaml output.json
```

### 6.3 Analysis Results Format

The framework supports multiple output formats for flexibility and interoperability.

#### 6.3.1 JSON Format (Machine-Readable)

**Primary format for programmatic access and tool integration:**

```json
{
  "taskset": "taskset.json",
  "timestamp": "2025-11-13T10:30:00Z",
  "schedulability": {
    "gfb": {
      "schedulable": true,
      "bound": 3.2,
      "utilization": 2.8
    },
    "bcl": {
      "schedulable": true,
      "per_task": {
        "task_0": true,
        "task_1": true
      }
    }
  },
  "execution": {
    "duration_s": 60,
    "tasks": {
      "task_0": {
        "deadline_misses": 0,
        "slack_time_us": {"min": 15.23, "avg": 45.67, "max": 89.12},
        "wakeup_latency_us": {"min": 2.45, "avg": 8.91, "max": 15.67}
      }
    }
  }
}
```

**Usage:**
```bash
rt-audit analyze rt-app-*.log --format json -o results.json
```

#### 6.3.2 CSV Format (Spreadsheet-Friendly)

**Flattened format for data analysis in spreadsheet tools:**

**Schedulability Results CSV:**
```csv
taskset,test,schedulable,bound,utilization,timestamp
taskset.json,gfb,true,3.2,2.8,2025-11-13T10:30:00Z
taskset.json,bcl,true,,,2025-11-13T10:30:00Z
```

**Execution Results CSV:**
```csv
taskset,task_name,duration_s,deadline_misses,slack_min_us,slack_avg_us,slack_max_us,latency_min_us,latency_avg_us,latency_max_us,timestamp
taskset.json,task_0,60,0,15.23,45.67,89.12,2.45,8.91,15.67,2025-11-13T10:30:00Z
taskset.json,task_1,60,0,20.15,50.32,95.78,3.12,9.45,16.23,2025-11-13T10:30:00Z
```

**Usage:**
```bash
rt-audit analyze rt-app-*.log --format csv -o results.csv
rt-audit validate taskset.json --format csv -o schedulability.csv
```

#### 6.3.3 Human-Readable Text Format (Default)

**Console output for interactive use:**

```
RT-Audit Analysis Report
========================
Taskset: taskset.json
Timestamp: 2025-11-13 10:30:00

Schedulability Analysis
-----------------------
✓ GFB Test: SCHEDULABLE
  - Total Utilization: 2.80
  - Schedulability Bound: 3.20
  - CPUs: 4

✓ BCL Test: SCHEDULABLE
  - task_0: ✓
  - task_1: ✓

Execution Results (60s duration)
---------------------------------
Task: task_0
  - Deadline Misses: 0
  - Slack Time (µs): min=15.23, avg=45.67, max=89.12
  - Wakeup Latency (µs): min=2.45, avg=8.91, max=15.67

Task: task_1
  - Deadline Misses: 0
  - Slack Time (µs): min=20.15, avg=50.32, max=95.78
  - Wakeup Latency (µs): min=3.12, avg=9.45, max=16.23
```

**Usage:**
```bash
rt-audit analyze rt-app-*.log
rt-audit validate taskset.json
```

#### 6.3.4 Format Conversion

**CLI supports flexible output:**

```bash
# Default: human-readable text to stdout
rt-audit analyze rt-app-*.log

# JSON for programmatic processing
rt-audit analyze rt-app-*.log --format json -o results.json

# CSV for Excel/LibreOffice/data analysis
rt-audit analyze rt-app-*.log --format csv -o results.csv

# Multiple formats simultaneously
rt-audit analyze rt-app-*.log --format json -o results.json --format csv -o results.csv
```

**Python API:**

```python
from rt_audit.core.parsing import analyze_logs
from rt_audit.core.output import format_results

results = analyze_logs('rt-app-task_0.log')

# Export to different formats
format_results(results, format='json', output='results.json')
format_results(results, format='csv', output='results.csv')
format_results(results, format='text', output=None)  # stdout
```

---

## 7. rt-app Integration and Execution Workflow

### 7.1 Current rt-audit Workflow (Preserved)

**Yes, rt-app integration remains the same:**

The current workflow will be **fully preserved** after refactoring:

```
1. Generate → 2. Validate → 3. Execute → 4. Analyze
   (Python)      (Python)      (rt-app)     (Python)
```

**Detailed Workflow:**

```bash
# 1. Generate taskset (Python generates rt-app JSON)
rt-audit generate --cpus 4 --tasks 8 --max-util 0.8 -o taskset.json

# 2. Validate schedulability (Python theoretical analysis)
rt-audit validate taskset.json
# Output: ✓ GFB Test: SCHEDULABLE, ✓ BCL Test: SCHEDULABLE

# 3. Execute taskset (rt-app runs the workload)
rt-app taskset.json
# OR use rt-audit wrapper:
rt-audit run taskset.json --duration 60
# Internally calls: rt-app taskset.json
# Produces: rt-app-task_0-0.log, rt-app-task_1-0.log, etc.

# 4. Analyze logs (Python parses rt-app logs)
rt-audit analyze rt-app-*.log
# Output: Deadline misses, slack time, latency statistics
```

### 7.2 rt-audit run Command

The `rt-audit run` command is a **convenience wrapper** around rt-app:

**What it does:**
1. Validates the taskset JSON format
2. Optionally sets up cgroups (if `--cgroup` or `--hierarchical` specified)
3. Calls `rt-app taskset.json` as a subprocess
4. Monitors execution
5. Returns rt-app log file paths for subsequent analysis

**Implementation:**

```python
# tools/run.py
def run_taskset(taskset_file, duration=None, cgroup=None, hierarchical=False):
    """Execute taskset using rt-app."""
    # Validate JSON
    taskset = load_taskset(taskset_file)

    # Setup cgroups if needed
    if cgroup or hierarchical:
        setup_cgroups(taskset)

    # Call rt-app
    cmd = ['rt-app', taskset_file]
    result = subprocess.run(cmd, capture_output=True)

    # Find generated logs
    logs = glob.glob('rt-app-*.log')

    print(f"Execution complete. Logs: {logs}")
    return logs
```

**Usage:**

```bash
# Simple execution (just calls rt-app)
rt-audit run taskset.json

# With duration override
rt-audit run taskset.json --duration 60

# With cgroup setup (for hierarchical tasksets)
rt-audit run taskset.json --hierarchical --duration 60

# Direct rt-app call (equivalent to simple case)
rt-app taskset.json
```

### 7.3 Log Parsing and Analysis

**rt-app produces logs** in its standard format:

```
# rt-app-task_0-0.log
{"idx": 0, "type": "run", "time": 1000234567, "thread": "task_0", "duration": 9823}
{"idx": 1, "type": "sleep", "time": 1000244567, "thread": "task_0", "duration": 90177}
{"idx": 2, "type": "run", "time": 1000334567, "thread": "task_0", "duration": 9856}
...
```

**Python parser extracts metrics:**

```python
# core/parsing/rtapp.py
def parse_rtapp_log(log_file):
    """Parse rt-app JSON log and extract metrics."""
    with open(log_file) as f:
        events = [json.loads(line) for line in f]

    # Calculate deadline misses, slack time, latency
    metrics = calculate_metrics(events)

    return {
        'task_name': extract_task_name(log_file),
        'deadline_misses': metrics.deadline_misses,
        'slack_time': metrics.slack_time,
        'wakeup_latency': metrics.wakeup_latency,
    }
```

### 7.4 Alternative: Rust Test Suite Execution

For **HCBS-specific testing**, the Rust test suite provides an alternative execution path:

```bash
# Python generates taskset
rt-audit generate --hierarchical -o taskset.json

# Rust test suite executes (alternative to rt-app)
rt-audit test taskset --config taskset.json --duration 60

# Rust test outputs results (JSON or logs)
# Python analyzes Rust test results
rt-audit analyze --json taskset_results.json
```

**Key difference:**
- **rt-app**: General SCHED_DEADLINE workload execution (Python → rt-app → Python)
- **Rust tests**: Kernel validation with stress testing, cgroup manipulation, etc. (Python → Rust → Python)

### 7.5 Complete Workflow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                  rt-audit Workflow                          │
└─────────────────────────────────────────────────────────────┘

Step 1: Generation (Python)
┌──────────────────────────┐
│ rt-audit generate        │
│ --cpus 4 --tasks 8       │
│ -o taskset.json          │
└───────────┬──────────────┘
            │
            v
    taskset.json (rt-app format)

Step 2: Validation (Python - Theoretical)
┌──────────────────────────┐
│ rt-audit validate        │
│ taskset.json             │
└───────────┬──────────────┘
            │
            v
    ✓ GFB: SCHEDULABLE
    ✓ BCL: SCHEDULABLE

Step 3: Execution (rt-app)
┌──────────────────────────┐
│ rt-audit run             │  ┌──────────────┐
│ taskset.json             │──▶│   rt-app     │
│ --duration 60            │  └──────┬───────┘
└──────────────────────────┘         │
                                     v
                    rt-app-task_0-0.log
                    rt-app-task_1-0.log
                    rt-app-task_2-0.log

Step 4: Analysis (Python - Empirical)
┌──────────────────────────┐
│ rt-audit analyze         │
│ rt-app-*.log             │
└───────────┬──────────────┘
            │
            v
    Deadline Misses: 0
    Slack Time: min=15.23µs, avg=45.67µs
    Latency: min=2.45µs, avg=8.91µs

    ✓ Theory matches practice
```

### 7.6 Summary: What Changes vs. What Stays the Same

**Stays the Same:**
- ✓ rt-app is still used for workload execution
- ✓ rt-app JSON format is still generated
- ✓ rt-app logs are still parsed for metrics
- ✓ Workflow: generate → validate → execute (rt-app) → analyze
- ✓ Same analysis metrics: deadline misses, slack time, latency

**New Additions:**
- ✓ Unified `rt-audit run` wrapper (optional, convenience)
- ✓ Alternative: Rust test suite for HCBS-specific testing
- ✓ Python can also generate tasksets for Rust tests
- ✓ Multiple output formats (CSV, JSON) for results
- ✓ Hierarchical taskset support with cgroup setup

**Key Point:** rt-app remains the **primary execution engine** for validating theory against practice. The refactoring just adds better tooling around it.

---

## 8. Testing Strategy

### 7.1 Unit Tests

**Coverage:** Core library modules (taskgen, analysis, parsing)

**Framework:** pytest

**Example:**
```python
def test_uunifast_sum_equals_target():
    """UUniFast should generate utilizations summing to target."""
    target_util = 3.5
    n_tasks = 10
    utils = uunifast(n_tasks, target_util)
    assert abs(sum(utils) - target_util) < 1e-6
```

### 7.2 Integration Tests

**Coverage:** End-to-end workflows (generate → validate → run → analyze)

**Example:**
```python
def test_full_workflow():
    """Test complete workflow from generation to analysis."""
    # Generate
    taskset = generate_taskset(cpus=4, tasks=8, max_util=0.8)

    # Validate
    result = check_schedulability(taskset)
    assert result.gfb_schedulable

    # Run (requires rt-app)
    execution = execute_taskset(taskset, duration=10)

    # Analyze
    analysis = analyze_logs(execution.log_files)
    assert analysis.total_deadline_misses == 0
```

### 7.3 Regression Tests

**Coverage:** Kernel behavior validation

**Categories:**
- Basic SCHED_DEADLINE functionality
- Interaction with other scheduling classes
- Cgroup integration
- CPU affinity and migration
- Parameter changes at runtime

**Execution:** Manual or automated (requires kernel with SCHED_DEADLINE)

### 7.4 Stress Tests

**Coverage:** Race conditions, edge cases, high load

**Categories:**
- Rapid taskset changes
- Cgroup churn
- CPU hotplug (future)
- High utilization scenarios

---

## 8. Dependencies & Requirements

### 8.1 System Requirements

**Mandatory:**
- Linux kernel ≥ 3.14 (SCHED_DEADLINE support)
- Python ≥ 3.8
- rt-app (for task execution)
- Root privileges (for real-time testing and cgroups)

**Optional:**
- Kernel with HCBS patches (for HCBS extension)
- ftrace/perf (for advanced tracing)

### 8.2 Python Dependencies

**Core:**
- `pyyaml` - YAML configuration parsing
- `pandas` - Data analysis and statistics
- `numpy` - Numerical computations
- `click` or `argparse` - CLI framework

**Development:**
- `pytest` - Testing framework
- `pytest-cov` - Code coverage
- `black` - Code formatting
- `mypy` - Type checking
- `sphinx` - Documentation generation

**Optional:**
- `matplotlib` - Visualization (for plots)
- `tabulate` - Pretty table printing

### 8.3 Build Dependencies

- `gcc` - For compiling C extensions (periodic_task)
- `make` - Build orchestration

---

## 9. Design Decisions - Resolved

### 9.1 Tool Naming

**Options:**
1. Keep `rt-audit` (current name)
   - **Pros:** Continuity, existing users familiar with it
   - **Cons:** "audit" may not fully capture broader scope (generation, testing, analysis)
2. Rename to `rt-test` or `rttest`
   - **Pros:** Shorter, captures testing aspect, broader scope
   - **Cons:** Generic, loses identity, may conflict with other tools
3. Rename to `sched-dl-tools` or `deadline-tools`
   - **Pros:** Descriptive, clear focus on SCHED_DEADLINE
   - **Cons:** Long, awkward for CLI, doesn't capture future RM/DM support
4. Rename to `rtsched` or `rt-sched`
   - **Pros:** General enough for multiple algorithms, professional sounding
   - **Cons:** May be too generic, less memorable

**Status:** OPEN - Decision pending

### 9.2 HCBS Integration Depth ✓

**Decision:** Fully integrated into core (not a plugin or optional extension)
- HCBS schedulability analysis in `core/analysis/hierarchical.py`
- Hierarchical taskset generation in `core/taskgen/hierarchical.py`
- Commands accept `--hierarchical` flag
- Not an afterthought or plugin

### 9.3 Rust Components ✓

**Decision:** Hybrid approach - preserve existing HCBS Rust test suite
- **Keep:** All Rust tests from HCBS-Test-Suite (regression, stress, constraints, time, tools)
- **Rationale:** Battle-tested, memory-safe, good for low-level kernel interaction
- **Python for:** Task generation, schedulability analysis, log parsing, CLI orchestration
- **Integration:** Python CLI calls Rust binaries as subprocesses

### 9.4 Distribution Model

**Options:**
1. PyPI package (`pip install rt-audit`) - for Python library
2. Git repository with `make install` - for complete system (Python + Rust)
3. System packages (deb/rpm) - future

**Recommendation:**
- Phase 1: Git repository with Makefile
- Phase 2: Optional PyPI for Python library only
- Future: System packages for major distros

### 9.5 Additional Open Questions

**Question 1:** Should we maintain backward compatibility with existing rt-audit scripts?
- **Consideration:** Users may have scripts calling `generate_taskset.py` directly
- **Options:**
  - Keep old scripts as deprecated wrappers
  - Hard break, document migration
  - Symlinks to new CLI

**Question 2:** How to handle cgroup v1 vs v2 in Python?
- **Options:**
  - Auto-detect (like Rust version with feature flags)
  - Explicit flag `--cgroup-version`
  - Runtime detection only

**Question 3:** Should Rust tests output structured JSON or plain text?
- **Consideration:** Python needs to parse results for analysis
- **Recommendation:** Add optional `--json` flag to Rust tests

---

## 10. Python ↔ Rust Integration Specification

### 10.1 Data Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                          User CLI                               │
│                    rt-audit <command>                           │
└────────────────────────┬────────────────────────────────────────┘
                         │
         ┌───────────────┴───────────────┐
         │                               │
    [Python CLI]                    [Python CLI]
         │                               │
         v                               v
┌────────────────────┐          ┌────────────────────┐
│  Python Components │          │  Rust Components   │
│                    │          │                    │
│  • Task Generation │          │  • Kernel Tests    │
│  • Schedulability  │◄────────►│  • Stress Tests    │
│    Analysis        │  JSON    │  • Cgroup Ops      │
│  • Log Parsing     │  Config  │  • System Utils    │
│  • Orchestration   │          │                    │
└────────────────────┘          └────────────────────┘
         │                               │
         v                               v
    [Results/Logs]                  [Execution]
```

### 10.2 Shared Configuration Format

**Taskset JSON (shared between Python and Rust):**

```json
{
  "version": "1.0",
  "type": "flat" | "hierarchical",
  "system": {
    "cpus": 4,
    "cgroup_version": "v2"
  },
  "tasks": [
    {
      "name": "task_0",
      "wcet_us": 10000,
      "period_us": 100000,
      "deadline_us": 100000,
      "cpu_affinity": [0, 1],
      "cgroup": "/test/cg1"  // for hierarchical
    }
  ],
  "cgroups": [  // only for hierarchical
    {
      "path": "/test/cg1",
      "runtime_us": 500000,
      "period_us": 1000000
    }
  ]
}
```

### 10.3 Integration Points

**1. Python generates → Rust executes**
```bash
# Python CLI generates taskset
rt-audit generate --hierarchical -o taskset.json

# Python CLI calls Rust binary
rt-audit test taskset --config taskset.json --duration 60

# Under the hood:
# subprocess.run(['./test_suite_v2/taskset', '--config', 'taskset.json', '--duration', '60'])
```

**2. Rust executes → Python analyzes**
```bash
# Rust test produces JSON output
./test_suite_v2/regression fair-server --json -o results.json

# Python parses and analyzes
rt-audit analyze --json results.json
```

**3. Python orchestrates Rust test suite**
```bash
# Python script runs multiple Rust tests
rt-audit test regression

# Internally:
# - Calls ./test_suite_v2/regression fair-server
# - Calls ./test_suite_v2/regression sched-deadline
# - Calls ./test_suite_v2/regression sched-fifo
# - Aggregates results
```

### 10.4 Rust Test Output Format

**Enhanced Rust tests should support JSON output:**

```rust
// In Rust test binaries
#[derive(Serialize)]
struct TestResult {
    test_name: String,
    success: bool,
    duration_s: f64,
    details: TestDetails,
}

// Example output
{
  "test_name": "fair_server_basic",
  "success": true,
  "duration_s": 10.5,
  "details": {
    "tasks_run": 4,
    "deadline_misses": 0,
    "bandwidth_used": 0.75
  }
}
```

**Implementation:**
- Add `--json` flag to Rust test binaries
- Default output remains human-readable
- JSON mode outputs to stdout or `--output` file

### 10.5 System Utilities Integration

**Python can call Rust tools directly:**

```python
# In Python core/cgroup.py
import subprocess

def mount_cgroup_fs():
    """Mount cgroup filesystem using Rust tool."""
    subprocess.run(['./test_suite_v2/tools', 'mount-cgroup-fs'], check=True)

def setup_rt_bandwidth(runtime_us=950000):
    """Configure RT bandwidth using Rust tool."""
    subprocess.run([
        './test_suite_v2/tools', 'rt-bw-change',
        str(runtime_us)
    ], check=True)
```

**OR implement in pure Python:**

```python
# Alternative: pure Python implementation
def mount_cgroup_fs():
    """Mount cgroup filesystem (pure Python)."""
    # Direct syscalls or ctypes
    pass
```

**Decision:** Use Rust tools when available, fallback to Python for portability

---

## 11. Success Criteria

### 11.1 Functional Requirements

**Core Features (Phase 1 - EDF/DEADLINE Focus):**
- [ ] Generate realistic SCHED_DEADLINE tasksets with UUniFast (flat)
- [ ] Generate hierarchical HCBS tasksets with bandwidth allocation
- [ ] Validate schedulability with GFB and BCL tests (global EDF)
- [ ] Validate schedulability with HCBS-specific tests (hierarchical)
- [ ] Execute tasksets with rt-app integration
- [ ] Analyze execution logs for deadline misses and metrics
- [ ] Support cgroup v1 and v2 for bandwidth management
- [ ] Abstract schedulability test interface for future algorithm support

**Test Suite Features:**
- [ ] Preserve all HCBS Rust regression tests (fair-server, SCHED_DEADLINE, SCHED_FIFO)
- [ ] Preserve all HCBS Rust stress tests (migration, affinity, cgroup churn, etc.)
- [ ] Preserve all HCBS constraint validation tests
- [ ] Preserve all HCBS timing benchmarks
- [ ] Enable Python-generated tasksets to run in Rust test framework

**Integration Features:**
- [ ] Python CLI orchestrates Rust test binaries
- [ ] Rust tests output JSON for Python analysis
- [ ] Unified configuration format (JSON) works across both languages
- [ ] Support YAML/CSV to JSON conversion
- [ ] System setup utilities (cgroup mounting, rt-throttling) available from both Python and Rust

### 11.2 Non-Functional Requirements

- [ ] Code coverage ≥ 80%
- [ ] Documentation for all public APIs
- [ ] Tutorial covering common use cases
- [ ] Installation time < 5 minutes
- [ ] Command response time < 1 second (excluding test execution)
- [ ] Compatible with Python 3.8-3.12

### 11.3 User Acceptance

- [ ] Kernel developers can run regression tests easily with `rt-audit test regression`
- [ ] Kernel developers can run HCBS-specific tests with existing Rust test suite
- [ ] Researchers can generate and analyze tasksets (both flat and hierarchical)
- [ ] Researchers can validate theoretical analysis against real execution
- [ ] Clear error messages for common issues
- [ ] Examples demonstrating each major feature (flat EDF and HCBS)
- [ ] Smooth migration path from old rt-audit scripts

---

## 12. References

### 12.1 Academic Papers

**EDF/DEADLINE (Current Focus):**
1. **UUniFast:** Bini, E., & Buttazzo, G. C. (2005). Measuring the performance of schedulability tests.
2. **GFB Test:** Goossens, J., Funk, S., & Baruah, S. (2003). Priority-driven scheduling of periodic task systems on multiprocessors.
3. **BCL Test:** Bertogna, M., Cirinei, M., & Lipari, G. (2005). Improved schedulability analysis of EDF on multiprocessor platforms.
4. **CBS:** Abeni, L., & Buttazzo, G. (1998). Integrating multimedia applications in hard real-time systems.

**Fixed-Priority (Future Extensions):**
5. **Rate Monotonic:** Liu, C. L., & Layland, J. W. (1973). Scheduling algorithms for multiprogramming in a hard-real-time environment.
6. **Response Time Analysis:** Audsley, N. C., Burns, A., Richardson, M., Tindell, K., & Wellings, A. J. (1993). Applying new scheduling theory to static priority pre-emptive scheduling.
7. **Global Fixed-Priority:** Baker, T. P. (2003). Multiprocessor EDF and deadline monotonic schedulability analysis.

### 12.2 Linux Documentation

- Documentation/scheduler/sched-deadline.rst
- Documentation/admin-guide/cgroup-v2.rst

### 12.3 Related Tools

- rt-app: https://github.com/scheduler-tools/rt-app
- HCBS patches: https://github.com/Yurand2000/HCBS-patch
- HCBS-Test-Suite: https://github.com/Yurand2000/HCBS-Test-Suite

---

## 13. Timeline

**Total Duration:** 10 weeks

| Phase | Duration | Key Deliverables |
|-------|----------|------------------|
| Repository Integration | 2 weeks | Merged codebase, unified build |
| Python Core Library | 2 weeks | Refactored Python, HCBS analysis |
| CLI Integration | 2 weeks | Python ↔ Rust integration, unified CLI |
| Testing & Validation | 2 weeks | End-to-end workflows, validation |
| Documentation & Polish | 2 weeks | Docs, CI/CD, packaging |

---

## 14. Next Steps

1. **Review this design document** with stakeholders ✓
2. **Resolve remaining open questions** (backward compatibility, cgroup detection, JSON output)
3. **Begin Phase 1:** Import HCBS-Test-Suite into rt-audit repository
   - Copy `test_suite_rs/` directory
   - Copy `contrib/periodic-task/` C binaries
   - Copy `scripts/` and build infrastructure
   - Create unified Makefile
4. **Validate** integration by building and running existing HCBS tests
5. **Begin Phase 2:** Start refactoring Python code into `core/` modules

---

## Appendices

### Appendix A: Command Reference Quick Guide

```bash
# Generation
rt-audit generate --cpus 4 --tasks 8 -o taskset.json
rt-audit convert design.yaml taskset.json

# Validation
rt-audit validate taskset.json

# Execution
rt-audit run taskset.json --duration 60

# Analysis
rt-audit analyze rt-app-*.log

# Testing
rt-audit test regression
rt-audit test stress --duration 60
rt-audit test all

# Setup
rt-audit setup check-deps
rt-audit setup mount-cgroups
rt-audit setup rt-throttle 950
```

### Appendix B: Example Workflows

#### B.1 Global EDF Workflow (Flat Taskset)

```bash
# 1. Check system prerequisites
rt-audit setup check-deps

# 2. Configure system
rt-audit setup mount-cgroups
rt-audit setup rt-throttle 950

# 3. Generate global EDF taskset
rt-audit generate --cpus 4 --tasks 8 --max-util 0.8 -o taskset.json

# 4. Validate schedulability (GFB + BCL)
rt-audit validate taskset.json

# 5. Execute taskset
rt-audit run taskset.json --duration 60

# 6. Analyze results
rt-audit analyze rt-app-*.log --export-csv results.csv

# 7. Run regression tests (optional)
rt-audit test regression
```

#### B.2 HCBS Workflow (Hierarchical Taskset)

```bash
# 1. System setup (same as above)
rt-audit setup check-deps
rt-audit setup mount-cgroups
rt-audit setup rt-throttle 950

# 2. Generate hierarchical taskset
rt-audit generate --hierarchical --cpus 4 --cgroups 3 --tasks 12 -o hcbs_taskset.json

# 3. Validate HCBS schedulability
rt-audit validate hcbs_taskset.json --hierarchical

# 4. Execute with cgroup hierarchy
rt-audit run hcbs_taskset.json --duration 60 --hierarchical

# 5. Analyze results
rt-audit analyze rt-app-*.log --hierarchical --export-csv hcbs_results.csv

# 6. Run HCBS-specific tests
rt-audit test time       # Bandwidth accounting
rt-audit test constraints # HCBS admission control
```

#### B.3 Mixed Workflow (Python Generation + Rust Testing)

```bash
# 1. Generate taskset with Python
rt-audit generate --hierarchical --cpus 4 --cgroups 2 --tasks 8 -o taskset.json

# 2. Validate with Python
rt-audit validate taskset.json --hierarchical

# 3. Execute with Rust test suite
rt-audit test taskset --config taskset.json --duration 60

# 4. Analyze with Python
rt-audit analyze --json test_results.json

# 5. Run full stress test suite (Rust)
rt-audit test stress --duration 120
```

### Appendix C: File Format Examples

See sections 4.3 (Configuration Format) and 6.2 (rt-app JSON Output) for detailed examples.

---

### Appendix D: Multi-Algorithm Support Roadmap

**Phase 1: EDF/DEADLINE Foundation (Weeks 1-10)**
- Focus: Global EDF and HCBS
- Deliverable: Working framework with EDF support
- Tests: GFB, BCL, HCBS schedulability
- Status: Current design document scope

**Phase 2: Fixed-Priority Foundations (Future - Est. 6-8 weeks)**
- Rate Monotonic (RM) schedulability analysis
  - Uniprocessor: Liu & Layland bound
  - Multiprocessor: Partitioned RM with bin-packing
- Deadline Monotonic (DM) analysis
- Priority assignment algorithms (OPA, DkC)
- SCHED_FIFO/RR integration with rt-app
- Example workflow:
  ```bash
  rt-audit generate --policy rm --cpus 4 --tasks 8 -o taskset_rm.json
  rt-audit validate taskset_rm.json --policy rm
  ```

**Phase 3: Advanced Fixed-Priority (Future - Est. 4-6 weeks)**
- Response Time Analysis (RTA)
  - Exact schedulability test
  - Blocking time computation
  - Priority inheritance support
- Global fixed-priority scheduling
- Hierarchical fixed-priority (similar to HCBS but with priorities)
- Mixed-criticality support

**Phase 4: Hybrid and Advanced Algorithms (Future - TBD)**
- Mixed EDF/RM tasksets
- Server-based scheduling (Sporadic Server, Deferrable Server)
- Reservation-based scheduling extensions
- Multiprocessor partitioning algorithms (First-Fit, Best-Fit, Worst-Fit)

**Implementation Strategy:**
1. **Maintain abstraction layer** - All algorithms implement `SchedulabilityTest` interface
2. **Reuse infrastructure** - Task generation, log parsing, test framework work across policies
3. **Incremental addition** - Each algorithm is a new module, doesn't break existing functionality
4. **Policy auto-detection** - CLI can detect policy from task parameters (e.g., has priority → fixed-priority)

**Example: Adding Rate Monotonic Support**

```python
# core/analysis/fixed_priority/rm.py
from core.analysis.base import SchedulabilityTest

class RateMonotonicTest(SchedulabilityTest):
    """Rate Monotonic schedulability test (Liu & Layland)."""

    def is_schedulable(self, taskset: Taskset) -> bool:
        if taskset.cpus > 1:
            # Multiprocessor - use partitioning
            return self._partitioned_schedulability(taskset)

        # Uniprocessor case
        n = len(taskset.tasks)
        bound = n * (2 ** (1/n) - 1)
        return taskset.total_utilization <= bound

    def get_bound(self, taskset: Taskset) -> float:
        n = len(taskset.tasks)
        return n * (2 ** (1/n) - 1)

    def assign_priorities(self, taskset: Taskset) -> Taskset:
        """Assign RM priorities (shorter period = higher priority)."""
        tasks = sorted(taskset.tasks, key=lambda t: t.period_us)
        for idx, task in enumerate(tasks):
            task.priority = len(tasks) - idx  # Higher number = higher priority
        return taskset
```

**CLI Extension:**
```bash
# tools/validate (extended)
def validate_taskset(taskset_file, policy=None):
    taskset = load_taskset(taskset_file)

    if policy is None:
        policy = detect_policy(taskset)

    if policy == "edf":
        tests = [GFBTest(), BCLTest()]
    elif policy == "rm":
        tests = [RateMonotonicTest(), ResponseTimeAnalysis()]
    elif policy == "dm":
        tests = [DeadlineMonotonicTest()]

    for test in tests:
        result = test.is_schedulable(taskset)
        print(f"{test.__class__.__name__}: {'✓' if result else '✗'}")
```

**Benefit:** This design allows researchers and kernel developers to test various RT algorithms within the same unified framework, comparing EDF vs. RM performance, testing hierarchical scheduling with different policies, and validating kernel behavior across scheduling classes.

---

**END OF DESIGN DOCUMENT**
