# Project Documentation — Vietnam Travel Atlas (`3–13 December 2026`)

This document provides the complete technical, architectural, editorial, and comparative documentation for the **Vietnam Travel Atlas** project, covering all three prompt specifications (`Vietnam-Map-Prompt.md`, `final_master_prompt_for_agy_antigravity.md`, `Vietnam-Codex-Final.md`), both generated single-file HTML applications (`Vietnam_agy.html` by **AGY / Antigravity** and `Vietnam_codex.html` by **OpenAI Codex**), and the **unified GitHub Pages release** ([`../index.html`](../index.html)).

---

## Table of Contents

1. [Project Purpose & Design Philosophy](#1-project-purpose--design-philosophy)
2. [File Inventory & Cryptographic Checksums](#2-file-inventory--cryptographic-checksums)
3. [Prompt Evolution & Data Lineage](#3-prompt-evolution--data-lineage)
4. [Travel Domain Specification & Rules](#4-travel-domain-specification--rules)
5. [Architecture Deep Dive: `Vietnam_agy.html` (AGY / Antigravity)](#5-architecture-deep-dive-vietnam_agyhtml-agy--antigravity)
6. [Architecture Deep Dive: `Vietnam_codex.html` (OpenAI Codex)](#6-architecture-deep-dive-vietnam_codexhtml-openai-codex)
7. [Comprehensive Technical & Editorial Comparison & Unified Release](#7-comprehensive-technical--editorial-comparison)
8. [Data Verification, Extraction & Local Testing](#8-data-verification-extraction--local-testing)
9. [Privacy, Security & Attribution Guardrails](#9-privacy-security--attribution-guardrails)

---

## 1. Project Purpose & Design Philosophy

The project serves two simultaneous goals:

1. **Practical Travel Companion:** Deliver a single, self-contained, German-language UTF-8 HTML travel atlas for a first-time traveller to Asia visiting Vietnam from **3–13 December 2026** (culminating in a friend's family wedding in Đồng Nai). It must open instantaneously from `file://` in airplane mode on both smartphones (`360×800`, `390×844`) and desktops (`1440×900`) and publish cleanly on GitHub Pages via [`../index.html`](../index.html).
2. **Autonomous Coding Agent Benchmark:** Compare how two different autonomous coding harnesses—**AGY / Antigravity** and **OpenAI Codex**—interpret, engineer, verify, and polish a demanding cartographic, stateful, offline-first web application from deeply structured Markdown build briefs with mandatory independent sub-agent review gates (target: all 7 rubric dimensions `≥ 9/10`, weighted mean `≥ 9.0/10`, zero blockers/major defects).

### Core UX Pillars

- **The Red Line (*Der rote Faden*):** The map is the primary workspace. A continuous crimson route line (`#C63232` in AGY, `#DC2626` in Codex and unified `index.html`) with light contrasting casing ties together numbered stops (`0` through `6`), day timelines, transport legs, and route switches.
- **Three Practical Questions:** Every screen prioritizes *„Wo bin ich?“* (Where am I?), *„Was lohnt sich hier?“* (What is worth doing here?), and *„Wie komme ich pünktlich weiter?“* (How do I get to the next stop on time?).
- **Epistemic & Status Honesty:** Every entry explicitly distinguishes **Bestätigt** (confirmed), **Geplant** (planned), **Alternative**, **Prüfen** (needs live verification), **Ergänzung** (supplement), and **Historisch / Archiv** (superseded). A published timetable or tariff is never represented as a confirmed ticket or live availability.
- **Local Timezone Fidelity:** All dates and 24-hour times strictly adhere to Vietnam local time (**`Asia/Ho_Chi_Minh`, UTC+07:00**) so a traveller's European device clock never shifts a night train or flight date backward.

---

## 2. File Inventory & Cryptographic Checksums

| File | Bytes | Lines | File SHA-256 (first 16 hex) | Embedded JSON Tag & SHA-256 |
|---|---:|---:|---|---|
| [`../index.html`](../index.html) | 1,380,651 | 2,024 | `cab073e7cccc1e70` | Unified `#trip-data` (186 POIs) + `#map-data` (7 verified pins) |
| [`Vietnam-Map-Prompt.md`](Vietnam-Map-Prompt.md) | 264,546 | 845 | `aecd7ebb32e1be60` | `VIETNAM_DATA`: `53e0410336a63af0...` |
| [`final_master_prompt_for_agy_antigravity.md`](final_master_prompt_for_agy_antigravity.md) | 53,895 | 306 | `b2213d15a41a769a` | `VIETNAM_SUPPLEMENTS`: `9c896055f0529b40...` |
| [`Vietnam-Codex-Final.md`](Vietnam-Codex-Final.md) | 345,273 | 1,045 | `88f44ea06ca00bf7` | `VIETNAM_DATA`: `d2e89805d33cf1c3...` |
| [`Vietnam_agy.html`](Vietnam_agy.html) | 628,729 | 7,184 | `680b918ce09a770b` | Inlined in `window.__ATLAS_DATA__` |
| [`Vietnam_codex.html`](Vietnam_codex.html) | 1,367,404 | 2,682 | `49f9920b7d34678d` | Inlined in `#trip-data` + `#map-data` |

---

## 3. Prompt Evolution & Data Lineage

### 3.1 `Vietnam-Map-Prompt.md` (Version 3 — Shared Core Baseline)

- **Role:** Original self-contained v3 build brief (`data snapshot 3 December 2026`) addressed to both Codex and AGY / Antigravity.
- **Core JSON (`VIETNAM_DATA`):**
  - `orte`: **128** stable place IDs (**76** with WGS84 `[lon, lat]` coordinates, **52** `null` — 49 public records awaiting verified pins + 3 intentionally private wedding locations).
  - `wege`: **40** inter-stage/regional transport legs across 4 route sequences (`karst`, `kueste`, `direkt`, `familienprogramm_und_rueckreise`).
  - `lokale_wege`: **3** local Hanoi legs linking hotel and tailor appointments.
  - `termine`: **2** confirmed appointments at Kingsford Tailor.
  - `reiseetappen`: **7** numbered stages (`0`–`6`), defining **10** stage alternatives across flexible stages `1`–`5`.
  - `etappen`: **10** regional guide objects (`HN`, `PU`, `TH`, `DH`, `PN`, `SG`, `BT`, `HT`, `DN`, `ALT`).
  - `uebernachtungen`: **9** Vietnam nights (`4–13 Dec`, of which `6–11 Dec` are the 5 flexible nights).
  - `wetter_zeitgebunden`: **15** dated weather snapshots (`2026-12-03`).
  - `leseschluessel`: **8** Vietnamese menu/signage/phrase glossary groups.
  - `bestelltipp`: **41** original food/order suggestions.
  - `quellenregister`: **266** indexed bibliographic/web/personal references (`q001`–`q266`).

### 3.2 `final_master_prompt_for_agy_antigravity.md` (Version 4 — AGY / Antigravity Track)

- **Role:** Merged v4 specification combining Gemini research and ChatGPT architectural refinements. Instructs AGY to load the untouched 128-record core JSON programmatically from its sibling file `Vietnam-Map-Prompt.md` and merge it with its own `VIETNAM_SUPPLEMENTS` block.
- **Key Additions over v3:**
  - **`VIETNAM_SUPPLEMENTS` (`version: "4.0-supplements"`):**
    - **`zusatz_orte` (32 entries, `sup_01`–`sup_32`):** Curated food, coffee, hidden speakeasies, craft villages, and viewpoints across Hanoi, Pù Luông, Thanh Hóa, Đồng Hới, Phong Nha, Saigon, Vĩnh Long, Hồ Tràm, and Huế (**28** with approximate coordinates, **21** with `bestelltipp` → **62 total order tips**). Tagged separately as `Ergänzung Gemini-Recherche`.
    - **`overrides` (3 explicit overrides):**
      1. `hanoi_display_xy`: Centers Hanoi's overview anchor on Hoàn Kiếm Lake (`[105.8525, 21.02889]`) instead of raw `[105.85, 21]`.
      2. `wetter_warnung`: Mandatory **plausibility warning** flagging that scraped Dec 3 forecast temperatures (29–38 °C) look unusually warm compared to December climatology (Hanoi ~15–22 °C, Pù Luông nights ~8–15 °C) and must be re-checked live before packing and on Dec 6 evening.
      3. `michelin_sterne_hinweis`: Notes 1-Michelin-star status and advance reservation need for *Tầm Vị* (Hanoi) and *Ănăn Saigon*.
    - **`praxis_guide` (6 actionable modules):** Kingsford Tropical Wool / half-lined suit checklist, TPBank/VPBank 0-fee ATMs & 500k/20k VND banknote caution, constant-speed street crossing & 1968 Vienna IDP (`A1/A`) vs. `<50 cc` scooter rules, wedding *Tiền mừng* envelope etiquette, Vietnamese coffee & *Nhậu* culture, and 4 tourist traps to avoid (*Cồn Phụng*, *Bản Lác*, *Tạ Hiện*, *Phùng Hưng Train Street*).
  - **Two-Tier Map Specification:** Cold-start zero-network offline vector map (Tier 1) + explicit opt-in online tile toggle (Tier 2: OSM / Voyager / Satellite).
  - **Sub-Agent Review Gate:** 7-dimension weighted rubric, `≥ 9/10` per dimension, maximum 6 review rounds safeguard.

### 3.3 `Vietnam-Codex-Final.md` (Version 4 — OpenAI Codex Track)

- **Role:** Completely standalone v4 specification replacing all prior prompts and companion files.
- **Key Expansions over v3:**
  - **`orte` expanded to 184 records** (`128` original + `56` curated additions across `SG` +16, `HN` +14, `ALT` +14, `HT` +5, `PN` +4, `PU` +1, `DH` +1, `BT` +1):
    - Incorporates many of the same culinary/cultural discoveries (e.g., *Cà Phê Đinh*, *Bún Chả 74 Hàng Quạt*, *The Haflington*, *Cà Phê Vợt Cheo Leo*, *Hỏa Lò*, *Mang Thít*) into the unified `orte` array with **62** total `bestelltipp` entries.
    - Explicitly classifies **2 Saigon clubs (`arcan`, `observatory`) as `archiv: true`**, banning them from active nightlife recommendations without dated reopening proof.
    - Separates **3 `nur_hinweis` warning-only entries** so warnings never render misleading "Directions" buttons.
    - Keeps **97** records at `xy: null` (3 private + 94 unpinned public/historical) and isolates **32** unverified coordinate leads in a quarantined `kartierungspruefung` object (`"ausdrücklich von der Anzeige ausgeschlossen"`).
  - **`wege` expanded to 41 legs:** Adds `weg_41` (`huega` → `citadel`, city transfer in Huế) so the Huế train never falsely terminates at the Imperial Citadel.
  - **Formalized Graph & State Schemas:**
    - `zoomstufen` expanded from 3 to **4 explicit half-open levels** (`z4–7`, `z8–10`, `z11–13`, `z14–19` with transitions at `8`, `11`, `14`).
    - `variantenlogik` (**10** declarative leg-span replacement definitions for swaps `1A`–`5B`).
    - `kombinationsregeln` (**4** explicit incompatibility constraints).
    - `unterwegs` (**5** concise practical guide cards that deliberately avoid prescribing fixed wedding gift amounts or guaranteeing ATM/insurance terms).
    - `quellenregister` expanded to **324** entries (`q001`–`q324`).
  - **Strict Regression Requirements:** Explicit tests for Huế station termination, Cái Răng boat-vs-car separation, Paradise Cave dropping river-boat fees, `direkt` + `1B` conflict flagging, `family` privacy, and open Dec 13 return-flight reverse planning.

---

## 4. Travel Domain Specification & Rules

### 4.1 Fixed Timeline (9 Nights in Vietnam · 5 Flexible Nights)

| Date | Stage | Plan & Key Transport | Sleep / Fixed Deadline |
|---|---|---|---|
| **Thu 3 Dec** | Outbound | Flight from Germany (origin/flight # open) | International flight (separate) |
| **Fri 4 Dec** | `0` Hanoi | Land `HAN` **18:00** → transfer (~45–60 min) → check-in **Golden Sun Hotel** (33 Hàng Quạt) | Golden Sun (**Bestätigt**, Night 1/2) |
| **Sat 5 Dec** | `0` Hanoi | Morning Hoàn Kiếm + phở → **10:00 Kingsford Tailor (Bestätigt: Stoffauswahl & Maßnehmen)** → Café Giảng / Đình Kim Ngân / 87 Mã Mây → Ngũ Xã or Văn Miếu | Golden Sun (**Bestätigt**, Night 2/2) |
| **Sun 6 Dec** | `0` → `1` | Check-out & luggage → **10:00 Kingsford Tailor (Bestätigt: Anprobe)** → conditional driver to **Pù Luông** (`240–270 min`) → **Evening Route Decision** | Free Night 1/5 (Mountain homestay) |
| **Mon 7 Dec** | `1` → Transit | Guided outing (Suối Chàm / Thác Hiêu / Kho Mường — *Hang Dơi* Bat Cave closed) → ~16:30 pickup to **Ga Thanh Hóa** (or stay for Plan B) | Free Night 2/5 (Sleeper `SE19`/`SE1` or 2nd night Pù Luông) |
| **Tue 8 Dec** | `2` → `3` | **`karst`:** Đồng Hới → Phong Nha boat/cave → `VDH` **VJ263 (16:55–18:30, SGN T1)** · **`kueste`:** Đồng Hới/Bảo Ninh → `VJ263` · **`direkt`:** `THD` **VN1277 (14:00–16:05, SGN T3)** · Evening: *Ốc Oanh* + Saigon bar | Free Night 3/5 (Saigon) |
| **Wed 9 Dec** | `3` → `4` | Coffee → ~10:00 driver to **Bến Tre** (`2–2.5 h`) → Nhơn Thạnh / Mỹ Lồng craft or kayak → family dinner | Free Night 4/5 (Delta homestay) |
| **Thu 10 Dec** | `4` → `5` | Early village walk/bike → ~10:00 driver to **Hồ Tràm** (`3.5–4.5 h`) → beachfront bungalow + seafood | Free Night 5/5 (Beach bungalow) |
| **Fri 11 Dec** | `5` → `6` | Morning beach → driver to **Hoa Cau Homestay** (Xuân Đông, Đồng Nai; target **~11:00**, from `09:00`) → evening **Dạm Ngõ** | Hoa Cau Homestay (Family-organized) |
| **Sat 12 Dec** | `6` Wedding | Ready **before 08:30** → *Mâm Quả* (6 trays) & *Lễ Gia Tiên* → Feast **11:00–14:00** → Indian/Kolkata evening celebration at **Bên Đồi from 16:30** | Hoa Cau Homestay |
| **Sun 13 Dec** | Return | **Return flight 23:55** (airport, airline, terminal & road conditions open until ticket confirmation) | Return flight |

### 4.2 Critical Business Logic Invariants

1. **Kingsford Tailor Dual-Event Dependency:** One venue (`89 Nguyễn Hữu Huân, Hoàn Kiếm, Hà Nội`, `+84 356 295 372`) with two confirmed 10:00 appointments (Sat 5 Dec & Sun 6 Dec). Shifting Sunday departure (e.g., to `13:00`) dynamically shifts Pù Luông ETA by `240–270 min` (`17:00–17:30` before breaks) and demotes/drops any afternoon walk while preserving both appointments across all routes.
2. **Night Train Midnight Boundary (`weg_04`):**
   - `SE19`: Departs Thanh Hóa **Mon 7 Dec 23:03** → Arrives Đồng Hới **Tue 8 Dec 05:16** (`6h 13m`).
   - `SE1`: Departs Thanh Hóa **Tue 8 Dec 01:10** *(calendar booking date = 8 Dec!)* → Arrives **Tue 8 Dec 07:21** (`6h 11m`).
   - Both represent the exact same travel night (`Free Night 2/5`); total flexible nights remain strictly **5**.
3. **Phong Nha Time Budget & Boat Tariff (`weg_06`):**
   - Reverse planning from `15:00` target at `VDH` minus `75 min` drive → `13:45` hard departure from dock (before buffer).
   - Boat formula for `1 ≤ n ≤ 12` paying adults: `700,000 VND / n + 150,000 VND` per person (`n = 1` → **850,000 VND**; `n = 4` → **325,000 VND / person**, `1,300,000 VND` total). Never double-counted across `dock` and `cave`.
4. **Private Wedding Records:** `family` (Hoa Cau Homestay), `bride` (bride's family home, ~3 km away), and `bendoi` (evening venue) remain distinct, unpinned, and anchored regionally to `xuan` (`Thoại Hương`) without external map/geocoding leaks.

---

## 5. Architecture Deep Dive: `Vietnam_agy.html` (AGY / Antigravity)

### 5.1 Bundle Anatomy (`628,729 bytes`, `7,184 lines`)

| Component | Size | Details |
|---|---:|---|
| HTML Body Shell | 11.5 KB | Semantic header, sidebar/sheet, `<main>` map stage, bottom day stepper, 3 native `<dialog closedby="any">` modals, polite live region |
| Inline CSS | 38.2 KB | Design tokens (`:root`), warm parchment palette (`#FAF7F2`, `#C63232`), responsive grid + mobile bottom-sheet styles, 6 `@media` breakpoints |
| `window.__ATLAS_DATA__` | 327.0 KB | `core` (232.0 KB) + `sup` (26.3 KB) + `geo` (87.9 KB) + `verified` (1.5 KB), inlined at file line `1924` |
| Application & Map JS | 243.2 KB | `AtlasMap` engine (file `L1925–3414`) + full state machine, search, filter, calculator, and DOM builder engine (file `L3420–7181`) |

### 5.2 Two-Tier Map Engine (`AtlasMap`)

- **Tier 1 (Cold-Start Offline Vector Canvas):**
  - Web Mercator projection (`lonLatToWorld` / `worldToLonLat`) with viewport bounds clamping and usable-inset fitting (dynamically accounts for the desktop left sidebar and mobile bottom sheet height so selected markers stay visible above the sheet).
  - Embedded Natural Earth 10m Vietnam geometry (25 polygon rings) + 4 neighbors (`CHN`, `KHM`, `LAO`, `THA`) + 50 named rivers + 3 Hanoi lakes (`Hồ Hoàn Kiếm`, `Hồ Tây`, `Hồ Trúc Bạch`) + 10 major cities + scale bar + graticule.
  - **4-Quadrant Non-Colliding Label Placer** (`rectsOverlap`) prevents text collisions between stage numbers, POI pins, and cluster badges.
  - **Co-Located Pin Grouping:** Exact coordinate buckets (e.g., *Ho Tram Beach Boutique* + *Gecko Restaurant* at `[107.40038, 10.46903]`) are grouped into selectable co-located clusters; selected places are always promoted unclustered.
  - **4 Semantic Zoom Pills:** Quick one-tap controls for `Land` (`z4–7`), `Region` (`z8–10`), `Stadt / Tal` (`z11–13`), and `Straße` (`z14–19`), plus an *„Umgebungsansicht (Offline)“* status indicator at street zoom offline.
- **Tier 2 (Opt-In Online Tile Layer):**
  - Defaults strictly to `'off'` (zero network calls on startup).
  - User-selectable providers: **OpenStreetMap**, **Carto Voyager**, and **Esri Satellit**.
  - Uses a single-tile connectivity probe (`_probeSingleTile`) with graceful silent fallback to Tier 1 vector geography if offline or blocked.

### 5.3 Build-Time Verified Coordinates (`verified` — 8 POIs)

AGY resolved 8 previously `null`-coordinate public records via OpenStreetMap / Nominatim on `2026-12-03`, preserving attribution and precision metadata:

| Place ID | Verified `[lon, lat]` | Precision / OSM Source |
|---|---|---|
| `golden` | `[105.849357, 21.032587]` | Hausnummer verifiziert (33 Phố Hàng Quạt) |
| `kings` | `[105.854647, 21.031834]` | Hausnummer verifiziert (89 Phố Nguyễn Hữu Huân) |
| `mamay` | `[105.853593, 21.034366]` | Hausnummer verifiziert (87 Phố Mã Mây) |
| `puppet` | `[105.853455, 21.031704]` | Gebäude verifiziert (57B Đinh Tiên Hoàng) |
| `huongmai` | `[105.841306, 21.046055]` | Betrieb verifiziert (25 Phố Ngũ Xã) |
| `baoninh` | `[106.634757, 17.468591]` | Halbinsel-Ortspunkt verifiziert (Xã Bảo Ninh) |
| `dhmarket` | `[106.627272, 17.464040]` | Markt verifiziert (Chợ Đồng Hới) |
| `benmarket` | `[106.376037, 10.235004]` | Markt verifiziert (Chợ Bến Tre) |

Combined with 76 original core points and 28 approximate supplement coordinates, **112 of 160 POIs** render directly on the map while the remaining 48 remain discoverable in lists and search (and route legs with unlocated endpoints fall back schematically via `resolveAnchorXY()`).

### 5.4 UI, State Machine & Engineering Highlights

- **Sidebar & Navigation:** Persistent top Kingsford anchor strip (`Bestätigt · Fixtermine Hanoi`), 4 sidebar tabs (`Tage`, `Route`, `Orte`, `Check`), bottom day-stepper (`Der rote Faden`), floating search bar with dropdown, 12 category filter chips with live counts, and a `Bắc · Trung · Nam` regional climate overlay toggle.
- **Native `<dialog closedby="any">` Modals (3):**
  1. `Wetter-Checks & Hinweise` — Prominently leads with the **Dec 3 plausibility warning** (`SUP.overrides.wetter_warnung`) and live links (Windy, etc.), followed by all 15 dated snapshots, Hang Dơi closure, and accommodation/tourist-trap cautions.
  2. `Praxis-, Kultur- & Hochzeits-Guide` — 4 tabs: `Hochzeit & Knigge`, `Menü & Sätze` (`leseschluessel`), `Praxis & Sicherheit` (suit checklist, ATMs/money, traffic/scooters, coffee/*Nhậu*, tourist traps), and `Ideen & Quellen (266)` with an inline searchable source register.
  3. `Karte, Speicher & Export` — Online tile provider selector, `localStorage` status check, copy+download JSON export, paste-to-import validation textarea, and deliberate two-step reset.
- **State Store & Gap Detection:** `computeActiveModel()` resolves active legs, numbered stops, night counts, and **8 explicit provisional gap rules** (`gap_vanlong_direkt`, `gap_maihich_direkt`, `gap_hue_direkt`, `gap_vanlong_hue`, `gap_hue_hui`, `gap_anbinh_hococ`, `gap_anbinh_phuochai`, `gap_cantho_hococ`, `gap_cantho_phuochai`) with full `undoStack` and `navStack` history.
- **Security & Accessibility:** **0 `innerHTML` calls** anywhere in 5,256 lines of JS—all DOM nodes are built via `el()` + `textContent` and URLs are checked by `safeUrl()`. Contains 95 `aria-*` attributes, keyboard arrow panning on the map canvas, Escape closing, and `prefers-reduced-motion` support.

---

## 6. Architecture Deep Dive: `Vietnam_codex.html` (OpenAI Codex)

### 6.1 Bundle Anatomy (`1,366,579 bytes`, `2,678 lines`)

| Component | Size | Details |
|---|---:|---|
| HTML Body Shell | 3.4 KB | Minimal semantic shell with `<header class="masthead">`, collapsible `<aside id="panel">`, 3-layer `<section id="map">`, `<nav id="timeline">`, single `<dialog>` |
| Inline CSS | 18.8 KB | Deep-emerald & warm-paper editorial theme (`#133B30`, `#FBFAF5`, `#DC2626`), 3-state mobile sheet (`collapsed`/`half`/`full`), landscape & narrow-phone (`≤365px`) rules |
| `<script id="trip-data">` | 291.2 KB | Complete v4 JSON dataset (184 POIs, 41 legs, 10 `variantenlogik`, 4 `kombinationsregeln`, 5 `unterwegs`, 32 `kartierungspruefung`, 324 sources) |
| `<script id="map-data">` | 924.8 KB | 10 countries (90.2 KB), 62 waterways (303.6 KB), **2,292 local OSM features across 7 extracts (615.5 KB)**, 1 verified pin (`kings`), checked `weg_06` river geometry |
| Application & Map JS | 117.4 KB | Compact `'use strict'` functional module (1,592 lines) |

### 6.2 Strict Offline CSP & 3-Layer Hybrid Cartography

- **Zero-Network Enforcement:** `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src data: blob:; connect-src 'none'; object-src 'none'; base-uri 'none'">` combined with `referrer="no-referrer"` and `x-dns-prefetch-control="off"` makes unintended network leakage architecturally impossible.
- **3-Layer Renderer:**
  1. `<canvas id="basemap">` — Draws 10 country polygons (`VNM`, `LAO`, `KHM`, `CHN`, `THA`, `MMR`, `MYS`, `IDN`, `PHL`, `BRN`), 62 regional waterways, and **7 clipped OSM street-level vector extracts** (2,233 LineStrings + 59 Polygons) with bounding-box culling (`intersects`) and an offline **High-Contrast Basemap** toggle (`#contrast`).
  2. `<svg id="route-map">` — Renders crisp active crimson routes, curved dashed flight arcs, paired rail styles, directional mode icons, amber/teal preview branches, and actual Sơn River geometry for `weg_06`.
  3. `<div id="map-markers">` — Accessible 44×44 px DOM marker buttons with distance-based clustering (`groupPins`), stage badges (`0`–`6`), warning pin styling, and cluster-picker dialog (`openCluster`).
- **7 Embedded Offline Street Extracts (`map-data.extracts`):**
  1. `Hanoi · Altstadt` (`[105.846, 21.025, 105.856, 21.036]`)
  2. `Saigon · Innenstadt` (`[106.694, 10.764, 106.711, 10.782]`)
  3. `Saigon · SGN` (`[106.648, 10.802, 106.674, 10.827]`)
  4. `Phong Nha · Sơn` (`[106.278, 17.579, 106.314, 17.616]`)
  5. `Hồ Tràm · Küste` (`[107.393, 10.457, 107.444, 10.482]`)
  6. `Bến Tre · Nhơn Thạnh` (`[106.383, 10.207, 106.407, 10.228]`)
  7. `Pù Luông · Làng Bang` (`[105.105, 20.461, 105.139, 20.491]`)
- **Build-Time Coordinate Verification:** Verifies `kings` at `[105.8546468, 21.031834]` (OSM node `6641697581`), matching AGY's coordinate to 6 decimal places. Keeps all 32 unverified candidates quarantined inside `kartierungspruefung`.

### 6.3 Tactical Planners, Atomic Route Swaps & Cost Ledger

- **Atomic Route & Conflict Engine:** Driven directly by `variantenlogik` and `incompat(route, swap)` (`direkt` + Stage 1/2 swaps; `1B` Vân Long + `2B` Huế; simultaneous Stage 4 + Stage 5 swaps). Supports live preview on the map (amber/teal dashed branches) and single-step `structuredClone` undo (`previous`).
- **3-Mode Phong Nha Activity Planner (`cavePanel`):**
  - `fluss` (default): Shows the river boat calculator (`700,000 / n + 150,000 VND`, optional 300k/400k guide accordion) AND an editable **reverse dock-to-VDH timer** (`dockTarget` default `15:00`, `dockDrive` `75 min`, `dockBuffer` `20 min`).
  - `paradise` (Paradise Cave): Dynamically swaps legs to `synthetic.para_in` / `para_out`, **drops the river-boat tariff**, and displays Paradise Cave entry + buggy reference (`270,000 VND`) with parking pickup warning.
  - `bong` (Bồng Lai Valley): Dynamically swaps legs to `synthetic.bong_in` / `bong_out` and prompts verifying valley pickup timing.
- **Dec 13 Reverse Return-Flight Planner (`returnPlanner`):** Interactive form for `airport` (3-letter IATA), `segment`, `airline`, `terminal`, `checkin` (min), `drive` (min), `traffic` (min), `driver`, international-first-leg toggle (conditional `SGN T2` note), HCMC–Long Thành expressway checkbox (conditional Dec 1 traffic notice `q061`), and editable comparison pickup time (`example`) showing exact minutes of reserve or shortfall.
- **Unit-Honest Cost Summary (`costSummary`):** Lists priced active legs grouped transparently by unit without fabricating fake sums across mismatched units (per-car vs. per-person vs. per-berth) and counts unpriced open legs separately.
- **Searchable *Unterwegs in Vietnam* Drawer (`renderGuide`):** Live-filters `unterwegs` cards, `hilfen`, cultural notes, glossary (`leseschluessel`), all 62 order tips, climate guidance, decision history (`cazo`, `arcan`, `observatory`), and open research notes.

---

## 7. Comprehensive Technical & Editorial Comparison

### 7.1 Architectural Trade-Offs

| Category | `Vietnam_agy.html` (AGY) | `Vietnam_codex.html` (Codex) |
|---|---|---|
| **Offline vs. Online Map Philosophy** | Lightweight offline country basemap (88 KB) + **opt-in online tiles** (OSM / Voyager / Satellite) when internet is available | **Strictly offline-only** (CSP blocks all network requests) compensated by **925 KB of embedded OSM street extracts** for the 7 key trip areas + High-Contrast mode |
| **File Weight** | **613.8 KiB** (~2.2× smaller) | **1,334.5 KiB** (dominated by 925 KB `map-data`) |
| **Coordinate Verification Stance** | Proactive: verified **8** major public POIs via OSM/Nominatim + plotted 28 approximate Gemini supplement points (112/160 pinned) | Conservative: verified **1** critical anchor (`kings`) + preserved 87 v4 points (88/184 pinned) while strictly quarantining 32 leads in `kartierungspruefung` |
| **Security Posture** | **Zero `innerHTML`** (pure DOM API via `el()` + `textContent`), `safeUrl()`, no `<meta>` CSP (needed for opt-in online tile `<img>` loading) | **Strict `<meta>` CSP** (`default-src 'none'; connect-src 'none'`), `no-referrer`, HTML-escaped `h()` template strings (13 controlled `innerHTML` writes) |
| **UI Mental Model** | **Tabbed Atlas + Multi-Dialog:** 4 persistent sidebar tabs (`Tage`, `Route`, `Orte`, `Check`) + persistent Kingsford strip + 3 dedicated native modals | **Focused Single-Rail Navigator:** Hierarchical drill-down views in one rail (`overview` → `day` / `place` / `leg` / `plan` / `alternatives` / `nights` / `prefs`) + 1 reusable modal |
| **Code Organization** | Explicit, readable, modular JS (5,256 lines) with dedicated `AtlasMap` class and structured UI builders | Ultra-compact functional JS (1,592 lines) with declarative data-driven graph rules (`variantenlogik`) |

### 7.2 Notable Divergent Editorial & Domain Decisions

1. **Dec 3 Weather Plausibility Check:**
   - **AGY** explicitly surfaces `overrides.wetter_warnung` at the top of its Weather modal, warning that the Dec 3 forecast readings (29–38 °C) appear suspiciously high for early December in northern Vietnam and advising packing warm layers + live re-checking via Windy.
   - **Codex** separates dated forecast snapshots (`wetter_zeitgebunden`) from regional December climate expectations (`klimahinweise`) per day/stage without a top-level anomaly banner.
2. **Saigon Nightlife (`The Observatory` & `Arcan`):**
   - **AGY** includes *The Observatory* (`sup_25`) as a Priority 3 supplemental nightlife tip with a note to verify Tuesday opening status.
   - **Codex** researched both *Arcan* and *The Observatory* further and explicitly marked them **`archiv: true`**, excluding them from active evening itineraries unless dated reopening evidence is confirmed.
3. **Practical Advice Restraint (`praxis_guide` vs. `unterwegs`):**
   - **AGY** provides concrete traveller rules-of-thumb from its Gemini supplement (e.g., TPBank/VPBank 0-fee ATMs, 500k/20k VND note trap, `1–2 Mio. VND` wedding gift guideline, `<50 cc` vs. 1968 Vienna IDP scooter rule, 4 named tourist traps).
   - **Codex** explicitly adheres to strict non-prescriptive restraint: its `unterwegs` cards avoid guaranteeing fee-free ATMs, prescribing uninvited wedding cash amounts, or asserting scooter insurance eligibility by engine displacement alone.
4. **Dec 8 Phong Nha & Dec 13 Return Planners:**
   - **AGY** implements the Sunday departure slider, train picker, Phong Nha boat party calculator, and personal notes for return airport/terminal/flight.
   - **Codex** extends tactical planning with the **3-way Phong Nha activity toggle** (dynamically swapping route legs & removing boat fees when selecting Paradise Cave or Bồng Lai) and a **full mathematical reverse return-flight calculator** for Dec 13.

### 7.3 Unified GitHub Pages Release ([`../index.html`](../index.html)) & Applied Fixes

To publish a single authoritative build via GitHub Pages (`main` / `(root)` + [`.nojekyll`](../.nojekyll)) without sacrificing any capability from either agent build, [`../index.html`](../index.html) merges the best of both tracks and resolves all defects uncovered during code and headless-browser auditing:

- **Merged Architecture:** Built on Codex's compact v4 engine, 925 KB embedded offline OSM street extracts, 3-mode Phong Nha planner, and Dec 13 reverse return-flight calculator, upgraded with AGY's opt-in Tier 2 online raster tile switcher (OpenStreetMap, Carto Voyager, Esri Satellite with single-tile connectivity probe and silent offline fallback) under a strict `<meta>` CSP (`default-src 'none'; connect-src 'none'`; `img-src` locked to `data:`, `blob:`, and the 3 tile hosts).
- **Merged Dataset & OSM Ground Truth:** Retains all 184 Codex v4 POIs (including `weg_41` Huế transfer, `kartierungspruefung` quarantine, archived `arcan`/`observatory`, and `golden` dual-hotel OSM warning at 33 Hàng Quạt), merges the 2 unique AGY supplemental entries (`suoi_raft`, `nem_chua` → **186 POIs**, **63 order tips**), adds AGY's 6 non-conflicting OSM-verified pins (`mamay`, `puppet`, `huongmai`, `baoninh`, `dhmarket`, `benmarket` → **7 verified pins**), and adds the Michelin-star notice (`tamvi`, `anan`) + Tourist-Traps comparison card.
- **UX & Bug Fixes Applied (Unified + Standalone Builds):**
  1. **Search/Guide First-Tap Click Bug (Fixed in `../index.html` & `Vietnam_codex.html`):** Previously, blurring `#search-input` or `#guide-input` fired a `change` event that rebuilt `#search-results` / `#guide-results` between `mousedown` and `mouseup`, silently dropping clicks on search results. Live re-rendering now runs strictly on `input` (`!finished`).
  2. **Invalid 7-Digit Canvas Hex Color (Fixed in `../index.html` & `Vietnam_codex.html`):** Fixed `#c1cbbbb` → `#c1cbb8` in `paintLocal.building`.
  3. **German Umlaut Digraph Search Folding (Added to `../index.html` & `Vietnam_codex.html`):** Queries like `Kueste` and `Hoehle` now fold `ae/oe/ue` → `a/o/u` alongside Vietnamese diacritics and `đ/ß`.
  4. **Dec 3 Weather Plausibility Check (Added to `../index.html` & `Vietnam_codex.html`):** Dedicated `Wetter` modal in `../index.html` and prominent plausibility banner in `weatherCards()` with live Windy & NCHMF links.
  5. **Hardened URL Validation & Favorite Deduplication (Fixed in `Vietnam_agy.html`):** Upgraded `safeUrl()` to use `new URL()` with credential rejection and strict `tel:\+[0-9]{7,16}` validation; deduplicated imported `favorites` via `Set`.
  6. **Archival Prompt Filename Note:** The historical prompt `final_master_prompt_for_agy_antigravity.md` refers to itself internally as `Vietnam-Final-Prompt-AGY.md`; use its committed filename below when extracting `VIETNAM_SUPPLEMENTS`.

---

## 8. Data Verification, Extraction & Local Testing

### 8.1 Programmatically Inspecting the Prompt JSON Payloads

Run the following Python 3 script **from the repository root** to extract and verify the SHA-256 checksums and record counts of all three Markdown prompt files:

```python
from pathlib import Path
import hashlib
import json

def extract_json(md_path: str, tag: str) -> tuple[dict, str]:
    md = Path(md_path).read_text(encoding="utf-8")
    start, stop = f"<!-- {tag}_BEGIN -->", f"<!-- {tag}_END -->"
    lines = md.split(start, 1)[1].split(stop, 1)[0].strip().splitlines()
    assert lines[0] == "```json" and lines[-1] == "```"
    raw = "\n".join(lines[1:-1])
    return json.loads(raw), hashlib.sha256(raw.encode("utf-8")).hexdigest()

core_v3, h_v3 = extract_json("vietnam_guide/Vietnam-Map-Prompt.md", "VIETNAM_DATA")
sup_agy, h_sup = extract_json("vietnam_guide/final_master_prompt_for_agy_antigravity.md", "VIETNAM_SUPPLEMENTS")
data_cdx, h_cdx = extract_json("vietnam_guide/Vietnam-Codex-Final.md", "VIETNAM_DATA")

assert h_v3 == "53e0410336a63af05d7f180ecae6d19d848171ef497574ac88244a5eb7ee53f1"
assert len(core_v3["orte"]) == 128 and len(core_v3["wege"]) == 40
assert len(sup_agy["zusatz_orte"]) == 32
assert h_cdx == "d2e89805d33cf1c300fb162e2a183849496654d1a22dc3810f37ba4a8bfe3aaa"
assert len(data_cdx["orte"]) == 184 and len(data_cdx["wege"]) == 41
print("All prompt datasets verified cleanly!")
```

### 8.2 Offline Verification Checklist

To verify either HTML file under realistic travel conditions:

1. Disconnect Wi-Fi / enable Airplane Mode (or block all network requests in browser DevTools).
2. Open `file:///.../Vietnam_agy.html` and `file:///.../Vietnam_codex.html` directly from disk.
3. Confirm:
   - Zero console errors and zero failed startup requests.
   - Search diacritic folding: `Pu Luong`, `Dong Hoi`, `Anprobe`, `89 Nguyen Huu Huan`, `SE19`, `VN1277`, `Banh xeo`.
   - Kingsford Tailor shows both **Sat 5 Dec 10:00** and **Sun 6 Dec 10:00** at one shop.
   - Shifting Sunday departure to `13:00` updates Pù Luông ETA to `17:00–17:30`.
   - Switching `SE19` ↔ `SE1` updates departure date `7.12.` ↔ `8.12.` and arrival `05:16` ↔ `07:21` while keeping flexible nights at `5`.
   - Phong Nha boat calculator yields `850.000 VND` for `n = 1` and `325.000 VND` per person for `n = 4`.
   - Switching `karst` / `kueste` / `direkt` updates the red route line, Stage 2 visibility, and `SGN` terminal (`T1` ↔ `T3`).
   - Exporting settings JSON and re-importing restores state cleanly even when `localStorage` is restricted on `file://`.

---

## 9. Privacy, Security & Attribution Guardrails

- **Private Locations:** Do **not** add private residential street addresses or coordinates for `family` (Hoa Cau Homestay exact pin), `bride`, or `bendoi` to any committed files in this public repository. Use each app's local-only personal notes field instead.
- **Coordinate Format:** All embedded `xy` arrays follow WGS84 **`[longitude, latitude]`** order. Never convert `null` coordinates to `[0, 0]`.
- **Safe External Actions:** Phone (`tel:+84356295372`), WhatsApp (`https://wa.me/84356295372`), Google Maps search links, and weather/rail links trigger strictly on explicit user tap—never automatically.
- **Map Licenses:**
  - Natural Earth vector geography: Public Domain.
  - OpenStreetMap vector extracts, Mapcarta points, and verified venue coordinates: © OpenStreetMap contributors ([ODbL](https://www.openstreetmap.org/copyright)).
  - Opt-in online raster tiles (`Vietnam_agy.html` Tier 2 only): OpenStreetMap, CARTO Voyager, and Esri / Maxar / Earthstar Geographics.
