# Turnstile Device Agent

**A gym turnstile has to know what to do when the system that grants entry stops answering. I built the Raspberry Pi software that makes that call at each gate, and I run the fleet across seven cities: [90,000+ recorded access approvals](docs/operations.md#field-results-method), every field update shipped remotely, with a known-good version to roll back to.**

The partner's platform decides who may enter. Everything at the gate is mine: the QR on the screen, the pulse to the turnstile controller and the outage policy. A brief disconnect gets a grace period. A sustained one triggers the venue's free-passage policy, trading access control for availability on purpose, and normal control returns only after a stable reconnect. When the platform was down for ten hours, the devices requested free passage and kept retrying, and all eight came back within a minute of one DNS change, with no site visit. A technician mounts each unit and checks passage on site. I bring it into service and support it remotely from then on.

[Architecture](docs/architecture.md) · [Field evidence](docs/operations.md#field-results-method)

![Four kiosk states with test data: scan QR, entry approval and package, offline free passage, and staff controls](assets/kiosk-screens.png)

*7-inch kiosk screens with test data. Members scan a QR and see their package after approval. The kiosk labels offline free passage. Staff can request timed free passage behind a venue PIN.*

<sub>The production source is private. This case study uses the real interface with test data and aggregate field measurements.</sub>

## At a glance

| | |
|---|---|
| **In the field** | Deployment records cover seven cities. |
| **Runs on** | Raspberry Pi 3 field hardware with touch or HDMI displays. FastAPI collector, Prometheus, Alertmanager and Grafana. |
| **Integrates with** | The partner platform's WebSocket API; turnstile controllers through GPIO in the field (direct, a relay board or a single shared input), with RS-485 serial as another implementation; USB card readers |
| **Delivery** | I deploy tagged releases remotely and can redeploy a known-good version. |
| **Stack** | Python on Raspberry Pi, FastAPI, Prometheus and Grafana |

## Field results

In the field audit, [over 98% of logged socket closes were followed by a reopen](docs/operations.md#field-results-method).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/month-at-the-gates-dark.svg">
  <img alt="29,158 access approvals at 13 turnstiles, 28 October to 27 November 2026. Daily bars cover 29 complete local days, with 520 to 1,316 approvals per day. The total and heatmap include both partial boundary days." src="assets/month-at-the-gates-light.svg">
</picture>

Collector audit, 28 October 00:00 to 27 November 04:30 UTC, 2026 (end excluded). Among non-test devices registered active or pending, 17 sent heartbeats and 13 logged access approvals.

| | |
|---|---|
| **Recorded access approvals** | 29,158 partner approvals for entry or exit across 13 turnstiles. The October report and this audit support the 90,000+ floor. |
| **Device response** | Across 28,834 new pulses, median 3 ms to software pulse start (p99 20 ms) and 12 ms to the GPIO output-start log (p99 65 ms), both from the approval log. |
| **Output decisions** | 29,158 logged decisions: 28,834 new pulses, 205 extensions and 119 ignored conflicts. The audit recorded zero pulse-failure events. |
| **Reconnection** | 1,400 of 1,419 socket closes were followed by a reopen on the same device before another close or a logged service stop or start. The median among matches was 4.1 seconds. |
| **Offline requests** | 513 free-passage requests. For 490 requests matched to a stable reconnect on the same device, median request-to-return was 33 seconds. |
| **Overnight returns** | A same-day approval followed 124 of 125 defined overnight reporting gaps. |

[Field results method →](docs/operations.md#field-results-method)

## Field milestones

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/fleet-growth-dark.svg">
  <img alt="20 non-test turnstiles marked active or pending on 27 November 2026, by network join date. Includes 20 stable tags from May to October and seven milestones." src="assets/fleet-growth-light.svg">
</picture>

**1 · Offline policy (June).** After a sustained platform disconnect, the device requests free passage and keeps retrying. The venue accepts unchecked access during that interval. A stable reconnect clears the offline request.

**2 · One shared controller input (July).** Entry, exit and free passage shared one input. I corrected the driver and bench tool’s shared assumption about a separate exit line, then verified electrical output for entry, exit and free passage on one live Pi.

**3 · Kiosk thermal budget (August).** On 21 August 2026, I compared smooth and stepped animation over ten minutes on one Pi 3 B+. Chromium used 0.9 to 1.7 CPU cores with smooth timing and 0.15 to 0.35 with stepped timing. Only the smooth run crossed the soft-temperature limit.

**4 · Resolver recovery (September).** The September operations account records a ten-hour platform interruption across four venues. Eight turnstiles requested free passage and kept retrying, then reconnected within a minute of my resolver change.

**5 · Making the fallback visible (October).** I kept the member message, labelled offline mode for staff and exposed logged offline requests to fleet monitoring. Venue hours and burn-in govern new critical device alerts. On 8 October 2026, a controlled interruption of one device’s reporting triggered a Telegram alert within 18 minutes.

**6 · Bench provisioning (October).** One resumable command prepares the device, exact tag, settings, remote access and reporting. A full bench run checks saved QR state before registration and software handoff. On 21 October 2026, ten devices logged individual bench software-ready reports. The technician checks passage in both directions on site.

**7 · Overlapping approvals (November).** Same-direction approvals can extend an active GPIO pulse. The agent logs and ignores opposing requests, avoiding late queued pulses. On 18 November 2026, 3.521 s elapsed from first close to last reopen across 12 devices.

More incidents turned into durable fixes, from rejected credentials to staff free mode: [running the fleet →](docs/operations.md#incidents-turned-into-durable-fixes)

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Architecture: a Raspberry Pi agent at each turnstile with a protocol adapter, runtime, kiosk display, output port and reporter; the partner access platform over WebSocket; a collector with Prometheus, Alertmanager to Telegram and Grafana in the company cloud" src="assets/architecture-light.svg">
</picture>

- **The partner authorizes access.** My agent owns the connection, kiosk, controller decisions, offline policy and local staff requests.
- **Platform messages stop at the client boundary.** There they become typed events with a resolved direction before the runtime can request a pulse; import tests keep hardware and display code protocol-free.
- **Links start at the device.** Fleet telemetry uses outbound connections and needs no inbound monitoring port at the venue, the collector has no device command channel, and operators reach field devices over a private Tailscale network.

What a member's scan looks like step by step, and what the turnstile does when the platform link drops: [full architecture →](docs/architecture.md)

## Key decisions

| Chosen | Why | Rejected |
|---|---|---|
| Request free passage after a sustained platform disconnect and label offline mode for staff | A turnstile that locks members out whenever the internet drops is worse than no turnstile | Denying entry while the platform is unreachable |
| Credential rejection uses first-message history | An early rejection requests technician setup. Later rejections follow the offline policy. | Treating the handshake as proof of readiness |
| One output interface: fake, GPIO relay, single shared input, RS-485 serial | New turnstile hardware is a new implementation, not a change to the runtime | Hardware logic inside the protocol code |
| Exact-tag bundles and hash-pinned candidates | I can verify the checkout and redeploy a known-good tag. Repository credentials stay on the operator side. | On-device branch pulls and in-place dependency updates |
| Devices push heartbeats and logs. New critical device alerts follow configured venue hours and burn-in | Outbound telemetry needs no inbound port | Monitoring agents on the Pis and paging on every missed heartbeat |
| Match each approval to the first output decision on the same device and connection before the next approval. Extensions carry the active pulse’s sequence. | Grant diagnostics hash the display name. Card diagnostics retain validity and length. | Retaining complete access messages for routine diagnosis |

Costs and the rest of the decisions: [design decisions →](docs/decisions.md)

## One release, a design for every venue

![Seven venue designs from the fleet, shown in portrait and landscape with demo data](assets/venue-themes.png)

*November 2026 gallery. A device-local stylesheet changes each venue’s design on the shared release.*

## How I work

I work with the partner’s engineers and our field technician. I test the live protocol with fake outputs and verify hardware changes on a bench Pi before field delivery. I use Claude Code and Codex under repository rules, review each change and own releases.

## Read more

- [Architecture](docs/architecture.md): parts, one access end to end, trust boundaries, the runtime on the device.
- [Design decisions](docs/decisions.md): what was chosen, why, what it costs, and what was rejected.
- [Running the fleet](docs/operations.md): device provisioning, releases, monitoring, incidents turned into durable fixes, and how the field results were measured.

[Turnstile on my profile](https://github.com/berkaybakac/berkaybakac/blob/main/case-studies.md#turnstile) · Other production work includes [Kadans](https://github.com/berkaybakac/kadans-case-study), in-store audio, and [Tellal](https://github.com/berkaybakac/tellal-case-study), its AI gateway. See also [Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study), [Retail Price Checker](https://github.com/berkaybakac/retail-price-checker-case-study), [Guardian Pickup](https://github.com/berkaybakac/guardian-pickup-case-study) and [Havale Bildirim](https://github.com/berkaybakac/havale-bildirim-case-study).
