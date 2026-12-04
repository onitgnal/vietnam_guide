# Vietnam Travel Atlas (`3–13 December 2026`) — AGY vs. Codex

> **Recommended Entry Point (GitHub Pages & Offline):** Use the unified best-of-both atlas at **[`../index.html`](../index.html)** *(1.32 MiB — combines Codex's v4 dataset, 7 offline OSM street extracts, and tactical planners with AGY's opt-in online tiles, 7 OSM-verified pins, Dec 3 weather plausibility warning, and umlaut digraph search)*.

A personal, **100% offline-first, single-file interactive travel atlas** for a 10-day trip through Vietnam (3–13 December 2026: Hanoi → Pù Luông → Đồng Hới / Phong Nha → Saigon → Bến Tre → Hồ Tràm → Đồng Nai Wedding), built independently from structured prompt specifications by two autonomous coding agents and unified into [`../index.html`](../index.html):

- **[`../index.html`](../index.html)** — **Unified Release (AGY + Codex)** published at the repository root for GitHub Pages
- **`Vietnam_agy.html`** — built by **AGY / Antigravity** from `final_master_prompt_for_agy_antigravity.md` + `Vietnam-Map-Prompt.md`
- **`Vietnam_codex.html`** — built by **OpenAI Codex** from `Vietnam-Codex-Final.md`

All three applications open directly from `file://` in airplane mode on mobile and desktop with zero servers, zero startup CDN dependencies, and zero telemetry, delivering a complete German-language travel interface with full Vietnamese diacritics (`Asia/Ho_Chi_Minh`, UTC+07:00).

> For an in-depth technical architecture breakdown, byte-level bundle analysis, data lineage, bug fixes, and full feature comparison, see **[DOCUMENTATION.md](DOCUMENTATION.md)**.

---

## Quick Start

No build step, server, or internet connection is required:

1. Clone or download this repository (or enable **GitHub Settings → Pages → `main` / `(root)`**).
2. Open directly in any modern browser (macOS, Windows, Linux, iOS, Android):
   - **[`../index.html`](../index.html)** *(1.32 MiB — **Unified Release**: 186 POIs, 7 OSM street extracts, opt-in OSM/Voyager/Esri tiles, 7 verified pins, Dec 3 weather plausibility modal, 3-mode Phong Nha & Dec 13 return planners)*
   - **[`Vietnam_agy.html`](Vietnam_agy.html)** *(614 KiB — AGY standalone build)*
   - **[`Vietnam_codex.html`](Vietnam_codex.html)** *(1.30 MiB — Codex standalone build)*

*(Optional)* To preview over local HTTP from the repository root:

```bash
python3 -m http.server 8000
# Open http://localhost:8000/ (unified), http://localhost:8000/vietnam_guide/Vietnam_agy.html, or .../Vietnam_codex.html
```

---

## Repository Contents

