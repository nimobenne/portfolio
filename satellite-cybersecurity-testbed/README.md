# Satellite Cybersecurity Testbed (Flatsat) — Solo Systems Build

**Type:** First solo engineering assignment, in progress, July 2026
**Stack:** NASA cFS (Core Flight System), Proxmox/Scale Computing HCI, Suricata, Zeek, Wazuh SIEM — all open source

## Problem

Real satellites can't be used for cybersecurity testing or training — they're single-instance, must stay operational, and touching a flight vehicle is not an option. A "flatsat" solves this by replicating satellite subsystems on the ground so researchers can attack, defend, and train against something realistic without risk. Existing flatsats are bespoke, fixed-lab installations, expensive to replicate. The assignment: build one that runs on a single portable edge-compute node, entirely from open-source software, as a general capability demonstration — a working proof, not a slideware pitch.

Given as a first solo assignment: no dedicated satellite/RF/cybersecurity background going in, part-time, no budget, no team.

## Approach

- **Scoped a full 5-layer reference architecture first** (compute core, satellite subsystem payloads, cyber instrumentation, remote access/training, anomaly detection), then deliberately narrowed to one disciplined pilot before building anything: prove **one real spacecraft-protocol attack, detected** — an attack against the actual satellite command/telemetry bus (CCSDS space packets via NASA's cFS), not generic IP traffic dressed up with satellite labels. A generic network-IDS demo would be indistinguishable from any other network demo; the protocol-specific attack surface is what makes the proof point credible.
- **De-risked the highest-uncertainty step first.** Before committing to an architecture, time-boxed a spike on NASA's full NOS3 small-satellite simulator. It proved too heavy for the available hardware, so the build pivoted to cFS's lighter core directly — a real go/no-go decision made from hands-on evidence, not assumption.
- **Built a personal review-gate system to compensate for working solo in an unfamiliar domain**: six role-scoped technical advisor personas (systems/HCI architecture, satellite subsystem modeling, detection engineering, red-team/attack realism, RF/SDR, and a claims-discipline editor), each queried before locking in an architecture decision or declaring a capability "proven."

## What's actually working

- **Full command-and-telemetry loop proven end to end** — cFS built and running, its command interface reachable and responding correctly over the network from a second machine, not just loopback.
- **A real architecture pivot when the first plan didn't hold up**: network-level traffic mirroring for the sensor layer turned out to be unsupported on the hypervisor's virtual switch. Rather than forcing that plan, the design was pivoted to host-based instrumentation (Suricata + Zeek running directly on the target node), a legitimate and recognized alternative (HIDS-style vs. NIDS-style) — and the resulting change in what could honestly be claimed ("host-based instrumentation," not "network sensor") was tracked explicitly rather than glossed over.
- **A working detection rule against a real attack technique**: a custom Suricata rule matching the satellite command bus's actual command signature with a rate threshold, modeling a command-replay/flood attack. Verified both ways — a single legitimate command produces no alert, a rapid burst of repeated commands fires the alert — confirming the rule actually discriminates rather than just matching on presence.
- **A real gap surfaced and documented, not hidden**: the flight-software target itself has no application-layer replay protection — the network-layer detection rule is the only thing catching the replay technique. That's an accurate, useful finding about the system under test, kept in the record rather than smoothed over.
- **SIEM integration underway**: standing up an open-source SIEM (Wazuh) to centralize alerts instead of leaving detection results in scattered logs — the step that turns a one-off detection demo into something that looks like a real security operations workflow.

## Engineering discipline applied throughout

- Every claim is tracked against what's actually been demonstrated vs. what's still aspirational — the architecture's broader differentiators (multi-node clustering, portability, disconnected/air-gapped operation) are explicitly kept out of any "proven" claim, since a single-node software pilot doesn't exercise them.
- Real infrastructure problems were diagnosed and fixed as they came up (a storage volume undersized relative to the virtual disk it was carved from, requiring a live partition/filesystem grow) rather than worked around.
- A lightweight "what's actually happening" status log is kept separate from the full technical detail, on the assumption that a manager-facing update and an engineering handoff document should not be the same artifact.

## Skills demonstrated

- Systems engineering under real ambiguity: scoping a large architecture, then cutting it down to the smallest pilot that still proves something real
- Hands-on infrastructure work across virtualization, networking, and security tooling — not just architecture on paper
- Honest engineering communication: tracking exactly what's proven vs. assumed, and treating an architecture pivot as a documented decision rather than a quiet workaround
- Building personal process (the advisor review-gate system) to de-risk solo work in an unfamiliar technical domain
