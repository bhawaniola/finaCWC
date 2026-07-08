# SANJEEVANI-Shield — Extension for Geopolitical Disturbances
*Can the same architecture protect civilians during conflict, civil unrest, cross-border shelling, or forced displacement — where there is an intelligent adversary, not just bad weather? Yes, with a hardened security profile. This file defines that profile, with honest pros and cons.*

> **Framing (important for the pitch and for ethics):** Shield is a *civilian-protection* profile — safe shelters, trustworthy warnings, and private data for displaced people, aligned with humanitarian principles. It is defensive by design. It is not, and should never be pitched as, a military communication system.

---

## 1. What changes vs a natural disaster

| Dimension | Natural disaster (base SANJEEVANI) | Geopolitical disturbance (Shield) |
|---|---|---|
| Adversary | Nature — powerful but not intelligent | A human adversary who **adapts**, probes, and lies |
| Main risk to comms | Infrastructure destroyed | Infrastructure destroyed **and** actively attacked (interception, spoofing, denial) |
| Alerts | Must be fast | Must be fast **and provably authentic** — a forged evacuation order is a weapon |
| Location data | Shared widely to help rescue | **Need-to-know only** — shelter occupancy data can endanger the people it describes |
| Failure mode to fear | Silence (no network) | **Lies** (a working network carrying false information) |

The base architecture already solves availability (tiers, multipath, island mode, store-and-forward — all reused unchanged). Shield adds three new guarantees:

1. **Authenticity** — only authorized parties can originate alerts; forgeries are detected and dropped automatically.
2. **Confidentiality** — an intruder on or near the network learns nothing useful about shelters, people, or movements.
3. **Integrity of sensing** — fake sensor readings cannot trigger false alarms or mask real threats.

**Scalability answer up front:** yes, Shield scales exactly like the base system, because every security mechanism below is *decentralized by design* — device identity is certificate-based (enrollment is automated, no manual per-device work), alert verification happens locally on every pod (no central bottleneck, works even in island mode), and the policy/audit systems (ISE, Splunk) are horizontally scalable products. The unit of scale is still the pod; Shield just makes each pod harder to fool.

---

## 2. Threat model (name the enemy's moves explicitly)

Assets to protect: **(a)** civilian lives, **(b)** shelter locations & occupancy data, **(c)** the alert channel's credibility, **(d)** sensor truth, **(e)** the coordination system (Webex rooms, dispatch), **(f)** the pods themselves (capturable hardware).

Adversary capabilities assumed (a capable but not nation-state-unlimited actor):
- Radio interception and direction-finding near shelters
- Setting up **evil twin** Wi-Fi (fake `SANJEEVANI-HELP`) to harvest data or serve fake portals
- **Injecting false pre-alerts** — the decoy scenario: *"Shelter 4 is compromised, move to location X"* where X is an ambush or exposed route
- Spoofing or physically tampering with sensors to fake a threat (trigger panic evacuation) or mask one
- Jamming/denial of RF links; blocking cloud reachability
- Capturing a pod and reading its storage
- Social engineering / compromising a volunteer account
- Phishing civilians via SMS that *looks like* official alerts

---

## 3. The Shield architecture — five hardening layers on the same core

### Layer 1 — The Trusted Alert Pipeline (the answer to the decoy attack)

The single most important addition. Rule: **an alert is not information; an alert is a signed document.**

