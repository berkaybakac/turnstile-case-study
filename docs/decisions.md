# Design decisions

[← Back to the overview](../README.md)

I built and run QR access software for a Raspberry Pi fleet in production since June 2026. These decisions cover member access, staff control and remote operations.

## Scope

**The platform authorizes individual member access.**
Accounts, packages, membership rules and the member app belong to the partner platform. The agent handles the connection, QR, screen, controller output and offline policy. Staff can request free mode locally.
- *Cost:* every new business rule waits for the platform; the device cannot "fix" a wrong decision locally.
- I ruled out caching membership data on unattended hardware. A local membership cache could diverge from the platform and would store personal data on site.

## Protocol

**Platform messages stop at the client boundary.**
The adapter handles optional fields and resolves entry or exit from a grant before the runtime can request a pulse. An unresolved direction cannot trigger a pulse. Where an expected device identity is configured, state-changing events wait until it matches.
- *Cost:* each new field or action is a deliberate change in the adapter and the protocol notes, with tests.
- *Rejected:* passing payload dictionaries through the system. The platform's messages changed over time (aliases, optional fields, unexpected values); a tolerant reader at the edge keeps that variability away from hardware.

**Application-level credential checks.**
The platform can accept a WebSocket handshake before rejecting a credential. If the platform rejects the credential before its first message in this run, the agent requests technician setup; later rejections follow the offline policy. A mismatched device identity always requests setup.

**The device detects dead connections itself.**
A keepalive ping with a short pong timeout closes a socket that still looks open but no longer carries traffic. The logs classify common connection failures and preserve an unknown category for investigation.
- *Rejected:* waiting for the operating system to report a broken socket, which can take far longer than members will wait at a turnstile.

## Availability

**Offline free-passage requests.**
After a sustained platform disconnect, the agent requests free passage. The kiosk labels offline mode for staff. A stable reconnect clears the offline request. The grace period is configurable. Independent staff and platform requests can keep free mode active. The venue accepts unchecked access during the interruption.

**Handling grants during an active pulse.**
Entry and exit grant pulses run on worker threads. Mode changes call the controller synchronously. Queuing can trigger a late pulse, so a same-direction grant can extend the active GPIO pulse. The agent logs and ignores opposing grants.

## Hardware

**One output port, several turnstile types.**
The runtime talks to a small output interface with a fake implementation (live smoke tests without driving hardware), GPIO implementations (a three-channel relay board and a single shared-pin variant) and a serial implementation for controllers driven over RS-485.
- *Safety:* the GPIO active level is validated against the device's hardware profile; a mismatch blocks the service from starting, because a wrong level would hold a relay energised.
- *Evidence boundary:* a completed serial write is not proof that a gate opened. Software support and physical acceptance are tracked separately.

**A card reader is another way to ask, not a key.**
A USB card reader's code is validated and sent to the platform on the current authenticated connection. It never drives the output directly; the platform decides as it does for a QR scan.

## Releases and the device

**Remote releases without repository credentials on the Pi.**
Runtime credentials are provisioned separately from the release bundle. The operator machine transfers an exact-tag Git bundle over SSH. Deployment checks the tag’s commit and verifies the bundle locally, checks its SHA-256 and verifies the bundle again on the Pi, then compares the checked-out commit with the expected hash.
- *Rejected:* pulling a branch on the device, which leaves a field device's version ambiguous and puts a long-lived secret on hardware in a public building.

**Candidate environments and a known-good rollback.**
Deploy reuses a healthy matching environment or prepares a hash-pinned candidate. Runtime and display checks precede activation. A failed candidate check can leave the live environment untouched. After restart, deploy verifies the service and attempts recovery if verification fails. The operator can redeploy a known-good tag. System package updates are a separate maintenance step.
- Preparing a candidate uses extra disk on the Pi, and activating it requires a service restart.

**A native user service, not a container.**
The kiosk needs the graphical session, the browser and GPIO devices on the host. A systemd user service in the kiosk session with a locked Python environment is simpler and more predictable on a Raspberry Pi 3 than containerising around them.

**Deployment privileges.**
Routine deployment invokes two root-owned helpers through exact passwordless sudo rules.

## Display

**A local web kiosk in Chromium.**
The React kiosk streams state, polls on reconnect and clears the view after a detected outage. Classic and portrait layouts poll. Portrait motion is opt-in.
- *Cost:* Chromium needs a ready desktop session. The runtime retries around that dependency.

**Fitting kiosk animation to the Pi’s thermal budget.**
In an August 2026 comparison on one Pi 3 B+, Chromium used 0.9 to 1.7 CPU cores with smooth timing and 0.15 to 0.35 with stepped timing. Only the smooth run crossed the soft-temperature limit during the ten-minute comparison.

**Device-local styling on a shared release.**
The November 2026 gallery renders seven venue designs with a demo QR and placeholder branding. Device-local CSS changes the appearance on the shared release.
- *Cost:* each design must be checked on its own screen size and orientation; a screenshot from the real device is the acceptance test, because it catches what browser emulation can miss.

**Staff free mode with the customer's own PIN.**
On enabled touch screens, staff enroll a venue PIN. The device stores a salted hash, checks the PIN for changes and briefly locks the panel after repeated failures. Staff can request timed or open-ended free passage. Expiry clears only the staff request.

## Fleet operations

**Outbound fleet telemetry.**
Each device pushes a heartbeat every minute and sends its audit log to the collector. Fleet telemetry requires no inbound monitoring port at the venue.

**Deduplicating retried batches.**
The collector keeps the last 2,048 record digests per device. A retry can duplicate rows if an interruption occurs between appending them and saving their digests.

**Device paging and fleet-wide signals.**
Venue hours and burn-in control when new critical device alerts can start. Pending devices stay unarmed. A firing alert can persist after closing. QR and service alerts require fresh heartbeats even while firing, so telemetry loss can end either signal.

Fleet and collector alerts have separate rules. Offline free-pass request logs from four or more devices within ten minutes flag a shared interruption. The rule filters stale events. Alternating boots under one device identity trigger a separate alert.

**Matching an approval to its output.**
Match each approval to the first output decision on the same device and connection before the next approval. Extensions carry the active pulse’s sequence. Grant diagnostics hash the display name. Card diagnostics retain validity and length.
