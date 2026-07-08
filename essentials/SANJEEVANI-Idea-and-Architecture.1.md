# Project SANJEEVANI — The Self-Healing Lifeline Network

> *Sanjeevani: the mythical herb that revives life. This network revives connectivity — the first casualty of every disaster.*

**One-liner for judges:**
"A shelter-in-a-box network that any volunteer can deploy in 30 minutes, that finds *whatever* path exists to the outside world — satellite, cellular, or a neighboring shelter — and that keeps triaging and locating people with on-box AI even when **no** path exists. In peacetime, the same hardware serves as community Wi-Fi and a flood early-warning system, so the infrastructure is never idle."

---

## 1. Why this idea wins

Most teams will build a *reactive* system that assumes the backhaul (satellite/LTE) always works. SANJEEVANI's three differentiators:

| Differentiator | What it means | Why judges care |
|---|---|---|
| **Dual-mode (peacetime ↔ disaster)** | Pods live in vulnerable villages year-round as community Wi-Fi + environmental monitoring. Meraki MT sensors detect rising water and *automatically flip the pod into disaster mode* before the flood peaks. | CSR sustainability story: no hardware rotting in a warehouse. Early warning is an explicit challenge requirement. |
| **Island-first design (Tier 0)** | Every pod runs local services (AI triage, shelter map, request queue) on edge compute. Zero backhaul ≠ zero service. Data store-and-forwards when a link returns. | Every other team dies when you ask: "What if the satellite link also fails?" You have an answer. |
| **Zero-touch scale** | A pod is a standardized kit claimed into the Meraki dashboard. Volunteers unbox, power on, done — config templates auto-apply. Scale = ship more boxes. | Scalability isn't just cloud autoscaling; it's *operational* scalability with unskilled hands. |

Plus the innovations from your earlier brainstorming, now integrated coherently:
- **Explainable AI triage** (severity scoring with visible reasoning, human override)
- **Voice-first, multilingual captive portal** (inclusive of injured/elderly/visually impaired)
- **Predictive failover** (ThousandEyes telemetry trends → switch paths *before* the link dies)
- **Aerial mesh nodes** (Meraki AP / Cisco URWB radio on a tethered drone to reach cut-off pockets)

---

## 2. Design principles

1. **Graceful degradation, never failure.** Three service tiers; the system slides down and climbs back automatically.
2. **Offline-first.** Every feature is designed to work locally first, sync later. Cloud is an accelerator, not a dependency.
3. **Share-nothing pods.** No pod depends on another pod to function. Mesh links are opportunistic bonuses.
4. **Life-safety traffic is sacred.** QoS classes: (1) E911/SOS, (2) triage/coordination, (3) logistics, (4) telemetry, (5) general internet. Enforced at every hop (Catalyst QoS → MX SD-WAN → cloud priority queues).
5. **Explainable AI with human override.** AI prioritizes and summarizes; humans decide. Every AI decision shows its reason.
6. **Zero trust everywhere.** Victims, volunteers, sensors, and operators live in separate segments with least-privilege access.

---

## 3. Service tiers (the "all scenarios" answer)

| | Tier 2 — Full cloud mode | Tier 1 — Mesh relay mode | Tier 0 — Island mode |
|---|---|---|---|
| **When** | At least one WAN uplink healthy | Own uplinks dead, but a neighbor pod reachable via Cisco URWB mesh | Completely cut off |
| **Voice E911** | Full RedSky GIS routing to best ERC | Routed via neighbor's uplink (QoS-protected) | Logged as SOS ticket for local responders |
| **AI triage** | Cloud LLM (full capability) | Cloud via relay, text-first to save bandwidth | Local lightweight model on IOx/edge compute |
| **Coordination** | Webex incident rooms, dispatch | Webex text-first mode | Local volunteer dashboard on pod Wi-Fi |
| **Location** | Cisco Spaces cloud + RedSky LIS | Cached maps + local Spaces data | Local Wi-Fi trilateration cache |
| **Data** | Live sync | Compressed delta sync | Store-and-forward queue (syncs on reconnect) |

Transitions are automatic: Meraki MX SD-WAN handles uplink failover in seconds; ThousandEyes trend detection triggers *predictive* failover; the pod's edge agent detects total isolation and promotes local services to primary.

---

## 4. Architecture — four planes + one cross-cutting plane

### Plane 1: Disaster Edge — the "Resilience Pod" (one per shelter/village)

Ruggedized, battery+solar backed, fits in two transport cases.

