# Satellite Cybersecurity Testbed on a Single Edge Node

*Whitepaper*

## Summary

You can't run attacks against a real satellite to test or train security teams. A "flatsat" solves that: it copies a satellite's systems on the ground so you can attack and defend them safely. Most flatsats are custom lab setups that are expensive to copy. This paper shows one approach: a small flatsat that runs on one portable edge-compute node, built only from open-source software, that can detect a real attack on a satellite's command system.

## Approach

**Start small.** The full design has five layers: compute, simulated satellite systems, security monitoring, remote training access and anomaly detection. The pilot proves just one thing: an attack on the satellite's own command protocol, detected. A plain network intrusion demo would look like any other network demo. An attack on the satellite protocol itself is what makes the testbed worth having.

**Test the riskiest part first.** NASA's full NOS3 small-satellite simulator needed more memory than the node had. The pilot uses NASA's lighter Core Flight System (cFS) instead.

## Reference architecture

| Layer | Open-source parts |
|---|---|
| Simulated satellite | NASA Core Flight System (cFS) |
| Ground station | OpenC3 COSMOS |
| Security monitoring | Suricata, Zeek |
| Central alerts | Wazuh SIEM |
| Attack tooling | MITRE Caldera |

Everything runs in virtual machines on one edge node. The pilot so far uses cFS, Suricata and Zeek. Wazuh is being added, and COSMOS and Caldera are planned.

## What the pilot showed

- **Commands and telemetry work end to end.** cFS runs and answers commands from a second machine across the network, not just on the same machine.
- **A detection rule that tells attacks from normal traffic.** A Suricata rule matches the satellite's command signature, with a rate limit, to catch a replay or flood attack. One normal command raises no alert. A fast burst of repeated commands does.
- **A gap in the target itself.** The flight software has no replay protection of its own. In this setup, the network rule is the only thing that catches the replay.

## Design change: host-based monitoring

The first plan copied network traffic to separate sensors. The hypervisor's virtual switch can't do that. The pilot runs Suricata and Zeek on the target machine instead. This is a standard alternative, but it changes the claim: the pilot shows host-based detection, not a separate network sensor.

## Limits

Some benefits of the full design are not proven by a single-node software pilot: clustering across nodes, moving the kit between sites, and running fully offline. They are design goals, not results.

## Next steps

- Send all alerts to Wazuh for one central view.
- Add more attack types from MITRE Caldera.
- Run the full five-layer design on the same node.
