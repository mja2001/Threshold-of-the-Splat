# Threshold of the Splat — Full Production Studio

A single-file, zero-dependency production workspace for managing **Threshold of the Splat**—a continuous two-minute spatial journey from luminous travertine Heaven to magma-fissured basalt Hell, physically anchored at both ends by a 14-second live-action plate.

Built as a local-first web application designed to run standalone, via **GitHub Pages**, or embedded directly inside **Google Sites**.

- **Repository:** `https://github.com/mja2001/Threshold-of-the-Splat`
- **Live Studio (GitHub Pages):** `https://mja2001.github.io/Threshold-of-the-Splat/` *(after enabling GitHub Pages)*

---

## Features

- **Production Overview:** Live completion metrics, shot approval progress, an 8-item critical source asset tracker (plate, Gaussian Splat export, camera metadata, synchronized RGB/depth/edge passes, actor refs, audio), and quick links to external Drive/project folders.
- **Storyboard & Shot Tracker:** Manages all 8 planned sequences with live status controls (`Not started`, `In progress`, `Generated`, `Review`, `Approved`), per-shot QC progress badges, and one-click CSV shot list export.
- **FLUX Prompt Workstation:** Scene-specific prompt editor with a persistent **Continuity Lock**, **Global Negative Prompt**, one-click clipboard copy (iframe-safe fallback included), default prompt restore, and a manual **Generation Record** log for tracking models, seeds, takes, and output links.
- **Assets Library:** Browser-local reference vault for images, video, audio, and production files. Reference images under 350 KB persist in browser storage; larger media files remain available for the active session.
- **Two-Minute Timeline:** Visual chapter map and editorial milestone table that updates automatically as shot statuses, source assets, and QC checks progress.
- **Continuity & QC:** Per-shot 6-point approval checklist, global continuity rules, and documented risk checks for plate-matched generative VFX (actor identity drift, perspective drift, ground contact failure, splat geometry instability, transformation discontinuity).
- **Portable Project Sync & Reporting:** Full workspace **Import / Export JSON**, CSV shot list export, and plain-text **Production Report** generation.

> **Note:** This workspace is strictly local-first. It does not connect to or invoke any external FLUX API and does not fabricate generated media.

---

## Sequence Breakdown (02:00 Runtime)

| Shot | Timecode | Title | Camera | Beat Summary |
| :--- | :--- | :--- | :--- | :--- |
| **01** | `00:00–00:15` | The Journey Begins | Wide establishing | The traveler stands at the threshold of luminous travertine architecture in soft gold light. |
| **02** | `00:15–00:30` | Enter the Realm | Slow forward track | The traveler moves deeper into the radiant travertine colonnade. |
| **03** | `00:30–00:45` | The Shift Begins | Medium / transition | Hairline fractures appear in the marble; stone particles begin to lift. |
| **04** | `00:45–01:00` | The World Melts | Wide continuous move | Travertine fractures and transforms into dark basalt with glowing molten fissures. |
| **05** | `01:00–01:15` | Descent | Tracking shot | The traveler continues across a darkening basalt pathway toward a volcanic landscape. |
| **06** | `01:15–01:30` | The Gates of Hell | Wide reveal | A monumental basalt gateway rises ahead, lit by magma seams and smoke. |
| **07** | `01:30–01:45` | The Final Transformation | Close-up | Volcanic light reveals the traveler's reaction as ash and embers drift past. |
| **08** | `01:45–02:00` | The New World | Wide final resolve | The traveler reaches the final basalt landscape, resolving back onto the ending plate. |

---

## Quick Start

### Run Locally
Clone the repository and open `index.html` directly in any modern browser—no build step or server required:

```bash
git clone [https://github.com/mja2001/Threshold-of-the-Splat.git](https://github.com/mja2001/Threshold-of-the-Splat.git)
cd Threshold-of-the-Splat
To push it straight from your terminal alongside `index.html`:

```bash
git add README.md
git commit -m "Add README documentation"
git push origin main