| Component | Cisco device | Role |
|---|---|---|
| Wi-Fi mesh | **Meraki MR36/MR46** (2–6 units) | Blanket coverage; captive portal SSID for citizens; mesh so only one AP needs wired uplink. One AP can be drone/mast-mounted for extended radius. |
| Switching | **Cisco Catalyst 9200 / IE3300 (rugged)** | PoE+ backbone powering APs, sensors, cameras; QoS marking at ingress; VLAN segmentation. |
| WAN + edge compute | **Cisco Catalyst IR1800 rugged router** (5G module + IOx) | Primary gateway; runs island-mode services in IOx containers (local triage model, MQTT broker, store-and-forward queue, offline dashboard). |
| SD-WAN failover | **Meraki MX67C** (integrated LTE) | Auto-failover between uplinks; Auto-VPN back to core; traffic shaping per QoS class. |
| Cellular | **Meraki MG41/MG51** | LTE/5G uplink where towers survive. |
| Satellite | LEO terminal (Starlink/OneWeb/5G-NTN) as Ethernet uplink into MX | Primary backhaul when terrestrial is gone. |
| Sensors | **Meraki MT10/MT12/MT14/MT30** | Water leak/level, temperature, air quality, panic button; feed early warning + shelter conditions. |
| Occupancy/location | **Cisco Spaces** over Meraki Wi-Fi (+ optional **Meraki MV** camera) | Headcount per shelter zone, device-level location for E911 (feeds RedSky LIS), asset tags for supplies. |
| Kiosk | Any tablet + **Webex device (optional)** | For citizens without smartphones. |

### Plane 2: Self-Healing Transport

| Path | Technology | Notes |
|---|---|---|
| Primary | 5G NTN / LEO satellite | Weather-sensitive → monitored by ThousandEyes |
| Secondary | **Meraki MG** cellular | Whatever towers survive |
| Tertiary | **Cisco URWB (Catalyst IW9165E/IW9167E)** point-to-multipoint mesh | Shelter-to-shelter links up to tens of km; a pod with a dead uplink relays through a neighbor. Also the drone/aerial link technology (URWB is designed for moving nodes). |
| Path selection | **Meraki MX SD-WAN** + **ThousandEyes** agents | MX steers per-class traffic over best path; ThousandEyes trends (rising loss/jitter = rain fade or jamming) trigger predictive re-route before failure. |

### Plane 3: Cloud Core (any unaffected region, multi-region active-active)

The "shock absorber" architecture from your scalability doc, formalized:

```
Pods → API Gateway (rate limiting, authn)
     → Kafka ingress (partitioned by district/pod-id; priority topics per QoS class)
     → Stateless microservices on Kubernetes (HPA autoscaling):
         • Triage service (LLM severity scoring, translation, summarization)
         • Location service (LMF; Spaces feeds → RedSky LIS; PIDF-LO)
         • Resource & volunteer tracker (inventory, rosters, assignments)
         • Alerting service (early-warning fan-out)
     → Redis cluster (live state: registrations, locations, ERC status)
     → PostGIS geospatial DB (ERC/PSAP boundaries, shelter records; geo-sharded, read replicas)
     → RedSky E911 cloud (status-aware GIS routing, bypasses flooded ERCs)
     → Webex APIs (incident rooms, dispatch), Webex Connect (SMS/WhatsApp blasts)
     → Splunk (all telemetry: network, app, security → dashboards + anomaly detection)
     → ThousandEyes (WAN path health, internet outage intelligence)
```

Scale mechanisms: idempotent event processing, backpressure via Kafka consumer lag, circuit breakers, priority queues so a telemetry flood can never starve an SOS, multi-region replication of Kafka + DB, DNS-based region failover.

### Plane 4: Intelligence (explainable, tied to POC)

| Capability | Input | Output |
|---|---|---|
| Early warning | MT sensor streams + weather feeds | "Water level rising 4 cm/hr at Pod 7 → predicted road cutoff in 3 hrs" → auto SMS blast (Webex Connect) + pod flips to disaster mode |
| AI triage | Captive-portal requests (text or transcribed voice, any language) | Severity score + one-line summary + reason ("mentions insulin + elderly") → routed to Medical/Rescue/Supplies Webex room |
| Predictive failover | ThousandEyes + Splunk telemetry trends | Path switch before outage; alert to NOC room |
| Resource forecasting | Consumption rates + occupancy (Spaces) | "Pod 3 runs out of water in 14 hrs" → logistics queue |

### Cross-cutting: Zero-Trust Security Plane

