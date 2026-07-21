# Public Architecture Overview

## Purpose

The project uses a controlled enterprise-style environment to study lateral-movement detection from a defender's perspective. Its architecture separates activity generation, monitoring, detection, explanation, and analyst review.

## Logical Components

### Simulated enterprise environment

Isolated components represent departmental users, internal application services, data services, and network infrastructure. They generate realistic but synthetic communication patterns for experimentation.

### Normal activity generation

Authorized scripts reproduce routine service access and authentication patterns. This activity provides a behavioral baseline against which unusual behavior can be compared.

### Purple-team simulation

Controlled scenarios introduce reconnaissance and lateral-movement behaviors inside the lab. Scenarios are repeatable and limited to systems owned by the project team.

### Monitoring and feature extraction

The monitoring layer observes lab traffic and converts network activity into behavioral features, such as communication frequency, destination novelty, protocol distribution, and host relationships.

### Detection engine

The engine combines transparent detection rules with anomaly-analysis techniques. Its purpose is to identify suspicious deviations while preserving evidence that an analyst can understand.

### Alerting and visualization

Alerts summarize the detected behavior, supporting evidence, and relevant MITRE ATT&CK context. A dashboard helps analysts review activity and compare defensive results across simulation rounds.

## Deliberate Omissions

This public description excludes exact addresses, ports, credentials, routing rules, thresholds, model files, configuration values, packet captures, and executable attack procedures.
