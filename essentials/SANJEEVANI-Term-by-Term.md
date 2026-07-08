# SANJEEVANI — Term by Term, in Plain Language
*A companion to `SANJEEVANI-Idea-and-Architecture.md`. It follows that document top to bottom and explains every term where it appears, assuming zero networking background. (`SANJEEVANI-Explained.md` is the deeper technical version for judge Q&A — read this one first.)*

---

## 0. The big picture in one story (read this first)

Imagine a village hit by a flood. Phone towers are underwater, fiber cables are cut. A volunteer opens two boxes at the school being used as a shelter, plugs things into a battery, and 30 minutes later:

- Everyone in the shelter has free Wi-Fi with a help page that opens automatically.
- An injured woman *speaks* into her phone — "my grandfather needs insulin" — and 40 km away, in an unaffected city, a doctor's Webex screen pops a card: *Severity 9/10, medical, Shelter 4 Zone B, reason: life-critical medication + elderly.*
- The shelter's traffic is riding a satellite dish. When rain weakens the satellite signal, traffic silently jumps to a surviving cell tower. When that dies, it hops through a radio link to the *next* shelter and rides their satellite. And if everything dies, the shelter keeps working alone — requests queue up locally and send themselves the moment any link comes back.

Every technical term in the architecture exists to make one sentence of that story true. Below, term by term.

---

## 1. Terms in the title and one-liner

**"Shelter-in-a-box" / Resilience Pod** — the whole network kit for one shelter packed as a standard product: Wi-Fi boxes, a switch, a router, sensors, battery. "Pod" = one complete, self-sufficient unit. Like a first-aid kit, but for connectivity.

**Backhaul** — the connection that carries the shelter's traffic *out* to the rest of the world. Your home's backhaul is the broadband line. Ours is satellite, or cellular, or a neighbor shelter's link. Disasters kill backhauls first — that's the whole problem we solve.

**Island mode** — the pod operating with *zero* backhaul, like an island cut off from the mainland. Local services still run: the help portal, the triage AI, the shelter map. Nothing is lost; it's just delivered later.

**Peacetime / dual-mode** — between disasters, the same equipment is the village's free community Wi-Fi and environmental monitoring station. "Disaster mode" is a software switch, not different hardware. Why it matters: nobody funds equipment that sits in a warehouse 364 days a year.

**Hazard pack** — a plug-in bundle that adapts the system to one disaster type: which sensors to watch, what readings mean danger, who to alert and how. Think of the pod as a gaming console and hazard packs as game cartridges — flood cartridge, earthquake cartridge.

---

## 2. The connectivity ladder: satellite → cellular → pod mesh → island

*This is the heart of the whole design, so here is the full story. The doc calls these "Tier 2 / Tier 1 / Tier 0" and "primary / secondary / tertiary paths."*

Think of it as four ways to get a letter out of a cut-off village:

1. **Satellite (the primary path).** A dish on the shelter roof talks straight to satellites — it doesn't care that every tower and cable in the district is destroyed. **LEO** (Low Earth Orbit) satellites fly low (~550 km), so the round trip is fast enough for live voice calls (~30–60 ms delay). **5G NTN** (Non-Terrestrial Network) is simply the industry standard for running mobile-network signals through satellites instead of towers. Weakness: **rain fade** — heavy rain absorbs the radio signal, like fog dimming a torch beam. In a flood or cyclone, rain is guaranteed — so we can never rely on satellite alone.

2. **Cellular (the secondary path).** Disasters rarely kill *every* tower — one 15 km away may still work faintly. The **Meraki MG** is a weatherproof antenna-box mounted high on a pole that grabs any surviving 4G/5G signal and turns it into a network cable for the pod. Slower, but alive.

3. **Pod mesh (the tertiary path).** Suppose *our* satellite dish is broken and no tower is reachable — but the shelter 8 km away still has a working uplink. **Cisco URWB** radios (Ultra-Reliable Wireless Backhaul, the Catalyst IW9165/9167) form long-distance wireless bridges between shelters — kilometers per hop, engineered to feel like a fiber cable. Our stranded pod passes its traffic to the neighbor, and the neighbor's satellite carries both. Like a bucket brigade: if your well is dry, you pass your bucket to the neighbor who still has water. Because URWB handles *moving* radios (it's used on trains), the same technology powers the drone-mounted node that hovers over a cut-off area.

