# Master Build Brief for AGY / Antigravity: `Vietnam.html` (3–13 Dec 2026)

**Version:** Final Merged Spec (v4 · Gemini + ChatGPT Unified)  
**Target Agent:** `agy` / Antigravity (Autonomous Coding Harness with Sub-Agent Reviewer)  
**Workspace Input Files:**
1. `Vietnam-Final-Prompt-AGY.md` *(this file — authoritative spec + supplemental structured data)*
2. `Vietnam-Map-Prompt.md` *(sibling file in the same workspace — contains the untouched 128-record core JSON payload `VIETNAM_DATA`, SHA-256 verified)*

> **Precedence Rule:** This file (`Vietnam-Final-Prompt-AGY.md`) governs all architecture, UI, QA, and override rules. Load the core dataset programmatically from `Vietnam-Map-Prompt.md` and merge it with the `VIETNAM_SUPPLEMENTS` JSON block at the bottom of this file. Never hand-copy or truncate records.

---

## 1. Mission & Deliverable

Build **one self-contained UTF-8 HTML file named `Vietnam.html`** that works immediately from `file://` on both phone and laptop—even in airplane mode.

- **Language:** All UI text, navigation, labels, and editorial notes in **natural German**, preserving **accurate Vietnamese names with full diacritics** (and searchable without diacritics). All times in **Vietnam local time (`Asia/Ho_Chi_Minh`, UTC+07:00, 24-hour format)**—never let a German system clock shift a train or flight date backward.
- **The Red Line (*Der rote Faden*):** The map is the primary workspace. A **continuous, unmistakable editorial crimson line (`#C63232` with warm light casing `#FFF9EF`)** tells the story of the active journey from Hanoi to the wedding. Carry its color and stop numbering (`0` through `6`) consistently across the map, day timeline, transport cards, and route switcher.
- **Core UX Questions:** Structure every view around three practical questions: **„Wo bin ich?“**, **„Was lohnt sich hier?“**, and **„Wie komme ich pünktlich weiter?“** Lead each stop with one top recommendation and one realistic alternative; keep deeper inventory discoverable without overwhelming the screen.
- **Status Honesty:** Clearly distinguish **Bestätigt**, **Geplant**, **Alternative**, **Prüfen**, **Ergänzung**, and **Historisch**. A published timetable or fare is never a confirmed reservation.

Work autonomously: parse both Markdown files with Python first, inspect counts and overrides, optionally run targeted build-time coordinate checks (Section 5.1), build `Vietnam.html`, execute automated Playwright + offline tests (Section 7), and run the mandatory **Independent Sub-Agent Review Loop** (Section 8) until release criteria are met.

---

## 2. Fixed Anchors, Confirmed Appointments & Itinerary

### A. Confirmed Anchor That Governs the First Weekend: Kingsford Tailor
**Kingsford Tailor** is **confirmed for two appointments at the same shop** (one place, two events). Surface both prominently in the itinerary, Hanoi detail, "Next Appointment" card, search, and shop card—even if exact street coordinates are unverified:

- **Shop:** Kingsford Tailor · **89 Nguyễn Hữu Huân, Hoàn Kiếm, Hà Nội** (retain ASCII copy/search variant: `89 Nguyen Huu Huan, Hoan Kiem, Hanoi`)
- **Phone / WhatsApp:** `+84 356 295 372`
- **Accessible Actions (tap-only, never auto-send):** Call (`tel:+84356295372`), WhatsApp (`https://wa.me/84356295372`), Copy Phone, Copy Address, Open in Google Maps.
- **Appointment 1 (Confirmed):** **Sat, 5 Dec, 10:00** — *Stoffauswahl und Maßnehmen* (leave breakfast buffer; *Café Giảng* at 39 Nguyễn Hữu Huân is on the same street right after).
- **Appointment 2 (Confirmed):** **Sun, 6 Dec, 10:00** — *Anprobe* (keep Sunday morning free for check-out, luggage, and fitting; **every departure from Hanoi depends on its finish**).
- **Actionable Suit Checklist (built into shop card & checklist tab):**
  - **Fabric for 30–34 °C Đồng Nai wedding:** Insist on **Tropical Wool (220–250 g/m²)** or **Wool–Linen blend**, **Half-Lined (*Halbfutter*)**—avoid heavy European worsted wool.
  - **Contractual Clarity:** Clarify wool percentage, lining, alterations, express fee, total price (note: €250 was an initial personal estimate; realistic 24–48h quality express is often higher), exact readiness, and tracked shipping to a family-confirmed recipient + phone number in Đồng Nai.
  - **Superseded:** Old Friday-evening appointment and Sunday 08:00 departure are obsolete; *Cazo Tailor* belongs in archive/history only.

### B. Conditional Sunday Departure Calculator (6 Dec)
Make Sunday’s departure time **interactively adjustable** (e.g., slider/stepper from 11:00 to 14:00, default example **11:30–12:00** after fitting + luggage pickup at *Golden Sun Hotel*, 33 Hàng Quạt):
- With 240–270 min road time (`weg_02`), departing 11:30–12:00 yields **15:30–16:30** arrival in Pù Luông (before extra stops).
- If set to **13:00**, arrival shifts dynamically to **17:00–17:30**, and any afternoon village walk automatically becomes conditional/dropped while preserving the family dinner and moving the hike to Monday morning.
- Apply the same post-fitting dependency to alternatives **Mai Hịch** and **Vân Long**. Never schedule the Sunday dawn market *Phố Đoàn*.

### C. Date-by-Date Itinerary (9 Nights in Vietnam · Exactly 5 Flexible Nights: 6–11 Dec)