| Layer | Cisco product | Protection |
|---|---|---|
| DNS | **Umbrella** | Blocks disaster-relief phishing; saves satellite bandwidth |
| Access | **Duo** | MFA for volunteers/operators touching PII or dispatch |
| Remote access | **Cisco Secure Access (SSE/ZTNA)** | Encrypted tunnels pod↔cloud; SIP trunk encryption |
| RF | **Meraki Air Marshal** | Rogue AP / evil-twin detection at shelters |
| Segmentation | VLANs on Catalyst + MX firewall | Citizens / volunteers / sensors / ops isolated; citizens get internet + portal only |
| Privacy | Retention policy, role-based access, encryption at rest | Victim PII minimized; comply with DPDP/GDPR |

---

## 5. Failure-scenario matrix (rehearse these for Q&A)

| # | Scenario | System behavior |
|---|---|---|
| 1 | Rising flood, infra still up | MT sensors trigger early warning; SMS blast via Webex Connect; pods pre-flip to disaster mode; evacuation routing on portal |
| 2 | 10,000 devices surge onto one pod | Catalyst QoS + MX shaping protect life-safety classes; captive portal queues requests; Kafka absorbs the burst; autoscaled consumers drain it |
| 3 | Satellite degrading (rain fade / jamming) | ThousandEyes trend → predictive switch to LTE/URWB before drop; text-first mode conserves bandwidth |
| 4 | All uplinks dead (island) | Tier 0: local triage, local dashboard, SOS ticketing, store-and-forward; auto-sync on reconnect |
| 5 | A pod is destroyed/washed away | Share-nothing design: other pods unaffected; URWB mesh re-forms; spare pod claimed into dashboard in minutes; drone node covers the gap |
| 6 | Nearest ERC/PSAP is itself flooded | RedSky status-aware GIS routing skips offline ERCs automatically |
| 7 | Cloud region outage | Multi-region active-active; DNS failover; pods buffer during the blip |
| 8 | Grid power gone | PoE budget sized for solar + LiFePO4; low-power mode (fewer APs, longer sensor intervals) |
| 9 | Phishing / rogue AP / DDoS | Umbrella, Air Marshal, rate limiting at gateway, Duo on all admin surfaces |
| 10 | Victims without smartphones | Kiosk tablet at pod, volunteer-assisted intake, Webex device; voice-first portal for low literacy |
| 11 | Language / accessibility barriers | Voice input + AI translation in triage; portal in local languages |
| 12 | Volunteer impersonation | Duo MFA + role-based access; check-in/out tracked via Spaces |

---

## 6. Key end-to-end workflows

### A. Early warning (BEFORE)
1. MT12 water sensor at riverbank pod crosses threshold; trend computed on IR1800 (IOx rule engine).
2. Pod flips to disaster mode; local Wi-Fi splash broadcasts evacuation notice.
3. Event → Kafka → Alerting service → Webex Connect SMS/WhatsApp blast to registered residents + Webex alert to district EOC room.
4. Splunk dashboard shows district-wide sensor heat map.

### B. Help request & AI triage (DURING)
1. Citizen joins `SANJEEVANI-HELP` SSID → captive portal (no password; Umbrella-filtered).
2. Types **or speaks** the emergency in any language ("Speak your emergency").
3. Edge agent transcribes; if backhaul up → cloud triage LLM; if island → local small model.
4. AI outputs severity + summary + reason; request lands in the right Webex room (Medical/Rescue/Supplies) as an adaptive card with location (Cisco Spaces zone) and one-tap "Accept" for volunteers (Duo-authenticated).
5. Status updates flow back to the citizen's portal session; Splunk tracks SLA (time-to-acknowledge).

### C. E911 voice call (DURING)
1. Victim dials emergency over Wi-Fi calling; SIP session hits the pod.
2. Cisco Spaces resolves device to "Shelter 4, Zone B" → RedSky LIS (PIDF-LO).
3. Call encrypted (Secure Access) → best available path (MX SD-WAN) → RedSky GIS routing → nearest *operational* ERC.
4. RedSky webhook → Webex API → incident room auto-created bridging ERC dispatcher + local volunteer coordinator + live location.

### D. Resource & volunteer tracking (DURING/AFTER)
1. Supplies tagged (BLE/QR); Spaces + MT30 buttons log movement; offline-first inventory app on pod.
2. Volunteers check in via Duo; rosters and assignments in the tracker service; Webex rooms per task force.
3. After-action: Splunk reports (response times, resource consumption, network health) → measurable-impact slide.

---

## 7. Scalability story (numbers for the pitch)