4. **Island (no path at all).** Every letter is written, stamped, and stored in a mailbag. The moment *any* road reopens — satellite recovers, a tower comes back, a mesh neighbor appears — the bag is sent. That's **store-and-forward** (details below). Meanwhile local services keep running so people inside the shelter still get triaged and organized.

**Who decides which path is used?** Two mechanisms, both automatic:
- The **Meraki MX (SD-WAN)** box constantly test-drives every path — measuring loss, delay, and wobble — and steers traffic over the best one, like Google Maps rerouting you around a traffic jam without you asking. Failover takes seconds.
- **ThousandEyes + predictive failover**: degradation is usually *gradual* (rain builds over 20 minutes; smoke thickens; jamming ramps up). ThousandEyes notices the *trend* — "packet loss has been climbing for 10 minutes" — and we switch paths *before* the link actually dies. Like leaving the office early because the sky is darkening, instead of waiting to get soaked.

**How the POC simulates this chain (no hardware):** each path is a virtual network connection to a Docker container that plays the "pod." Cutting the satellite = disconnecting that virtual link; the failover logic then picks the next one; disconnecting all of them = island mode, and you watch requests queue locally and sync on reconnect. Same logic, fake wires — which is exactly what a POC is supposed to prove.

---

## 3. Terms from "Why this idea wins" (§1 of the doc)

**Hazard-agnostic core** — the ~80% of the system that works the same in every disaster: Wi-Fi, triage, tracking, coordination, security. "Agnostic" = doesn't know or care which hazard it is.

**Edge compute** — running programs *at the shelter itself* ("the edge" of the network) instead of in a distant cloud. Needed because the cloud may be unreachable. Our edge computer is inside the router (see IOx, below).

**Store-and-forward** — when offline, save every message locally in a queue; transmit automatically when a connection returns. Exactly like WhatsApp's clock icon: the message isn't lost, it's waiting. Every citizen request, sensor reading, and status update in SANJEEVANI behaves this way.

**Zero-touch (deployment)** — the volunteer does nothing technical. Every Meraki device is registered to a cloud **dashboard** (a control website) by its serial number before shipping; the instant it gets any internet, it downloads its whole configuration from a **template** (SSIDs, security rules, priorities) by itself. Unbox → plug in → walk away.

**Explainable AI triage** — the AI sorts requests by urgency *and shows its reasoning* ("insulin = life-critical + elderly"), so a human can check and override it. Opposite of a "black box." (The hackathon brief demands this explicitly.)

**Captive portal** — the page that opens by itself when you join public Wi-Fi (like airport Wi-Fi login). We use it as the help desk: no app to install, no password, works on the cheapest phone.

**Voice-first** — the portal's main button is "Speak your emergency," because injured, elderly, low-literacy, or panicking people can't type forms.

**Aerial mesh node** — a Wi-Fi/URWB radio lifted on a tethered drone or mast. Height beats obstacles: at 60 m up, the radio sees over flooded buildings and reaches pockets no vehicle can.

---

## 4. Terms from the requirements mapping (§2)

**QoS class** (Quality of Service) — a priority label on every piece of traffic. Five lanes: (1) emergency calls, (2) triage/coordination, (3) logistics, (4) sensor data, (5) general browsing. When 3,000 people share one thin satellite link, lane 1 always goes first — like an ambulance lane that never jams. "Enforced at every hop" = the switch, the WAN box, and the cloud all respect the same lanes; one gap would break the guarantee.

**VLAN** (Virtual LAN) — slicing one physical network into sealed compartments: citizens, volunteers, sensors, operations, hospital. Same cables, separate worlds — like corridors in a hotel where your keycard only opens your floor. A hacked citizen phone cannot even *see* the dispatch system.

**BLE / QR-tagged supplies** — supply crates carry Bluetooth beacons (BLE = Bluetooth Low Energy) or printed QR codes. Bluetooth tags are tracked automatically by the Wi-Fi network (see Cisco Spaces); QR codes are scanned by volunteers. Result: "Where are the blankets?" has a live answer.

**MT30 smart button** — a battery-powered Cisco button you can program: press = "water stock empty" or "need medical help at tent 12." The simplest possible interface for chaotic environments.

**Duo check-in** — volunteers prove who they are with **MFA** (multi-factor authentication: password *plus* a tap on their own phone). Stops impostors, and doubles as a shift attendance log.

**Met-office feed / IMD** — weather-department data pulled over the internet (IMD = India Meteorological Department). For cyclones, the "sensor" is the weather service itself — that's why the cyclone hazard pack has days of warning.

