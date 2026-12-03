# Running the fleet

[← Back to the overview](../README.md)

I provision devices, ship releases and monitor the QR access fleet. A technician mounts each unit and checks passage on site. [Field measurements](#field-results-method)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/operations-dark.svg">
  <img alt="A full bench run checks saved QR state before registration and software handoff. The technician verifies passage on site. Remote updates check the candidate and restarted service, with recovery if verification fails." src="../assets/operations-light.svg">
</picture>

## Provisioning a new turnstile

In October 2026 I combined provisioning and verification into one resumable bench command. A full bench run checks saved QR state before registration and software handoff. Preparation can pause until site settings are available. Pending devices do not start critical device alerts.

One device logged software readiness in the 8 October 2026 rollout pilot. A separate [controlled alert test](#incidents-turned-into-durable-fixes) took place that day. On 21 October 2026, ten devices logged individual bench software-ready reports. Any failed stage fails that device’s handoff. A technician mounts each unit and checks passage in both directions on site.

I assign a separate platform credential to each serving gate and stage a replacement without connecting it under the live credential.

## Releases

Since late June 2026 I have shipped exact-tag bundles over the private network. Deploy reuses a healthy matching environment or prepares a hash-pinned candidate. Runtime and display checks run before activation and can leave the live environment intact on failure. After restart, deploy verifies that the service is enabled and active and attempts recovery on failure. I can redeploy a known-good tag.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/timeline-dark.svg">
  <img alt="Twenty stable tags from May to October 2026, with features, fixes and the September connectivity loss" src="../assets/timeline-light.svg">
</picture>

## Monitoring and alerting

Devices push minute heartbeats and audit events. The collector manages registration, alert eligibility and metrics. Prometheus evaluates rules, Alertmanager sends Telegram alerts and Grafana shows fleet health. Monthly reports preserve approval counts, pulse timing and heartbeat coverage as raw events rotate. Alert settings below are from v1.12.0.

| Alert | Signal |
|---|---|
| Device offline | Starts when an armed device’s heartbeat stays over 25 minutes old for a further 2 minutes |
| QR missing | Starts after 10 min of a missing QR with heartbeat age ≤15 min while armed. Maintenance is excluded. |
| Service down | Starts after 5 min of an inactive service with heartbeat age ≤15 min while armed. Probe timeouts are unknown. |
| Shared interruption (info) | Four or more devices log offline free-passage requests within 10 minutes |
| Identity conflict | Alternating boot IDs under one identity produced a conflict marker within 15 minutes |
| Unregistered device (info) | Unregistered status persists for 30 min with heartbeat age under 24 hours |
| Collector health | Scrape or registry failure persists for 5 minutes, or disk stays below 8 GB for 15 minutes |

Venue hours and burn-in control when new critical device alerts can start on active devices. A firing alert can persist after closing while its conditions hold. QR and service alerts require fresh heartbeats even while firing, so telemetry loss can end either signal. Fleet and collector alerts have separate rules.

## Incidents turned into durable fixes

| Field observation | Response |
|---|---|
| The September operations account records a ten-hour platform interruption affecting eight turnstiles at four venues on 19 September 2026 | The devices requested free passage. All eight reconnected within a minute of my DNS resolver change, without a deploy, restart or site visit. |
| An interruption began at one venue on 30 September 2026 | Both devices requested free passage and reconnected automatically. HTTPS errors pointed to possible venue-network interference. |
| After a sustained platform disconnect, the June build requested free passage. Staff saw the same screen used for deliberate free passage. | In October I kept the member message and added an offline label for staff. |
| Alerting drill | On 8 October 2026, a controlled interruption of one device’s reporting triggered a Telegram alert within 18 minutes. |
| On 23 October 2026, ten devices at six venues lost platform connections within 80 seconds | I prepared a timestamped report for partner investigation. The shared-interruption rule shipped on 24 October and filters stale offline events. |
| A connection can stop carrying traffic while the socket still appears open | A keepalive timeout triggers reconnection. The logs classify common connection failures and preserve an unknown category for investigation. |
| The platform can reject a credential after the handshake | If the platform rejects the credential before its first message in this run, the agent requests technician setup; later rejections follow the offline policy. A mismatched device identity always requests setup. |
| The platform dispatches to the latest connection for a credential | The health report flags a superseded connection. I stage replacement cards separately from the serving gate’s live credential. |
| A response can be lost after the collector stores a batch | The collector keeps the last 2,048 record digests per device. A retry can duplicate rows if an interruption occurs between appending them and saving their digests. |
| Kiosk animation | In a comparison documented on 21 August 2026 on one Pi 3 B+, Chromium used 0.9 to 1.7 CPU cores with smooth timing and 0.15 to 0.35 with stepped timing. Only the smooth run crossed the soft-temperature limit during the ten-minute comparison. |
| The on-screen keyboard can cover a setup form’s buttons | Setup keeps its save and keyboard controls above the keyboard and retains entered values between sections. Browser tests cover the device screen sizes. |
| Staff report a turnstile access problem | The audit log shows whether a grant arrived, which output decision followed and how the connection behaved at that time. |

## Privacy in operations

Match each approval to the first output decision on the same device and connection before the next approval. Extensions carry the active pulse’s sequence. Grant diagnostics hash the display name. Card diagnostics retain validity and length. The collector and registry stay private.

## Field results method

Two production measurements support **90,000+ recorded access approvals**. The October production report counted **64,000+** at **seven turnstiles** from **12 June to 16 October 2026**. The collector audit counted **29,158** at **13 turnstiles** from **28 October 2026 00:00 UTC** to **27 November 2026 04:30 UTC** (end excluded). The floor omits 17 to 27 October. The unit is a partner approval for entry or exit. Physical passage is checked separately on site.

November 2026 deployment records show a rollout across seven cities. The **27 November 2026** registry snapshot had **20 non-test turnstiles** (7 active and 13 pending) with dated network joins. During the collector audit, **17** eligible devices sent heartbeats and **13** logged approvals. The audit covers active or pending non-test devices. It excluded two approvals on an unregistered device.

- **Approvals.** Count distinct device, connection and sequence tuples in the filtered November approval export. The October report separately used payload-hash deduplication.
- **Decisions.** Match each approval to the first output decision on the same device and connection before the next approval. Extensions carry the active pulse’s sequence. The 29,158 matches include 28,834 starts, 205 extensions and 119 ignored conflicts.
- **Pulse timing.** Across 28,834 new pulses, median time from the approval log was 3 ms to software start (p99 20 ms) and 12 ms to the GPIO output-start log (p99 65 ms). Matching by device, connection, sequence and pulse ID found 28,831 software completions, three unmatched starts and zero logged pulse-failure events.
- **Socket reopening.** 1,400 of 1,419 closes (98.66%) were followed by a reopen on the same device before another close or logged service stop or start. The median among matches was 4.1 s. The other 19 hit a stop (14) or start (5) first. One had no later reopen in the export. On 18 November 2026, first close to last reopen took 3.521 s across 12 devices.
- **Offline requests.** Devices logged 513 requests after the grace period. Of those, 490 matched a stable reconnect on the same device before another request or logged service stop or start. The median among matches was 33 s.
- **Overnight returns.** Look for at least four hours of empty heartbeat bins between adjacent local dates, with the previous day’s last bin at or after 17:00 and the returning bin before noon. A same-day approval followed 124 of 125 such gaps.