- **Unit of scale = pod.** 1 pod ≈ 500–1,000 people. District = 20–50 pods. State = 1,000+. Nothing changes architecturally — pods are identical, cloud scales horizontally.
- **Deploy time:** unbox → power → online in **< 30 minutes** (Meraki zero-touch claim + config templates; no engineer on site).
- **Surge absorption:** Kafka ingress decouples spike (100k events/min) from processing; consumers autoscale; priority topics guarantee SOS latency even at saturation.
- **Bandwidth realism:** a satellite uplink may be 5–50 Mbps shared. Text-first protocols, compressed delta sync, and QoS mean life-safety traffic needs < 1 Mbps guaranteed.
- **Cost realism:** pods are dual-use (peacetime community Wi-Fi + telehealth + e-learning), so CSR budget buys year-round value, not idle insurance.

---

## 8. Cisco pillar mapping (the "Prove" slide)

| Pillar | Products used | Function in SANJEEVANI |
|---|---|---|
| **Connect** | Meraki MR, MX, MG; Catalyst 9200/IE3300; Catalyst IR1800; Cisco URWB IW9165/9167 | Pod LAN/WLAN, SD-WAN multipath backhaul, inter-shelter mesh, rugged edge routing |
| **Sense** | Meraki MT (10/12/14/30), Cisco Spaces, Meraki MV | Flood early warning, shelter conditions, occupancy, E911 micro-location, asset tracking |
| **Observe** | ThousandEyes, Splunk | Path health + predictive failover; full-stack telemetry, anomaly detection, after-action reporting |
| **Engage** | Webex APIs, Webex Connect, RedSky E911 | Incident rooms, adaptive-card dispatch, SMS/WhatsApp blasts, status-aware emergency call routing |
| **Secure** | Umbrella, Duo, Secure Access, Meraki Air Marshal | DNS protection, MFA, ZTNA tunnels, rogue-AP defense, segmentation |

---

## 9. POC plan (buildable by 13 Jul, no hardware required)

**Simulate the edge, use real cloud APIs.**

| Real thing | POC stand-in |
|---|---|
| Meraki MT sensors | Python MQTT publisher replaying a flood curve |
| Meraki dashboard / Spaces | Cisco DevNet always-on Meraki sandbox API (real API calls, real dashboard) |
| Pod edge compute (IR1800 IOx) | Docker container "pod-agent" (portal + local triage + store-and-forward queue) |
| Backhaul failover | Docker network disconnect/reconnect of the pod-agent container |
| Cloud core | Docker Compose: Kafka + Redis + PostGIS + 3 small FastAPI microservices |
| Triage LLM | Claude/other LLM API (cloud tier) + a tiny local model or rule-based fallback (island tier) |
| Webex | Real Webex developer account — rooms, adaptive cards, bot (free) |
| ThousandEyes | Trial account or simulated telemetry stream into the failover logic |
| Splunk | Splunk Free / or Grafana dashboard labeled as Splunk-equivalent |

**5-minute demo script:**
1. *Early warning:* replayed sensor data crosses threshold → Webex alert + simulated SMS + dashboard turns red. (30s)
2. *Triage:* open captive portal on phone, **speak** "my grandfather needs insulin" → adaptive card appears in Medical Webex room with severity 9/10 + reason + shelter zone. (90s)
3. *Island mode:* kill the backhaul container live on camera → submit another request → it queues locally with "offline — will sync" → restore network → card appears in Webex. (90s)
4. *Predictive failover:* inject rising packet-loss telemetry → dashboard shows path switch before the "outage" hits. (60s)
5. *Close on the Splunk/ops dashboard:* pods map, requests SLA, resource levels. (30s)

**GitHub repo structure:**
```
sanjeevani/
├── pod-agent/          # captive portal, local triage, store-and-forward, MQTT
├── cloud/              # docker-compose: kafka, redis, postgis, microservices
├── services/triage/    # LLM scoring + translation
├── services/alerting/  # early warning fan-out, Webex Connect
├── services/tracker/   # resources + volunteers
├── integrations/       # meraki_api.py, webex_api.py, spaces_sim.py, te_sim.py
├── dashboard/          # ops map UI
└── docs/               # this architecture doc + diagrams
```

---

## 10. 3-slide pitch deck outline

1. **The problem + the idea** — "Connectivity is the first casualty. SANJEEVANI: peacetime community network that becomes a self-healing lifeline. Deployed by volunteers in 30 minutes." (photo of flood + pod diagram)
2. **Architecture** — the 4-plane diagram with Cisco device callouts + the three service tiers.
3. **Impact + proof** — measurable outcomes (early-warning lead time, time-to-connectivity, triage SLA), Cisco pillar table, demo screenshot, scale numbers.
