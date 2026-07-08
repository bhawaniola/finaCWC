# SANJEEVANI — How It Actually Works
*Every big claim from the architecture, opened up: the exact flow, the timings, the code that does it, and the edge cases. Read with the `sanjeevani/` code open. Each section ends with the doubts worth asking.*

Format per claim:
- **The claim** (what the pitch says)
- **The flow** (numbered, actor by actor — this is the part that makes it true)
- **Where in the code** (so you can verify it yourself)
- **Edge cases** (what happens when it goes wrong)

Key timing constants used everywhere (from the code):
| Constant | Value | Where |
|---|---|---|
| Heartbeat interval | 5 s | `pod-agent/app.py` `heartbeat_loop` |
| Offline threshold on dashboard | 12 s (no heartbeat) | `control-center/app.py` `/state` |
| Queue flush retry | every 3 s | `pod-agent/app.py` `flusher_loop` |
| Path health cache | 3 s | `pod-agent/app.py` `relay_quality` |
| "Degraded" loss threshold | 25% | `DEGRADED_LOSS = 0.25` |
| Worker poll cycle | 0.3 s | `control-center/app.py` `worker_loop` |
| Satellite / tower simulated latency | 80 ms / 30 ms | `docker-compose.yml` |

---

## Claim 1 — "A sensor flips the pod into disaster mode automatically"