| File | Role | Size | Lines | Summary |
|---|---|---:|---:|---|
| [`../index.html`](../index.html) | **Unified Release (Pages Root)** | 1,380.7 KB | 2,024 | Best-of-both single-file atlas: 186 POIs, 41 legs, 324 sources, 7 offline OSM street extracts + opt-in online tiles, 7 verified pins, weather plausibility check, digraph search. |
| [`Vietnam_agy.html`](Vietnam_agy.html) | **AGY Deliverable** | 628.7 KB | 7,184 | Self-contained offline-first atlas with two-tier map engine (offline Natural Earth/OSM vector + opt-in online tiles), 160 POIs, 8 verified pins, zero `innerHTML`. |
| [`Vietnam_codex.html`](Vietnam_codex.html) | **Codex Deliverable** | 1,367.4 KB | 2,682 | Self-contained strict-CSP (`connect-src 'none'`) atlas with 925 KB embedded vector geography (7 OSM street extracts), 184 POIs, 41 legs, reverse return-flight planner. |
| [`Vietnam-Map-Prompt.md`](Vietnam-Map-Prompt.md) | **Base Spec (v3)** | 264.5 KB | 845 | Shared foundational v3 build brief + untouched 128-record core JSON payload (`VIETNAM_DATA`, 40 legs, 266 sources). |
| [`final_master_prompt_for_agy_antigravity.md`](final_master_prompt_for_agy_antigravity.md) | **AGY Prompt (v4)** | 53.9 KB | 306 | Merged v4 Gemini + ChatGPT spec for AGY; adds `VIETNAM_SUPPLEMENTS` (32 POIs, 3 overrides, 6-section practical guide) on top of `Vietnam-Map-Prompt.md`. |
| [`Vietnam-Codex-Final.md`](Vietnam-Codex-Final.md) | **Codex Prompt (v4)** | 345.3 KB | 1,045 | Standalone v4 spec for Codex; expands core JSON to 184 POIs, 41 legs, 4 zoom levels, `variantenlogik`, `kombinationsregeln`, `unterwegs`, and 324 sources. |
| [`DOCUMENTATION.md`](DOCUMENTATION.md) | **Technical Docs** | — | — | Comprehensive architectural, data-model, UX, security, and comparison reference for the entire project. |

---

## Prompt & Build Lineage

Both HTML deliverables descend from the same v3 core itinerary (`Vietnam-Map-Prompt.md`, snapshot `2026-12-03`), branching into two v4 prompt strategies before autonomous build and independent sub-agent review:

```mermaid
flowchart TD
    V3["Vietnam-Map-Prompt.md (v3 Base Spec · 128 POIs · 40 Legs · 266 Sources)"]
    AGY_P["final_master_prompt_for_agy_antigravity.md (v4 Merged Spec · +32 Gemini Supplements & 3 Overrides)"]
    CDX_P["Vietnam-Codex-Final.md (v4 Standalone Spec · 184 POIs · 41 Legs · 324 Sources)"]
    AGY_H["Vietnam_agy.html (AGY / Antigravity · 614 KB · Two-Tier Vector + Opt-In Online Tiles)"]
    CDX_H["Vietnam_codex.html (OpenAI Codex · 1.33 MB · Strict CSP + 7 Offline OSM Street Extracts)"]

    V3 -->|"Programmatic core JSON load"| AGY_H
    AGY_P -->|"Merged spec + VIETNAM_SUPPLEMENTS"| AGY_H
    V3 -->|"Expanded & unified into v4"| CDX_P
    CDX_P -->|"Single-file handoff"| CDX_H
```

---

## Head-to-Head Comparison: `Vietnam_agy.html` vs. `Vietnam_codex.html`