**EOC** — Emergency Operations Center: the district's command room. Gets a permanent Webex room and a live dashboard.

**E911** — the North-American term for emergency calling where the call carries the caller's *location* automatically ("Enhanced 911"). We use the concept (and the RedSky platform) generically: emergency call + automatic precise location, even indoors.

---

## 5. Terms from the hazard packs (§3)

**Lead time** — how much warning physics gives you. Floods: hours (water rises measurably). Cyclones: days (satellites track them at sea). Earthquakes: effectively **zero** — the shaking travels at kilometers per second, so no consumer system outruns it. This is why the earthquake pack is *post-event focused*: instead of warning, it instantly switches to counting people (for search-and-rescue), collecting SOS tickets, and assuming island mode (towers collapse).

**PM2.5 / TVOC** — air-quality numbers from the MT14 sensor. PM2.5 = microscopic particles (smoke); TVOC = airborne chemical vapors. Rising PM2.5 = wildfire smoke approaching; TVOC spike = chemical leak.

**Soil moisture / tilt sensors** — landslide precursors: soaked soil + ground beginning to lean. These are third-party sensors (not Cisco) that join the pod over MQTT (below).

**Plume** — the drifting cloud of a chemical release. "Plume-aware messaging" = people upwind are told *stay indoors, seal windows* (**shelter-in-place**) while people in the cloud's path are told *evacuate now* — opposite instructions, chosen by zone. Blanket messaging in a chemical incident kills people; zoned messaging saves them.

**YAML** — a configuration file format humans can read, like a structured recipe card. Hazard packs are YAML files: *watch this sensor; above this value, run this alert plan.* "New disaster = new YAML, zero code changes" means an official could add a new hazard by editing text, not hiring a programmer.

**Playbook engine** — the small program (running on the pod, mirrored in cloud) that reads those YAML recipes and executes them: watches sensor streams, fires alerts, flips the pod's mode.

**The four lifecycle phases** — disaster *management* ≠ just response. **Mitigation** = reduce risk before anything happens (our peacetime mode). **Preparedness** = be ready (drills, volunteer rosters). **Response** = the emergency itself. **Recovery** = rebuild (and our network stays up to coordinate it, while Splunk reports what happened for next time).

---

## 6. Terms from the design principles (§4)

**Graceful degradation** — when parts fail, the system gets *simpler*, never *dead*. Opposite of all-or-nothing. The tier ladder (section 2 above) is this principle made concrete.

**Offline-first** — every feature is built to work locally *first*, with the cloud as a bonus — not the reverse. A feature that needs the cloud to exist is a feature that dies with the backhaul.

**Share-nothing pods** — no pod *needs* another pod. If Pod 3 is washed away, Pods 1–50 don't even notice. Mesh links are opportunistic gifts, not dependencies. (This is a classic reliability design: no single point of failure between units.)

**Zero trust** — never assume anything on the network is friendly just because it's *on* the network. Every user and device proves itself for every access, and gets the minimum it needs. Hotel keycard, not master key.

---

## 7. Terms from the pod hardware (§6, Plane 1)

**Access point (AP)** — the box that broadcasts Wi-Fi. **SSID** — a Wi-Fi network's name; we broadcast an open `SANJEEVANI-HELP` for citizens and hidden, locked ones for staff.

**Meraki MR36/46** — Cisco's cloud-managed Wi-Fi 6 APs. **Wi-Fi 6** matters because of *density*: its scheduler (OFDMA) serves hundreds of small phone transmissions efficiently — a shelter is exactly that. **Mesh Wi-Fi** — APs relay traffic wirelessly AP-to-AP, so only one needs a cable; you can't dig cable trenches through a flooded camp.

**Catalyst 9200 / IE3300 switch** — the wired hub connecting everything. "IE" = Industrial Ethernet: sealed, fanless, survives heat/damp/vibration, mounts on a rail. **PoE+** (Power over Ethernet) — the switch pushes electricity down the same cable as data, so one solar-charged battery powers the switch and the switch powers every AP, sensor, and camera. Fewer plugs = faster setup, fewer failures. **PoE budget** = the switch's total power allowance; we size it for solar.

**Catalyst IR1800** — a rugged 5G router (built for police cars and utilities). Two superpowers: swappable **5G module** (upgrade radios without replacing the router), and **IOx** — a built-in space where the router runs *our own programs* in **containers** (a container = a program boxed up with everything it needs, the standard being Docker). So the router itself hosts island mode: the local portal, triage model, message queue, playbook engine. No extra server in the kit.

