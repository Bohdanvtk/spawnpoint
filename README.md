# ✦ SPAWNPOINT: your new city is an open world

**Built with Gemini 3 at DevFest Linz 2026 (Vibe Lounge).**

You just moved to a new city. You don't know where to register, where to eat, where to train or where people hang out.
SPAWNPOINT turns the city into an open-world game: you get **side missions in real places around you** and level up while you settle in.

## Where Gemini is used

| Feature | Gemini |
|---|---|
| **Mission designer** | Gemini 3 Flash receives your profile (who you are, budget, transport, time, interests, free-text wishes) plus **974 real places from OpenStreetMap** and picks a personalised route of missions. |
| **Mission texts** | Titles, objectives, local tips and German phrases are written by Gemini. |
| **Photo check-in** | **Gemini Vision** looks at your photo and decides if you really completed the mission. |
| **Live events** | Gemini + Google Search grounding finds real events happening in your city today (needs paid tier / Google AI credits). The DevFest Linz 2026 agenda is built in with a live “NOW” marker. |
| **Category on demand** | Tap a category with no missions (e.g. *Nightlife*) and Gemini generates missions of exactly that kind. |
| **Reliability** | Model chain with automatic fallback (`gemini-3-flash-preview` → `gemini-3.1-flash-lite` → …), minimal thinking for ~2x faster answers. |

## Features
- Animated prologue: city picker on a 3D globe, Apple-style avatar creator, profile, interests
- Satellite map with real places as icons (🍜 🍕 ☕ ⚽ 🏛 …) from OpenStreetMap
- In-app walking / cycling routes (OSRM, routing.openstreetmap.de), camera follows you
- **Quest lines**: e.g. *Asian Food Tour*: visit 10 real Asian restaurants, with a progress “race” against other players
- **Events**: live DevFest Linz 2026 timeline, add any talk to your map, Gemini finds more events
- **Photo check-in**: drag & drop or camera, Gemini Vision scans the photo and verifies the visit
- **Rewards (business model)**: local partners pay for *verified* new visitors. Players unlock deals with XP (coffee upgrade, -15% on a bowl…) and get a coupon with a code. Partner offers in this beta are samples.
- XP, levels, leaderboard, live weather (Open-Meteo)
- Beta community layer (activity feed, players online, leaderboards). These players are **simulated** in this beta.

## Run it
It is a single static page, no build step.

```bash
python -m http.server 8765
# open http://127.0.0.1:8765/
```

Paste a Gemini API key (free at [aistudio.google.com](https://aistudio.google.com)) into ⚙ Settings. The key stays in your browser's localStorage and is sent only to Google's Gemini API. Without a key, use **Demo without internet**.

## Data & credits
- Places: © OpenStreetMap contributors (ODbL), snapshot of Linz in `linz_pois.json`
- Imagery & roads: Esri World Imagery / World Transportation
- Routing: OSRM via routing.openstreetmap.de · Weather: Open-Meteo · Map: Leaflet · Globe: d3-geo + world-atlas