| Date | Day Plan & Active Transport | Sleep / Fixed Deadline |
|---|---|---|
| **Thu, 3.12.** | Outbound flight from Germany (origin/flight # open). | International flight (shown separately) |
| **Fri, 4.12.** | Land **HAN 18:00** → Transfer (~45–60 min) → Check-in **Golden Sun Hotel** (33 Hàng Quạt). Optional *Chả Cá Thăng Long* (6B Đường Thành) & short lake walk. | Golden Sun Hotel (**Bestätigt**, Night 1/2) |
| **Sat, 5.12.** | Early Hoàn Kiếm Lake / Long Biên Bridge + *Phở Gia Truyền* → **10:00 Kingsford Tailor (Bestätigt)** → *Café Giảng* / *Café Đinh* → *Đình Kim Ngân* & *87 Mã Mây* → Afternoon *Ngũ Xã* (*Phở Cuốn Hương Mai*) or *Văn Miếu* (*Tầm Vị*) → Evening *Bia Hơi* (Bát Đàn/Đường Thành) or *The Haflington*. | Golden Sun Hotel (**Bestätigt**, Night 2/2) |
| **Sun, 6.12.** | Check-out & luggage → **10:00 Kingsford Tailor Fitting (Bestätigt)** → Driver to **Pù Luông** (adjustable departure) → Short walk only if daylight allows → Family dinner + **Evening Route Decision**. | **Free Night 1/5:** Mountain homestay (*Chez Tam et Tung* / *OH Pu Luong*) |
| **Mon, 7.12.** | One guided outing (*Suối Chàm* waterwheels / *Thác Hiêu* / *Kho Mường* valley—note Bat Cave closure) → Pickup ~16:30 to **Thanh Hóa** (2.5–3.5h) → Dinner (*Bánh Cuốn Bà Lành* before 21:00 or *Dạ Lan Central* + *Nem Chua* snack) → Night train. | **Free Night 2/5:** Sleeper train (`SE19` / `SE1`) *or* 2nd night Pù Luông (Plan B) |
| **Tue, 8.12.** | **Default (`karst`):** Morning Đồng Hới (*Cháo Canh Sương Hồng*) → Phong Nha cave (boat or dry Paradise Cave) → 15:00 VDH → **VJ263 (16:55–18:30, SGN T1)**. **Coast (`kueste`):** Đồng Hới / Bảo Ninh + VJ263. **Direct (`direkt`):** Driver to THD → **VN1277 (14:00–16:05, SGN T3)**. Evening: **Ốc Oanh** (open till 03:00!) + *Saigon Saigon Rooftop* / *STIR* / *Pasteur Street* / *Acoustic Bar*. | **Free Night 3/5:** Saigon (*Fusion Suites* or D1/D3) |
| **Wed, 9.12.** | Sleep in → Coffee (*Cà Phê Vợt Cheo Leo* / *Maison Marou*) → Driver ~10:00 to **Bến Tre** (2–2.5h) → Craft village (*Nhơn Thạnh* mats or *Mỹ Lồng* rice paper) or late-afternoon kayak → Family dinner. | **Free Night 4/5:** Delta homestay (*Ba Danh* / *Coco Happy Farm* / *Mekong Home*) |
| **Thu, 10.12.** | Early 06:30 village walk/bike + breakfast → Driver ~10:00 to **Hồ Tràm** (~181 km, 3.5–4.5h) → Beachfront bungalow (*Ho Tram Beach Boutique*, confirm *Premier Ocean*) → **Hồ Tràm Beach Fish Market** or *Cây Dương*. | **Free Night 5/5:** Beach bungalow (*Hồ Tràm*) |
| **Fri, 11.12.** | Sunrise beach walk & breakfast → Driver to **Hoa Cau Homestay** (Xuân Đông, Đồng Nai; target **~11:00**, from 09:00 onward; exact pin from family). Evening: **Dạm Ngõ** family dinner. | **Hoa Cau Homestay** (Family-organized) |
| **Sat, 12.12.** | Ready at homestay **before 08:30** → *Mâm Quả* (6 red trays) & *Lễ Gia Tiên* → Feast **11:00–14:00** → Rest → Kolkata/Indian evening celebration at **Bên Đồi from 16:30**. | **Hoa Cau Homestay** |
| **Sun, 13.12.** | **Return flight 23:55** (exact departure airport & terminal open until ticket confirmed; Long Thành opens Dec 24, likely SGN T2). Optional *Megalithgrab Hàng Gòn* or *Chợ Lớn* **only with verified buffer** (watch HCMC–Long Thành expressway expansion jams). | Return flight |

---

## 3. Unified Route State Machine & Decision Logic

Use **one reactive state store** driving the map, numbered stops (`0`–`6`), day timeline, overnight counter, airport/terminal badge, train times, price subtotals, warnings, and checklists:

1. **Three Core Variants (Reuniting in Saigon):**
   - `karst` (**Karst & Höhle**, default): Night train → Đồng Hới → Phong Nha river boat (returns to `dock`) → `VDH` → `VJ263` (`SGN T1`).
   - `kueste` (**Stadt & Küste**): Night train → Đồng Hới / Bảo Ninh (removes inland cave legs) → `VDH` → `VJ263` (`SGN T1`).
   - `direkt` (**Direkt in den Süden**, Plan B): 2nd night Pù Luông → `THD` → `VN1277` (`SGN T3`). Skips rail, Đồng Hới, Phong Nha, and Stage 2 completely (Stage 2 must not look visited; stop numbers remain stable).
2. **Night Train Picker (`weg_04`):**
   - `SE19`: Departs Thanh Hóa **Mon, 7 Dec 23:03** → Arrives Đồng Hới **Tue, 8 Dec 05:16** (6h 13m).
   - `SE1`: Departs Thanh Hóa **Tue, 8 Dec 01:10** *(booking date = 8 Dec!)* → Arrives **07:21** (6h 11m).
   - Switching updates booking-date warning, morning schedule on Dec 8, and keeps free-night count strictly at **5**.
3. **Phong Nha Time Budget & Boat Calculator (Dec 8):**
   - Work backward from **15:00 at VDH** (75-min drive → leave dock by 13:45 without extra margin).
   - Party-size calculator (`1 ≤ n ≤ 12`, validate invalid input cleanly): `700,000 VND / n + 150,000 VND` per adult (`n = 1` → **850,000 VND**; `n = 4` → **325,000 VND** per person). Never double-count boat/entry at both `dock` and `cave`.
4. **Ten Interchangeable Stage Swaps (2 per Free Stage 1–5):**
   - Stage 1: **Mai Hịch** | **Vân Long** (boards rail at `Ga Ninh Bình`)
   - Stage 2: **Đồng Hới / Bảo Ninh** | **Huế / Thủy Biều** (requires `HUI` flight)
   - Stage 3: **Thảo Điền** | **Chợ Lớn & Hồ Thị Kỷ**
   - Stage 4: **An Bình** (Vĩnh Long) | **Cần Thơ / Cái Răng**
   - Stage 5: **Hồ Cốc & Bình Châu** | **Phước Hải & Long Hải**
   - **Rule:** Preview consequences (benefit, trade-off, overnight/transfer change) before applying. Applying replaces affected legs cleanly and supports one-click undo. If a combination creates an unverified gap (e.g., *Vân Long* + *Direktflug THD* or *Huế* without confirmed HUI flight), display the exact gap and mark it visibly provisional—never fabricate timetables or routes.
5. **History Separation:** Earlier *Tuy Hòa*, *Quy Nhơn*, *Nha Trang*, overnight sleeper-bus drafts, and *Cazo Tailor* live only in a compact **"Frühere Überlegungen / Archiv"** section—never in active routes.

---

## 4. Visual Design, Dual-Tier Map & Progressive Disclosure

### Aesthetic Direction
Editorial, warm cartographic atlas—never a noisy dashboard:
- **Palette:** Warm parchment background (`#FAF7F2`), deep ink text (`#1A1D21`), muted sage terrain, pale slate-blue water, **editorial crimson active route (`#C63232`) with light casing (`#FFF9EF`)**, dashed muted slate (`#516779`) for alternatives being compared, dotted teal (`#087875`) for Plan B comparison (turns red `#C63232` when activated).
- **Typography:** Crisp sans-serif stack with complete Vietnamese diacritic support (system UI + optional local/fallback font metrics), clean visual hierarchy, generous whitespace, minimum **44×44 CSS px** touch targets, high WCAG AA contrast, no emoji pins (use clean consistent inline SVG icons for car, train, plane, boat, bed, food, coffee/bar, culture, nature, tailor, warning).
- **Layout:**
  - **Desktop (≥ 1024px):** Dominant map (65–72% width) + sleek scrollable left itinerary/detail sidebar (360–420px) + clean floating top filter/search bar + compact bottom day-stepper ("Der Rote Faden: 3.–13. Dez").
  - **Mobile (360px–767px):** Edge-to-edge map + swipeable/button-controlled bottom sheet (collapsed / half / full) that leaves the selected pin visible above the sheet.

### Two-Tier Map Architecture (Offline-First + Opt-In Online Detail)
1. **Tier 1 – Default Cold-Start Offline Vector Map (Zero Network Requests):**
   - Inline simplified, projection-correct WGS84 vector geography directly inside `Vietnam.html`: recognizable Vietnam coastline, national borders, neighbouring Laos/Cambodia labels, major rivers (Red River, Mã, Nhật Lệ/Sơn, Perfume, Saigon, Mekong delta branches), major cities, scale bar, and crisp attribution.
   - Works 100% offline from `file://` in airplane mode with smooth pan, zoom (z4–z19), clustering, spiderfying of co-located points (`boutique` + `gecko`), and corridor context. At street zoom offline, visibly display an **"Umgebungsansicht (Offline)"** pill with one-click Google Maps links and optional online tile toggle.
2. **Tier 2 – Optional Online Detail Layer (Explicit User Toggle Only):**
   - Provide a clean **"Online-Karte laden (OSM / Voyager / Satellit)"** toggle. Only after user click does it request online map tiles underneath the exact same vector overlays and markers. If offline or blocked, fail gracefully without errors and keep Tier 1 intact.

### 4-Step Progressive Disclosure (3 Semantic Levels)
- **z4–7 (Land):** Only the red active route, numbered stage markers (`0`–`6`), Dec 6 weather decision badge at Pù Luông, and optional `Bắc / Trung / Nam` regional orientation badges. Group close southern stops (`3`–`6`) cleanly without losing numbers.
- **z8–10 (Region):** Stage anchors, transport hubs (`HAN`, `Ga Thanh Hóa`, `THD`, `Ga Đồng Hới`, `VDH`, `SGN`, `Ga Ninh Bình`, `HUI`), national parks/reserves, and alternative branches (only when comparing or filtered on).
- **z11–13 (Stadt / Tal):** Priority 1 POIs (confirmed *Golden Sun*, confirmed *Kingsford Tailor*, top food, key craft villages, top stays, active warnings) + numeric clusters for Priority 2–3 entries.
- **z14–19 (Straße / Dorf):** Individual venues, separated SGN terminals (`T1`, `T2`, `T3`), co-located pin selector (*Ho Tram Boutique* + *Gecko*), and supplemental hidden gems.
- **Null-Coordinate & Private Pin Rules:**
  - **100% Polyline Rendering:** Route legs whose endpoint has `xy: null` (e.g., `golden`, `dock`, `baoninh`, `anbinh`, `family`) MUST resolve visually to their `eltern_id` coordinates (dashed/schematic indicator labeled *„Verlauf schematisch“*) unless verified coordinates were added at build time.
  - **Private Wedding Pins (`family`, `bride`, `bendoi`):** Never invent house pins; keep them unpinned on the map, anchored regionally to `xuan` (`Thoại Hương`), and accessible inside Stage 6.
  - **Hanoi Anchor Override:** Render Hanoi’s regional stage marker at Hoàn Kiếm Lake (`[105.8525, 21.02889]`) rather than `[105.85, 21]`.
  - **Never drop null-coordinate public POIs:** Every public record without an exact pin must remain fully discoverable in its stage list, category filters, and global search, clearly labeled *„Adresse / Suchpin“* with a Google Maps search button.

---

## 5. Required Interactive Modules & Content Depth

1. **Synchronized Day ↔ Map ↔ Detail Navigation:** Clicking a day frames that day’s segment and opens its timeline/bed/appointments; clicking a stop or route leg selects the corresponding day. Closing a detail sheet returns cleanly to context without resetting route state. Always offer *„Gesamtroute“*, *„Nächster Termin / Reisetag“*, *„Suchen“*, *„Filter“*, and *„Zurück“*.
2. **Vietnam-Smart Global Search:** Searches all core + supplemental POIs, dishes, day labels, appointment titles, train/flight numbers (`SE19`, `SE1`, `VJ263`, `VN1277`), airport codes (`HAN`, `THD`, `VDH`, `HUI`, `SGN`), and aliases—folding case, whitespace, and accents including `Đ/đ → D/d`. Must pass queries: `Pu Luong`, `Dong Hoi`, `Saigon`, `Anprobe`, `89 Nguyen Huu Huan`, `SE19`, `VN1277`, `Banh xeo`, `Cheo Leo`, `Hang Gon`. Note if a hit sits on an inactive branch without auto-switching routes.
3. **Category Filter Chips (with live counts & reset):** `Essen & Kaffee`, `Nachtleben & Bars`, `Schlafen`, `Dörfer & Handwerk`, `Kultur & Geschichte`, `Natur & Strand`, `Verkehr`, `Termine`, `Geheimtipps / Ergänzungen`, `Alternativen`, `Merkliste`, `Warnungen & No-Gos`. Fixed appointments always stay visible in the timeline.
4. **Honest Weather & Alerts Drawer:**
   - Display the dated **Dec 3 snapshot** (`wetter_zeitgebunden`) **together with a clear verification warning** explaining that the scraped Dec 3 temperatures (29–38 °C) appear unusually high compared to typical December climatology (e.g., Hanoi ~15–22 °C, Pù Luông nights ~10–15 °C) and **must be re-checked live** via the included links (Windy / Met Office / AccuWeather / NCHMF) before packing and on **Dec 6 evening**.
   - Keep **Hang Dơi (Kho Mường Bat Cave)** safety suspension clearly separate from the **Phong Nha River Cave** water-level check.
   - Keep **The Beach House / Minh Trí** flagged honestly as a review-based accommodation caution (check recent photos/reviews before booking), and include our **Tourist-Trap Notes** (*Cồn Phụng*, *Bản Lác*, *Tạ Hiện*, *Phùng Hưng Train Street*) and **Expressway Expansion Note** (conditional on taking HCMC–Long Thành toward SGN on Dec 13).
5. **Praxis-, Kultur- & Hochzeits-Guide (Modal / Tab):**
   - Full `leseschluessel` (Vietnamese menu & signage glossary + polite phrases).
   - **Wedding Program & Etiquette:** *Dạm Ngõ*, *Mâm Quả* (6 trays, guest not assumed to be carrier), *Lễ Gia Tiên*, *Bên Đồi*, plus ***Tiền mừng* cash envelope guide** (1–2 Mio. VND or 50–100 EUR/USD in crisp bills).
   - **Survival Pack:** **TPBank / VPBank** 0-fee ATMs, **500k vs. 20k VND** blue-note trap, constant-speed street crossing, **<50 cc vs. 1968 Vienna IDP (A1/A)** scooter insurance rule, coffee & *Nhậu* etiquette (*„Một, hai, ba, dô!“*).
6. **Local Persistence & Portable Export/Import:** Save active branch, train selection, Sunday departure time, boat party size, favorites, checklist state, and optional custom notes (including private wedding pin / return airport entry) in `localStorage` with graceful fallback when blocked on `file://`, plus validated JSON export/import and deliberate reset. Zero telemetry, zero external API calls on load.

### 5.1 Optional Build-Time Verification (If Web Access Is Available)
If `agy` has web access at build time, verify exact coordinates for the top unlocated public records (`golden`, `kings`, `dock`, `baoninh`, `cheztam`, `balanh`, `suong`, `bamboo`, `stir`, `coco`, `mylong`, `cay`). Record source, date, and precision for any verified pin. Never fabricate coordinates, prices, or live availability. If offline during build, proceed cleanly using the embedded pack + `eltern_id` fallbacks.

---

## 6. Engineering & Security Guardrails

- **Single File (`Vietnam.html`):** Inline all CSS, JS, SVG icons, vector map geometry, and JSON data. Escape `</script>` sequences safely. Render dynamic strings via `textContent` / safe DOM builders (no unsafe `innerHTML` injection). Validate imported JSON and external URL schemes (`http:`, `https:`, `tel:`).
- **Coordinate Order:** All embedded `xy` pairs are WGS84 **`[longitude, latitude]`**. Convert once in a single adapter function. Never turn `null` into `[0, 0]`.
- **Accessibility:** Keyboard navigation, visible focus rings, `Escape` closes drawers/modals and restores focus, `prefers-reduced-motion`, 200% zoom resilience, safe-area insets on mobile, no hover-only critical controls.

---

## 7. Automated Acceptance Tests (Run Against Final `Vietnam.html`)

Test the actual generated `Vietnam.html` via real headless browser (Playwright) with **network completely blocked** from `file://` across **360×800**, **390×844**, landscape phone, tablet, and **1440×900** desktop, plus 200% zoom and keyboard navigation:

1. **Data Integrity:** All **128 core place IDs**, **40 core legs**, **3 Hanoi local legs**, **2 confirmed Kingsford appointments**, **10 stage swaps**, **15 weather snapshots**, **266 source references**, AND all **32 supplemental POIs + practical guide modules** survive ingestion and remain source-distinguishable.
2. **Cold Offline First Open:** Vietnam map renders recognizably with zero console errors and zero blocked network failures; active route is crimson red; no blocking modal; Vietnamese diacritics render cleanly.
3. **Kingsford Appointment Test:** Search `89 Nguyen Huu Huan` or `Anprobe` → shows one shop with both **Sat 5 Dec 10:00** & **Sun 6 Dec 10:00**; phone/WhatsApp/copy/Maps controls work safely; suit fabric checklist (Tropical Wool / half-lined) visible; no Friday fitting or 08:00 Sunday departure.
4. **Sunday Delay Test:** Change Sunday departure to `13:00` → Pù Luông arrival updates to `17:00–17:30` (before breaks), afternoon walk turns conditional/dropped, both appointments preserved across all 3 route variants.
5. **Train Midnight Test:** Toggle `SE19` ↔ `SE1` → departure date shifts `7.12.` ↔ `8.12.`, arrival shifts `05:16` ↔ `07:21`, free-night count remains `5`.
6. **Three Core Routes & 10 Swaps:** `karst` includes boat return before `VDH`; `kueste` removes inland cave legs; `direkt` removes rail/`VDH`/Stage 2 and adds 2nd mountain night + `THD` + `VN1277` + `SGN T3`. All 10 swaps preview, apply, undo cleanly, and flag incompatible gaps honestly.
7. **Boat Price Calculator:** `n = 1` → `850,000 VND`; `n = 4` → `325,000 VND` per person; invalid values (`0`, `13`, `-1`) handled safely; no double counting.
8. **Search, Filters, Clusters & Null Pins:** All required search queries succeed; overlapping pins (*Ho Tram Boutique* + *Gecko*) are individually selectable; null-coordinate public POIs open cleanly with Maps search link; private wedding locations stay unpinned; return airport stays unspecified until user enters it.
9. **Persistence & Offline:** Reload works with and without `localStorage`; JSON export/import restores state; online tile toggle fails gracefully offline.

---

## 8. Mandatory Independent Sub-Agent Review Loop (Target ≥ 9.0 / 10)

The builder agent **must not grade its own work**. After building and passing Section 7 tests, delegate evaluation to an **independent Reviewer Sub-Agent** (separate context, read-only access to `Vietnam.html`, this brief, screenshots across desktop & mobile, and test logs—never reveal prior scores or prompt for leniency).

### Reviewer Prompt
> Act as a demanding, independent travel-app QA engineer, cartographer, and UX reviewer. Test `Vietnam.html` offline as a first-time Vietnam traveller. Verify both Kingsford appointments, shift Sunday departure to 13:00, switch trains (`SE19`/`SE1`) and routes (`karst`/`kueste`/`direkt`), test stage swaps, check the Phong Nha boat calculator, verify weather disclaimers, inspect desktop (1440×900) and mobile (360×800, 390×844) screenshots for label collisions/overflow, test search/filters/glossaries, and verify privacy of wedding addresses. Report concrete defects with severity and exact fixes. Score each of the 7 dimensions as an integer `1–10` plus an independent overall integer verdict (`9` = excellent with only minor polish; `10` = exceptional). Mark untested paths as unverified. You may fail the build.

### Scoring Rubric & Release Gate

| Dimension | Weight | Key Criteria |
|---|---:|---|
| Travel accuracy & timing | 20% | Fixed appointments, Sunday delay calc, train midnight, 5 nights, honest weather/unconfirmed flags |
| Map & geographic integrity | 15% | Recognizable offline geography, crisp red route, zero broken polylines, semantic zoom, honest precision |
| Usability & navigation | 15% | Instant clarity, day↔map sync, route swaps, diacritic-folding search, effortless recovery |
| Visual design | 15% | Editorial typography, restraint, zero collisions/clipping, clean hierarchy |
| Content & usefulness | 15% | All 128 core + 32 supplemental entries, `Bestelltipp`, Wikipedia/sources, suit/wedding/survival guides |
| Mobile & accessibility | 10% | Touch targets ≥44px, bottom sheet usability, contrast, keyboard, 200% zoom |
| Reliability & performance | 10% | Cold offline `file://` startup, zero console errors, persistence/export, graceful online-tile fallback |

- **Pass Condition:** **Every single dimension ≥ 9/10**, weighted mean **≥ 9.0/10**, independent overall verdict **≥ 9/10**, all Section 7 tests pass, and **zero blockers or major defects**.
- **Iteration & Safeguard Rule:** Fix all defects from each review, rebuild, re-run full Playwright tests and fresh screenshots, and re-submit to a fresh Reviewer Sub-Agent pass. Repeat until passed, up to a **maximum of 6 review rounds** (if round 6 still has an 8/10 on a subjective polish dimension with zero blockers/majors, deliver the best candidate and explicitly report the remaining 8/10 gap rather than looping infinitely). If a true sub-agent or headless browser is unavailable in the environment, complete all build/static tests and label the delivery **„Unabhängige Prüfung ausstehend“**—never fabricate a passing review.
- **Delivery Output:** Deliver `Vietnam.html` (clean UI, zero QA panels inside the app) plus a concise summary table of review rounds, final 7 scores, weighted mean, tested viewports, offline test result, and any newly verified coordinates.

---

## 9. Programmatic Data Extraction & Supplemental Data Block

Use this Python snippet to load and validate both datasets before building `Vietnam.html`:

```python
from pathlib import Path
import json, hashlib

def extract_json(md_path: str, tag: str) -> tuple[dict, str]:
    md = Path(md_path).read_text(encoding="utf-8")
    start, stop = f"<!-- {tag}_BEGIN -->", f"<!-- {tag}_END -->"
    lines = md.split(start, 1)[1].split(stop, 1)[0].strip().splitlines()
    assert lines[0] == "```json" and lines[-1] == "```"
    raw = "\n".join(lines[1:-1])
    return json.loads(raw), hashlib.sha256(raw.encode("utf-8")).hexdigest()

core, core_hash = extract_json("Vietnam-Map-Prompt.md", "VIETNAM_DATA")
sup, _ = extract_json("Vietnam-Final-Prompt-AGY.md", "VIETNAM_SUPPLEMENTS")

assert len({p["id"] for p in core["orte"]}) == 128
assert len(core["wege"]) == 40 and len(core["termine"]) == 2
assert len(sup["zusatz_orte"]) == 32
print("Core SHA-256:", core_hash, "| Total POIs:", len(core["orte"]) + len(sup["zusatz_orte"]))
```

<!-- VIETNAM_SUPPLEMENTS_BEGIN -->
```json
{
  "version": "4.0-supplements",
  "herkunft_label": "Ergänzung Gemini-Recherche (separat gekennzeichnet)",
  "overrides": {
    "hanoi_display_xy": {
      "ort_id": "hanoi",
      "xy": [105.8525, 21.02889],
      "grund": "Der Rohanker [105.85, 21] liegt ~3,2 km südlich des Hoàn-Kiếm-Sees. Für die Kartenanzeige auf Hoàn Kiếm zentrieren."
    },
    "wetter_warnung": {
      "aktiv": true,
      "hinweis": "Achtung Plausibilitätscheck: Die am 03.12. abgerufenen Temperaturen (29–30 °C in Hanoi/Pù Luông, bis 38 °C in Đồng Nai) wirken für Anfang Dezember ungewöhnlich hoch (typisch Dezember: Hanoi 15–22 °C, Pù Luông nachts 8–15 °C, Süden 27–33 °C). Vor dem Packen und am 06.12. abends zwingend live über Windy / Apple Weather / verlinkte Dienste prüfen! Leichte Jacke/Pullover für Hanoi, Bergland und kalte Zug-Klimaanlage nicht weglassen."
    },
    "michelin_sterne_hinweis": {
      "ids": ["tamvi", "anan"],
      "text": "Tầm Vị (Hanoi) und Ănăn Saigon sind 1-Michelin-Stern-Restaurants: unbedingt vorab reservieren und höheres Budget einplanen."
    }
  },
  "praxis_guide": {
    "anzug_kingsford": {
      "geschaeft": "Kingsford Tailor, 89 Nguyễn Hữu Huân, Hoàn Kiếm, Hà Nội (+84 356 295 372)",
      "termine": ["Sa 05.12. 10:00 Stoffauswahl & Maßnehmen", "So 06.12. 10:00 Anprobe"],
      "stoff_empfehlung": "Unbedingt Tropical Wool (220–250 g/m²) oder Wolle-Leinen-Mix mit Halbfutter (Half-Lined) wählen — in Đồng Nai herrschen am 12.12. oft 30–34 °C bei hoher Luftfeuchtigkeit. Keine schwere europäische Kammgarnwolle aufschwatzen lassen.",
      "checkliste": [
        "Wollanteil und Stofffoto schriftlich festhalten",
        "Halbfutter (Half-Lined / Buggy-Lined) und leichte Konstruktion vereinbaren",
        "Gesamtpreis inkl. Express, Änderungen und Versand separat bestätigen",
        "Bei Versand nach Đồng Nai: Empfängername, vietnamesische Telefonnummer der Familie, Lieferfrist vor 11.12. und Trackingnummer klären"
      ]
    },
    "geld_und_atm": {
      "kostenlose_atms": "TPBank (lila Automaten) und VPBank erheben für ausländische Karten in der Regel 0 VND lokale Automatengebühr.",
      "geldschein_falle": "Vorsicht im Dunkeln und bei Taxifahrten: 500.000 VND (türkis-blau) und 20.000 VND (dunkelblau) sehen sich extrem ähnlich!",
      "bargeld": "Für Märkte, Garküchen, Boote und kleine Homestays immer ausreichend Bargeld in kleineren Scheinen dabeihaben."
    },
    "verkehr_und_roller": {
      "strasse_ueberqueren": "Niemals rennen, niemals abrupt stehenbleiben. Blickkontakt halten, langsam und mit konstanter Geschwindigkeit gehen — Rollerfahrer berechnen deine Bahnkurve und fahren hinter dir vorbei.",
      "roller_fuehrerschein": "Mopeds unter 50 cm³ (und gedrosselte E-Roller) sind ohne Führerschein erlaubt. Alle üblichen Mietroller (110–125 cm³) erfordern rechtlich den deutschen Internationalen Führerschein nach dem Wiener Abkommen von 1968 mit eingetragener Motorradklasse (A1/A); ohne ihn droht Verlust des Auslandskrankenversicherungsschutzes."
    },
    "hochzeit_knigge": {
      "geldgeschenk": "Tiền mừng: Üblich ist Bargeld in einem Hochzeitsumschlag (oft am Eingang erhältlich, Namen darauf schreiben). Richtwert für internationale Freunde: 1–2 Mio. VND (~35–75 €) oder 50–100 EUR/USD in makellosen, ungefalteten Scheinen.",
      "kleidung_ablauf": "11.12. Dạm Ngõ: Smart Casual (Hemd/Polo). 12.12. vor 08:30: im Anzug bereit; im Haus Schuhe ausziehen, am Ahnenaltar der Familie folgen. 12.12. ab 16:30 Bên Đồi: indisch/Kolkata-Abendfeier."
    },
    "kaffee_und_nhau": {
      "kaffee": "Cà phê đen đá (schwarz auf Eis), Cà phê sữa đá (mit süßer Kondensmilch & Eis), Bạc xỉu (viel Milch, wenig Kaffee), Cà phê trứng (Eierkaffee, Hanoi), Cà phê muối (Salzkaffee, Huế).",
      "trinkkultur": "Nhậu (gemeinsames Essen & Trinken): Nicht allein trinken, Glas mit Blickkontakt heben und „Một, hai, ba, dô!“ (1, 2, 3, Prost!) rufen — optional „100 %“ (auf Ex) oder „50 %“. Bier im Süden meist mit großem Eiswürfel (Đá)."
    },
    "touristenfallen_meiden": [
      {"ort": "Cồn Phụng (Phönix-Insel, Bến Tre)", "etappe": "BT", "grund": "Stark auf Bus-Tagestourismus aus Saigon ausgelegt; ländliches Nhơn Thạnh und Mỹ Lồng sind deutlich authentischer."},
      {"ort": "Bản Lác (Mai Châu)", "etappe": "ALT", "grund": "Viele Souvenirstände und Tagesgruppen; weiche auf Mai Hịch oder den Rand von Pom Coọng aus."},
      {"ort": "Tạ Hiện Beer Street (Hanoi)", "etappe": "HN", "grund": "Sehr laut und touristisch; für echtes Bia Hơi lieber Straßenecken rund um Đường Thành / Bát Đàn wählen."},
      {"ort": "Phùng Hưng Train Street (Hanoi)", "etappe": "HN", "grund": "Häufig polizeilich abgesperrt (nur über Café-Schlepper); authentischer Bahnübergang im Wohnviertel an Lê Duẩn / Khâm Thiên."}
    ]
  },
  "zusatz_orte": [
    {"id":"sup_01","xy":[105.8528,21.0314],"name":"Café Đinh (Versteckter Balkon-Eierkaffee)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Café","ebene":"Essen","prioritaet":1,"min_zoom":13,"adresse_oder_gebiet":"13 Đinh Tiên Hoàng, 2. Stock, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt, vor Ort per Adresse prüfen","reisezeit_und_dauer":"5.12. morgens oder nachmittags, 30 Min.","ortsnotiz":"Durch einen winzigen Taschenladen eine dunkle Steintreppe in den 2. Stock hochlaufen. Geführt von Nachfahren des Café-Giảng-Gründers — winziger Kolonialbalkon direkt über dem Hoàn-Kiếm-See.","bestelltipp":"Cà phê trứng (Eierkaffee) heiß oder eisgekühlt.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_02","xy":[105.855,21.0168],"name":"Phở Thìn 13 Lò Đúc","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"13 Lò Đúc, Hai Bà Trưng, Hà Nội","position_status":"Ungefährer Straßenpunkt, vor Ort per Adresse prüfen","reisezeit_und_dauer":"5.12. Frühstück oder Mittag","ortsnotiz":"Völlig anderer Phở-Stil als Bát Đàn: Das Rindfleisch wird zuerst scharf mit viel Knoblauch und Ingwer im Wok angebraten und kommt mit einem Berg Frühlingszwiebeln in die kräftige Brühe.","bestelltipp":"Phở tái lăn (einziges Gericht auf der Karte).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_03","xy":[105.8491,21.0324],"name":"Bún Chả 74 Hàng Quạt (Hinterhof)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":1,"min_zoom":13,"adresse_oder_gebiet":"74 Hàng Quạt (Hinterhof), Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt, gleiche Straße wie Golden Sun Hotel","reisezeit_und_dauer":"5.12. mittags (10:30–14:00)","ortsnotiz":"In derselben Gasse wie das Golden Sun Hotel! Holzkohlegrill direkt im engen Durchgang — lokaler und weniger touristisch als die bekannten großen Bún-Chả-Adressen.","bestelltipp":"Bún chả mit extra Nem cua bể (Krabben-Frühlingsrolle).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_04","xy":[105.848,21.0348],"name":"Bánh Cuốn Gia Truyền 14 Hàng Gà","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"14 Hàng Gà, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt, vor Ort per Adresse prüfen","reisezeit_und_dauer":"5.12. morgens oder mittags","ortsnotiz":"Hauchdünne, frisch über gespanntem Stoff dampfgegarte Reismehl-Crêpes gefüllt mit Schweinehack und Judasohr-Pilzen, getoppt mit Röstzwiebeln.","bestelltipp":"Bánh cuốn thịt oder mit Ei (trứng), dazu Chả quế (Zimt-Schweinewurst).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_05","xy":[105.8545,21.0338],"name":"Xôi Yến (Kult-Klebreis)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"35B Nguyễn Hữu Huân, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt, nahe Kingsford Tailor","reisezeit_und_dauer":"4.12. spät abends oder 5.12. morgens","ortsnotiz":"Gleich auf der Straße von Kingsford Tailor und Café Giảng. Herzhafter gelber Klebreis mit Mungobohnenpaste, Röstzwiebeln und geschmortem Fleisch — ideal für späten Hunger.","bestelltipp":"Xôi xéo thập cẩm (gemischt mit Huhn, Paté und geschmortem Ei).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_06","xy":[105.8465,21.0253],"name":"Hỏa-Lò-Gefängnis („Hanoi Hilton“)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Museum","ebene":"Kultur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"1 Hỏa Lò, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt, vor Ort per Adresse prüfen","reisezeit_und_dauer":"5.12., ca. 60–75 Min. mit Audioguide","ortsnotiz":"Ehemaliges französisches Kolonialgefängnis für vietnamesische Unabhängigkeitskämpfer, später US-Kriegsgefangenenlager. Kompakt, eindrücklich und zu Fuß ab Altstadt erreichbar.","bestelltipp":null,"wikipedia":"https://de.wikipedia.org/wiki/H%E1%BB%8Fa-L%C3%B2-Gef%C3%A4ngnis","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_07","xy":[105.849,21.0288],"name":"St.-Joseph-Kathedrale & Gasse Ấu Triệu","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Kultur","ebene":"Kultur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"40 Nhà Chung / Ấu Triệu, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"5.12. spätnachmittags, 30 Min.","ortsnotiz":"Neugotische Kathedrale von 1886 mitten in der Altstadt; direkt daneben in der Gasse Ấu Triệu sitzen abends hunderte Studenten auf Plastikhockern bei Zitronentee und Sonnenblumenkernen.","bestelltipp":"Trà chanh (eisgekühlter Zitronentee) und Hướng dương (Sonnenblumenkerne).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_08","xy":[105.8369,21.0479],"name":"Trấn-Quốc-Pagode am Westsee","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Kultur","ebene":"Kultur","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Thanh Niên, Tây Hồ, Hà Nội","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"5.12. kombinierbar mit Ngũ Xã, 30 Min.","ortsnotiz":"Älteste buddhistische Pagode Hanois (6. Jh.) auf einer schmalen Landzunge zwischen Westsee und Trúc-Bạch-See — liegt direkt auf dem Weg von Ngũ Xã.","bestelltipp":null,"wikipedia":"https://de.wikipedia.org/wiki/Tr%E1%BA%A5n-Qu%E1%BB%91c-Pagode","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_09","xy":[105.8488,21.0365],"name":"The Haflington (Museum-Speakeasy)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"94 Hàng Mã, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"5.12. abends","ortsnotiz":"Versteckte Cocktailbar über einer Gasse, gestaltet wie ein europäisches Naturkundemuseum mit großem Dinosaurierskelett über dem Tresen. Exzellente Drinks, entspanntes Publikum.","bestelltipp":"Signature Cocktail mit lokalen Gewürzen erfragen.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_10","xy":[105.8505,21.0308],"name":"Polite & Co (Klassische Speakeasy)","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"5B Bảo Khánh, Hoàn Kiếm, Hà Nội","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"5.12. abends","ortsnotiz":"Klassische, gediegene Speakeasy-Bar in Gehweite des Golden Sun Hotels.","bestelltipp":"Phở-inspirierter Cocktail oder klassischer Old Fashioned.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_11","xy":[105.8412,21.0215],"name":"Bahnübergang Lê Duẩn / Khâm Thiên","etappe":"HN","eltern_id":"hanoi","routenwahl":"Gemeinsam","kategorie":"Spaziergang","ebene":"Kultur","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Kreuzung Lê Duẩn / Khâm Thiên, Hà Nội","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"5.12., je nach Zugfahrplan","ortsnotiz":"Alltägliche, nicht-touristische Alternative zur oft abgesperrten Train Street an der Phùng Hưng — hier verläuft die Nord-Süd-Bahn mitten durch das echte Wohnviertel.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_12","xy":[105.189,20.438],"name":"Webdorf Bản Lặn (Indigo-Brokat)","etappe":"PU","eltern_id":"pulu","routenwahl":"Gemeinsam","kategorie":"Handwerk","ebene":"Kultur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"Bản Lặn, Pù Luông, Thanh Hóa","position_status":"Ungefährer Dorfpunkt, mit lokalem Guide erfragen","reisezeit_und_dauer":"7.12. vormittags als Trekking-Ziel ab Bản Đôn","ortsnotiz":"Abseits der Standardpfade weben Thái-Frauen hier noch auf traditionellen Holzwebstühlen und färben Stoffe mit Naturindigo.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_13","xy":null,"name":"Bambus-Floßfahrt am Suối Chàm","etappe":"PU","eltern_id":"pulu","routenwahl":"Gemeinsam","kategorie":"Natur","ebene":"Natur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"Suối Chàm, Chiềng Lau, Pù Luông","position_status":"Adresse/Name, mit Gastgeber vereinbaren","reisezeit_und_dauer":"7.12. vormittags, 60–90 Min. (kombinierbar mit Wasserrädern)","ortsnotiz":"Ruhige, lokal organisierte Fahrt auf handgebundenen Bambusflößen durch die stille Flussschleife zwischen Kalksteinhügeln.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_14","xy":null,"name":"Nem Chua Thanh Hóa (Zugproviant)","etappe":"TH","eltern_id":"thanh","routenwahl":"Nachtzugroute","kategorie":"Marktessen","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"Spezialitätenläden im Zentrum von Thanh Hóa (nahe Bahnhof)","position_status":"Regionaltypische Spezialität, Fahrer nach gutem Laden fragen","reisezeit_und_dauer":"7.12. abends vor Einstieg in SE19/SE1","ortsnotiz":"Die landesweit berühmteste Spezialität der Provinz: pikant fermentierte Schweinefleisch-Häppchen mit Knoblauch, Chili und Schwarte in grüne Bananenblätter gewickelt — idealer Snack fürs Schlafwagenabteil.","bestelltipp":"Ein Bündel frische Nem chua (nach Schärfegrad fragen).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_15","xy":null,"name":"Quán Cháo Canh Gia Bảo","etappe":"DH","eltern_id":"dong","routenwahl":"Nachtzugroute","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"8 Lý Thường Kiệt, Đồng Hới","position_status":"Adresse/Name, vor Ort prüfen","reisezeit_und_dauer":"8.12. morgens nach dem Zug","ortsnotiz":"Bewährte Alternative zu Sương Hồng für das klassische Quảng-Bình-Frühstück nach dem Nachtzug.","bestelltipp":"Cháo canh cá lóc mit knusprigen Ram (Frühlingsrollen).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_16","xy":[106.34,17.565],"name":"East Hill Phong Nha (Panorama im Bồng-Lai-Tal)","etappe":"PN","eltern_id":"phong","routenwahl":"Höhlenroute","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"Thôn Bồng Lai, Bố Trạch, Quảng Bình","position_status":"Ungefährer Talpunkt","reisezeit_und_dauer":"8.12. Mittagspause bei Bồng-Lai-Wahl","ortsnotiz":"Liegt auf einer kleinen Anhöhe mit weitem Rundblick über das grüne Tal und die Karstberge; Hängematten, kühle Getränke und gegrilltes Landhuhn — entspannte Alternative zum Pub With Cold Beer.","bestelltipp":"Gegrilltes Huhn mit Muối Cheo (grüne Basilikum-Limetten-Chili-Paste).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_17","xy":null,"name":"The Duck Stop (Bồng-Lai-Tal)","etappe":"PN","eltern_id":"phong","routenwahl":"Höhlenroute","kategorie":"Dorf","ebene":"Kultur","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Thôn Bồng Lai, Bố Trạch","position_status":"Adresse/Name","reisezeit_und_dauer":"8.12. nur bei eigener Bồng-Lai-Runde, 30–45 Min.","ortsnotiz":"Herzlich geführter, leicht skurriler Bauernhof einer jungen lokalen Familie — unterhaltsamer Einblick in den Humor und ländlichen Alltag im Tal.","bestelltipp":"Hausgemachter Bánh xèo auf dem Hof.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_18","xy":[106.25,17.535],"name":"Botanic Garden & Gió-Wasserfall","etappe":"PN","eltern_id":"phong","routenwahl":"Höhlenroute","kategorie":"Natur","ebene":"Natur","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Vườn Thực Vật Phong Nha, ĐT20","position_status":"Ungefährer Parkpunkt","reisezeit_und_dauer":"8.12. bei trockenem Wetter statt Höhle, ca. 1,5 Std.","ortsnotiz":"Kurzer, teils steiler Rundweg durch echten Primärdschungel zu einem 30 m hohen Wasserfall — sehr wenige Besucher, gute Vogel- und Insektenbeobachtung.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_19","xy":[106.7032,10.7705],"name":"14 Tôn Thất Đạm Apartment (Snuffbox & Mockingbird)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":1,"min_zoom":13,"adresse_oder_gebiet":"14 Tôn Thất Đạm, Bến Nghé, ehem. District 1, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. abends oder 9.12. morgens","ortsnotiz":"Rauer, dunkler und deutlich weniger touristisch als 42 Nguyễn Huệ: In diesem verwitterten Wohnblock aus den 1960ern verstecken sich die 1920er-Speakeasy Snuffbox, das Vintage-Café Mockingbird und kleine Independent-Studios.","bestelltipp":"Cocktail bei Snuffbox (abends) oder Kaffee bei Mockingbird.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_20","xy":[106.6795,10.7689],"name":"Cà Phê Vợt Cheo Leo (Holzkohle-Stofffilter seit 1938)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Café","ebene":"Essen","prioritaet":1,"min_zoom":13,"adresse_oder_gebiet":"109/36 Nguyễn Thiện Thuật, ehem. District 3, Saigon","position_status":"Ungefährer Gassenpunkt, genaue Hẻm-Nummer nutzen","reisezeit_und_dauer":"9.12. morgens vor Abfahrt ins Delta, 30 Min.","ortsnotiz":"Versteckt in einer engen Wohngasse brüht diese Familie seit 1938 Kaffee über Holzkohle im Tontopf durch ein feines Stoffnetz (Vợt). Echter Zeitkapsel-Geheimtipp fast ohne Touristen.","bestelltipp":"Cà phê sữa đá oder Bạc xỉu aus dem Tontopf.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_21","xy":[106.6975,10.7892],"name":"Bánh Mì Bảy Hổ","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"19 Huỳnh Khương Ninh, Đa Kao, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"9.12. oder 13.12. tagsüber","ortsnotiz":"Winziger Familienstand seit den 1930ern mit perfekt krossem Baguette, hausgemachter Paté und Schweinebauch.","bestelltipp":"Bánh mì thịt đặc biệt.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_22","xy":[106.6924,10.7712],"name":"Bánh Mì Huỳnh Hoa (Spät-Abend-Kult)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"26 Lê Thị Riêng, Bến Thành, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. spät abends (oft bis ~22:00/23:00)","ortsnotiz":"Berühmt für gigantisch belegte Baguettes (fast 500 g pro Stück) mit mehreren Schichten Paté, Butter und Aufschnitt — perfekter Snack nach einer späten Ankunft oder vor Bars.","bestelltipp":"1 Bánh mì teilen oder für den großen Hunger.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_23","xy":[106.6982,10.7785],"name":"Pasteur Street Brewing (Original Taproom)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"144 Pasteur (im Hinterhof), ehem. District 1, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. abends","ortsnotiz":"Pionier der vietnamesischen Craft-Beer-Szene, versteckt in einem schmalen Hof in D1.","bestelltipp":"Jasmine IPA oder Passion Fruit Wheat Ale.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_24","xy":[106.6908,10.7798],"name":"Acoustic Bar (Live-Rock/Pop mit Locals)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"6E1 Ngô Thời Nhiệm, ehem. District 3, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. ab ~21:00 Uhr","ortsnotiz":"Legendäre Live-Musik-Bar mit extrem starken vietnamesischen Rock- und Pop-Bands, dicht gedrängt voller Einheimischer — viel authentischer als Bùi Viện.","bestelltipp":"Rechtzeitig vor 21:00 Uhr da sein oder an der Bar stehen.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_25","xy":[106.7055,10.768],"name":"The Observatory (Electronic / Underground Club)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Bar","ebene":"Nachtleben","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Aktuellen Standort im Zentrum / D4 vorab prüfen","position_status":"Adresse/Standort vorab online prüfen","reisezeit_und_dauer":"8.12. spät (Spielplan Di prüfen)","ortsnotiz":"Saigons renommiertester Club für elektronische Musik (House/Techno) und internationale DJs.","bestelltipp":"Vorab prüfen, ob am Dienstagabend geöffnet.","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_26","xy":[106.6953,10.777],"name":"Wiedervereinigungspalast (1960er-Bunker)","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Museum","ebene":"Kultur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"135 Nam Kỳ Khởi Nghĩa, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"9.12. früh oder 13.12., ca. 60–90 Min.","ortsnotiz":"Perfekt erhaltene 1960er-Jahre-Architektur-Zeitkapsel — besonders faszinierend ist der unterirdische Kommandobunker mit alten Funkgeräten und Kartenräumen.","bestelltipp":null,"wikipedia":"https://de.wikipedia.org/wiki/Wiedervereinigungspalast","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_27","xy":[106.6999,10.7798],"name":"Hauptpostamt & Buchstraße Nguyễn Văn Bình","etappe":"SG","eltern_id":"saigon","routenwahl":"Gemeinsam","kategorie":"Spaziergang","ebene":"Kultur","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"2 Công Xã Paris / Đường Sách Nguyễn Văn Bình, Saigon","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"9.12. morgens vor Abfahrt ins Delta, 30–45 Min.","ortsnotiz":"Historisches gelbes Hauptpostamt (1891) direkt neben einer schattigen, autofreien Bücher- und Kaffee-Allee — idealer ruhiger Start in den Mittwochmorgen.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_28","xy":[106.095,10.22],"name":"Ziegelöfen von Mang Thít (Lò Gạch)","etappe":"ALT","eltern_id":"anbinh","routenwahl":"Alternative: An Bình","kategorie":"Handwerk","ebene":"Kultur","prioritaet":2,"min_zoom":12,"adresse_oder_gebiet":"Mang Thít, entlang des Cổ-Chiên-Flusses, Vĩnh Long","position_status":"Ungefährer Gebietsanker","reisezeit_und_dauer":"9./10.12. in der An-Bình-Variante","ortsnotiz":"Das „Königreich der roten Ziegel“: Hunderte bienenkorbförmige Backstein-Brennöfen stehen wie kleine Burgen direkt am Flussufer — extrem fotogen und kaum besucht.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_29","xy":[107.428,10.465],"name":"Hamptons Pier Hồ Tràm","etappe":"HT","eltern_id":"hotram","routenwahl":"Gemeinsam","kategorie":"Spaziergang","ebene":"Natur","prioritaet":3,"min_zoom":15,"adresse_oder_gebiet":"Hồ Tràm, Phước Thuận, Xuyên Mộc","position_status":"Ungefährer Küstenpunkt","reisezeit_und_dauer":"10.12. zum Sonnenuntergang, 20–30 Min.","ortsnotiz":"270 m langer Steg hinaus ins Südchinesische Meer — netter kurzer Spaziergang in der Abendbrise.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_30","xy":[107.265,10.405],"name":"Minh-Đạm-Berg (Felsenhöhlen & Küstenblick)","etappe":"HT","eltern_id":"phuochai","routenwahl":"Alternative Strandbasis westlich von Hồ Tràm","kategorie":"Natur","ebene":"Natur","prioritaet":3,"min_zoom":14,"adresse_oder_gebiet":"Núi Minh Đạm, zwischen Long Hải und Phước Hải","position_status":"Ungefährer Bergpunkt","reisezeit_und_dauer":"10.12. bei Phước-Hải-Variante, 60–90 Min.","ortsnotiz":"Bewaldeter Granitberg direkt hinter dem Fischerdorf Phước Hải mit historischen Widerstandshöhlen und weitem Blick über Küste und Rundboote.","bestelltipp":null,"herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_31","xy":[107.5735,16.4735],"name":"Cà Phê Muối 142 Đặng Thái Thân (Original Salzkaffee)","etappe":"ALT","eltern_id":"citadel","routenwahl":"Alternative: Huế","kategorie":"Café","ebene":"Essen","prioritaet":1,"min_zoom":13,"adresse_oder_gebiet":"142 Đặng Thái Thân, Huế","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. in der Huế-Variante, 25 Min.","ortsnotiz":"Gilt als Geburtsort des vietnamesischen Salzkaffees — leicht gesalzene, cremige Milch über starkem Filterkaffee (süß-salzig-bitter).","bestelltipp":"Cà phê muối đá (geeist).","herkunft":"Ergänzung Gemini-Recherche"},
    {"id":"sup_32","xy":[107.599,16.4785],"name":"Cơm Hến Hoa Đông (Flussinsel Cồn Hến)","etappe":"ALT","eltern_id":"citadel","routenwahl":"Alternative: Huế","kategorie":"Restaurant","ebene":"Essen","prioritaet":2,"min_zoom":14,"adresse_oder_gebiet":"64 Kiệt 7 Ưng Bình, Cồn Hến, Huế","position_status":"Ungefährer Straßenpunkt","reisezeit_und_dauer":"8.12. in der Huế-Variante","ortsnotiz":"Versteckt auf einer grünen Flussinsel im Parfümfluss: winzige Flussmuscheln auf Reis mit Kräutern, Erdnüssen, knuspriger Schweineschwarte und heißer Muschelbrühe.","bestelltipp":"Cơm hến oder Bún hến.","herkunft":"Ergänzung Gemini-Recherche"}
  ]
}
```
<!-- VIETNAM_SUPPLEMENTS_END -->