**Meraki MX67C** — the pod's traffic director: **SD-WAN** (Software-Defined WAN) = it measures every uplink continuously and steers each QoS lane over the current best path, automatically. **Auto-failover** = jumps to the next path in seconds when one dies. **Auto-VPN** = builds an encrypted tunnel from every pod to headquarters with one click — normally days of manual work, here automatic at any scale. **Traffic shaping** = enforcing the QoS lanes at the WAN door. The "C" = built-in cellular with a SIM slot.

**LEO terminal as Ethernet uplink** — the satellite dish (Starlink-class) just presents itself as a network cable plugged into the MX; to the MX it's simply "path number one."

**Meraki MT10/12/14/30** — tiny battery sensors (years of battery) that report over Bluetooth *to the Meraki APs* — no wiring, no extra receiver: MT10 temperature/humidity, MT12 water detection, MT14 air quality, MT30 smart button.

**MQTT** — a featherweight messaging protocol built for weak networks; the lingua franca of IoT sensors. Non-Cisco sensors (soil, accelerometer) publish readings to a small **broker** (message post office) running on the pod, so sensing works even in island mode.

**Cisco Spaces + trilateration** — Spaces turns the Wi-Fi network into an indoor positioning system. Three or more APs each hear your phone at different signal strengths; comparing them pins your location — like three friends guessing where a ringing phone is by how loudly each hears it. Why not GPS? GPS fails indoors, under debris, and under storm cloud — exactly where victims are. Uses: live **occupancy** (headcount per zone — critical for earthquake search-and-rescue: "the app says 34 people were in Zone B"), caller location for emergency calls, and tracking BLE-tagged supplies.

**Meraki MV camera** — smart camera that counts people *on the camera itself* (footage never leaves the pod → saves bandwidth, protects privacy).

**Kiosk / Webex device** — a mounted tablet at the pod for people with no smartphone; a Webex screen for face-to-face calls with remote doctors (telehealth) or officials.

---

## 8. Terms from the transport plane (§6, Plane 2)

**Primary / secondary / tertiary path** — satellite / cellular / mesh, in that order of preference. Explained fully in section 2 above.

**Point-to-multipoint** — one URWB radio talking to several others at once (hub and spokes), vs point-to-point (a single pair). Lets one well-connected hub shelter serve many stranded ones.

**Loss / latency / jitter** — the three health numbers of a link. Loss = % of packets that vanish. Latency = trip time. Jitter = how *inconsistent* the trip time is (voice hates jitter). SD-WAN and ThousandEyes read these constantly.

**Jamming** — deliberately flooding radio frequencies to drown communications. Appears as the same gradual degradation as weather — and the same defense works: detect the trend, move to another path/medium early.

---

## 9. Terms from the cloud core (§6, Plane 3)

*The cloud core is a factory that must survive 100,000 panicked messages a minute. Each term is one station on the assembly line.*

**API gateway** — the single guarded front door. Checks each arriving pod's identity (**authn** = authentication) and applies **rate limiting** — per-sender speed caps so one broken or malicious device can't flood us (**DDoS** = deliberately drowning a service in junk traffic).

**Kafka (message queue)** — the shock absorber, and the single most important scalability idea. Pods *publish* events into named channels (**topics**); services *consume* them at their own pace. The queue absorbs any burst — like a dam turning a flash flood into a steady flow, or a hospital token system replacing a mob at the counter. **Partitions** — each topic is split into parallel sub-queues (we split by district), so ten regions are processed by ten workers simultaneously, and one district's flood can't slow another's. **Priority topics** — SOS events ride their own dedicated channel that bulk sensor data can never congest. **Consumer lag** — how far behind the workers are; our signal to add more workers.

**Stateless microservices** — the work is done by many small independent programs (triage service, location service, alerting, tracker). **Stateless** = no program keeps private memory of a session; all state lives in Redis/the database. Consequence: any copy can handle any request, so you can add 50 copies in a minute — that's **horizontal scaling** (more machines) vs vertical (a bigger machine). **Kubernetes** = the system that runs and babysits the containers. **HPA** (Horizontal Pod Autoscaler) = the Kubernetes feature that adds/removes copies automatically based on load. (Kubernetes "pod" = one running container group — an unfortunate name clash with our shelter pods; in the pitch, say "instances.")

