# The Code, Told as a Story
*There are exactly three `app.py` files in this project, and each one is a character. Read this once and the whole codebase makes sense.*

---

## First: what is a "pod"?

**In the real world:** a pod is the box of Cisco equipment standing in one shelter — Meraki MR access points making a Wi-Fi bubble, a Catalyst switch wiring things together, and a Catalyst IR1800 rugged router whose IOx feature can run our software *on the router itself*. One shelter = one pod.

**In this simulation:** a pod is **one Docker container running `pod-agent/app.py`**. We run four of them (pod1–pod4). Each container is a small web server with a brain: it serves web pages, answers HTTP calls, and runs three background workers that never sleep.

**The one rule that defines a pod:** it does NOT know the control center's address. Look at `docker-compose.yml` — pod1's environment has `SATELLITE_URL`, `TOWER_URL`, `NEIGHBORS`… but no control-center URL (only the one-time `/pubkey` enrollment address). A pod can only shout *through* a relay or *via* a neighbor. That's what makes killing a relay container a real failure.

---

## Story 1 — `pod-agent/app.py`: a day in the life of pod1

### Birth
When the container starts, pod1 reads its birth certificate from environment variables: *"I am `pod1`. My shelter is `Riverside School Shelter`. My satellite dish is at `http://satellite:8000`. My cell tower is `cell_tower_1`. My neighbor is `pod2`."* Then it opens the `hazard-packs/` drawer and memorizes every YAML card — flood, earthquake, heatwave — each one saying *watch this sensor, panic above this number, and here's the warning to broadcast.*

### The three staff members (background loops)
The moment the server is up, three tireless workers start walking in circles:

- **The heartbeat messenger** (`heartbeat_loop`, every 5 s) writes a postcard — *"I'm alive, Tier 2, disaster mode off, 0 letters queued"* — and hands it to the courier (below) to send to headquarters. If no postcard arrives for 12 seconds, headquarters assumes pod1 has gone dark.
- **The mailbag boy** (`flusher_loop`, every 3 s) checks the mailbag on the floor (`/data/queue.jsonl` — a real file, so it survives a reboot). If there are undelivered letters, he asks the courier to try again. The moment *any* road reopens, the bag empties itself. Nobody has to remember to do it.
- **The clerk fetching the royal seal** (`enrollment_loop`) keeps calling headquarters until he gets the **public key** — the pattern that lets pod1 recognize a genuine royal stamp on alerts. Once fetched, it's cached forever, so pod1 can verify alerts even when fully cut off.

### The courier — `deliver()` — the most important function in the project
Every single message leaves pod1 through this one function. The courier's rulebook:

1. Check the satellite road: knock on `satellite:8000/health` (1-second patience, answer remembered for 3 s). Healthy? Lossy (≥25% — that's rain fade)? Or silent?
2. Check the cell tower the same way.
3. Take the best road — healthy beats lossy, satellite beats tower on ties. Hand over the letter (`POST /ingest`). If the road eats it (503 — lossy links drop real packets), try the next road.
4. All own roads dead? Walk to the neighbor's house: `POST pod2:8000/relay` with the letter, a hop budget of 2, and a list of houses already visited (so the letter never walks in circles).
5. Nobody can help? Return empty-handed. The caller drops the letter in the mailbag — island mode. The mailbag boy takes over from here.

Whatever happened sets the pod's tier: own road = **T2**, neighbor's road = **T1**, mailbag = **T0**.

### The front desk (citizen portal)
`GET /` serves `portal.html` — the page a refugee's phone opens on shelter Wi-Fi. When someone submits *"my grandfather needs insulin"* (`POST /request`), the desk clerk immediately scores it locally with `triage_local.py` — no internet needed: *insulin = medical 9, grandfather = vulnerable +1 → severity 10* — then hands the event to the courier. The refugee is told the truth: *"delivered via uplink:satellite"* or *"queued offline — will sync automatically."*

### The watchman on the roof (sensors + playbook engine)
`POST /sensor` is the watchman receiving readings. He notes each value (keeps the last 30) and checks every hazard card: absolute limit crossed? Or rising too fast (flood: +25 cm across 5 readings)? If yes: latch the card (no re-firing every second), flip the whole pod into **disaster mode**, and send an `early_warning` letter via the courier — through the same ladder, so a warning is never lost either.

### The favor for the neighbor (`POST /relay`)
When pod2 knocks with *its* letter, pod1 first checks the visited list — *"am I already on it? Then refuse (508), that's a loop."* Otherwise pod1 runs its own courier on the neighbor's letter. That's the whole mesh: **relaying = running my courier for your letter.**

### The manager's phone line (`/manage/*`)
A locked drawer of switches, opened only with the `x-manager-token` (our stand-in for Duo MFA). It can flip pod1's own radios off (`/manage/network/satellite/down` — the courier then skips that road), rename the pod, show the mailbag, or force a flush now. Citizen pages can never reach this drawer.

### The notice board with the royal seal (`POST /alert`)
When an alert arrives, pod1 checks three things before pinning it up: the **signature** matches the royal seal (Ed25519, cached at enrollment), the **sequence number** is newer than the last accepted one (a re-sent old genuine alert = replay = refused), and the **scope** includes pod1. Fail any check → refuse with 401 *and* send a `security_event` letter uphill so headquarters sees the attack. Pass all three → the portal shows the green "✓ Verified" banner. There is no unverified path onto the notice board.

---

## Story 2 — `relay/app.py`: the weather-beaten postman

The smallest character (~60 lines), played three times: once as `satellite`, twice as the cell towers. He does exactly three things:

- `GET /health` — *"How are you?"* → *"Alive, 5% loss, 80 ms."* This is what pod couriers knock on before choosing a road.
- `GET /set?loss=0.4` — the **weather control lever**. Setting loss to 40% *is* the rainstorm. This is how the demo creates rain fade without touching anything else.
- `POST /ingest` — the actual delivery: sleep for the road's latency (satellite 80 ms, tower 30 ms), roll a die against the loss setting — bad roll means the letter is *genuinely dropped* (503, and the pod's courier tries another road) — otherwise wrap the letter as `{"via": "satellite", "event": …}` and hand it to headquarters.