- **Cryptographic signing.** Every alert is a structured payload (type, geographic scope, validity window, sequence number, issuing authority) signed with the issuing authority's private key (Ed25519 — fast, tiny signatures, POC-friendly). Pods hold the public keys, distributed at enrollment through the Meraki dashboard config channel and cached locally — so **verification works even in island mode, no cloud needed**.
- **Verification at every pod, before broadcast.** A pod's portal/splash/PA system will only display an alert whose signature verifies AND whose sequence number is fresh (replay of an old genuine alert is also rejected) AND whose geographic scope matches this pod (a valid alert for District A arriving at District B = suspicious, quarantined).
- **Two-person rule for high-impact alerts.** Evacuation orders and *any shelter-location change* require two authorized approvers, each Duo-MFA-authenticated (hardware FIDO2 keys for EOC staff), in the alerting console. Routine sensor warnings can flow automatically but are visibly labeled "sensor-derived — unconfirmed" until a human confirms. This directly kills the single-compromised-account attack.
- **Provenance shown to citizens.** The portal displays a verification badge on every alert ("✓ Verified: District EOC · 14:32"). Outbound SMS (Webex Connect uses registered, whitelisted sender IDs) carries a short verification code the citizen can cross-check on the portal or kiosk. Community education in peacetime mode teaches one rule: *"No badge, no move."*
- **Shelter relocation is pull, not push.** The most dangerous message class — "go to shelter X instead" — is **never delivered via inbound links or SMS text alone**. Relocation info is only shown inside the authenticated portal session after signature verification, and mirrored on the physical kiosk at the current shelter. A decoy SMS pointing to an ambush has no way to acquire the verification badge.
- **Key lifecycle.** Compromised or lost keys are revoked by pushing a revocation list through the dashboard/Auto-VPN channel; pods refuse alerts signed with revoked keys. Break-glass: pre-signed emergency alert templates exist for the case where the signing service itself is unreachable.

### Layer 2 — Device & network identity (nothing unknown gets on)

- **802.1X + Cisco ISE (Identity Services Engine):** every staff/ops device presents a certificate before the Catalyst switch or MR AP grants access; unknown devices land in a quarantine VLAN with zero visibility. ISE is the bouncer with the guest list.
- **WPA3-Enterprise** on all staff/ops SSIDs (per-user encryption keys); the citizen SSID remains open (accessibility requirement) but is hard-isolated: portal + filtered internet only, no route to anything internal.
- **MACsec** (link-layer encryption) between switches; **Auto-VPN/IPsec** across the WAN; TLS 1.3 at the application layer. Intercepting any single hop yields ciphertext.
- **Meraki Air Marshal in active mode:** continuously scans for evil-twin SSIDs impersonating `SANJEEVANI-HELP`, alerts the EOC, and actively contains the rogue (de-authenticates clients from it). Every containment event lands in Splunk.
- **Cisco Trust Anchor / secure boot:** Cisco hardware verifies its own firmware cryptographically at boot — a tampered or counterfeit device fails to start. Answers the supply-chain question.

### Layer 3 — Sensor truth (pre-alerts must be accurate AND unforgeable)

- **Quorum sensing (N-of-M corroboration).** No single sensor can trigger a public alert. A "threat detected" auto-alert requires independent corroboration — different sensor types or different locations agreeing (e.g., two water probes + upstream rainfall; or acoustic anomaly + MV camera motion). One weird reading → "investigate" queue for a human, not a siren.
- **Authenticated sensor identity.** Meraki MTs are already cloud-authenticated with encrypted transport. Third-party MQTT sensors get per-device credentials + TLS to the pod broker; the broker rejects unknown publishers. Nobody can inject readings by standing nearby with a transmitter.
- **Physical tamper detection.** Sensor enclosures carry MT door/motion sensors and tamper-evident seals; MV cameras cover critical sensor sites; a tamper event automatically downgrades that sensor's trust weight and flags the EOC.
- **Statistical anomaly detection (Splunk).** Readings inconsistent with physics or with neighboring sensors (a "flood" reported by one dry-zone sensor; a temperature jumping in a physically impossible curve) are auto-flagged as suspected spoofing — this catches both malfunction and manipulation with the same math.

### Layer 4 — Information protection (the intruder learns nothing)

- **Need-to-know RBAC.** Roles see the minimum: a supplies volunteer sees stock levels, never occupancy lists; occupancy is exposed as *aggregates* ("Zone B: ~34 people"), never as identities, except to the smallest vetted group.
- **Dark-mode posture (per-pod toggle).** In elevated threat: public shelter maps are disabled; shelter locations are shared point-to-point inside authenticated sessions only; staff SSIDs go hidden; transmit power is reduced to shrink the RF footprint; URWB inter-shelter links use **directional** antennas (a narrow beam is far harder to intercept or even notice than an omnidirectional broadcast).
- **Minimal data at rest + remote kill.** Pods store the minimum PII locally (cloud-first when connected; island data encrypted). Every Meraki device is cloud-claimed: a captured device can be remotely unclaimed/wiped and becomes a brick with no data and no network access. Bonus tripwire: if a pod's location changes without an authorized move order, keys are auto-revoked and the EOC is alerted — a stolen pod turns itself off.
- **Immutable audit.** Every alert issued, every access to occupancy data, every config change is logged to Splunk with signer identity. Deters insiders; enables forensics.

