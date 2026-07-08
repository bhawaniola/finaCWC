# SANJEEVANI Explained — Every Term, Every Technicality
*Study guide for the team. If a judge asks "what is X and why did you use it?", the answer is here.*

---

## Part 1 — Networking fundamentals used in the design

**LAN / WAN.** LAN (Local Area Network) = the network *inside* one shelter (switches, Wi-Fi). WAN (Wide Area Network) = the links *out* of the shelter to the world (satellite, cellular). Disasters mostly kill the WAN; our LAN is designed to be useful even with no WAN (island mode).

**Access Point (AP) & SSID.** An AP broadcasts Wi-Fi. An SSID is the network name users see. We broadcast `SANJEEVANI-HELP` (open, captive-portal) for citizens and hidden, authenticated SSIDs for volunteers/ops.

**Mesh Wi-Fi.** APs that wirelessly relay traffic to each other, so only one AP needs a cable. Critical in a shelter/camp: you can't pull Ethernet through a flooded field. Meraki MRs do this natively — power an AP anywhere and it joins the mesh.

**Captive portal.** The web page that pops up when you join a public Wi-Fi (like at airports). We use it as the citizen's help interface: no app install, no password, works on any phone. This is a deliberate accessibility decision — in a disaster you cannot ask people to download an app.

**PoE (Power over Ethernet).** The switch sends electricity over the same cable as data. One solar-charged battery powers the switch; the switch powers every AP, sensor, and camera. Fewer power points = faster deployment and fewer failure points. "PoE budget" = total watts the switch can supply; we size it for solar.

**VLAN (Virtual LAN).** Logically slicing one physical network into isolated segments. Ours: citizens / volunteers / sensors / operations / hospital. A compromised citizen phone can't touch the dispatch system. This is the segmentation half of "zero trust."

**QoS (Quality of Service).** Traffic classes with priorities. When a 20 Mbps satellite link carries 3,000 users, QoS guarantees an SOS call always beats someone's video. Our classes: (1) E911/SOS, (2) triage/coordination, (3) logistics, (4) telemetry, (5) general internet. Marked at the Catalyst switch (ingress), honored by the MX (WAN egress) and again by cloud priority queues — end-to-end, every hop.

**Backhaul / uplink.** The link that carries the pod's traffic to the internet/core. We have three: satellite (primary), cellular (secondary), inter-shelter mesh relay (tertiary).

**SD-WAN (Software-Defined WAN).** A controller that continuously measures every uplink (loss, latency, jitter) and steers each traffic class over the best one, failing over automatically in seconds. That's the Meraki MX's job. Without SD-WAN, failover is manual — a non-starter mid-disaster.

**LEO satellite / 5G NTN.** LEO = Low Earth Orbit satellites (~550 km up, e.g., Starlink/OneWeb) — low latency (~30–60 ms) vs old GEO satellites (~600 ms), so voice calls actually work. NTN = Non-Terrestrial Network, the 3GPP standard for running 5G over satellites. It's our primary backhaul because it doesn't care that every tower and fiber in the district is underwater. Weakness: **rain fade** — heavy rain absorbs the radio signal — which is exactly why we monitor it with ThousandEyes and pre-emptively fail over.

**LTE / 5G cellular.** Used opportunistically: disasters rarely kill *every* tower. The Meraki MG gateway turns any surviving cellular signal into an Ethernet uplink.

**MQTT.** A tiny publish/subscribe messaging protocol built for unreliable, low-bandwidth links — the IoT standard. Sensors publish readings to a broker; the playbook engine subscribes. We run a local broker on the pod so sensing works offline, bridging upstream to Kafka when a link exists.

**Store-and-forward.** If the network is down, don't fail — queue the message locally and transmit when connectivity returns. The pod agent does this for every triage request, sensor event, and status update. Paired with **idempotency** (see Part 4) so replays never duplicate.

**Trilateration (Wi-Fi location).** Estimating a device's position from its signal strength as seen by 3+ APs. This is how Cisco Spaces locates people *indoors without GPS* (GPS fails inside buildings and under cloud/debris).

---

## Part 2 — The Cisco hardware, device by device

