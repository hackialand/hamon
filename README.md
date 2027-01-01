# Hamon

![:](hamon_banner.png)

## Overview
Hamon is an early C++ prototype exploring process coordination and distributed word counting. Its longer-term goal is a system-oriented runtime for describing, launching, supervising and coordinating processes against explicitly declared resources.

Its goal is to provide a coherent foundation for local execution first, with an architecture that can evolve toward distributed execution. The runtime is intended for workloads such as data processing, computational tasks, applications and pipelines.

The intended central design choice is simple: **a process is the public unit of execution, and resource use is explicit**. Hamon should not silently decide which resources an application is allowed to consume.

> **Project status:** the current executable is a small local word-count prototype. The v0.2 architecture, capabilities and API described below are design direction, not a claim that they are implemented. API names and examples may change as the implementation is validated.

## Current prototype

The `hamon` executable detects the available hardware thread count, chooses the largest power of two not exceeding it (falling back to one node if detection returns zero), and starts that many child processes. The processes use a hypercube topology to distribute chunks of `input.txt`, count whitespace-separated tokens, and reduce their counts to node 0. The input file is opened relative to the process's current working directory.

This is a fixed demonstration, not yet a general runtime: the executable does not accept command-line options, and the configuration parser in `Hamon.cpp` is not wired into the executable. Chunks are divided by byte offsets, so a word can be split across nodes and word counts can be inaccurate. Tokens are counted as-is; punctuation and letter case are not normalized.

Each node binds a TCP server socket on port 8000 plus its node ID, on all network interfaces. Nodes connect to one another through `127.0.0.1`; make sure the required ports are available. Because the listening sockets bind to all interfaces, do not run the prototype on an untrusted or exposed network. The prototype does not enforce CPU, memory or process resource limits.

## Design principles

- **Process-oriented execution** — applications are organised around supervised processes, not a public thread-pool abstraction.
- **Explicit resources** — applications declare resource constraints and permissions before execution.
- **Separation of concerns** — control, execution and communication are distinct architectural planes.
- **Logical topology** — a ring or hypercube describes relationships between logical nodes; it is not a description of physical hardware.
- **Observable execution** — state transitions, results and diagnostics should be inspectable.
- **Portable foundations** — operating-system-specific behaviour belongs behind backend interfaces.
- **Extensibility** — adapters integrate external systems without defining Hamon's core model.

## Intended capabilities

| Area                | v0.2 direction                                               |
| ------------------- | ------------------------------------------------------------ |
| Process execution   | Launch, supervise and observe local processes                |
| Resource management | Explicit CPU, memory and process constraints, where supported by the OS backend |
| Planning            | Jobs, tasks and dependency relationships                     |
| Topologies          | Ring, hypercube and explicitly defined custom topologies     |
| Communication       | Versioned local IPC; transport abstraction for future network support |
| Observability       | Execution states, results, errors and trace events           |
| Extensibility       | Adapter boundary for integrations such as Kpack              |

## Architecture

The proposed v0.2 architecture is organised around three main planes, with the public C++ API above them and operating-system backends below them.

```mermaid
flowchart TB
    APP[Application] --> API[Public C++ API]
    API --> CP[Control Plane]
    CP --> JR[Job Registry]
    CP --> TP[Task Planner]
    CP --> RM[Resource Manager]
    CP --> SV[Supervisor]
    CP --> EP[Execution Plane]
    EP --> PL[Process Launcher]
    EP --> PM[Process Monitor]
    EP --> IPC[IPC Manager]
    EP --> RC[Result Collector]
    EP --> COMM[Communication Plane]
    COMM --> TRANS[Local transport / future network transport]
    TRANS --> OS[Operating-system backends]
```

### Control Plane

The control plane describes and coordinates work. Its intended responsibilities include:

- **JobRegistry** — tracks submitted jobs.
- **TaskGraph / Planner** — represents task dependencies and determines an execution order.
- **ResourceManager** — validates declarations and manages resource reservations.
- **Supervisor** — coordinates process lifecycle and cleanup.
- **ExecutionRegistry** — tracks concrete execution attempts.

### Execution Plane

The execution plane performs and observes the work:

- **ProcessLauncher** prepares the process environment and launches the executable.
- **ProcessMonitor** observes process termination and exit status.
- **IPCManager** manages local process communication.
- **ResultCollector** gathers outputs, results and diagnostics.

### Communication Plane

The communication plane separates message semantics from the underlying transport. The initial focus is local IPC; network transport is a later extension.

A message envelope is expected to carry identifiers such as `protocol_version`, `message_id`, `job_id`, `task_id`, `execution_id`, `message_type`, `sequence` and `payload`.

## Core concepts

| Concept       | Meaning                                                      |
| ------------- | ------------------------------------------------------------ |
| `Job`         | A complete unit of requested work                            |
| `Task`        | A logical unit within a job, possibly dependent on other tasks |
| `Process`     | A concrete operating-system process used to perform work     |
| `Execution`   | One concrete attempt to execute a task                       |
| `ResourceSet` | An explicit declaration of permitted or constrained resources |
| `Topology`    | A logical graph describing nodes and their relationships     |

A task and an execution are not the same identity. A task may be attempted more than once; each attempt must have its own execution identity and observable outcome.

## Explicit resource management

Hamon distinguishes three operations that must not be conflated:

1. **Discovery** — inspect available machine capabilities. Discovery is informational; it does not grant permission to use a resource.
2. **Declaration** — the application states which resources may be used and which limits apply.
3. **Allocation** — Hamon validates the declaration and reserves or applies the requested resources where the backend supports it.

For example, a job could declare a permitted CPU set, a memory ceiling and a maximum number of processes. A resource that has not been declared must not be silently treated as authorised.