### Layer 5 — People (the layer attackers actually prefer)

- Tiered volunteer vetting: sensitive roles (dispatch, occupancy data) require higher vetting + hardware-key MFA; casual helpers get task-scoped access only.
- Dual control on dangerous actions (mirrors the alert two-person rule).
- Peacetime training: recognize social engineering; drill the "no badge, no move" rule with the community — the human firewall for the decoy attack.
- Instant revocation: one click in ISE/Duo removes a compromised account from everything simultaneously.

---

## 4. Attack → defense matrix

| # | Attack | Defense chain | Residual risk (honest) |
|---|---|---|---|
| 1 | **Decoy pre-alert** ("move to shelter X" → ambush) | Signed alerts → pod-side verification → two-person rule → relocation is pull-only via authenticated portal → SMS verification codes → citizen education | Telco-level SMS spoofing can still deliver a *lookalike* text; the badge/code system + education is the mitigation — panic can defeat education |
| 2 | Eavesdropping on shelter/occupancy data | WPA3-E, MACsec, IPsec, TLS; need-to-know RBAC; aggregates only; directional links; dark mode | RF *presence* is still detectable (see cons) |
| 3 | Evil twin `SANJEEVANI-HELP` | Air Marshal detect + active containment; HTTPS portal; verification badges; kiosk as ground truth | An open citizen SSID is inherently spoofable — flagged as a known limitation, monitored not eliminated |
| 4 | Sensor spoofing / tampering to fake or mask a threat | Authenticated sensor identity; quorum N-of-M; tamper sensors + camera + seals; Splunk statistical anomaly detection; human confirm before high-impact auto-alerts | A sophisticated attacker compromising *multiple* independent sensors simultaneously; quorum raises the bar, doesn't make it infinite |
| 5 | Jamming / RF denial | Path diversity (satellite/cellular/mesh/wired where feasible); spectrum monitoring (Air Marshal/URWB stats) to *detect and report* interference; island mode + store-and-forward; couriered encrypted sync as last resort | Sustained wideband jamming by a capable actor can deny local RF — the system then degrades to island + courier, it does not magically transmit |
| 6 | Pod capture | Encryption at rest, minimal local PII, remote unclaim/wipe, unauthorized-movement tripwire, tamper-evident cases, secure boot | Data created between last sync and capture; minimized, not zero |
| 7 | Compromised volunteer account | Least privilege, Duo/hardware keys, dual control, full audit, instant revocation | A vetted *insider* with legitimate access remains the hardest problem in all of security |
| 8 | Cloud blocked/unreachable | Island-first design; alert verification uses locally cached public keys (no cloud needed); optional sovereign/local hosting of the core | Fleet management features degrade while cloud is unreachable |
| 9 | Phishing wave against citizens | Umbrella DNS filtering on pod Wi-Fi; verification badges; registered sender IDs | Citizens on *cellular* (off our Wi-Fi) are outside our DNS protection |

---

## 5. Pros and cons — the honest slide

### Pros

1. **The core architecture transfers unchanged.** Tiers, pods, queues, island mode — availability engineering built for floods is exactly what infrastructure-denial attacks require. You get the hardest part for free.
2. **Security scales with it.** Certificate enrollment is automated, alert verification is local to every pod, ISE/Splunk/Duo are horizontally scalable enterprise products. No new bottleneck appears at 1,000 pods.
3. **The Cisco story gets *stronger*.** Shield uses the portfolio's actual differentiators: ISE, Duo, Umbrella, Air Marshal, MACsec, Trust Anchor secure boot. No other vendor covers this span in one stack — this is a genuinely defensible "why Cisco" answer.
4. **The decoy attack has a clean, demoable defense.** Signed alerts + pull-only relocation is simple cryptography with huge narrative impact — and it's POC-able in an afternoon (see §7).
5. **Dual-use framing still holds.** The same Shield profile protects against alert-spoofing pranks and misinformation during *natural* disasters too (fake evacuation rumors kill people in floods as well). Nothing here is wasted in peacetime.
6. **Verification works offline.** Because pods cache public keys, a forged alert is rejected even by a fully isolated island pod — the defense has no cloud dependency.