**The flow (flood example, exact sequence):**
1. The water sensor takes a reading (production: Meraki MT12 sends it over Bluetooth to the nearest Meraki MR access point, which forwards it to the pod; POC: `replay_flood.py` POSTs `{"sensor": "water_level", "value": 125}` to the pod's `/sensor` endpoint).
2. The pod's **playbook engine** appends the value to that sensor's recent-readings list (last 30 kept) and then loops over every loaded hazard pack (`hazard-packs/*.yaml`).
3. For each pack whose `sensor` field matches, two checks run in order:
   - **Absolute check:** `value >= threshold` (flood: 150 cm)?
   - **Trend check:** across the last `trend_window` readings (flood: 5), did the value rise by at least `trend_min_rise` (flood: 25 cm)? This is why the demo triggers at ~125 cm — *before* the absolute danger line. That's the "early" in early warning.
4. On trigger: the pack is latched (`packs_triggered[name] = True`, so it can't re-fire every second), `state["mode"] = "disaster"`, and the pod builds an `early_warning` event containing the hazard name, severity from the YAML, the filled-in alert message, and the trigger reason ("rising 65 over last 5 readings").
5. That event goes out via `send_or_queue()` — meaning it uses the full failover ladder (Claim 3), and if the pod is islanded it queues and syncs later. Early warning is never lost.
6. The control center receives it, and because `type == early_warning` it enters the **SOS priority stream**, gets processed within ~0.3 s, and automatically calls `broadcast_alert()` — the signed alert goes to every pod (Claim 7), and a Webex/SMS blast fires (Webex Connect in production).
7. Every pod's portal now shows the green "✓ Verified" alert banner; the triggering pod's portal banner switches to red "DISASTER MODE".

**Where:** `pod-agent/app.py` → `/sensor` handler; `control-center/app.py` → `process()` early_warning branch.

**Edge cases:** A single weird reading fires the pack in the POC — production adds quorum sensing (Shield doc §3, Layer 3: N-of-M sensors must agree). If the pod is offline at trigger time, the alert still latches locally (portal shows disaster mode) and the event syncs later. Reset between demos: `POST /reset`.

**Worth asking:** How would quorum sensing change this flow? Why latch instead of re-firing? What if two packs trigger simultaneously?

---

## Claim 2 — "Different disasters, same system — just a YAML file"

**The flow:** The playbook engine (step 2–3 above) has **no hazard-specific code**. It reads `name, sensor, threshold, trend_window, trend_min_rise, severity, alert` from each YAML at startup. Flood uses trend + threshold; earthquake omits the trend fields so only the absolute check applies (0.4 g — because quakes give zero lead time, the pack is *post-event*: the alert text sends people to assembly points instead of warning them in advance); heatwave watches `temperature` and can be driven by a **real Meraki MT reading** via `integrations/meraki_live.py --feed-pod`.

**Proof in the demo:** run `replay_flood.py` then `replay_quake.py` — two different disasters, two different alert behaviors, zero code changed between them. Adding "landslide" = writing `landslide.yaml` with `sensor: soil_tilt` — 7 lines.

**Worth asking:** Where would a pack put zone-specific logic (evacuate zone A, shelter-in-place zone B)? Answer today: the `scope` field of alerts supports per-pod targeting — packs could carry a scope map; that's a natural extension to implement.

---

## Claim 3 — "The pod always finds the best path — and switches before a link dies"

**The flow (every single event, every time):**
1. `deliver()` is called with the event. It considers paths **in fixed priority order**: satellite first, then the pod's assigned cell tower (order is preserved by index — satellite is primary because it's disaster-independent).
2. For each path it calls `relay_quality(url)`: a GET to the relay's `/health` with a **1-second timeout**. Three outcomes:
   - Reply with `loss < 0.25` → **"good"**
   - Reply with `loss >= 0.25` → **"degraded"** (alive, but visibly sick)
   - Timeout / refused → **dead** (path skipped entirely)
   The result is cached for 3 seconds — so a dead satellite doesn't cost 1s on every request, and the pod re-discovers a healed path within 3 s.
3. Paths are ranked: all "good" paths before all "degraded" ones, priority order within each group. **This is predictive failover in miniature:** when rain fade pushes satellite loss to 40%, satellite is still *alive*, but the ranking demotes it below the healthy tower — traffic moves *before* the outage. (Production: ThousandEyes watches loss/latency/jitter *trends* across minutes and the Meraki MX applies per-QoS-class steering; our loss threshold is the same idea with one rule.)
4. The pod POSTs the event to the best relay's `/ingest`. The relay simulates the physics — sleeps its latency (satellite 80 ms), rolls the dice on loss (a lossy link genuinely drops packets: HTTP 503) — then forwards to the control center wrapped as `{"via": "satellite", "event": ...}`. A 503 makes the pod try the next path — so even a degraded link that eats the packet doesn't lose the event.
5. If **all own paths fail** → mesh (Claim 4). If mesh fails → queue (Claim 5).
6. Tier is set from the outcome: own uplink → **T2**, mesh → **T1**, nothing → **T0**. The next heartbeat (≤5 s) carries the new tier to the dashboard.

**Where:** `pod-agent/app.py` → `relay_quality()`, `deliver()`, `set_tier()`; `relay/app.py` → `/ingest`.

**Edge cases:** Both paths degraded but alive → the degraded one is still used (degraded beats mesh). Satellite heals → cache expires in ≤3 s and priority order restores it automatically — no operator action, which is the "self-healing" claim made concrete.

**Worth asking:** Why fixed priority instead of lowest-latency-wins? (Answer: predictability under stress; production MX does per-class policies — voice could prefer the tower while bulk sync prefers satellite.) What's the worst-case time to detect total isolation? (2 dead-path probes ≈ 2 s worst case, then mesh attempts.)

---

## Claim 4 — "A pod with dead uplinks relays through a neighbor"

**The flow (pod4's request when satellite + tower 2 are down):**
1. pod4's `deliver()` exhausts its own paths (both dead, ~2 s worst case).
2. It POSTs the event to each neighbor's `/relay` endpoint in order — body carries `hops` (starts at 2, decremented each forward) and `visited: [pod4]` (loop protection).
3. pod3 receives it. First check: *am I in `visited`?* No → proceed. pod3 now runs **its own full `deliver()`**: its satellite (dead), its tower 2 (dead), then *its* neighbors with `hops=1, visited=[pod4, pod3]`.
4. pod2 receives it, isn't in visited, runs `deliver()`: tower 1 is **alive** → POST to `cell_tower_1/ingest` → control center. pod2 replies to pod3 with `via: "pod2:uplink:cell_tower"`; pod3 replies to pod4 with `via: "pod3:pod2:uplink:cell_tower"` — the full relay chain is visible on the dashboard.
5. pod4 marks itself **Tier 1**. Citizens at pod4 notice nothing — requests just work.
6. Loop safety: if the event ever reaches a pod already in `visited`, that pod answers HTTP 508 immediately. `hops` hitting 0 stops forwarding. So the worst case is bounded: 2 hops, no cycles.

**Production mapping:** the pod-to-pod links are Cisco URWB (IW9165 radios) — point-to-multipoint, kilometers per hop, sub-10 ms handoffs; the relay *decision* lives in routing, not application code. Our `hops/visited` scheme is a readable stand-in for what URWB/mesh routing protocols do at layer 2/3.

**Edge cases:** Neighbor reachable but itself islanded → it returns 503 (no path), pod4 tries its next neighbor, then queues. Two pods relaying through each other simultaneously → fine; `visited` prevents ping-pong per event.

**Worth asking:** Why cap at 2 hops? (Each hop adds latency and consumes the shared exit link; in production URWB handles longer chains in radio hardware where it's cheap.) What bandwidth does the exit pod sacrifice? (Real concern — production answer: QoS classes apply to relayed traffic too, so pod2's own SOS still beats pod4's telemetry.)

---

## Claim 5 — "Zero backhaul ≠ zero service (island mode)"

**The flow (what actually still works and why):**
1. Everything the citizen touches is served **by the pod itself**: the portal HTML, the `/request` endpoint, the `/status` poll, local triage — none of it needs the WAN. That's not an accident; it's the offline-first principle: the cloud enriches, it is never required.
2. A request arrives → local triage scores it in-process (`triage_local.py`: keyword rules with severity, category, and a visible reason — "matched: insulin, grandfather (vulnerable)" → severity 10). The volunteer dashboard on the pod could act on this locally with zero connectivity.
3. `deliver()` fails everywhere → the event is **appended to a file**: `/data/queue.jsonl`, one JSON line per event. A file, not memory — the pod can reboot (battery swap!) and the queue survives.
4. The citizen's portal answer says exactly what happened: *"queued offline — will sync automatically."* The banner shows amber ISLAND MODE with the queue count. No lying to users.
5. Meanwhile heartbeats fail silently (they're never queued — stale heartbeats are noise), so within 12 s the EOC dashboard flips that pod to gray *"island / no contact"* — the EOC knows exactly which shelters are dark, which is itself operational intelligence.

**Where:** `pod-agent/app.py` → `enqueue()`, `send_or_queue()`, `triage_local.py`.

**Worth asking:** What's the local model in production vs the keyword rules? (Doc says: small quantized LLM on the IR1800's IOx, rules as the floor beneath it.) How big can the queue grow? (JSONL is tiny — thousands of events per MB; disk outlives the disaster.)

---

## Claim 6 — "Nothing is lost — everything syncs when any link returns"

**The flow (recovery, second by second):**
1. `flusher_loop` wakes every 3 s. If the queue file is empty → back to sleep. This loop runs forever, island or not — recovery needs no trigger, no operator, no restart.
2. Tower comes back at T+0. Worst case timeline: quality cache expires (≤3 s) + next flusher tick (≤3 s) → by **T+6 s** the first queued event is delivering.
3. Each queued line is retried via the full ladder (`deliver()` — so recovery works via mesh too, not just own uplinks). Delivered lines are dropped; failures stay in the file for the next tick. Partial recovery is fine — deliver what you can.
4. Every replayed event is stamped `queued_sync: true`, and the control center *also* independently flags anything whose `created_at` is >12 s older than its arrival. The dashboard shows "⟳ synced from queue" — the judges literally watch the island's backlog arrive.
5. Duplicates: every event carries a UUID from birth. If a flush POST succeeds but the response is lost (pod retries → same event twice), the ID makes deduplication possible at the control center — that's the idempotency principle. (POC keeps this simple; production Kafka consumers dedupe on the ID.)

**Where:** `pod-agent/app.py` → `flusher_loop()`; `control-center/app.py` → `process()` delay check.

**Worth asking:** What order do queued events replay in? (File order = chronological — oldest first, which is what triage wants.) What if the queue holds an `early_warning` from an hour ago? (It syncs with original timestamps; the EOC sees *when* it happened — late data is still after-action gold.)

---

## Claim 7 — "A spoken sentence becomes a triaged card in the right room"

**The full pipeline, end to end:**
1. **Capture:** citizen taps 🎤 — the browser's built-in speech recognition (Web Speech API, on-device, free) fills the textarea. Typing works identically; voice is an input method, not a dependency.
2. **Local score:** `/request` runs `triage_local()` synchronously — even before any network, the request has severity/category/reason attached. This is what makes island triage possible at all.
3. **Transport:** the event rides the ladder (Claims 3–5).
4. **Priority classing:** control center's `/ingest` checks: `local_severity >= 8`, or type `early_warning`/`security_event` → **SOS stream**; everything else → standard stream. This decision is made *before* queueing, so a panicking crowd's telemetry can never delay an insulin request.
5. **Queue:** event lands in Redis Streams (`XADD`). This is the shock absorber: ingest is a ~1 ms append even if triage is busy. (Production: Kafka topics partitioned by district; same append-only log semantics — that's why Redis Streams is an honest stand-in.)
6. **Drain discipline:** the worker always reads the SOS stream first and only touches the standard stream when SOS is empty (`worker_loop`: reads SOS, `break`s if it found work). Starvation of the SOS lane is structurally impossible.
7. **Cloud triage:** `triage()` — if `ANTHROPIC_API_KEY` is set, the LLM re-scores with a one-line reason; any failure (timeout, bad JSON) silently falls back to the pod's local score. The AI can only *improve* triage, never block it.
8. **Action:** severity ≥ 8 → `post_webex()` posts a formatted card to the real Webex room (or logs it). Dashboard event feed updates within one poll (2 s).

**Where:** `pod-agent/portal.html` → `speak()`; `control-center/app.py` → `/ingest`, `worker_loop`, `triage.py`, `webex.py`.

**Worth asking:** Where does the volunteer's "Accept" go? (POC shows the card; production: Webex adaptive card button → webhook → status update back to the citizen's portal session — an implementable extension and a great judge question to pre-empt.) What about non-English speech? (Web Speech API supports Indian languages via `rec.lang`; translation belongs to the cloud triage step.)

---

## Claim 8 — "A forged alert can never reach citizens"

**The flow — first, the legitimate path:**
1. At startup the control center generates an Ed25519 keypair in memory. The private key never leaves the process.
2. Each pod, at boot, fetches the **public** key from `/pubkey` (retrying every 2 s until it succeeds) and caches it forever. This is "enrollment" — production installs the key via the Meraki dashboard config channel *before deployment*, which is why verification later needs no connectivity.
3. To send an alert: the control center increments a global sequence number, builds the alert `{id, seq, hazard, message, scope, issued_at}`, serializes it **canonically** (sorted keys, no whitespace — both sides must byte-match), signs those bytes, and attaches the hex signature.
4. Each pod receiving `/alert` re-serializes the alert the same canonical way (minus the signature field) and runs three independent checks, in order:
   - **Signature** verifies against the cached public key → else 401 "invalid signature"
   - **Freshness:** `seq` must be greater than the last accepted `seq` → else 401 "replay rejected" (an attacker re-sending yesterday's *genuine* evacuation alert is caught here)
   - **Scope:** alert for `all` or naming this pod → else 401 "scope mismatch" (a real alert for district A can't be re-aimed at district B)
5. Only after all three does the alert render on the portal with the "✓ Verified: District EOC · #seq" badge — and only the badge path exists; there is no unverified render path in the code.

**Now the attack (`inject_forged_alert.py`):** the attacker POSTs a perfectly well-formed decoy ("move to the riverbank NOW") with a garbage signature directly to the pod. Check 1 fails → 401 → **and** the pod fires a `security_event` upstream (severity 9 → SOS lane) → red panel on the EOC dashboard within ~1 s, naming the attempt. The attacker gets a rejection *and* gets reported.

**Why the attacker can't just sign it themselves:** signing requires the private key, which exists only inside the control center process. The public key on pods can *verify* but cannot *create* signatures — that's the asymmetry in "asymmetric cryptography."

**Where:** `control-center/app.py` → `broadcast_alert()`, `canonical()`; `pod-agent/app.py` → `/alert`, `enrollment_loop()`.

**Worth asking:** What if the control center itself is compromised? (Shield doc: two-person rule before the signing service, hardware keys, audit — the POC signs automatically; production gates the *right to request* a signature.) What if a pod boots fully islanded? (No key → it refuses all alerts with 503 "no trust anchor" — fail-closed, never fail-open.)

---

## Claim 9 — "The EOC sees everything — even what it can't reach"

**The flow:** every pod heartbeats every 5 s (tier, mode, queue length) through whatever path works. The control center stamps arrival time; `/state` marks any pod silent for >12 s as *"island / no contact"* — so the dashboard's knowledge is explicitly **last-known + staleness**, never a pretense of live data. Paths get the same treatment from the other side: the control center probes every relay's `/health` every 3 s (the mini-ThousandEyes), so the paths panel shows UP / DEGRADED (loss %) / DOWN independently of what pods report. Two independent vantage points — pod-reported tiers and center-probed paths — let an operator distinguish "pod is dead" from "path to pod is dead," which is exactly the diagnosis a real EOC needs.

**Worth asking:** Why 12 s? (2 missed heartbeats + margin — fast enough to matter, slow enough to avoid flapping.) Why aren't heartbeats queued? (A stale heartbeat is worse than none — it would say "I'm fine" about the past.)

---

## The one-paragraph answer to "why will this work at 1,000 pods?"

Every mechanism above is **local or append-only**: pods make failover decisions alone (no coordination), mesh is bounded to 2 hops (no network-wide flooding), the center's ingest is an O(1) queue append, triage workers scale horizontally by adding consumers, alerts are verified at each pod with a cached key (no central check per alert), and the dashboard reads pre-aggregated state. Nothing anywhere does work proportional to the *number of pods* on the critical path of a single SOS. That's the design property — share-nothing edges, append-only core — that the scalability claims rest on.
