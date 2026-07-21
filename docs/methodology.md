# Public Methodology

## 1. Establish a controlled environment

Create an isolated, containerized lab that represents a simplified enterprise network. The environment is separated from production systems and is used only with explicit authorization.

## 2. Generate a normal baseline

Produce repeatable, synthetic enterprise activity and observe ordinary host-to-host relationships, service use, authentication behavior, and communication frequency.

## 3. Run authorized simulations

Introduce controlled behaviors representing discovery and lateral movement. All scenarios remain confined to the lab and are mapped to research objectives.

## 4. Extract behavioral features

Transform observed traffic into defensible indicators such as destination novelty, fan-out, timing, protocol use, and deviation from established host behavior.

## 5. Detect and explain

Apply interpretable rules and anomaly-analysis methods. Each alert should preserve enough context for an analyst to understand why the behavior was considered suspicious.

## 6. Map to MITRE ATT&CK

Associate relevant findings with recognized ATT&CK techniques to improve consistency and analyst interpretation. Mapping is contextual and does not alone prove malicious intent.

## 7. Evaluate and refine

Measure precision, recall, F1 score, false positives, and Time to Detect. Review missed detections and noisy alerts, refine the defensive logic, and repeat the authorized purple-team cycle.

## Research Boundaries

- Synthetic or explicitly approved data only
- No real malware
- No third-party targets
- No production credentials or infrastructure
- No automatic destructive or containment actions
- Human review of conclusions and published results
