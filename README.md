# Vietnam Travel Atlas (`3–13 December 2026`)

A **100% offline-first, single-file interactive travel atlas** for a 10-day trip through Vietnam (**3–13 December 2026**: Hanoi → Pù Luông → Đồng Hới / Phong Nha → Saigon → Bến Tre → Hồ Tràm → Đồng Nai Wedding), ready to publish directly on **GitHub Pages** and open offline from `file://` in airplane mode.

- **Unified GitHub Pages Entry Point:** [`index.html`](index.html) *(1.32 MiB — combines the best features of both autonomous builds below)*
- **Archived Standalone Builds & Prompts:** [`vietnam_guide/`](vietnam_guide/)
  - [`vietnam_guide/Vietnam_agy.html`](vietnam_guide/Vietnam_agy.html) *(AGY / Antigravity)*
  - [`vietnam_guide/Vietnam_codex.html`](vietnam_guide/Vietnam_codex.html) *(OpenAI Codex)*
- **Full Technical Documentation:** [`vietnam_guide/DOCUMENTATION.md`](vietnam_guide/DOCUMENTATION.md)

---

## Publishing with GitHub Pages

This repository is pre-configured for zero-build static hosting via [`index.html`](index.html) and [`.nojekyll`](.nojekyll) at the repository root:

1. Open **Settings → Pages** in this GitHub repository.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. Once deployed, the unified travel atlas is live at:
   - `https://onitgnal.github.io/vietnam_guide/`
   - Archived standalone comparison builds remain directly reachable at:
     - `https://onitgnal.github.io/vietnam_guide/vietnam_guide/Vietnam_agy.html`
     - `https://onitgnal.github.io/vietnam_guide/vietnam_guide/Vietnam_codex.html`

> You can also save `index.html` directly to any phone or laptop and open it from `file://` in airplane mode with zero server or network dependencies.

---

## What [`index.html`](index.html) Unifies

[`index.html`](index.html) merges the strongest engineering, cartographic, and editorial features of both `Vietnam_codex.html` and `Vietnam_agy.html` while fixing every defect found during code and browser QA:

- **Two-Tier Hybrid Cartography:**
  - **Tier 1 (Default, 0 startup network calls):** 925 KB embedded vector basemap (10 countries, 62 waterways, **2,292 OSM street-level features across 7 extracts**, Sơn River geometry for `weg_06`) + **Offline High-Contrast mode**.
  - **Tier 2 (Opt-In Only):** Explicit layer switcher for **OpenStreetMap**, **Carto Voyager**, and **Esri Satellite** raster tiles underneath the crisp SVG route overlay, with single-tile connectivity probing and silent offline fallback.
  - **Strict CSP:** `default-src 'none'; connect-src 'none'` with `img-src` locked strictly to `data:`, `blob:`, and the 3 opt-in tile hosts.
- **Complete Unified Dataset (186 POIs · 41 Legs · 324 Sources · 63 Order Tips):**
  - Full Codex v4 dataset (including `weg_41` Huế station transfer, `variantenlogik`, `kombinationsregeln`, archived `cazo`/`arcan`/`observatory`, and `nur_hinweis` warnings) + the 2 unique AGY supplemental entries (`suoi_raft` Suối Chàm bamboo raft & `nem_chua` Thanh Hóa train snack).
  - **7 OSM-verified pins** (`kings` + 6 non-conflicting OSM pins from AGY: `mamay`, `puppet`, `huongmai`, `baoninh`, `dhmarket`, `benmarket`), while deliberately keeping `golden` (33 Hàng Quạt) unpinned with Codex's verified dual-hotel OSM conflict card and keeping private wedding locations (`family`, `bride`, `bendoi`) strictly unpinned.
- **Tactical Planners & Editorial Checks:**
  - **Dedicated `Wetter` Modal & Plausibility Banner:** Surfaces AGY's Dec 3 temperature plausibility check (29–38 °C vs. typical December climate) with live links to Windy & NCHMF alongside all 15 dated weather snapshots.
  - **Sunday Departure Presets (`11:30–13:30`) + Custom Time Picker** after the confirmed 10:00 Kingsford Tailor fitting (with 220–250 g/m² Tropical Wool / half-lined suit checklist).
  - **3-Mode Phong Nha Planner** (`Fluss` / `Paradise Cave` / `Bồng Lai` with automatic boat-fee removal & reverse VDH dock timer) + **Dec 13 Reverse Return-Flight Planner**.
  - **German Umlaut Digraph + Vietnamese Diacritic Search:** Handles `ae/oe/ue` (`Kueste`, `Hoehle`), `đ/ß`, and Vietnamese accents seamlessly; fixes the search/guide blur-`change` click bug where clicking a result on first tap previously failed.
  - **Michelin-Star Notice** on *Tầm Vị* & *Ănăn Saigon*, harmonized **Tourist-Traps & Alternatives** guide card, and **File + Clipboard + Paste-JSON** portable settings backup.

---

## Local Preview & Verification

```bash
python3 -m http.server 8000
# Open http://localhost:8000/ (unified index.html)
```

For full technical architecture, checksums, and data verification scripts, see [`vietnam_guide/DOCUMENTATION.md`](vietnam_guide/DOCUMENTATION.md).
