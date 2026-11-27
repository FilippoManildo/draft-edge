# draft-edge

Connect IQ data field for Garmin Edge: during a ride, show who joined the same ride code and how far ahead or behind they are. Firebase Realtime Database holds the ride facts. Edge and server share one repository because they share one contract.

## Status

**Design phase.** Product and architecture decisions are settled; application code is not implemented yet.

## Problem

On a group ride you want to see who is on the same code and the gap, without leaving the native Edge activity. A phone app or a map inside the data field is a different product. Older Edge models cannot do foreground networking from a data field, so they stay out of scope.

## Differentiation

1. **List only** — names, gap in metres and seconds, freshness of the last update; no map and no course sketch in the field
2. **Ride code as the group secret** — six characters; no accounts, no Garmin login in the prototype
3. **Facts on the wire, gaps on the device** — each Edge writes its own node; metres and seconds are derived locally
4. **Spark Realtime Database** — one small state, updated often, read together; no Cloud Functions in the prototype

## Planned stack

| Area | Choice |
|------|--------|
| Device | Connect IQ data field (Monkey C), API 5.0.0+ |
| Targets | Edge 540, 840, 1040, 1050, 550, 850, Explore 2 and newer of the same line |
| Backend | Firebase Realtime Database, Spark plan, `europe-west1` |
| Transport | REST PUT/GET, JSON, no Firebase SDK on the device |

## Planned layout

```
edge/     # Connect IQ data field
server/   # Firebase rules and tools (course upload later)
```

Releases stay independent: build the data field with the Connect IQ SDK; deploy Firebase with `firebase deploy`.

## Prototype scope

**In scope:** ride code and display name in settings; PUT own rider facts every 12 seconds while the timer is running; GET the group; list with distance-based gaps («percorsi»); empty and network states; Firebase rules that enforce the contract.

**Out of scope for the prototype:** map or course sketch in the field; Cloud Functions / Blaze; accounts and Garmin login; phone app; Edge models without foreground networking in `compute()` (530, 830, 1030); reading native course geometry; `MapTrackView` inside the data field.

Later phases (still list-only until an explicit map step): GPX on the ride node and gaps along the course; local estimate for riders who go silent.
