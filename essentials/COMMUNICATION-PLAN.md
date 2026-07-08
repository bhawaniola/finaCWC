# Full Communication Simulation — Structured Build Plan

Goal: every actor in the disaster area can talk to every actor they need to,
through the same failover ladder, with island mode degrading gracefully.

## 0. The actors and the communication matrix

| From \ To | Refugee | Volunteer | Shelter (pod) | EOC (central portal) |
|---|---|---|---|---|
| **Refugee** | — | mediated via request status (never direct chat — safety) | help request on captive portal ✅ | help request forwarded ✅ |
| **Volunteer** | status notes on the request 🔨 P2 | task board comments 🔨 P1 | resource updates 🔨 P4 | accept / complete events 🔨 P1 |
| **Shelter** | signed alerts ✅ | task push-down 🔨 P3 | mesh resource requests 🔨 P5 | heartbeats ✅, sensor events ✅, resource reports 🔨 P4 |
| **EOC** | request status push 🔨 P2, signed alerts ✅ | task assignment 🔨 P3, Webex ✅ | signed alerts ✅, status pushes 🔨 P2 | — |

✅ = already working · 🔨 Pn = built in phase n below.

**LAN reality being simulated:** refugees and volunteers are devices on the
pod's Wi-Fi (browser tabs pointed at that pod's port = devices on that pod's
`SANJEEVANI-HELP` SSID). Citizens use the open portal; volunteers use a
token-guarded console on a separate path (production: separate VLAN + Duo MFA).

**One transport rule for everything:** every new message type below is just a
new `type` of event flowing through the existing `send_or_queue()` ladder
(satellite → cellular → mesh → island queue). Nothing gets a second transport.

---

## Phase 1 — Volunteer console on the pod (the missing actor)

**What:** a `/volunteer` page served by each pod-agent, token-guarded
(`x-volunteer-token`, env `VOLUNTEER_TOKEN` — the Duo stand-in). Shows the
pod's triaged requests newest-first with severity chips, and per request:
**Accept** (with volunteer name), **Add note**, **Mark resolved**.

**Build steps:**
1. `pod-agent/app.py`: request registry becomes stateful — each entry gets
   `status` (`submitted → accepted → resolved`) and `history` (list of
   `{at, actor, action, note}`).
2. New endpoints (volunteer-token-guarded):
   - `GET  /volunteer/requests` — this pod's requests + statuses
   - `POST /volunteer/requests/{id}/action` — body `{action, volunteer, note}`
3. Every action creates a `task_update` event
   (`{request_id, action, volunteer, note}`) sent via `send_or_queue()` —
   so a volunteer at an **islanded** pod can still accept and resolve; the
   events sync when a path returns.
4. New page `pod-agent/volunteer.html` (dark theme like the EOC pages);
   token entered once, kept in localStorage.
5. `docker-compose.yml`: add `VOLUNTEER_TOKEN` to pods.

**Done when:** volunteer accepts a request on pod1's console while pod1 is
islanded; on recovery the EOC feed shows the accept with `⟳ synced from queue`.

## Phase 2 — Request lifecycle visible to the refugee (closing the loop)

**What:** the refugee's "Your requests" list updates live:
`submitted → triaged (sev 9) → assigned to Ravi → volunteer en route → resolved`.

**Build steps:**
1. `control-center/app.py`: add a **request registry** (`request_id → {status,
   assignee, history}`) updated by `help_request` and `task_update` events.