Why he matters: because pods can *only* reach headquarters through him, `docker stop satellite` is not pretend-failure — the road physically ceases to exist. He is the honesty of the whole simulation.

---

## Story 3 — `control-center/app.py`: headquarters

### The gate (`POST /ingest`)
Every letter from every postman arrives here. The gatekeeper asks one question: *is this life-or-death?* (`early_warning`, `security_event`, or severity ≥ 8). Yes → the **SOS basket**. No → the standard basket. The baskets are Redis Streams — append a letter in ~1 ms and move on, even if processing is busy. This is the shock absorber: 100k letters a minute can arrive; none is refused. (Production: Kafka. Same append-only idea.)

### The clerk (`worker_loop`)
One worker walks the baskets forever — **always emptying the SOS basket before touching the standard one** (that's why an SOS can never be stuck behind bulk telemetry — it's structural, not a promise). For each letter:
- **heartbeat** → update the wall map (pod tiers, modes, queue sizes).
- **help_request** → hand to the triage doctor (`triage.py`: keyword rules, upgraded by an LLM if a key is configured, silently falling back if the LLM hiccups), then post severity ≥ 8 cases to the Webex room.
- **early_warning** → immediately order a kingdom-wide alert (next paragraph).
- **security_event** → red light on the wall + Webex.
One bad letter can't kill the clerk — each is processed inside a try/except.

### The signet ring (`broadcast_alert`)
Headquarters is the only holder of the **private key** (generated at startup, never leaves the process). To broadcast: increment the sequence number, write the alert in canonical form (sorted keys, no spaces — so both sides byte-agree), stamp it, and hand a copy to every pod's notice board. Pods verify with the public key. An attacker can *verify* alerts all day; without the ring he cannot *create* one.

### The scout (`path_probe_loop`)
Every 3 s, headquarters itself knocks on every postman's `/health` and paints the paths panel — UP / DEGRADED (loss %) / DOWN. This is deliberately independent of what pods report, so an operator can tell "the pod is dead" apart from "the road to the pod is dead." (This is the mini-ThousandEyes.)

### The wall screens and the control room
`GET /` serves the EOC dashboard (paths, pods, triaged feed, security panel). `GET /manager` serves the manager console; its buttons go to `/manager/pods/...` endpoints, which **proxy** the command to the right pod with the manager token attached — the browser can't reach containers by their internal names, so headquarters forwards on its behalf.

---

## Intra vs inter communication — the complete wiring

**Intra-pod (inside one shelter):** in production this is LAN traffic that never leaves the shelter — refugee's phone → Meraki AP → Catalyst switch → IR1800. In the simulation, "inside the pod" is literally *inside one Python process*: the portal handler, courier, watchman, and mailbag share one `state` dictionary and call each other as functions. The only network hop is the refugee's browser → the pod's mapped port (`localhost:9201` → container port 8000) — your browser tab *is* a device on pod1's Wi-Fi.

**Inter-component (between containers):** everything is HTTP POSTs of JSON events on Docker's internal network, where containers address each other **by service name** (`http://satellite:8000`, `http://pod2:8000` — Docker's built-in DNS resolves these; that's why the code never uses localhost internally):

| Arrow | Route | Carries |
|---|---|---|
| pod → headquarters | pod → relay `/ingest` → CC `/ingest` (never direct) | requests, warnings, heartbeats, security events |
| pod → pod | `POST neighbor:8000/relay` (hop budget + visited list) | mesh-relayed letters |
| headquarters → pod | direct `POST pod:8000/alert` (documented simplification) | signed alerts |
| CC → relays | `GET /health` every 3 s | path panel truth |
| your browser → pod | `localhost:9201–9204` | portal (you = refugee device) |
| your browser → CC | `localhost:9000`, `/manager` | dashboard, console |
| CC → pod (proxied) | `/manager/...` → pod `/manage/...` + token | simulation controls |

### One letter's complete journey (tie it all together)
Refugee at pod3 types "trapped near the bridge" → portal `POST /request` → local triage: rescue, 9 → courier: satellite dead (stopped), tower2 dead → knocks on pod2 `/relay` → pod2's courier: tower1 healthy → `POST cell_tower_1/ingest` → postman sleeps 30 ms, dice pass → CC gate: severity 9 → SOS basket → clerk: triage confirmed → Webex card + dashboard row `via cell_tower_1`, path `mesh->pod2:uplink:cell_tower` → pod3 marks itself T1. Total: ~1 second, four containers, zero configuration during the crisis.
