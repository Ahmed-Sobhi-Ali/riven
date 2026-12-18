<div align="center">

<img src="assets/riven-banner.png" alt="Riven — Distributed Docker Control Plane" width="100%" />

**One control plane. Every Docker host. Full control.**

Manage independent Docker environments from a single interface, without introducing a container orchestration layer.

![Language](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Runtime](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Target](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/Status-Early%20Development-D97706?style=flat-square)

[Overview](#overview) · [Architecture](#architecture) · [Capabilities](#planned-capabilities) · [Getting started](#getting-started) · [Roadmap](#roadmap) · [Contributing](#contributing)

**An independent engineering project by Ahmed Sobhi, sponsored by [Black Node](https://blacknodehq.com).**

</div>

---

> [!IMPORTANT]
> Riven is in early development. The architecture and capabilities described below represent the target design, not a production-ready implementation. The current development baseline is an ASP.NET Core project using Minimal APIs.

## Overview

Riven is a distributed control plane for managing Docker hosts across multiple servers. It is designed to centralize operations, visibility and access control while leaving every Docker host independent.

Managing containers across a fleet of servers often means switching between SSH sessions, repeating commands and tracking infrastructure state manually. Riven aims to replace that workflow with a unified management interface and a consistent API.

**The core idea: cluster the control plane, not the Docker hosts.**

Riven is not a container scheduler, a replacement for Docker Engine, or an alternative implementation of Kubernetes. It manages existing Docker environments directly. You choose where containers run; Riven provides the means to operate them.

### Engineering principles

| Principle | Design intent |
| :--- | :--- |
| **Independent hosts** | No mandatory host clustering, scheduler or workload migration. |
| **Distributed control** | Multiple active control-plane replicas with shared coordination. |
| **Direct operations** | Explicit host-scoped commands forwarded to the local Docker Engine. |
| **Real-time visibility** | Stream container events, logs and resource metrics. |
| **Secure connectivity** | Agent-initiated connections, authenticated communication and least-privilege access wherever possible. |
| **Operational simplicity** | Support a small self-hosted installation as well as a larger clustered deployment. |

## Architecture

### System topology

The proposed architecture uses identical ASP.NET Core instances behind a load balancer. The application logic and active agent connections are hosted by the core nodes; persistent state and inter-node coordination are externalized.

```mermaid
flowchart TB
    UI["Web Dashboard"]
    SDK["CLI / API Clients"]

    LB["Load Balancer / Ingress<br/>HTTPS · HTTP/2"]

    subgraph CP["RIVEN · ACTIVE-ACTIVE CONTROL PLANE"]
        direction LR
        N1["Core 01<br/>Minimal APIs<br/>Command Router · Agent Gateway<br/>SignalR Hub"]
        N2["Core 02<br/>Minimal APIs<br/>Command Router · Agent Gateway<br/>SignalR Hub"]
        NN["Core N<br/>Identical replica<br/>Scale horizontally"]
    end

    subgraph SH["SHARED DATA & COORDINATION"]
        direction LR
        DB[("PostgreSQL<br/>Persistent state")]
        REDIS[("Redis<br/>Connection registry")]
        NATS["NATS<br/>Command and event bus"]
    end

    subgraph HOSTS["INDEPENDENT DOCKER HOSTS"]
        direction LR
        subgraph H1["Host 01"]
            direction TB
            A1["Riven Agent"]
            D1["Docker Engine"]
            C1["Containers · Images<br/>Networks · Volumes"]
            A1 <-->|"Local socket"| D1
            D1 --- C1
        end
        subgraph H2["Host 02"]
            direction TB
            A2["Riven Agent"]
            D2["Docker Engine"]
            C2["Containers · Images<br/>Networks · Volumes"]
            A2 <-->|"Local socket"| D2
            D2 --- C2
        end
        subgraph HN["Host N"]
            direction TB
            AN["Riven Agent"]
            DN["Docker Engine"]
            CN["Containers · Images<br/>Networks · Volumes"]
            AN <-->|"Local socket"| DN
            DN --- CN
        end
    end

    UI -->|"HTTPS / SignalR"| LB
    SDK -->|"REST API"| LB
    LB --> N1 & N2 & NN
    N1 & N2 & NN <--> DB
    N1 & N2 & NN <--> REDIS
    N1 & N2 & NN <--> NATS
    A1 & A2 & AN -.->|"Outbound gRPC / mTLS"| LB

    classDef client fill:#172338,stroke:#64748b,color:#f1f5f9
    classDef edge fill:#16465a,stroke:#38bdf8,color:#e0f2fe
    classDef core fill:#302451,stroke:#a78bfa,color:#ede9fe
    classDef store fill:#153e37,stroke:#34d399,color:#d1fae5
    classDef agent fill:#3c2856,stroke:#c084fc,color:#f3e8ff
    classDef docker fill:#153650,stroke:#38bdf8,color:#e0f2fe
    class UI,SDK client
    class LB edge
    class N1,N2,NN core
    class DB,REDIS,NATS store
    class A1,A2,AN agent
    class D1,D2,DN,C1,C2,CN docker
```

*Target topology. Each agent establishes a persistent, bidirectional connection through ingress to one core node at a time. Every core uses the same shared services. The drawing groups connections to keep the topology readable.*

### Component responsibilities

| Component | Proposed technology | Responsibility |
| :--- | :--- | :--- |
| **Riven Core** | C# / ASP.NET Core Minimal APIs | API, authentication, authorization, host management and command routing. |
| **Agent Gateway** | Bidirectional gRPC | Owns live agent sessions, receives events and dispatches operations. |
| **Riven Agent** | C# / .NET Worker Service | Executes authorized local Docker operations, streams telemetry and reconnects when required. |
| **Dashboard** | Web application / SignalR | Central management and live updates. |
| **PostgreSQL** | Relational storage | Durable hosts, users, permissions, command records and audit history. |
| **Redis** | Shared ephemeral state | Agent-to-node mapping, leases, heartbeats and live presence. |
| **NATS** | Messaging layer | Inter-node command routing and event distribution; durable delivery where required. |
| **Ingress** | HTTP/2-capable load balancer | Distributes incoming API traffic and long-lived agent connections. |

### Distributed command routing

A request does not need to arrive at the replica that owns the target agent connection.

For example, when an operator restarts a container on a host connected to Core 02, a request received by Core 01 is routed across the cluster.

```mermaid
sequenceDiagram
    autonumber
    actor U as Operator
    participant C1 as Core 01
    participant DB as PostgreSQL
    participant R as Redis Registry
    participant B as NATS
    participant C2 as Core 02
    participant A as Riven Agent
    participant D as Docker Engine

    U->>C1: Restart container on selected host
    C1->>C1: Authenticate and authorize
    C1->>DB: Record command with unique ID
    C1->>R: Resolve agent connection owner
    R-->>C1: Core 02 + session generation
    C1->>B: Route command to Core 02
    C1-->>U: Accepted + command ID
    B->>C2: Deliver command
    C2->>C2: Validate session ownership
    C2->>A: Dispatch over live gRPC stream
    A->>D: Execute Docker restart
    D-->>A: Operation result
    A-->>C2: Result with command ID
    C2->>DB: Persist outcome
    C2->>B: Publish status update
    B-->>C1: Forward event
    C1-->>U: Live status update / queryable result
```

This is an illustrative asynchronous command path. A reliable implementation must handle the gap between recording and publishing commands, delivery retries, stale session ownership and uncertain Docker outcomes. A transactional outbox, durable messaging and agent-side deduplication are proposed approaches. Exactly-once execution of arbitrary Docker side effects is not assumed.

### Scaling and failure recovery

```mermaid
flowchart LR
    A["Agent"] <-->|"Active session"| F["Core 01<br/>Unavailable"]
    A -.->|"Reconnect with backoff"| L["Ingress"]
    L --> S["Core 02<br/>Healthy"]
    S --> R[("Redis<br/>New session lease")]
    S --> P[("PostgreSQL<br/>Reconcile pending commands")]
    A --- D["Docker Engine<br/>Containers continue running"]

    classDef failed fill:#501f2c,stroke:#fb7185,color:#ffe4e6
    classDef healthy fill:#153e37,stroke:#34d399,color:#d1fae5
    classDef common fill:#172f49,stroke:#60a5fa,color:#eff6ff
    class F failed
    class S,D healthy
    class A,L,R,P common
```

- **Scale out:** add equivalent core nodes behind ingress. Existing sessions remain on their owning nodes; new or reconnected sessions can be distributed across healthy replicas.
- **Connection ownership:** use renewable leases and session generations so stale instances cannot dispatch commands as current owners.
- **Failure recovery:** agents reconnect with exponential backoff and jitter, refresh registration and reconcile observed host state.
- **Host independence:** running containers do not depend on Riven remaining online. Management operations may temporarily be unavailable during a control-plane outage.
- **High availability:** redundant ingress, database and messaging/state services are required alongside multiple core replicas. Scaling the API alone is not sufficient.

#### Deployment modes

| | Standalone | Clustered |
| :--- | :--- | :--- |
| Control-plane replicas | One | Multiple active replicas |
| Ingress | Optional | Required |
| Shared services | Single instances | Redundant, appropriately configured services |
| Agent connections | One gateway | Distributed session ownership |
| Failover | Restart and reconnect | Reconnect to healthy replica |
| Intended use | Small installations and development | Larger environments requiring resilient management |

Both modes are design targets; supported installation manifests and measured capacity will be documented as implementation matures.

## Planned capabilities

All items below are planned unless they are explicitly marked implemented in a release or verified in the repository.

| Area | Target operations |
| :--- | :--- |
| **Hosts** | Enroll agents, monitor connectivity, inspect host resources. |
| **Containers** | List, create, inspect, start, stop, restart and remove containers. |
| **Images** | List, pull, build, inspect and remove images. |
| **Networks** | Create, inspect, remove and connect containers to networks. |
| **Volumes** | Create, inspect and remove volumes. |
| **Compose** | Manage Docker Compose stacks on individual hosts. |
| **Logs & terminal** | Stream logs and provide authorized interactive container sessions. |
| **Observability** | Container and host metrics, Docker events and health visibility. |
| **Access control** | Role-based permissions, scoped operations and audit trails. |
| **Clustering** | Shared registry, inter-node routing, reconnect and recovery. |

## Technology stack

| Layer | Technology | Status |
| :--- | :--- | :--- |
| Core language | C# | Selected |
| HTTP API | ASP.NET Core Minimal APIs | Initial project scaffold |
| Agent runtime | .NET Worker Service | Proposed |
| Agent transport | gRPC / HTTP/2 | Proposed |
| Dashboard events | SignalR | Proposed |
| Persistence | PostgreSQL | Proposed |
| Ephemeral state | Redis | Proposed |
| Cluster messaging | NATS | Proposed |
| Container integration | Docker Engine API | Proposed |

The initial implementation favors a modular monolith with horizontal replication. Components should only be extracted into separate services when operational needs justify the added complexity.

## Getting started

### Development prerequisites

- Git
- .NET SDK compatible with the target framework declared in [Riven.csproj](Riven.csproj)

The current scaffold does not require Docker, Redis, PostgreSQL or NATS to start. Those dependencies will be introduced alongside the relevant implementation.

From the repository page, clone the repository using your preferred SSH or HTTPS URL, then enter the cloned directory.

```bash
dotnet --version
dotnet restore
dotnet build
dotnet run
```

Open the local HTTP address printed in the terminal. This starts the current development scaffold, not a functional Docker management system.

> [!NOTE]
> Production installation instructions, container images, agent packages and stable API references will be added when the corresponding functionality is available.

## Roadmap

The roadmap is organized by engineering dependencies, not fixed delivery dates.

- [x] Initialize the ASP.NET Core project and Git repository.
- [ ] **Foundation:** standardized API contracts, configuration, persistence and authenticated access.
- [ ] **Host connectivity:** agent enrollment, secure gRPC sessions, heartbeats and host registry.
- [ ] **Docker management:** container lifecycle, image, network and volume operations.
- [ ] **Distributed coordination:** session ownership, cross-node commands, durable status tracking and recovery.
- [ ] **Management experience:** dashboard, real-time logs, metrics and terminal access.
- [ ] **Operational readiness:** access policies, auditing, integration tests, failure testing, packaging and deployment guides.

## Security considerations

Riven's intended role is privileged infrastructure management. Access to a typical Docker daemon can grant extensive control over its host; it must be treated as a high-trust capability.

The target design includes:

- Agent-initiated connections and mutually authenticated TLS.
- Explicit enrollment, identity verification and certificate rotation.
- Server-side authorization for each host and operation.
- Strict validation of commands and isolation of credentials.
- Audit records for security-sensitive actions and changes.
- No requirement to expose the Docker daemon directly to the public Internet.

These are security design objectives, not claims of completed implementation or an independent security assessment.

If you discover a security issue, contact the maintainers privately through an established private reporting channel. Do not publish exploit details, credentials or sensitive infrastructure information in a public issue.

## Contributing

Riven is an independent, community-oriented engineering project. Architecture discussions, feedback, bug reports and contributions are welcome as the project develops.

The intended workflow is straightforward:

1. Discuss substantial changes with the maintainers before implementation.
2. Work on a dedicated branch, based on the latest `main`.
3. Keep changes focused and include relevant tests.
4. Submit a pull request with the motivation, technical approach and verification steps.
5. Address review feedback before merging.

The `main` branch is intended to remain under maintainer review. Please confirm the project's contribution and licensing terms with the maintainers before submitting code while those terms are being finalized.

## Project stewardship

Riven was created by **Ahmed Sobhi** as an independent engineering project developed with community contributors.

The project is intended to retain its own engineering identity and community while benefiting from the support of its corporate sponsor.

<div align="center">

**OFFICIAL PROJECT SPONSOR**

### [BLACK NODE](https://blacknodehq.com)

Supporting the development of Riven and its infrastructure.

</div>

## License

Licensing terms are being finalized. No license or commercial-use permission is granted by this README. A definitive license and contribution policy will be published separately before broad public code contributions are accepted.

---

<div align="center">

**RIVEN**

<div align="center">

## Project Team

| Name | Role |
| :---: | :---: |
| **Ahmed Sobhi** | Creator & Lead Maintainer |
| **Nada Mostafa Al Komi** | Core Contributor |

### Official Sponsor

**[BLACK NODE](https://blacknodehq.com)**

Supporting independent engineering and infrastructure innovation.

</div>

</div>
