# Architecture

[← Back to the overview](../README.md)

I built the kiosk agent and fleet collector. The partner authorizes access. The agent turns each grant into a controller decision.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/architecture-dark.svg">
  <img alt="Each Pi connects to the access platform and sends telemetry to a collector. The collector manages device registration and alarm eligibility. Prometheus scrapes its metrics and evaluates alert rules. Alertmanager sends notifications to Telegram, and Grafana displays the fleet." src="../assets/architecture-light.svg">
</picture>

## Parts and responsibilities

| Part | Responsibility |
|---|---|
| Protocol adapter | Parses platform messages and resolves entry or exit from a grant before the runtime can request a pulse |
| Device runtime | Credentialed WebSocket for QR, grants, partner modes and reconnects. The runtime applies the offline policy. |
| Kiosk display | Chromium on touch or HDMI. The React layout streams state and polls during reconnect. Classic and portrait layouts poll. An optional second screen shows the member photo. |
| Output port | Fake (smoke tests), GPIO relay board, single shared-pin GPIO, or serial for RS-485 controllers; one interface, chosen per device |
| Card reader (optional) | Validates a USB card code and sends it to the platform as an access request; never drives the output |
| Staff panel | On enabled touch screens, timed or open-ended free-passage requests behind a venue PIN |
| Health and audit | A health command for the field, a structured event log for matching grants to output decisions, and a heartbeat for the collector |
| Reporter | Minute heartbeats and retries of failed audit posts while records remain in the active log |
| Collector | Registry, recent record digests, alert eligibility and metrics. Prometheus evaluates rules, Alertmanager sends Telegram alerts and Grafana shows the fleet. |
| Operations | Resumable bench provisioning, remote exact-tag releases over private Tailscale and on-site passage checks |

## From QR scan to controller output

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/scan-to-gate-dark.svg">
  <img alt="The partner authorizes access and the agent signals the controller. After a sustained platform disconnect, the agent requests free passage. A stable reconnect clears the offline request." src="../assets/scan-to-gate-light.svg">
</picture>

1. The device requests a QR over its authenticated connection, displays it and refreshes it before it expires.
2. The member scans the QR in the platform’s mobile app. The partner platform checks membership and authorizes individual access.
3. The agent resolves entry or exit from the grant. After a grant it requests the next QR.
4. Grant pulses signal the controller on worker threads. The kiosk shows available member details. A same-direction grant can extend an active GPIO pulse. The agent logs and ignores an opposing grant.
5. Match each approval to the first output decision on the same device and connection before the next approval. Extensions carry the active pulse’s sequence. Grant diagnostics hash the display name. Card diagnostics retain validity and length.

## Trust boundaries

- **Partner platform → device.** The platform authorizes individual member access. When an expected device identity is configured, state-changing events wait for a match. The agent applies the offline policy and handles staff free mode locally.
- **Device → turnstile:** only the output port drives hardware; its electrical settings are validated against the device's hardware profile before the service may start.
- **Device → collector.** Fleet telemetry uses outbound connections and requires no inbound monitoring port at the venue. The collector receives telemetry and has no device command channel.
- **Operator → device.** Operators use SSH over a private Tailscale network. Two root-owned helpers have exact passwordless sudo rules.
- **Credentials.** Release transfer requires no repository credentials on the Pi. Runtime credentials are provisioned separately.

## Runtime on the device

The Python asyncio agent runs as a systemd user service in the kiosk session. Entry and exit grant pulses run on worker threads. Mode changes call the controller synchronously. Timers run the reporter and metrics sampler. A background monitor reapplies display rotation and touch alignment.

## Stack

Python, asyncio, WebSockets, Chromium, React, TypeScript, Raspberry Pi GPIO and serial, Linux, systemd, Bash, Tailscale, FastAPI, Prometheus, Alertmanager, Grafana, Docker Compose for monitoring, pytest, Playwright, Ruff, Pyright, ShellCheck, GitHub Actions.
