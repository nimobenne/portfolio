# AI-Run Satellite Cybersecurity Testbed on One Box

*Whitepaper*

**Status:** Completed. Demoed live at BEST Defence 2026.

**Stack:** NASA cFS, OpenC3 COSMOS, Scapy, Zeek, Suricata, Wazuh, Open vSwitch, Grafana, Prometheus, Loki, local LLM (Qwen 3.6 35B), Python

## Summary

You can't attack a real satellite to train or test a security team. A flatsat is a ground copy of a satellite's systems that you can attack safely. Most flatsats are custom lab setups that are hard to copy and move.

This testbed runs on one field-deployable box with no cloud. It runs real NASA flight software and a real ground station. One AI picks and launches an attack, sensors try to catch it, and a second AI writes the incident note. Plain code, not the AI, decides whether the attack was caught. The lab also shows what it misses.

## The lab

Four virtual machines on one virtual switch, plus a local AI node:

| Machine | Software | Role |
|---|---|---|
| Satellite | NASA Core Flight System (cFS) | The target. Real open-source flight software. |
| Ground station | OpenC3 COSMOS | Sends commands and receives health reports, like a mission operator. |
| Attacker | Scapy | Forges packets and fires the attacks, bypassing the ground station's normal command path. |
| Sensor | Zeek, Suricata, Wazuh | Watches a copy of the satellite's traffic. |
| Virtual switch | Open vSwitch | Connects the machines and mirrors the satellite's traffic to the sensor. |
| AI node | Local LLM, 128 GB memory | Runs both AIs and the dashboard. Nothing leaves the box. |

Commands go to the satellite on UDP 1234. Health reports come back on UDP 2234. Live metrics and logs from every machine go to Grafana, Prometheus and Loki.

## How a run works

1. **Pick.** An operator presses one button. The red-team AI chooses one of four attacks and explains why. It can only choose from that list and never picks the same attack twice in a row.
2. **Send.** The attacker machine fires the attack for real.
3. **Effect.** The dashboard shows the satellite's real counters moving.
4. **Alert.** The sensor, an independent check or a staleness timer raises the alarm.
5. **Note.** A second AI writes a short incident note: what happened, what the evidence shows, how serious it is, and one next step.

The verdict (caught, not seen or unknown) comes from code that reads the evidence. The AI explains the verdict but can't change it, so it can't mark its own homework. If the sensor isn't healthy, the verdict is "unknown" rather than a guess. A whole run takes about 30 to 50 seconds.

## The four attacks

| Attack | What it does | Result |
|---|---|---|
| **Replay** | Sends 30 "do nothing" commands straight to the satellite in 10 seconds. The command counter climbs by 30. | **Caught** by a custom Suricata rule, about 14 seconds in. Shows that anyone who can reach the satellite can command it. |
| **Forge** | Sends the ground station 30 fake health reports with a false command count. | **Caught** by an independent capture taken on the satellite itself, which disagrees with the ground screen (typically 22 to 24 mismatches). Shows why one telemetry source isn't enough. |
| **Interrupt** | Redirects the satellite's health reports away from the ground station for 15 seconds, then restores them. A separate timer guarantees the restore. | **Caught** by a staleness check. The age of the last report passes the 5-second limit and peaks at about 19 to 24 seconds. |
| **Nav spoof** | Sends one well-formed navigation command claiming an altitude of 50,000 km. Real altitude is about 408 km. | **Not seen, on purpose.** The satellite accepts the command, and no rule checks the values. A well-formed command can still be a lie. |

The system has more test actions that are off for the demo: invalid-length commands and an oversized parameter (both rejected by the satellite), listen-only recon and a sensor capture check.

## The dashboard

- **Opening screen.** What the lab is, plus live navigation readouts. A feed sends a real command to the satellite about every 8 seconds, using a simulated space-station-like orbit (408 km, 51.6°, 7.66 km/s). The orbit values and the Earth picture are labelled as simulated.
- **Network overview.** A live map of the lab. It shows each machine's status, CPU, memory, disk and services, plus mission link and sensor health.
- **Demo console.** The AI attack button, manual attack buttons, a live chart that changes with each attack (packets sent, sensor alerts, satellite counters), the verdict scoreboard and the AI incident notes. Each result is tagged with its tactic from SPARTA, a public catalogue of space attack tactics.
- **Metrics.** Grafana dashboards of live machine metrics and telemetry history.
- **Evidence and findings.** Every action fired, every sensor event, what is proven and what isn't, plus a one-click JSON download of the full record.

A separate visitor screen shows each run in four stages with a live scoreboard, using real data only.

## Engineering notes

- **Too heavy, so go lighter.** NASA's full NOS3 simulator needed more memory than the box had, so the lab uses the lighter cFS core.
- **Bugs found by checking live data.** The first dashboard read the wrong COSMOS field names, so four health feeds were silently dead. Fixing the names brought them back. The oversized-parameter test waited on a counter that never moves, because cFS rejects that command at the message bus before the app sees it. It now checks the real cFS event log instead.
- **Fail closed.** If the AI returns anything outside the allowed list, nothing fires. If the machines or the sensor aren't healthy, the run is held.
- **Tested offline.** The AI agent has 15 offline tests with a stubbed model, and its design went through three rounds of outside code review.

## Limits

- It detects and reports. It does not block. Command authentication is the next build.
- Mirrored traffic reaching the sensor was confirmed in short tests only. Continuous delivery, detection delay and false-alarm rate are not measured yet.
- One flight-software instance, scripted attacks, no radio link and no flight hardware.
- No cloud was used in the demo. A full cold-boot test from power-off hasn't been run yet.

## Next steps

- Add command authentication so forged and replayed commands are refused, not just detected.
- Measure detection delay and false alarms over long runs.
- Add a value check that catches the nav spoof.