| Dimension | `Vietnam_agy.html` (AGY / Antigravity) | `Vietnam_codex.html` (OpenAI Codex) |
|---|---|---|
| **File Size / Lines** | **628.5 KB** (613.8 KiB) · 7,180 lines | **1,366.6 KB** (1,334.5 KiB) · 2,678 lines |
| **Data Bundle** | **160 POIs** (128 core + 32 Gemini supplements), 40 legs, 3 Hanoi local legs, 62 order tips, 266 sources | **184 POIs** (128 core + 56 curated additions incl. archived clubs & warning records), 41 legs (+Huế station transfer), 62 order tips, 324 sources |
| **Pinned Coordinates** | **112 / 160 pinned** (76 core + **8 OSM/Nominatim verified** + 28 approximate supplement coords) | **88 / 184 pinned** (87 v4 + **1 OSM verified** `kings`; 32 unverified leads isolated in `kartierungspruefung`) |
| **Map Architecture** | Custom `<canvas>` Web Mercator engine + DOM markers (`AtlasMap`), 88 KB Natural Earth 10m + 50 rivers + 3 lakes + 10 cities | Hybrid 3-layer `<canvas>` basemap + `<svg>` vector routes + DOM markers, **925 KB** embedded geography (10 countries, 62 waterways, **2,292 local OSM features across 7 street extracts**, checked `weg_06` river geometry) |
| **Online Tiles / Contrast** | **Opt-in Tier 2 tile switcher**: OpenStreetMap, Carto Voyager, Esri Satellite (with single-tile probe & silent fallback) | **Strict offline-only** (`CSP connect-src 'none'`); provides offline Light + **High-Contrast basemap** toggle + external Google Maps links |
| **Visual Identity** | Warm parchment editorial (`#FAF7F2`, crimson `#C63232`), 4-tab sidebar (`Tage`, `Route`, `Orte`, `Check`), persistent Kingsford top banner | Dark emerald masthead (`#133B30`) + warm paper (`#FBFAF5`, crimson `#DC2626`), collapsible left rail, focused single-panel navigation |
| **Route & Swap Engine** | 3 core routes (`karst`, `kueste`, `direkt`), 10 swaps with preview & undo, 8 explicit provisional gap rules | 3 core routes, 10 atomic swaps driven by `variantenlogik` & `kombinationsregeln`, synthetic legs for Paradise Cave / Bồng Lai / Cái Răng boat |
| **Interactive Planners** | Sunday departure slider (`11:00–14:00`), `SE19`/`SE1` train picker, Phong Nha boat calculator (`1–12` guests), custom return-flight note fields | Sunday departure time picker, `SE19`/`SE1` train picker, **3-mode Phong Nha planner** (`Fluss` / `Paradise Cave` / `Bồng Lai`) with customizable VDH dock reverse timer, **full Dec 13 reverse return-flight planner** |
| **Weather & Alerts** | Dedicated `Wetter & Hinweise` modal featuring an **explicit Dec 3 temperature plausibility warning** (29–38 °C check vs. typical December climate) + Windy/NCHMF links | Separates dated `wetter_zeitgebunden` snapshots, `klimahinweise`, and `hinweise` cards per stage/day; hides archived clubs (`arcan`, `observatory`) from active itinerary |
| **DOM & Security** | **Zero `innerHTML`** (pure `el()` DOM builder + `textContent`), `safeUrl()` validation, 3 native `<dialog closedby="any">` modals | **Strict `<meta>` CSP** (`default-src 'none'; connect-src 'none'`), `no-referrer`, HTML-escaped template helpers (`h()`), `safeURL()` |
| **Persistence & Backup** | `localStorage` (`vietnam_atlas_2026_v4`) with fallback + JSON copy/download + paste-to-import textarea + two-step reset | `localStorage` (`vietnam-rot2026-v1`) with fallback + `.json` file download + file-picker import + schema validation + confirm reset |
| **Accessibility** | 95 `aria-*` attrs, 44×44 px targets, keyboard map pan + Escape handling, 4-quadrant non-colliding labels, `prefers-reduced-motion` | 45 `aria-*` attrs, 44×44 px targets, keyboard map pan + timeline Arrow stepping + Escape history back, `prefers-reduced-motion` |

---

## Core Journey & Domain Rules (*Der rote Faden*)

Both apps model the exact same personal trip constraints (`Asia/Ho_Chi_Minh`, UTC+07:00, **9 nights in Vietnam**, **5 flexible nights** from 6–11 December):

- **Fixed Anchors (Bestätigt):**
  - **Fri 4 Dec 18:00:** Arrival `HAN` → **Golden Sun Hotel** (33 Hàng Quạt, Hanoi, 2 nights).
  - **Sat 5 Dec 10:00 & Sun 6 Dec 10:00:** **Kingsford Tailor** (89 Nguyễn Hữu Huân, Hoàn Kiếm · `+84 356 295 372`) — two confirmed appointments at one shop (*Stoffauswahl & Maßnehmen* + *Anprobe*). Every departure from Hanoi on Sunday depends on when the fitting ends.
  - **Fri 11 – Sat 12 Dec:** Family wedding in **Xuân Đông, Đồng Nai** (Hoa Cau Homestay, *Dạm Ngõ*, *Mâm Quả* / *Lễ Gia Tiên* before `08:30`, feast `11:00–14:00`, Indian/Kolkata evening celebration at *Bên Đồi* from `16:30`). Private street addresses are intentionally omitted.
  - **Sun 13 Dec 23:55:** Return flight (exact airport & terminal kept explicitly open until ticket confirmation).
