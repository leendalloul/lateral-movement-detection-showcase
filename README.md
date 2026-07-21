# Purple-Team Lateral Movement Detection

A documentation-only showcase of a senior cybersecurity project that explores how behavioral network analysis can identify lateral movement inside an isolated, simulated enterprise environment.

> **Public showcase notice:** The source code, operational configuration, datasets, packet captures, credentials, trained artifacts, and detailed attack procedures are intentionally excluded for security, privacy, and academic-integrity reasons.

## Project Overview

Traditional perimeter defenses are often less effective after an attacker gains an internal foothold, particularly when malicious activity uses legitimate credentials and ordinary network protocols. This project examines that problem through a controlled purple-team lab in which normal enterprise activity and authorized adversary simulations are observed by a behavioral detection pipeline.

The system is designed to establish normal communication patterns, identify meaningful deviations, generate explainable alerts, and map suspicious behavior to the MITRE ATT&CK framework. It provides a safe research environment for studying detection quality without using real malware or targeting production systems.

## Core Capabilities

- Isolated, containerized enterprise-network simulation
- Representative departmental workstations and internal services
- Normal-traffic generation for behavioral baselining
- Controlled purple-team adversary simulation
- Host-to-host communication monitoring
- Rule-based and machine-learning-assisted anomaly detection
- Explainable, analyst-oriented alert generation
- MITRE ATT&CK technique mapping
- Detection-performance evaluation using security metrics
- Monitoring and investigation dashboards

## High-Level Workflow

```mermaid
flowchart LR
    Normal["Normal enterprise activity"] --> Lab["Isolated lab network"]
    Simulation["Authorized adversary simulation"] --> Lab
    Lab --> Monitor["Traffic monitoring"]
    Monitor --> Features["Behavioral feature extraction"]
    Features --> Detection["Detection engine"]
    Detection --> Alerts["Explainable alerts"]
    Alerts --> Mapping["MITRE ATT&CK mapping"]
    Alerts --> Dashboard["Analyst dashboard"]
    Dashboard --> Review["Purple-team review"]
    Review --> Detection
```

This diagram is intentionally simplified and does not expose operational network design or attack procedures. See [docs/architecture.md](docs/architecture.md) for the public architecture overview.

## Detection Approach

The project focuses on behavior rather than recognizing one specific offensive tool. Examples of evaluated signals include unusual connection fan-out, previously unseen destinations, atypical service usage, cross-boundary communication, and deviations from a learned baseline.

Detections are designed to be interpretable and aligned with relevant MITRE ATT&CK concepts, including:

- Network Service Discovery (T1046)
- Remote System Discovery (T1018)
- Remote Services (T1021)

See [docs/methodology.md](docs/methodology.md) for the documentation-safe methodology.

## Evaluation

The project is structured to evaluate both detection quality and operational usefulness. Relevant measures include:

- Precision
- Recall
- F1 score
- False-positive rate
- Time to Detect (TTD)
- Alert explainability and analyst usefulness

Numerical results are not published here unless they have been independently verified and approved for public release.

## Technology Overview

- Docker-based isolated simulation
- Python data processing and detection pipeline
- Behavioral and statistical analysis
- Machine-learning-assisted anomaly detection
- Network-traffic metadata and packet-capture analysis
- Web-based monitoring and investigation interfaces
- MITRE ATT&CK-aligned classification

Implementation details are intentionally kept private.

## Scope and Safety

This project is limited to an authorized academic lab. It does not include real malware, production deployment, automated intrusion prevention, destructive actions, or instructions for attacking third-party systems.

Read the [ethical-use statement](docs/ethical-use.md) and [security policy](SECURITY.md) before referencing or sharing this project.

## Academic Context

This senior project was developed for CS 4176 under the supervision of Dr. Mohammad Nauman by:

- Leen Dalloul
- Natali Soukh
- Zainab Taha

Team-member names are included for accurate academic attribution. Individual contributions should only be added with the agreement of the team.

## Repository Contents

```text
.
├── README.md
├── SECURITY.md
├── LICENSE
├── assets/
│   └── README.md
└── docs/
    ├── architecture.md
    ├── ethical-use.md
    └── methodology.md
```

## Project Status

Academic senior project. The implementation and research artifacts remain private.

## License

The documentation and visuals in this showcase are provided for portfolio and evaluation purposes. All rights are reserved. See [LICENSE](LICENSE).