### Cons and hard limits (say these before the judges do)

1. **The adversary adapts.** Against nature you engineer margins; against humans you enter an arms race. Shield raises attack cost sharply; it cannot promise invulnerability, and claiming otherwise would be the fastest way to lose credibility.
2. **Physics leaks presence.** Any radio transmitter — Wi-Fi, URWB, satellite terminal — is detectable and roughly locatable by a capable adversary with direction-finding gear. Dark mode shrinks the footprint (power control, directional beams, hidden SSIDs); it cannot make a shelter's network invisible. In the most extreme threat environments, the humanitarian trade-off "connectivity vs visibility" must be decided *by humans, per situation* — the system makes it a conscious toggle, not an accident.
3. **The open citizen SSID is a structural soft spot.** Accessibility (no passwords, any phone) and strong authentication pull in opposite directions. We consciously keep access open and put the trust in the *content layer* (signed alerts, badges, kiosks) rather than the *radio layer*. Evil twins are monitored and contained, not made impossible.
4. **Timeliness vs authenticity tension.** Two-person rules and quorum sensing add seconds-to-minutes of latency to the most critical alerts. Mitigation: pre-authorized playbooks (approvals given *in advance* for defined trigger conditions) — but the tension is real and must be tuned per alert class.
5. **Key management is an operational burden.** Signing keys, revocation, hardware tokens, enrollment ceremonies — with volunteer-run organizations this is the part most likely to be done sloppily in practice. The design automates what it can (ZTP, ISE); it cannot automate discipline.
6. **Insider risk floor.** A properly vetted person with legitimate access who turns is only *limited* (least privilege, dual control, audit) — never eliminated. True for every security system ever built; say it plainly.
7. **Higher cost and complexity.** ISE licensing, hardware keys, vetting processes, directional antennas, audits — Shield is meaningfully more expensive than the base profile. Appropriate response: Shield is a *profile*, enabled where the threat justifies it, not a mandatory tax on every flood shelter.
8. **A hackathon POC is not conflict-grade assurance.** Real deployment in a conflict zone would require professional threat modeling, red-teaming, legal review (local law + international humanitarian law), and coordination with humanitarian organizations (ICRC-style neutrality principles). Position Shield as a *credible architecture direction with a working core*, not a finished product for war zones.

---

## 6. Ethical guardrails (one paragraph that wins trust)

Shield exists to keep civilians alive: trustworthy warnings, safe shelters, private data. Design commitments: data minimization (what isn't stored can't be stolen), human authority over every high-impact decision (AI and automation only recommend), neutrality (the system serves civilians regardless of side, consistent with humanitarian principles), and transparency about limits (this document's cons list). Any use of the platform for offensive purposes is out of scope and against its design intent.

---

## 7. What to demo (Shield adds one killer POC moment)

Add to the §11 demo script of the main doc — **the forged-alert rejection demo (~60s):**

1. Terminal 1: legitimate alerting service issues an evacuation alert → it's signed → pod verifies → portal shows it **with the green "Verified: District EOC" badge**.
2. Terminal 2: "attacker" script injects a well-formed but unsigned (or wrongly-signed / replayed) alert — *"Shelter 4 compromised, move to riverbank"* — directly at the pod's alert endpoint.
3. The pod **drops it**, logs a security event, and Splunk/Grafana pops a red "forged alert attempt — source X" panel while the citizen portal shows *nothing*.
4. One sentence to the judges: *"In a conflict scenario, a fake evacuation order is a weapon. In SANJEEVANI, an alert isn't information — it's a signed document, and every pod checks the signature even when fully offline."*

Implementation cost: one Ed25519 keypair (Python `pynacl` / `cryptography`), ~40 lines of signing/verifying code, one Splunk/Grafana panel. Highest impact-per-line-of-code in the entire POC.

---

## 8. One-line summary

**Same pods, same tiers, same scale — plus one new axiom: in a geopolitical scenario the network must guarantee not only that messages get through, but that only *true* messages get through, and that the network itself never betrays the people it shelters.**