2. Add an **outbox loop** in the control center: on any status change, POST
   `/status-update` to the origin pod; if the pod is unreachable, keep it in
   the outbox and retry every 5 s (store-and-forward in the downhill
   direction — mirrors the pod's queue uphill).
3. `pod-agent/app.py`: `POST /status-update` merges the new status into the
   local request entry (last-writer-wins by timestamp; history is appended,
   never overwritten — so an island-mode local accept and a cloud assignment
   both survive the merge).
4. `portal.html`: render `status` + latest history line under each request.

**Done when:** refugee submits on pod1 → volunteer accepts on the console →
within 5 s the refugee's portal shows "accepted by Ravi".

## Phase 3 — EOC assignment (the dispatcher acts)

**What:** the EOC operator assigns requests to a shelter's volunteer team from
the dashboard.

**Build steps:**
1. `dashboard.html`: each `help_request` row gets an **Assign** dropdown
   (pod list) + button → `POST /assign {request_id, pod, team_note}`.
2. Control center: `/assign` updates the registry, pushes a `task_push` to the
   target pod (volunteer console shows it under "Assigned to us"), posts to
   Webex ("🆘 sev 9 assigned to pod2 medical team"), and pushes status to the
   origin pod (Phase 2 outbox).
3. Auto-assignment option (nice-to-have): severity ≥ 9 auto-assigns to the
   nearest pod with `category=medical` capability — one rule, explainable.

**Done when:** EOC assigns a pod3 request to pod2's team; pod2's volunteer
console shows it; accepting it updates the refugee at pod3.

## Phase 4 — Shelter resources (volunteers report, EOC forecasts)

**What:** each shelter tracks water/food/medicine/blanket stock; EOC sees all
shelters and gets "runs out in X hours" warnings.

**Build steps:**
1. Pod: `state["resources"] = {water_l: 500, food_packs: 200, ...}`;
   volunteer console gets +/- controls → `POST /volunteer/resources`.
2. Resource levels ride the existing **heartbeat** (no new transport).
3. Control center: resources panel per pod on the dashboard; consumption rate
   = simple delta over time → forecast line ("pod3 water: ~14 h left") —
   amber < 24 h, red < 6 h.
4. `resource_request` event type: volunteer hits "Request resupply" → SOS-lane
   event → dashboard logistics list + Webex post.

**Done when:** dropping pod3's water stock fast makes the dashboard forecast
turn red and a resupply request appears.

## Phase 5 — Shelter ↔ shelter mutual aid (optional, strong demo)

**What:** an islanded-from-EOC shelter can still ask its mesh neighbors for
help ("need 50 water packs at pod4").

**Build steps:**
1. Pod: `POST /volunteer/mutual-aid` → sends `aid_request` event to each
   NEIGHBOR's `/aid` endpoint directly over the mesh (this is pod-to-pod, so
   it works even when the EOC is unreachable — that's the point).
2. Receiving pod shows it on its volunteer console (accept/decline); the
   answer travels back the same way; both pods also queue a copy for the EOC
   so the center learns about it after recovery.

**Done when:** with all uplinks down on pod3+pod4 but mesh up between them,
pod4 requests water from pod3 and gets an accept — EOC finds out only after
a path returns (and the dashboard shows both events as synced-late).

## Phase 6 — Populating the LAN (many refugees, surge realism)

**What:** simulate a real shelter crowd.

**Build steps:**
1. Manual: each browser tab / incognito window / phone on your hotspot opened
   to `localhost:9201` = one refugee device on pod1's Wi-Fi.
2. Scripted crowd: `scripts/simulate_crowd.py N POD_URL` — N refugees with
   distinct names/categories/messages posting over ~60 s (reuses stdlib
   urllib like the other scripts). Run with N=50 against one pod during the
   failover demo to show the queue absorbing a surge.
3. Production mapping to state in the pitch: citizens on the open SSID in the
   citizen VLAN; volunteers on a hidden SSID in the volunteer VLAN (Catalyst
   segmentation); volunteer console access = Duo MFA; EOC = Secure Access ZTNA.

## Phase 7 — The end-to-end demo script (what you record)

1. **Crowd joins:** `simulate_crowd.py 30 http://localhost:9201` — feed fills,
   SOS lane stays ahead of telemetry (show queue depths).
2. **Refugee story:** speak "grandfather needs insulin" on pod1 → sev 10.
3. **Dispatcher story:** EOC assigns it to pod2's medical team → Webex card.
4. **Volunteer story:** pod2 volunteer console → Accept as "Ravi" → refugee's
   portal updates to "accepted by Ravi" within seconds.
5. **Resilience story:** toggle pod1 fully off in the manager console →
   another refugee submits → island queue; volunteer at pod1 still resolves a
   local request offline → restore paths → both sync, EOC timeline complete.
6. **Mutual aid story (if Phase 5 built):** pod4 asks pod3 for water over
   mesh while both are EOC-dark.
7. Close on the dashboard: full communication matrix demonstrated — refugee ↔
   volunteer ↔ shelter ↔ EOC, every arrow shown live, every arrow
   island-tolerant.

---

## Build order & effort (realistic for the deadline)

| Phase | Effort | Depends on | Demo value |
|---|---|---|---|
| 1 Volunteer console | ~3 h | — | High — adds the missing actor |
| 2 Status loop to refugee | ~2 h | 1 | Very high — "the loop closes" moment |
| 3 EOC assignment | ~2 h | 2 | High — dispatcher story |
| 4 Resources | ~2 h | 1 | Medium-high — challenge requirement #2 |
| 6 Crowd script | ~30 min | — | Medium — surge realism |
| 5 Mutual aid | ~2 h | 1 | Optional wow |
| 7 Demo recording | ~1 h | all | The submission itself |

Minimum convincing set: **Phases 1 + 2 + 6** (one evening). Full story: + 3 + 4.

## Rules that keep it coherent (don't break these)

1. Every message is an event through `send_or_queue()` — one transport, one
   queue, one recovery path. No side channels.
2. Every actor-facing surface shows *why* (triage reasons, history entries) —
   the explainability thread runs through everything.
3. Citizen surfaces are open; operator surfaces are tokened (Duo stand-in);
   the two never share a page.
4. Anything the EOC pushes downhill gets an outbox + retry (mirror of the
   pod's uphill queue) — both directions are store-and-forward.
5. Merges after island mode: history lists append (never overwrite), status
   = last-writer-wins by timestamp. Say this sentence to judges when asked
   about conflicts.
