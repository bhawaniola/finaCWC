# SANJEEVANI — One-Pager for Our Cisco Advisor

**Idea in one line:** A "shelter-in-a-box" network that a volunteer deploys in 30 minutes — it warns communities before disaster, keeps shelters connected during it, and keeps working even when every uplink is dead.

---

## The workflow, in 6 steps

**1. Peacetime mode.** Pods (Meraki MR Wi-Fi + Catalyst switch + IR1800 router + Meraki MT sensors) live in vulnerable villages year-round as free community Wi-Fi. Sensors quietly watch water level, air quality, temperature. Everything is managed from the Meraki cloud dashboard — zero on-site IT.

**2. Early warning.** A sensor trend crosses a threshold (water rising 4 cm/hour). The pod flips itself into disaster mode and the system blasts SMS/WhatsApp warnings via Webex Connect, plus an alert to the district EOC's Webex room. Different disasters = different "hazard packs" (YAML rule files) — flood, earthquake, cyclone, wildfire — same system.

**3. Shelter online.** People walk into the shelter and join the open Wi-Fi. A help page opens automatically (captive portal — no app, no password, any phone). They type or **speak** their emergency, in any language.

**4. AI triage.** AI scores each request's urgency with a visible reason ("insulin + elderly = severity 9") and posts it as a card in the right Webex room — Medical, Rescue, or Supplies. A volunteer taps "Accept." Humans always have the override.

**5. Self-healing connectivity.** Traffic rides satellite first. If rain degrades it, Meraki MX SD-WAN + ThousandEyes shift traffic to cellular (Meraki MG) or relay through a neighboring shelter (Cisco URWB mesh) — *before* the link dies. If everything dies, the pod runs alone ("island mode"): triage and coordination continue locally on the IR1800's IOx containers, and all data syncs automatically when any link returns. Emergency calls carry indoor location (Cisco Spaces → RedSky E911) to the nearest *working* response center.

**6. Recovery + proof.** Splunk dashboards show response times, resource consumption, and network health — measurable impact for the after-action report, and lessons that feed the next deployment.

---

## Cisco pillar mapping (exactly the recommended Impact Architecture)

| Pillar | What we use |
|---|---|
| Connect | Meraki MR/MX/MG, Catalyst 9200/IE3300, Catalyst IR1800, Cisco URWB |
| Sense | Meraki MT sensors, Cisco Spaces |
| Observe | ThousandEyes, Splunk |
| Engage | Webex APIs, Webex Connect, RedSky E911 |
| Secure | Umbrella, Duo, Secure Access, Meraki Air Marshal |

## POC (by 13 Jul, no hardware)

Pods simulated as Docker containers; sensors replayed via MQTT scripts; **real** Meraki DevNet sandbox API + **real** Webex rooms/cards. Demo highlights: sensor-triggered SMS alert → spoken request becomes a Webex triage card → we cut the network live and show island mode queue-and-sync → predictive failover on rising packet loss.

## The three questions we'd love your input on

1. Which Meraki/URWB capabilities should we emphasize (or are we misusing any)?
2. Is the DevNet sandbox the right way to show real Meraki API integration for judges?
3. Any Cisco reference deployments (disaster/tactical connectivity) we should cite?
