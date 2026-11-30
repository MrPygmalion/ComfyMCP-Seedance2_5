# Comfy Cloud MCP + Seedance 2.5 — AI Cinematic Workflow

**No spaghetti node graphs. No `$4,000` local GPU. No Higgsfield subscription required.**

This repository accompanies the **MrPygmalion** tutorial **[`Comfy Cloud MCP + Seedance 2.5: AI Cinematic Workflow`](https://www.youtube.com/watch?v=Z4l9Y6lVNLw)**. Instead of dragging 40 ComfyUI nodes by hand, you drop one portable Agent Skill (**[`SKILL.md`](./SKILL.md)**) into **Antigravity CLI (`agy`)**, **Claude Code**, or **Cursor**, and let your AI agent orchestrate **Seedream 5.5** + **Seedance 2.5 Draft** + open-source **SeedVR2 7B Sharp (`1080p`)** end-to-end over the official **Comfy Cloud MCP** server.

All 5 reference sheets and both pre-wired ComfyUI workflow templates are included so you can **clone this repo, optionally customize any character, prop, location, or beat, and run the job yourself** — with your own rendered `480p` draft and `1080p` final `.mp4` landing directly in the project root for instant playback.

---

## Quick Start (Follow Along With the Video)

### 1. Create a Comfy Cloud Account & Grab Your API Key
- Sign up for Comfy Cloud here: **[Comfy Cloud Pricing](https://comfy.org/pricing?via=mrpygmalion)** *(Affiliate disclosure: using this link supports MrPygmalion at no extra cost to you.)*
- Open Comfy's Developer Platform (**[platform.comfy.org/profile/api-keys](https://platform.comfy.org/profile/api-keys)**) and generate your **`COMFY_API_KEY`**.
- **Plan & Cost Breakdown (`10-Second` `1080p` Default):** Partner Nodes (`Seedream 5.5` + `Seedance 2.5`) and programmatic Comfy Cloud API/MCP access require a paid Comfy Cloud plan starting at **Standard (`$20/month` or `$16/mo` yearly — `~4,200 credits/month`)**:
  - **Mode A — Run Demo using this repo's sheets as-is (`~389 credits` / `~$1.85` for full `1080p`):** Upload the included sheets (`0 credits`), render your **`10-second` `480p` Draft** (`~311 cr` / `$1.48`), and upscale to crisp **`1080p` via open-source `SeedVR2 7B Sharp`** (`~77 cr` / `$0.37`) — **`~10–11` full `1080p` scenes/month on Standard** *(vs. `~$9.50` per clip for native ByteDance `1080p`)*.
  - **Mode B — Remix (swap any detail or build an all-new scene from scratch, `~407–448 credits` / `~$1.93–$2.12` for full `1080p`):** Add `~18 credits` (`~$0.08`) per targeted `Seedream 5.5` edit to swap a character, outfit, prop, setting, or beat — or generate 4 new sheets (`~42 cr`) + 1 storyboard (`~18 cr`) + `10s` `480p` Draft (`~311 cr`) + **`1080p` `SeedVR2 7B Sharp`** (`~77 cr`) for **`~9` all-new `1080p` scenes/month on Standard**.

### 2. Connect the Official Comfy Cloud MCP Server (`https://cloud.comfy.org/mcp`)
- **Claude Code:**
  ```bash
  claude mcp add --transport http comfy-cloud https://cloud.comfy.org/mcp
  ```
- **Cursor / Windsurf / Generic `mcp.json`:**
  ```json
  {
    "mcpServers": {
      "comfy-cloud": {
        "transport": "http",
        "url": "https://cloud.comfy.org/mcp",
        "headers": {
          "X-API-Key": "YOUR_COMFY_API_KEY"
        }
      }
    }
  }
  ```

### 3. Run [`SKILL.md`](./SKILL.md) in Your CLI Agent
1. Clone this repository and pass `@SKILL.md` to your CLI agent (or drop `SKILL.md` into your agent's skills folder).
2. On Turn 1, the agent verifies your Comfy Cloud MCP connection and lets you pick:
   - **Mode A — Run Demo (Fastest / As-Is):** Use the included starter sheets in `characters/`, `props/`, `setting/`, and `storyboard/` untouched and render your own `480p` draft + `1080p` final directly into the project root (or any folder you choose).
   - **Mode B — Remix (100% Conversational — Tweak or Build From Scratch):** Talk to the agent in plain English to tweak or swap any character, prop, setting, or storyboard beat while reusing untouched sheets — or pitch a brand-new story and let the agent guide you through building every asset from scratch (no manual YAML editing required, though power users can still edit `User Variables` in [`SKILL.md`](./SKILL.md) directly).
3. The agent drafts every `Key: Value` prompt, JSON payload, and live credit quote, and waits for your explicit **`confirm`** before spending a single credit.

---

## Repository & Output Layout

The repo ships all 5 example sheets and both scrubbed workflow templates. No pre-rendered `.mp4` files are checked into Git — when you run the workflow yourself, your rendered `480p` draft and `1080p` final `.mp4` land directly in the project root for easy access:

```text
ComfyMCP-Seedance2_5/
  README.md                                             # You are here
  SKILL.md                                              # Portable Agent Skill for Comfy Cloud MCP
  characters/
    anais_seedream55_4panel_charsheet.png               # Character 1 (4-panel turnaround)
    pursuer_seedream55_4panel_charsheet.png             # Character 2 (4-panel turnaround)
  props/
    glock19_seedream55_4panel_propsheet.png             # Hero prop (4-panel orthographic/3/4)
  setting/
    alley_seedream55_4panel_setsheet.png                # Empty 180-degree location turnaround
  storyboard/
    storyboard_4panel.png                               # 4-panel camera-locked storyboard
  workflows/
    seedance25_draft_5ref_workflow.json                 # Step 3: 5-ref Seedance 2.5 Draft (480p)
    seedvr2_7b_sharp_1080p_upscale_workflow.json        # Step 4: Locked SeedVR2 7B Sharp (1080p)
  # Your own rendered outputs land right here at the project root when you run the job:
  #   scene_draft_480p.mp4                              # Generated in Step 3
  #   scene_final_1080p.mp4                             # Generated in Step 4 (SeedVR2 7B Sharp)
```

---

## The 4 Consistency Pillars + Storyboard (Included Reference Sheets)

To stop characters, weapons, and backgrounds from drifting across cuts, **Step 1** generates four cheap `Seedream 5.5` sheets (`~$0.05–$0.08` each) before **Step 2** locks all four into a 180-degree-accurate 4-panel storyboard:

| Character 1 (`characters/`) | Character 2 (`characters/`) |
|---|---|
| ![Anais Character Sheet](./characters/anais_seedream55_4panel_charsheet.png) | ![Pursuer Character Sheet](./characters/pursuer_seedream55_4panel_charsheet.png) |

| Hero Prop (`props/`) | Empty Set Sheet (`setting/`) |
|---|---|
| ![Glock 19 Prop Sheet](./props/glock19_seedream55_4panel_propsheet.png) | ![Dark Alley Set Sheet](./setting/alley_seedream55_4panel_setsheet.png) |

### 4-Panel Action Storyboard (`storyboard/`)
![4-Panel Action Storyboard](./storyboard/storyboard_4panel.png)

---

## Seedance 2.5 Tiers + Open-Source `1080p` Upscale Path

| Model / Path | Supported Resolutions | Typical Cost (`10s`) | Best Use |
|---|---|---|---|
| **`Seedance 2.5 Draft` + `SeedVR2 7B Sharp`** *(Headline)* | **`480p` → `1080p`** | **`~$1.85`** (`$1.48` + `$0.37`) | Best everyday `1080p` pipeline — keeps exact Draft motion + native audio at **~28× lower upscale cost** than native `1080p` API. |
| **`Seedance 2.5 Draft`** *(Preview)* | **`480p` only** | **`~$1.48`** | Same core 2.5 physics/choreography brain; outputs a `draft_task_id` valid for 7 days. |
| **`Seedance 2.5 Flash`** | **`480p`, `720p` only** | **`~$2.18`** (`720p`) | Faster standalone tier (capped at `720p`). |
| **`Seedance 2.5`** *(Full / `DraftToFinal`)* | **`480p`, `720p`, `1080p`, `4k`** | **`~$9.50`** (`1080p`) / **`~$15.23`** (`4K`) | Native ByteDance final render for hero big-screen `4K` shots. |

---

## Key DevEx Gotchas Solved Inside This Repo

1. **`widgets_values_named` Priority Trap:** Newer ComfyUI save-format workflows store both a positional `widgets_values` array and a **`widgets_values_named`** dictionary on every node. Comfy Cloud's server-side save-to-API converter gives `widgets_values_named` priority — editing only `widgets_values` silently runs stale inputs. `SKILL.md` enforces updating **both** fields and auditing the compiled API graph (`include_workflow: true`) before spending credits.
2. **Stock `SeedVR2` Template Traps (Already Fixed in `workflows/seedvr2_7b_sharp_1080p_upscale_workflow.json`):** Comfy's default `utility_seedvr2_video_upscale` template clips videos to 4 seconds via an `ImageFromBatch` (`96`-frame) node and uses `batch_size: 5`, `temporal_overlap: 0`, `color_correction: "lab"` inside a hidden subgraph (causing temporal "AI fuzz" in motion). Our shipped flat workflow removes `ImageFromBatch` and locks **`seedvr2_ema_7b_sharp_fp16.safetensors`**, **`batch_size: 41`**, **`temporal_overlap: 4`**, **`uniform_batch_size: true`**, **`prepend_frames: 4`**, and **`color_correction: "wavelet"`**.

---

## Actual Comfy Cloud Billing Receipt (Full Demo R&D Session)

Pulled directly from Comfy Cloud's `get_billing_activity` ledger (`~211 credits = $1.00 USD`):

| Stage | Model | Runs | Credits | USD |
|---|---|---|---|---|
| Pre-Production Sheets & Storyboard Iterations | `Seedream 5.5` | 12 images | `179.83` | `$0.85` |
| Draft Action Videos (`12s` v1 + `10s` v2, `480p`, Audio) | `Seedance 2.5 Draft` | 2 videos | `684.98` | `$3.25` |
| Open-Source `1080p` GPU Upscale (`rtx_pro_6000`) | `SeedVR2 7B Sharp` | 1 video | `77.21` | `$0.37` |
| **Total R&D Session Spend** | | **15 jobs** | **`942.02`** | **`$4.47`** |

*(A clean single-pass run using the repo's included sheets costs **`~$1.85`** for a full `10s` `1080p` audio-synced scene, or **`~$2.12`** when generating all 5 sheets from scratch.)*

---

## Links & Disclosure
- **Workflow Hub & Guides:** [mrpygmalion.onrender.com](https://mrpygmalion.onrender.com)
- **YouTube Walkthrough:** [Comfy Cloud MCP + Seedance 2.5: AI Cinematic Workflow (`@MrPygmalion`)](https://www.youtube.com/watch?v=Z4l9Y6lVNLw)
- **FTC Disclosure:** Links to Comfy Cloud in this repository and accompanying videos may be affiliate links, meaning MrPygmalion may earn a commission on qualifying signups at no additional cost to you.