**Redis (in-memory cache)** — the reception whiteboard vs the filing cabinet: data kept in RAM for microsecond reads — who's registered where, live locations, which emergency centers are up. A **cluster** = several Redis machines sharing the data with copies, so one machine dying loses nothing.

**PostGIS (geospatial database)** — a database that understands maps natively: "which response-center's territory contains this point?", "nearest working shelter?" **Geo-sharded** = data split by region so queries stay local. **Read replicas** = live copies that serve dashboards so heavy reading never slows emergency writes.

**LMF (Location Management Function)** — telecom jargon for the service that computes a caller's final coordinates from all location clues. Ours fuses Cisco Spaces data and feeds the result to RedSky.

**RedSky / LIS / PIDF-LO / PSAP / ERC / GIS routing** — the emergency-call chain: **PSAP/ERC** = the emergency call center (Public Safety Answering Point / Emergency Response Center). **LIS** (Location Information Server) = the lookup table "this caller → Shelter 4, Zone B" (fed by Spaces). **PIDF-LO** = the standard XML slip that staples that location *inside* the call itself. **SIP** = the signaling protocol that sets up internet voice calls. **GIS routing** = matching the caller's coordinates against center territories on the map to pick the right one — and ours is **status-aware**: it skips centers that are themselves flooded or offline.

**Webex APIs / adaptive cards / Webex Connect** — **API** = a doorway for programs to command a product ("create a room," "post a message"). Our code auto-creates incident rooms and posts **adaptive cards** — messages with live buttons and fields, so a volunteer taps **Accept** on a rescue task right inside Webex, no separate app. **Webex Connect** = Cisco's bulk SMS/WhatsApp sending platform — the early-warning blast channel, because SMS reaches ₹1,000 feature phones with no data plan.

**Splunk** — the system's black-box recorder and dashboard engine: every log, metric, and event from network + sensors + apps + security lands there; it powers live dashboards, **anomaly detection** (spotting weird patterns automatically), **SLA** tracking (SLA = a promised service level, e.g. "every request acknowledged within 5 minutes" — and we *measure* it), and after-action reports proving impact.

**Scale mechanisms line** — five reliability tricks: **Idempotent** = processing the same message twice has the same effect as once (every event carries an ID; repeats are ignored) — mandatory because store-and-forward *will* resend things. Like pressing the lift button twice: one lift. **Backpressure** = when a stage is saturated, upstream buffers instead of overrunning it — queues grow, nothing is dropped. **Circuit breaker** = if a dependency keeps failing (say, the SMS gateway), stop hammering it, switch to fallback, probe gently later — like an electrical fuse preventing a house fire. **Priority queues** = the SOS fast lane, again, inside the cloud. **Multi-region active-active** = the whole cloud runs in two distant regions *simultaneously*, both live, constantly mirroring — if one region dies, the other is already serving (vs "active-passive," a cold spare that needs waking). **DNS failover** = the internet's address book re-points our name to the surviving region automatically.

---

## 10. Terms from the intelligence plane (§6, Plane 4)

**LLM** — Large Language Model: AI that understands free-form human text ("roof collapsed, grandfather diabetic, water rising") without forms or keywords. **Severity scoring** = it outputs urgency 1–10 + category + one-line summary + the *reason* (the explainability requirement). **Human override** = volunteers can re-score; the AI recommends, humans decide. **Local lightweight model** = a small compressed model (or transparent keyword rules) running on the pod's router for island mode — less clever than the cloud model, but alive when the cloud isn't.

**Transcription / translation** — speech becomes text; dialects become the responders' language. Removes literacy, injury, panic, and language barriers in one stroke.

**Predictive failover model** — deliberately *simple* math: "loss rising more than X% per minute for Y minutes → switch paths now." Simple = explainable = defensible in front of judges. Don't oversell it as deep learning; sell it as *engineering judgment encoded*.

**Resource forecasting** — consumption rate × current occupancy → "Pod 3 exhausts water in ~14 hrs" → logistics acts *before* the shortage. Straightforward arithmetic, huge operational value.

---

## 11. Terms from the security plane (§6)

**Umbrella (DNS-layer security)** — **DNS** is the internet's phone book (name → address); every connection starts with a lookup. Umbrella checks each lookup against threat intelligence and refuses the bad ones — so the post-disaster phishing wave ("click for flood compensation") dies *before* a connection even opens, and junk traffic never wastes satellite bandwidth.

**Duo (MFA)** — see section 4. Password + phone-tap. Stolen passwords stop working.

