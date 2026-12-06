# Threshold of the Splat — Full Production Studio

![Status](https://img.shields.io/badge/Status-Active%20Development-d8b477?style=flat-square)
![Runtime](https://img.shields.io/badge/Target%20Runtime-02%3A00%20(8%20Shots)-ee7844?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Single--File%20Local--First-75d6a6?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages%20%7C%20Google%20Sites%20%7C%20Bolt.new-91b5ff?style=flat-square)

**One traveler. Two worlds. A threshold between them.**

**Threshold of the Splat — Full Production Studio** is a single-file, zero-dependency film production workspace built to manage a continuous two-minute spatial VFX journey: from luminous travertine **Heaven** to magma-fissured basalt **Hell**, physically anchored at both ends by a **14-second live-action plate**.

Designed to run offline in any browser, live via **GitHub Pages**, on **Bolt.new**, or embedded directly inside **Google Sites**.

### Project Links
- **GitHub Repository:** https://github.com/mja2001/Threshold-of-the-Splat
- **Bolt.new Workspace:** https://bolt.new/p/73491995
- **Live Studio (GitHub Pages):** https://mja2001.github.io/Threshold-of-the-Splat/

---

## Workspace Modules

The studio is organized into seven synchronized views inside a single self-contained `index.html` file:

1. **Overview (`Dashboard`)** — Real-time completion metrics, approved shot counter, 8-item critical source asset checklist, and quick links to external Google Drive and project URLs.
2. **Storyboard & Shot Tracker** — Full 8-shot sequence breakdown with live status selectors (`Not started`, `In progress`, `Generated`, `Review`, `Approved`), per-shot QC progress badges, and one-click CSV shot list export.
3. **FLUX Prompt Workstation** — Scene-by-scene creative prompts paired with a persistent **Continuity Lock**, **Global Negative Prompt**, iframe-safe clipboard copy, default prompt restore, and a manual **Generation Record** log (model, output URL/ID, seed/take notes).
4. **Assets Library** — Browser-local reference media vault supporting images, video, audio, and production files. Images under 350 KB persist in `localStorage`; larger clips and audio remain available for the active session.
5. **Two-Minute Timeline** — Visual 120-second chapter map and live **Editorial Milestones** table that dynamically tracks progress from source acquisition through final conform.
6. **Continuity & QC** — Per-shot 6-point approval checklist, global continuity rules, and documented risk reviews for plate-matched generative VFX.
7. **Project Settings** — Editable title, logline, target runtime, production notes, shared source links, and full workspace reset.

> **Important Scope Note:** This studio is strictly local-first. It does **not** connect to any external FLUX API and does not fabricate or synthesize source plates, Gaussian Splats, or generative renders.

---

## Sequence Breakdown (02:00 Runtime)

| Shot | Timecode | Title | Camera Move | Beat Summary |
| :--- | :--- | :--- | :--- | :--- |
| **01** | `00:00–00:15` | **The Journey Begins** | Wide establishing | The traveler stands at the threshold of luminous travertine architecture in soft gold light. |
| **02** | `00:15–00:30` | **Enter the Realm** | Slow forward track | The traveler moves deeper into the radiant travertine colonnade. |
| **03** | `00:30–00:45` | **The Shift Begins** | Medium / transition | Hairline fractures appear in the marble; tiny stone particles begin to lift. |
| **04** | `00:45–01:00` | **The World Melts** | Wide continuous move | Travertine fractures and transforms into dark basalt with glowing molten fissures. |
| **05** | `01:00–01:15` | **Descent** | Tracking shot | The traveler continues along a darkening basalt stone path toward a volcanic landscape. |
| **06** | `01:15–01:30` | **The Gates of Hell** | Wide reveal | A monumental basalt gateway rises ahead, lit by magma seams, smoke, and embers. |
| **07** | `01:30–01:45` | **The Final Transformation** | Close-up | Warm volcanic light reveals the traveler's restrained reaction as ash drifts past. |
| **08** | `01:45–02:00` | **The New World** | Wide final resolve | The traveler reaches the final dark basalt world and resolves back onto the ending plate. |

---

## Production Pipeline & Editorial Milestones

```text
[14s Live-Action Plate] + [Gaussian Splat Export] + [Locked Camera / RGB / Depth / Edge Passes]
                                          │
                                          ▼
                      ┌───────────────────────────────────────┐
                      │   FLUX Prompt Workstation (Shots 1-8) │
                      │   Prompt + Continuity Lock + Negative │
                      └───────────────────────────────────────┘
                                          │
                                          ▼
                      ┌───────────────────────────────────────┐
                      │     Continuity & QC Verification      │
                      │  (6 Shot Checks + 6 Global Rules)     │
                      └───────────────────────────────────────┘
                                          │
                                          ▼
                      [Final 02:00 Conform, Sound & Delivery]
```

| Stage | Milestone | Core Deliverable |
| :--- | :--- | :--- |
| **01** | Source acquisition | 14s plate, Gaussian Splat scene, locked camera metadata, synchronized control passes |
| **02** | Look development | Approved actor references and Heaven / Hell lighting keyframes |
| **03** | Shot generation | Eight scene generations, logged seeds/models, and selected takes |
| **04** | Compositing & continuity | Plate integration, transitions, grounded contact shadows, cleanup |
| **05** | Final editorial | Two-minute conform anchored to opening/ending plate, audio, grade, delivery |

---

## Critical Source Assets Checklist

Track receipt of all 8 foundational deliverables directly on the Overview dashboard:

- [ ] Original 14-second live-action plate
- [ ] Gaussian Splat scene / project export
- [ ] Locked camera path / camera metadata
- [ ] Synchronized RGB pass
- [ ] Synchronized depth pass
- [ ] Structural edge pass
- [ ] Approved actor reference frames
- [ ] Audio / music / ambience

---

## FLUX Prompting & Continuity Framework

Every shot combines its scene-specific creative prompt with two studio-wide guardrails when copied from the **FLUX Prompt Workstation**:

### Default Continuity Lock
> Same single traveler as reference plate; preserve face, hair, body proportions, wardrobe silhouette and movement. Match source camera path, lens perspective, horizon, actor scale and ground plane. Photoreal cinematic VFX, stable architecture, consistent parallax and realistic contact shadows.

### Default Global Negative Prompt
> `face morphing, extra limbs, duplicate actor, floating feet, sliding shadows, camera shake, horizon drift, geometry boiling, flickering textures, inconsistent architecture, random cuts, text, watermark, logo`

### Per-Shot QC Checklist (6 Points)
1. Actor identity, face, and wardrobe remain consistent.
2. Camera path, horizon, lens perspective, and scale remain stable.
3. Feet stay grounded; original contact shadows are retained.
4. No face morphing, duplicate actor, or extra limbs.
5. No texture flicker, geometry boiling, or temporal shimmer.
6. Transformation reads as one continuous spatial journey.

### Global Continuity Rules & Tracked Risks
- **Tracked Risks:** Actor identity drift, camera/perspective drift, ground contact failure, Gaussian Splat geometry instability, and Heaven-to-Hell transformation discontinuity.
- **Global Rules:** Locked single actor identity, coherent camera trajectory and ground plane, intentional warm-to-volcanic lighting and architectural progression, and strict opening/ending plate conform.

---

## Getting Started & Deployment

### 1. Run Locally
No build tools, package managers, or backend servers are required:

```bash
git clone [https://github.com/mja2001/Threshold-of-the-Splat.git](https://github.com/mja2001/Threshold-of-the-Splat.git)
cd Threshold-of-the-Splat
```

Open `index.html` directly in any modern browser.

### 2. Deploy via GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Choose `main` and `/ (root)`, then click **Save**.
4. Your studio goes live at `https://mja2001.github.io/Threshold-of-the-Splat/`.

### 3. Embed in Google Sites
- **Recommended (Live URL):** In Google Sites, open **Pages → + → Full page embed → Add embed → By URL** and paste `https://mja2001.github.io/Threshold-of-the-Splat/`.
- **Direct HTML Embed:** Open **Pages → + → Full page embed → Add embed → Embed code** and paste the complete contents of `index.html`.
- Click **Insert** and **Publish**.

---

## Team Sync & Data Exports

Because `localStorage` is scoped to each user's browser (and automatically falls back to **Session only** mode if a browser blocks third-party iframe storage inside Google Sites):

1. Add your shared **Google Drive project folder** URL under **Project settings**.
2. Click **Export JSON** in the top navigation bar to save `threshold-of-the-splat-project.json` to the shared Drive folder.
3. Collaborators click **Import** to restore all shot statuses, edited prompts, generation logs, QC checkboxes, links, and embedded thumbnail previews.

### Supported Export Formats
- **Project Backup (`.json`):** Full portable workspace state for cross-device and team handoff.
- **Shot List (`.csv`):** Spreadsheet-ready table of all 8 shots, timecodes, camera moves, descriptions, and statuses.
- **Production Report (`.txt`):** Clean plain-text status summary of approved shots, source links, and production notes.

---

## Repository Structure

```text
Threshold-of-the-Splat/
├── index.html      # Complete single-file Production Studio (HTML, CSS, JS)
└── README.md       # Project documentation, pipeline, and deployment guide
```

---

## Tech Stack

- **Core:** Vanilla HTML5, CSS3 (CSS Grid, Flexbox, responsive breakpoints), ES6+ JavaScript
- **Persistence:** `localStorage` (`tos_full_v2`) with graceful sandboxed-iframe fallback
- **Utilities:** Clipboard API + `execCommand` iframe fallback, Blob-based client-side CSV/JSON/TXT exports, FileReader local previews

---

## Author

**Alayham Almajali** — [@mja2001](https://github.com/mja2001)