**Meraki MR36 / MR46 (Wi-Fi 6 access points).** Cloud-managed APs. Why these: (a) mesh natively, (b) zero-touch — a volunteer plugs it in, it phones the Meraki dashboard and configures itself, (c) built-in location scanning that feeds Cisco Spaces, (d) Air Marshal security radio. Wi-Fi 6 matters because it handles *dense* crowds (OFDMA schedules many small transmissions efficiently — exactly a shelter's traffic pattern).

**Meraki MX67C (security appliance / SD-WAN).** The pod's WAN brain: multiple uplinks (satellite via Ethernet, integrated LTE with a SIM slot), automatic failover, per-class traffic shaping, stateful firewall, and **Auto-VPN** — one click builds an encrypted tunnel from every pod back to the core, at any scale. The "C" = cellular built in.

**Meraki MG41/MG51 (cellular gateway).** A weatherproof box that converts LTE/5G into Ethernet. Mounted high (better signal) and feeds the MX as a second uplink. Separating it from the MX lets us position each for best RF.

**Meraki MT sensors.** Battery-powered (years of life), talk over Bluetooth to Meraki APs — no wiring, no extra gateway. MT10 = temperature/humidity, MT12 = water detection, MT14 = indoor air quality (PM2.5, TVOC — smoke/chemical proxy), MT30 = programmable smart button (we use it for "stock received / stock empty" and panic events). These are the nerves of the hazard packs.

**Meraki MV (smart camera, optional).** On-camera people analytics (no video needs to leave the pod — privacy + bandwidth win). Used for occupancy counts and door-queue monitoring.

**Catalyst 9200 / IE3300 (switches).** The wired backbone. 9200 = branch-class PoE+ switch; IE3300 = the *industrial ethernet* variant — rugged (extreme temperatures, humidity, vibration), DIN-rail mount, exactly what a flood-zone deployment needs. Both do QoS marking and VLANs at the port level.

**Catalyst IR1800 (rugged industrial router).** The pod's most important box. Rugged 5G router used in police vehicles/utilities, with two superpowers for us: (1) modular WAN (5G module today, private-LTE tomorrow), (2) **IOx** — Cisco's built-in container runtime, meaning the router itself runs our Docker containers: the local MQTT broker, the playbook engine, the offline triage model, the store-and-forward queue, the local dashboard. That's how island mode exists *without adding a server to the kit*.

**Cisco URWB — Catalyst IW9165E / IW9167E.** Ultra-Reliable Wireless Backhaul (Cisco's acquisition of Fluidmesh). Point-to-point / point-to-multipoint radio links spanning kilometers with fiber-like reliability, sub-10 ms handoffs, and support for *moving* nodes (it's used on trains and mining trucks). In SANJEEVANI it's (a) the shelter-to-shelter mesh — a pod whose uplinks died relays through a neighbor — and (b) the radio on the tethered drone/mast for reaching cut-off pockets. This is the piece most competing teams won't know exists, and it converts the "drone Wi-Fi" idea from hand-waving into a shipping Cisco product.

**Cisco UCS (cloud core servers).** If the core is self-hosted (government data center), Kafka/Redis/microservices run on UCS C-series. On public cloud, this line item disappears — the architecture is deployment-agnostic.

---

## Part 3 — The Cisco software & cloud services

**Meraki Dashboard + zero-touch provisioning (ZTP).** Every Meraki device is claimed into a cloud dashboard by serial number *before shipping*. Config templates (SSIDs, VLANs, QoS, firewall rules) auto-apply the moment the device gets any internet. This is why a schoolteacher can deploy a pod: there is literally no on-site configuration step. Also gives fleet-wide monitoring of 1,000 pods from one screen — the operational scalability story.

**Cisco Spaces.** Cloud platform that turns Cisco Wi-Fi into an indoor-location engine: live maps of people density (occupancy per zone), device location (trilateration), and BLE asset-tag tracking. Three uses here: search-and-rescue headcounts after an earthquake, "Shelter 4, Zone B" precision for emergency calls (feeds RedSky's LIS), and tracking tagged supply crates.

**Cisco ThousandEyes.** Internet-visibility agents that constantly probe every WAN path (loss, latency, jitter, routing). The key trick: degradation is usually *gradual* (rain fade builds over minutes; jamming ramps up). ThousandEyes trend data lets us fail over *before* the link dies — "predictive failover." It also sees *beyond* our edge: if the satellite provider's ground station has an outage, ThousandEyes' internet intelligence tells us why.

**Splunk (now Cisco).** The observability data lake: every log and metric from network, sensors, apps, and security lands here. Gives us live ops dashboards, anomaly detection (traffic spikes, sensor outliers), SLA tracking (time-to-acknowledge per request), and — crucial for CSR — **after-action reports** proving measurable impact.

**Webex APIs.** Programmable meetings/messaging: our code creates incident rooms on the fly, posts **adaptive cards** (interactive message cards with buttons — a volunteer taps "Accept" on a rescue task right inside Webex), and bridges the emergency dispatcher, field coordinator, and live location into one room.

**Webex Connect.** Cisco's CPaaS (Communications Platform as a Service) — programmatic SMS/WhatsApp/RCS at scale. This is the early-warning blast channel: SMS reaches feature phones, no smartphone or data plan required. Inclusivity requirement, solved.

**RedSky E911.** Cisco-partnered emergency-call routing platform. Terms: **PSAP/ERC** = the emergency call center. **LIS** (Location Information Server) = database mapping a caller to a dispatchable location. **PIDF-LO** = the XML format that carries location inside the SIP call signaling. **GIS routing** = matching the caller's coordinates against jurisdiction polygons to pick the right center — and in our design, *status-aware*: it skips centers that are themselves flooded/offline.

**SIP.** Session Initiation Protocol — the signaling standard that sets up voice calls over IP. "Encrypting SIP trunks" = protecting the call setup + audio between pod and RedSky cloud.

**Cisco Umbrella.** DNS-layer security: every web lookup from the pod is checked against threat intelligence before the connection even starts. Blocks the phishing wave that follows every disaster ("click here for flood relief payments") and saves precious satellite bandwidth by killing junk traffic at the DNS step.

**Cisco Duo.** Multi-factor authentication with push-notifications. Volunteers authenticate to dispatch systems and PII with phone-push MFA — defeats stolen passwords and volunteer impersonation. Doubles as digital check-in/check-out for shift tracking.

**Cisco Secure Access (SSE/ZTNA).** Zero-Trust Network Access: instead of a flat VPN ("you're in, see everything"), each user/service gets a per-application encrypted tunnel with continuous verification. Remote NGO staff get exactly the dashboard they need and nothing else.

**Meraki Air Marshal.** The dedicated security radio in Meraki APs. Detects **rogue APs** and **evil twins** — attacker-run fake `SANJEEVANI-HELP` networks set up to harvest victims' data — and can actively contain them.

---

## Part 4 — Cloud-core technologies (the scalability machinery)

**Message queue / Kafka.** The shock absorber. Producers (pods) write events to **topics**; consumers (services) read at their own pace. **Partitions** split a topic across servers for parallelism — we partition by district/pod-id so one region's flood can't slow another's. **Consumer lag** = how far behind processing is; it's our autoscaling signal. Why it matters: when 100k events/min arrive, a direct-to-database design collapses; a queue absorbs the burst and lets processing catch up. **Priority topics**: SOS events ride a dedicated fast lane that logistics/telemetry can never congest.

**Redis (in-memory cache).** Live state that must be read in microseconds: who's registered where, current device→location mappings, which emergency centers are up. RAM-speed instead of disk-speed. Run as a **cluster** (sharded + replicated) so no single node loss hurts.

**PostGIS (geospatial database).** PostgreSQL with geographic types: jurisdiction polygons, shelter coordinates, flood-zone shapes. Answers "which emergency center's polygon contains this point?" and "nearest operational shelter to X?" natively. **Geo-sharding** = splitting data by region so each region's queries stay local. **Read replicas** = copies that serve dashboards without loading the primary.

**Microservices, stateless, Kubernetes, HPA.** Each function (triage, location, alerting, tracking) is a small independent service. **Stateless** = no service keeps session data locally (state lives in Redis/DB), so any instance can serve any request — which is what makes horizontal scaling trivial. Kubernetes runs the containers; **HPA** (Horizontal Pod Autoscaler) adds instances automatically when load (e.g., Kafka lag) rises.

**Idempotency.** Processing the same message twice produces the same result as once (dedupe by event ID). Non-negotiable in store-and-forward systems where retries and replays are guaranteed.

**Backpressure.** When a downstream component is saturated, upstream slows/buffers instead of overrunning it. Kafka gives us this naturally: queues grow, consumers drain, nothing is dropped.

**Circuit breaker.** If a dependency (e.g., an external SMS gateway) starts failing, stop hammering it, fail fast to a fallback, retry gradually. Prevents one broken integration from cascading.

**Multi-region active-active.** Two+ cloud regions both live simultaneously, replicating data; if one fails, DNS shifts traffic to the survivor. Contrast active-passive (a cold standby that needs spin-up time). We choose active-active because "the disaster took out the cloud region too" is a real scenario (regional grid/fiber failures).

**API gateway / rate limiting.** Single entry door to the cloud: authenticates pods, throttles abusive/broken clients, so a misbehaving device can't DDoS our own core.

**Delta sync.** After island mode, don't re-send everything — send only what changed, compressed. Matters enormously on a 5 Mbps shared satellite link.

**Eventual consistency.** In island mode, the pod's local data and the cloud diverge; on reconnect they converge (last-writer-wins + human review for conflicting triage states). We consciously choose **availability over consistency** (the CAP trade-off) — in a disaster, a slightly stale answer now beats a perfect answer never.

---

## Part 5 — The AI layer (kept explainable, as the brief demands)

**AI triage.** An LLM reads each help request ("my grandfather needs insulin and our roof collapsed") and outputs: severity score (1–10), one-line summary, category (medical/rescue/supplies), and — the *explainable* part — the reason ("insulin = life-critical medication + elderly person + structural damage"). Volunteers see the reason and can override. Two tiers: full cloud LLM when connected; a small quantized model (or transparent keyword-rule fallback) on the pod for island mode.

**Speech-to-text + translation.** The portal's "Speak your emergency" button records audio, transcribes, and translates dialects for NGO workers. Removes literacy, injury, and language barriers — this is the inclusivity requirement, engineered.

**Predictive failover model.** Simple, defensible time-series trend detection on ThousandEyes/Splunk telemetry (e.g., "loss rising >X%/min for Y minutes ⇒ switch now"). Deliberately *not* a black box — judges are told exactly what triggers it.

**Resource forecasting.** Linear consumption-rate projection per supply item vs occupancy: "Pod 3 exhausts water in ~14 hrs." Drives the logistics queue before shortages become emergencies.

*Positioning for judges: every AI feature is (a) explainable, (b) has a human override, (c) has a non-AI fallback. AI prioritizes; humans decide.*

---

## Part 6 — Security & privacy concepts

**Zero trust.** Never trust by network position; verify every user/device per access, least privilege. Implemented via VLAN segmentation (Catalyst/MX), MFA (Duo), ZTNA (Secure Access), DNS filtering (Umbrella), rogue-AP defense (Air Marshal).

**Encryption in transit / at rest.** In transit: Auto-VPN/TLS/ZTNA tunnels + encrypted SIP. At rest: encrypted databases, minimal retention.

**PII & DPDP/GDPR.** Victims' names, locations, medical hints are sensitive personal data. India's DPDP Act (and GDPR as the global reference) demand purpose limitation, minimization, and deletion. We collect the minimum, restrict via role-based access + Duo, and auto-purge post-event. Having this answer ready impresses judges.

**DDoS / rate limiting.** Flooding a service with junk traffic to knock it over; the API gateway throttles per-client, and QoS keeps life-safety lanes clear regardless.

---

## Part 7 — Terms from the challenge itself

**CSR** = Corporate Social Responsibility. **POC** = Proof of Concept — a small working demo proving feasibility, not a finished product. **HLD** = High-Level Design — architecture at the component level (what talks to what), vs LLD (Low-Level Design: exact configs, schemas). **EOC** = Emergency Operations Center — the district command post; we give it a Webex room + Splunk dashboard.

---

## Part 8 — Likely judge questions, with answers

1. **"What if the satellite fails too?"** → Tier 0 island mode: triage, mapping, ticketing run locally on the IR1800; data store-and-forwards on reconnect. (Demo this live.)
2. **"How is this different from just giving shelters a Starlink dish?"** → A dish gives raw internet to whoever grabs it. We add prioritized life-safety traffic, E911 with indoor location, AI triage, tracking, security, and multi-path failover — and it still works when the dish doesn't.
3. **"Why Cisco, specifically?"** → Every pillar is the official Impact Architecture stack; plus two things only Cisco has in one portfolio: URWB for long-range self-healing mesh and IOx for running our code *on the router*.
4. **"Does it only work for floods?"** → No — hazard packs. Same core, different YAML: we demo flood and earthquake packs live with zero code change.
5. **"Who pays for hardware sitting idle between disasters?"** → It's never idle: peacetime community Wi-Fi, telehealth, e-learning, environmental monitoring. Disaster readiness is a *mode*, not a separate system.
6. **"Is the AI safe for life-critical decisions?"** → AI only prioritizes and summarizes with visible reasoning; humans accept/override; rule-based fallback exists. Matches the brief: "keep it explainable."
7. **"Privacy of victim data?"** → Minimum collection, VLAN + role isolation, Duo MFA, encryption, DPDP-compliant retention/purge.
8. **"How does it scale to a state-wide disaster?"** → Pod = unit of scale (share-nothing, zero-touch); cloud = Kafka partitions + stateless autoscaling services + multi-region active-active. No architectural change from 1 pod to 1,000.