Enforcement is operating-system dependent. A backend must report unsupported constraints rather than pretending they are enforced. Process supervision and resource limits do **not**, by themselves, constitute a security sandbox.

## Topologies

Topologies are logical structures. A logical node is not automatically a physical CPU, machine or process; placement is a separate mapping.

### Ring

A ring connects each logical node to its neighbour, with the final node connected back to the first.

### Hypercube

A d-dimensional hypercube has `2^d` vertices. Two vertices are adjacent when their identifiers differ by exactly one bit:

$$
v_k = i \oplus 2^k
$$

where `k` ranges from `0` to `d - 1`.

For example, a 3-dimensional hypercube has 8 vertices. This is a logical connectivity model; it does not imply that the host has eight CPUs or that each vertex must map to a separate machine.

### Custom topology

A custom topology should be explicitly defined by the application, with its nodes and edges validated before use.

## Process lifecycle

The proposed lifecycle keeps normal completion, failure and termination distinct:

```mermaid
stateDiagram-v2
    [*] --> Declared
    Declared --> Validated
    Validated --> Prepared
    Prepared --> Starting
    Starting --> Running
    Running --> Completed
    Running --> Failed
    Running --> Terminating
    Terminating --> Terminated
    Completed --> [*]
    Failed --> [*]
    Terminated --> [*]
```

- **Completed** — the process finished normally.
- **Failed** — execution failed and a diagnostic should be available.
- **Terminated** — execution was deliberately stopped or interrupted.

The exact transitions and recovery semantics remain part of the v0.2 implementation contract.

## C++ API direction

Hamon's intended public interface is a native C++ API. The following is **illustrative pseudocode**, not a promise of a currently compilable API:

```cpp
#include <hamon/api/runtime.hpp>

int main() {
    hamon::Runtime runtime;

    auto job = runtime.create_job("image-processing");

    auto resources = hamon::ResourceSet{}
        .cpu({0, 1})
        .memory_limit(2_GiB)
        .process_limit(2);

    job.set_resources(resources);
    job.create_process("worker", "./worker");

    auto execution = runtime.submit(job);
    execution.wait();

    return execution.success() ? 0 : 1;
}
```

The final API should favour explicit configuration, strong types, predictable ownership and useful error reporting.

## Portability and operating-system backends

Hamon's core should not depend directly on one process-creation or resource-control mechanism. Platform-specific capabilities belong in backends.

The intended targets include Unix-like systems such as Linux and the BSD family. Exact support must be documented per backend and per capability. CPU affinity, memory limits, process limits, IPC and isolation mechanisms differ between operating systems; unsupported enforcement must be reported clearly.

## Project structure

### Current source layout

The current implementation is a small, flat C++ project:

```text
hamon/
├── CMakeLists.txt
├── main.cpp
├── Hamon.cpp / Hamon.hpp             # Configuration parser (not used by the executable)
├── HamonCube.cpp / HamonCube.hpp
├── HamonNode.cpp / HamonNode.hpp
└── tests/                            # Google Test tests
```

### Proposed v0.2 layout

The following is a proposed organisation, not a statement that all directories already exist:

```text
hamon/
├── CMakeLists.txt
├── include/hamon/
│   ├── api/             # Public C++ API
│   ├── topology/        # Topology, nodes and routes
│   └── errors.hpp
├── src/
│   ├── core/
│   ├── planner/
│   ├── resources/
│   ├── process/
│   ├── supervisor/
│   ├── ipc/
│   ├── transport/
│   └── topology/
├── backends/            # OS-specific implementations
├── adapters/            # Optional integrations (e.g. Kpack)
├── tests/
│   ├── unit/
│   ├── integration/
│   └── system/
├── examples/
└── docs/
```

## Roadmap

### v0.2 — local runtime foundation

- [ ] Define stable `Job`, `Task`, `Process` and `Execution` contracts.
- [ ] Establish the public C++ API.
- [ ] Implement local process launch and supervision.
- [ ] Implement explicit resource declarations and backend capability reporting.
- [ ] Add task dependencies and planning.
- [ ] Define ring and hypercube topology models.
- [ ] Establish local IPC and a versioned message envelope.
- [ ] Add execution traces, diagnostics and integration tests.
- [ ] Validate the initial Kpack adapter boundary.

### Later versions

- **v0.3** — multi-machine execution and network transport.
- **v0.4** — stronger failure handling, recovery and lifecycle guarantees.
- **Future** — optional accelerators and additional execution backends.

These are directions, not delivery commitments.

## Build, run and test

The current build requires CMake 3.31.6 or newer, a C++ compiler with C++26 support and compatible POSIX APIs (the executable uses `fork`, `waitpid` and TCP sockets). CMake downloads Google Test during configuration, so the first configure requires network access.

From the repository root, configure and build:

```sh
cmake -S . -B build
cmake --build build
```

The `hamon_tests` target runs CTest automatically after it is built. To run the tests again explicitly:

```sh
ctest --test-dir build --output-on-failure
```

The repository includes an `input.txt` sample. Run the program from the repository root so it can find that file:

```sh
./build/hamon
```

To count a different text file, replace the contents of `input.txt` before running. The number of child processes is selected automatically from the detected hardware thread count; it is not currently configurable.

## Security and reliability notes

- Validate job and resource declarations before launching a process.
- Define clear ownership and cleanup rules to avoid orphan processes.
- Keep process isolation distinct from sandboxing.
- Record execution outcomes and diagnostics, including failures.
- Never report a resource restriction as enforced unless the active backend can enforce it.

## Contributing

Design discussions, bug reports and contributions are welcome. Before opening a pull request, include the target operating system, compiler, reproduction steps and relevant logs when reporting a platform-specific issue.

## License

This project is distributed under the license in [`LICENSE`](LICENSE).

---