**Secure Access / SSE / ZTNA** — modern remote access: instead of a **VPN** (a master key — once in, see everything), **ZTNA** (Zero Trust Network Access) gives each person an encrypted corridor to *one specific application* and nothing else, checked continuously. The remote NGO nurse sees the medical queue — not the dispatch console. (SSE = the industry umbrella term for this cloud-delivered security stack.)

**SIP trunk encryption** — the voice-call stream between pod and RedSky is wrapped in encryption so calls can't be tapped in transit.

**Air Marshal / rogue AP / evil twin** — a dedicated security radio inside Meraki APs that scans the airwaves. A **rogue AP** is an unauthorized Wi-Fi transmitter; an **evil twin** is the nasty version — an attacker broadcasting a *fake* `SANJEEVANI-HELP` to harvest victims' data. Air Marshal detects and actively contains both.

**PII / retention / DPDP / GDPR** — **PII** = personally identifiable information (names, locations, medical hints — a disaster system is full of it). **Retention policy** = data is auto-deleted after the event. **DPDP** = India's Digital Personal Data Protection Act; **GDPR** = Europe's equivalent, the global benchmark. Our compliance story: collect the minimum, wall it off (VLANs + roles + Duo), encrypt it (**at rest** = on disk, **in transit** = on the wire), purge it after.

---

## 12. Terms from the failure matrix & workflows (§7–§8)

**Captive portal queueing** — under crush load the portal itself politely queues users ("you are #14") instead of collapsing — the same trick ticket-booking sites use on sale day.

**LiFePO4** — lithium-iron-phosphate battery chemistry: safer (doesn't catch fire like regular lithium), long-lived, happy with solar charging. The pod's power buffer.

**Low-power mode** — when energy runs short: fewer APs on, sensors report less often, camera off. Connectivity shrinks; it doesn't die.

**Wi-Fi calling** — phones can place normal voice calls *over Wi-Fi* instead of towers (built into Android/iOS). This is how a victim "dials emergency" through our pod with zero apps installed.

**Webhook** — a reverse API call: "when X happens, *you* call *my* URL." RedSky answering a call fires a webhook at our service, which instantly builds the Webex incident room. Event → automatic action, no polling.

**SLA (time-to-acknowledge)** — the measured promise: how long from a citizen's request until a volunteer accepts it. Splunk graphs it live; it's your impact metric for the judges.

---

## 13. Terms from the POC plan (§11)

**POC (proof of concept)** — a small working demo that proves the *risky ideas* are real (failover, island mode, triage), not a finished product. Judges expect exactly this.

**Docker / Docker Compose** — Docker boxes a program with everything it needs (a **container**); Compose starts a whole set of them (Kafka + Redis + database + services) with one command. Your entire "cloud" runs on a laptop.

**MQTT publisher replaying a flood curve** — a Python script pretending to be the water sensor, feeding recorded flood readings so the demo triggers on cue. Same for an earthquake shock profile — proving two hazard packs live.

**DevNet Meraki sandbox** — Cisco's free always-on demo environment: your code makes *real* Meraki dashboard API calls against Cisco-hosted equipment. This is what makes the Cisco integration genuine rather than a logo on a slide.

**FastAPI** — a quick Python framework for building the small web services (triage, alerting, tracker).

**Quantized local model** — a compressed, shrunken AI model small enough to run on modest hardware — the island-mode triage brain. **Rule-based fallback** = if even that fails, transparent keyword rules (e.g., "unconscious," "bleeding," "insulin" → high severity) still triage. Three layers, no single point of AI failure.

**Docker network disconnect** — the demo's showstopper mechanic: cutting the container's virtual network cable *live on camera* to prove island mode, then reconnecting to watch the queued requests sync. This simulates the whole satellite → cellular → mesh → island ladder without owning a single radio.

**Grafana** — an open-source dashboard tool; acceptable stand-in for Splunk dashboards in the POC (label it as the Splunk-equivalent).

---

## 14. If you remember only five things

1. **Backhaul dies first; we bring four answers** — satellite, cellular, neighbor-mesh, and a mode that needs none (island + store-and-forward).
2. **QoS = the ambulance lane**, enforced at every hop, so an SOS always beats a video stream.
3. **Hazard packs** make one system fit every disaster — a YAML recipe per hazard, zero code changes.
4. **Kafka is the dam** that turns a 100k-events/minute panic-flood into a steady, prioritized stream.
5. **Everything AI is explainable and overridable**, and everything personal is segmented, encrypted, and purged.