- **Three Reconciling Route Branches (Dec 6 Evening Decision):**
  1. **`karst` (*Karst & Höhle*, default):** Night train (`SE19` 23:03 or `SE1` 01:10 next calendar day) → Đồng Hới → Phong Nha river cave (return boat `700,000 VND / n + 150,000 VND` per adult) → `VDH` → `VJ263` (`SGN T1`).
  2. **`kueste` (*Stadt & Küste*):** Same night train → Đồng Hới / Bảo Ninh coast (skips inland cave transfer) → `VDH` → `VJ263` (`SGN T1`).
  3. **`direkt` (*Direkt in den Süden*, Plan B):** 2nd night in Pù Luông → driver to `THD` → `VN1277` (`SGN T3`), skipping rail and Stage 2 cleanly.
- **Ten Interchangeable Stage Swaps (2 per flexible stage 1–5):**
  - Stage 1: *Mai Hịch* | *Vân Long* (Ninh Bình rail)
  - Stage 2: *Đồng Hới / Bảo Ninh* | *Huế / Thủy Biều* (`HUI` flight)
  - Stage 3: *Thảo Điền* | *Chợ Lớn & Hồ Thị Kỷ*
  - Stage 4: *An Bình* | *Cần Thơ / Cái Răng*
  - Stage 5: *Hồ Cốc & Bình Châu* | *Phước Hải & Long Hải*

---

## Which Version Should You Use?

- **Choose [`Vietnam_agy.html`](Vietnam_agy.html)** if you want:
  - A **smaller, faster single file (614 KB)** with **opt-in online map tiles** (OpenStreetMap, Carto Voyager, Esri Satellite) whenever cellular/Wi-Fi is available.
  - **8 build-time OSM-verified pins** right on the map (including Golden Sun Hotel, Kingsford Tailor, 87 Mã Mây, Bảo Ninh, and key markets).
  - The **explicit Dec 3 weather plausibility warning**, persistent Kingsford anchor bar, and dedicated multi-tab practical/wedding/culture dialogs (including TPBank/VPBank ATM, VND banknote, scooter-license, and tourist-trap checklists).
- **Choose [`Vietnam_codex.html`](Vietnam_codex.html)** if you want:
  - **Rich street-level offline cartography** inside Hanoi Old Quarter, Saigon Downtown, SGN Airport, Phong Nha river, Hồ Tràm, Bến Tre, and Pù Luông with **zero network access possible** (enforced via CSP `connect-src 'none'`).
  - The **expanded 184-record v4 dataset** (including `weg_41` Huế station transfer, 324 citations, and stricter verification separating archived clubs `Arcan` & `The Observatory`).
  - **Granular tactical planners**: the 3-way Phong Nha activity selector (`Fluss` / `Paradise Cave` / `Bồng Lai`), unit-honest cost ledger, and the full **Dec 13 reverse return-flight calculator**.

---

## Privacy, Provenance & Attribution

- **Privacy by Design:** Private wedding addresses (`family`, `bride`, `bendoi`) are intentionally omitted from both datasets, remain unpinned on the map, and are never passed to external geocoders or map links. Zero analytics or background requests.
- **Geographic Attribution:**
  - Country boundaries & rivers: [Natural Earth](https://www.naturalearthdata.com/) (Public Domain).
  - Local street extracts & verified venue coordinates: © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL).
  - Optional Tier 2 tiles in `Vietnam_agy.html` (opt-in only): OpenStreetMap, CARTO Voyager, and Esri World Imagery.
- **Data Snapshot Date:** `2026-12-03` — all published train timetables, fares, weather forecasts, and opening hours are dated planning snapshots and must be re-checked with live operators prior to travel.
