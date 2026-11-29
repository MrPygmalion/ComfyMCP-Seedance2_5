---
name: comfy-seedance-cinema
description: End-to-end AI cinematic workflow over Comfy Cloud MCP using Seedream 5.5 (4-Pillar consistency sheets & 180-degree storyboard), Seedance 2.5 Draft (5-reference 480p video + audio), and locked SeedVR2 7B Sharp (1080p GPU upscale) with live credit quotes and confirm guardrails.
---

# Comfy Cloud MCP + Seedance 2.5 — AI Cinematic Workflow (`SKILL.md`)
By **MrPygmalion** | Zero local GPU required. Runs end-to-end with any AI agent via the official **Comfy Cloud MCP** server (`https://cloud.comfy.org/mcp`) using **Seedream 5.5** (4-Pillar Asset Sheets + 4-Panel Storyboard), **Seedance 2.5 Draft** (5-Reference `480p` Video + Native Audio), and open-source **SeedVR2 7B Sharp** (`1080p` GPU Upscale).

## Agent Workflow Setup (Run FIRST Before Explaining or Executing Anything)

Execute these setup checks immediately on Turn 1 before drafting any generation step:

1. **Verify Comfy Cloud MCP Connection:**
   Call `get_server_info` on the `comfy-cloud` MCP server to verify the workspace is connected and authenticated.
   - **If NOT connected:** Halt immediately and walk the user through connecting the official remote Comfy Cloud MCP server (`https://cloud.comfy.org/mcp`):
     - **Step A — Get a Comfy Cloud API Key:** Sign in at Comfy's Developer Platform (`https://platform.comfy.org/profile/api-keys`) -> **Profile -> API Keys** -> click **+ New** to generate and copy your `COMFY_API_KEY`.
     - **Step B — Add `comfy-cloud` to Your MCP Client:**
       - **Claude Code:**
         ```bash
         claude mcp add --transport http comfy-cloud https://cloud.comfy.org/mcp
         ```
         *(Complete browser OAuth when prompted, or export `COMFY_API_KEY` in your shell profile.)*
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
     - **Step C — Restart your agent** so `comfy-cloud` tools load, then re-run this prompt.
2. **Choose Workflow Mode & Confirm Output Folder (`PROJECT_DIR`):**
   Inspect the current repo folders (`characters/`, `props/`, `setting/`, `storyboard/`, `workflows/`) and ask the user:
   - **Output folder (`PROJECT_DIR`):** Ask where generated videos should be saved — defaulting to `.` (the cloned repository root) so rendered `.mp4` files land cleanly at the top level, or any custom folder path the user prefers.
   - **Workflow Mode:**
     - **Mode A — Run Demo (As-Is / Fastest):** Uses the 5 starter sheets already inside `characters/`, `props/`, `setting/`, and `storyboard/` strictly as-is (`0 credits` to upload via `upload_file`). Skip **Step 1** and **Step 2** completely and jump straight to **Step 3** (`480p` Draft) and **Step 4** (`1080p` SeedVR2 7B Sharp), saving rendered videos directly to `PROJECT_DIR` (default: project root).
     - **Mode B — Remix (100% Conversational — Tweak Example Assets or Build From Scratch):** Never require the user to edit YAML by hand. Ask in plain English whether they want to **(1) Tweak / swap details in the example scene** or **(2) Build a brand-new scene from scratch** *(if they already manually edited the `User Variables` block below, honor their edits directly)*:
       - **B1 — Tweak / Swap Details in the Example Scene:** Ask in plain English what they want changed (`Character 1`, `Character 2`, `Hero Prop`, `Setting`, `Storyboard / Beats`, or local reference photos to upload — e.g., *"change Anais's jacket to red leather"*, *"swap the alley for a snowy Tokyo street"*, *"replace the prop"*).
         - For **detail edits** on an existing starter sheet, upload that starter PNG via `upload_file` and pass it into **Step 1** (`partner_generate`) as an in-place edit reference so pose, framing, and untouched details stay locked.
         - For **full swaps** of an element, generate a fresh sheet in the corresponding **Step 1** sub-step.
         - Reuse every untouched starter sheet strictly as-is (`0 credits`), update **Step 2** (`storyboard_4panel.png`) whenever any visual element or beat changed, then proceed to **Step 3** and **Step 4**.
       - **B2 — Brand-New Scene From Scratch (Conversational Creative Brief):** If `User Variables` still holds the default Anais alley preset, **do NOT run Steps 1–4 with defaults**. Instead, guide the user through a short, friendly plain-text **Creative Brief Interview** (1–2 conversational turns — or let the user pitch a 2-sentence story idea and draft the structured brief for their approval) covering the exact inputs this 5-reference pipeline needs:
         1. **Format & Look:** `ASPECT_RATIO` (`16:9` or `9:16`), `DURATION_SECONDS` (`4–15s`, default `10s`), visual `STYLE`, and `LIGHTING_TARGET`.
         2. **Characters:** `CHARACTER_1` and `CHARACTER_2` (plain-English descriptions and/or any local photo paths they want to upload via `upload_file`).
         3. **Hero Prop:** `HERO_PROP` (the key featured or handled object in the scene).
         4. **Setting / Location:** `SET_LOCATION` — specifically define **both opposite ends** of the space (`End_A_Behind_Camera_Entry` and `End_B_Opposite_180_Reverse`) so camera cuts never morph the background.
         5. **Story Beats & Audio:** The 4 sequential `SCENE_BEATS` (anchored to `End_A` / `End_B`) plus `AUDIO_DESIGN` (ambience, foley, SFX).
         - Present the completed Creative Brief summary for a quick user thumbs-up, confirm whether to keep `PROJECT_DIR` as `.` or use a clean subfolder (e.g., `./scene_02` so the repo's starter sheets stay untouched), ensure the 5 clean asset subdirectories exist, and guide the user through **Steps 1 → 4**:
       ```text
       PROJECT_DIR/
         characters/                 # char1_charsheet.png, char2_charsheet.png
         props/                      # prop_sheet.png
         setting/                    # set_sheet.png
         storyboard/                 # storyboard_4panel.png
         workflows/                  # seedance25_draft_5ref_workflow.json, seedvr2_7b_sharp_1080p_upscale_workflow.json
         scene_draft_480p.mp4        # Generated by viewer in Step 3 (saved at project root for easy access)
         scene_final_1080p.mp4       # Generated by viewer in Step 4 (saved at project root for easy access)
       ```
   - Confirm workspace connection + chosen mode/folder in 2 lines, then proceed directly to the first active step.

## Configuration: User Variables & Mandatory Guardrails

### User Variables (Default Example Preset — Optional Direct Edit)

*(In **Mode B — Remix**, you do NOT need to edit this block manually — just talk to your agent in plain English and it will fill or override these values in conversation. Power users may still edit this YAML directly before running.)*

```yaml
PROJECT_DIR: "."             # "." uses the cloned repo root (so rendered .mp4 videos land right at root); use "./scene_02" to start a separate project
CLIENT_OS: "darwin"          # "darwin" (macOS), "linux", or "windows"
ASPECT_RATIO: "16:9"         # "16:9" (YouTube) or "9:16" (Shorts/TikTok)
DURATION_SECONDS: 10         # Never exceed 15 seconds per shot (4-15 recommended; 10s default)
LIGHTING_TARGET: "5.0 / 10 brightness (-1.5 EV underexposed low-key night cinematography, deep shadows, no bright overhead streetlights)"
STYLE: "Photorealistic live-action action-thriller cinematography, 35mm anamorphic lens, shallow depth of field, natural film grain"

CHARACTER_1:
  Name: "Anais"
  Local_Ref_Paths: []        # Optional: 1-3 local PNG/JPG face or turnaround images to upload via upload_file; leave empty to use existing sheet or text-to-sheet
  Brief: "Woman in a matte-white quilted winter puffer jacket, charcoal turtleneck, dark winter pants, and black lace-up boots"

CHARACTER_2:
  Name: "Pursuer"
  Local_Ref_Paths: []
  Brief: "Caucasian male with short stubble wearing a dark ribbed knit beanie with a black pullover hoodie hood pulled up over his head, dark cargo jeans, and black boots"

HERO_PROP:
  Name: "Glock 19 Gen 5"
  Brief: "Matte-black Glock 19 Gen 5 compact 9mm semi-automatic pistol (squared steel slide, front/rear serrations, black polymer grip, white-dot front sight, U-notch rear sight, realistic compact hand scale)"

SET_LOCATION:
  Name: "Dark Brick City Alley"
  End_A_Behind_Camera_Entry: "Narrow wet brick alley opening back onto a wider dim misty city cross-street with faint traffic lights, dark iron fire escape on right wall, matte-black dumpster tucked on left wall"
  End_B_Opposite_180_Reverse: "Dead-end of the exact same narrow wet brick alley receding into deep shadow, black metal drainpipes on brick wall, recessed doorway with a single tiny dim distant wall sconce"

SCENE_BEATS:
  Beat_1_Camera_A: "0.0s - 3.0s: Medium-wide front tracking shot looking back toward End_A (street entrance); CHARACTER_1 walks calmly deeper into the alley looking innocent and unaware while CHARACTER_2 turns off the street behind her with hands buried inside his front hoodie pocket"
  Beat_2_Camera_A: "3.0s - 5.5s: Push-in and rack focus past CHARACTER_1's soft-focus foreground onto CHARACTER_2 closing the distance behind her with violent intent and hands deep inside his hoodie pocket"
  Beat_3_Camera_A: "5.5s - 7.2s: Still on Camera A looking toward End_A; CHARACTER_1 stops on a dime and makes a single clean 180-degree pivot to her left (NO 360-degree spin — her back/left shoulder turns toward camera to face CHARACTER_2) while smoothly drawing HERO_PROP"
  Beat_4_Camera_B_Reverse: "7.2s - 10.0s: Hard 180-degree reverse cut to Camera B with End_B (dead-end alley) behind CHARACTER_1; tight waist-up medium close-up at strictly 1x real-time normal speed (NO slow motion) as CHARACTER_1 locks a two-handed tactical stance aimed 15-20 degrees slightly off-center past the left side of the lens and fires three rapid real-time rounds with crisp muzzle flashes"

AUDIO_DESIGN: "Quiet night alley ambience, distinct wet footsteps accelerating behind, quick jacket rustle and metallic draw, three punchy rapid real-time 9mm gunshots echoing off brick walls, tiny brass casing clinks; no background music"
```

### Mandatory Spend, Prompt & Quality Guardrails

Follow these rules on EVERY step without exception:

1. **Always Draft & Confirm Before Spending:** Before any `partner_generate`, `submit_workflow`, or `run_saved_workflow` spend, show:
   - A clean **`Key: Value`** readable prompt (no rambling paragraphs), AND
   - The exact JSON input object or workflow overrides that will be executed.
   Wait for the user to reply **`confirm`** before spending any credits.
2. **Always Show Live Credit Quotes:** Never execute a paid video node without first showing the exact Comfy Cloud spend quote (or estimated GPU credits for open-source GPU nodes).
3. **Visual Audit Every Sheet:** Download every generated image into its designated `PROJECT_DIR` subfolder and visually inspect all 4 panels (identity consistency, clothing, realistic prop scale, zero unwanted text/watermarks, and 180-degree spatial continuity) before advancing.
4. **In-Place Iteration Saves Credits:** If 3 of 4 panels are solid and only 1 panel or 1 prop needs adjustment, pass the previous `prompt_id` (or uploaded local sheet) + target reference into `partner_generate` to edit ONLY that panel/prop in place (`~$0.06–$0.09`).
5. **Draft First, Upscale Second:** Always validate motion, pacing, and audio in **`Seedance 2.5 Draft` (`480p`, `~$1.48`)** first (`DURATION_SECONDS <= 15`) before upscaling to **`1080p` via `SeedVR2 7B Sharp` (`~$0.37`)** or native `4K`.

## Step 1: Generate or Remix the 4 Consistency Sheets (`Seedream 5.5`)

*(Skip Step 1 entirely in Mode A — Run Demo. In Mode B — Remix, skip any sub-step whose starter sheet in `characters/`, `props/`, or `setting/` the user chose to keep as-is.)*

Call `partner_generate` on `comfy-cloud` with:
- `client_os`: from `CLIENT_OS`
- `type`: `"image"`
- `model`: `"byteplus/images-generations"`
- `params`: `{ "model": "seedream 5.5", "size": "2048x2048", "response_format": "url", "watermark": false }` *(use `"2560x1440"` for Step 1.4)*
- `wait_for_output`: `true` *(if the inline wait window times out, poll `wait_for_job`, call `get_output`, download into the exact subfolder below, and visually inspect)*

Execute one sub-step at a time (draft -> `confirm` -> download -> visual audit). For any sub-step where the user is tweaking details on an existing starter sheet in **Mode B1**, upload that existing starter sheet via `upload_file` and attach it in `medias` (`role: "image"`) so identity/layout stays locked while only the requested change is applied.

- **1.1 — Character 1 4-Panel Sheet (`PROJECT_DIR/characters/char1_charsheet.png`, `2048x2048`):**
  - If `CHARACTER_1.Local_Ref_Paths` is non-empty (or tweaking the repo's starter sheet), upload via `upload_file` and attach in `medias` (`role: "image"`).
  - 2x2 neutral warm-grey studio grid (`Text: None`):
    - `Top-Left`: Extreme close-up front headshot
    - `Top-Right`: Extreme close-up back-of-head shot
    - `Bottom-Left`: Full-body front standing pose cropped cleanly at the neck/chin (wardrobe lock)
    - `Bottom-Right`: Full-body rear standing pose cropped cleanly at the neck
- **1.2 — Character 2 4-Panel Sheet (`PROJECT_DIR/characters/char2_charsheet.png`, `2048x2048`):**
  - If `CHARACTER_2.Local_Ref_Paths` is non-empty (or tweaking the repo's starter sheet), upload via `upload_file` and attach in `medias` (`role: "image"`).
  - Same 2x2 studio grid schema matching `CHARACTER_2.Brief` (`Text: None`).
- **1.3 — Hero Prop 4-Panel Turnaround Sheet (`PROJECT_DIR/props/prop_sheet.png`, `2048x2048`):**
  - If tweaking the repo's starter prop sheet, upload it via `upload_file` and attach in `medias` (`role: "image"`).
  - 2x2 neutral warm-grey studio product grid (`Text: None`) matching `HERO_PROP.Brief`:
    - `Top-Left`: Crisp orthographic left profile
    - `Top-Right`: Crisp orthographic right profile
    - `Bottom-Left`: Front three-quarter isometric angle
    - `Bottom-Right`: Rear three-quarter angle
- **1.4 — Empty Set / Location 4-Panel Sheet (`PROJECT_DIR/setting/set_sheet.png`, `2560x1440`):**
  - If tweaking the repo's starter set sheet (e.g., weather, lighting, or architectural changes), upload it via `upload_file` and attach in `medias` (`role: "image"`).
  - **CRITICAL: Zero people / zero characters in the set sheet** so video models never clone ghost silhouettes.
  - 2x2 architectural turnaround matching `LIGHTING_TARGET` (`Text: None`):
    - `Top-Left`: Eye-level view of `End_B_Opposite_180_Reverse`
    - `Top-Right`: Exact 180-degree reverse eye-level view of `End_A_Behind_Camera_Entry`
    - `Bottom-Left`: Elevated wide establishing shot showing both ends' layout
    - `Bottom-Right`: Low ground-level texture & lighting detail

## Step 2: Generate or Remix the 4-Panel Action Storyboard (`Seedream 5.5`, 4 Sheets Attached)

*(Skip Step 2 in Mode A — Run Demo, or in Mode B — Remix if the user kept the included `storyboard/storyboard_4panel.png` as-is.)*

- **2.1 — Draft & Generate Storyboard (`PROJECT_DIR/storyboard/storyboard_4panel.png`, `2560x1440`):**
  Call `partner_generate` (`seedream 5.5`, `size: "2560x1440"`) passing all 4 Step 1 sheets in `medias` (using `prompt_id` for freshly generated sheets or `upload_file` hashes for reused local PNGs):
  - `image_1`: Character 1 Sheet (`1.1`)
  - `image_2`: Character 2 Sheet (`1.2`)
  - `image_3`: Hero Prop Sheet (`1.3` — explicitly enforce **accurate real-world compact hand scale, NOT oversized**)
  - `image_4`: Empty Set Sheet (`1.4`)

  **Mandatory 180-Degree Blocking & Set-Continuity Rule (Prevents 360° Spins, Mid-Beat Jump Cuts & Background Morphing):**
  - Any consecutive panels sharing **Camera A** (e.g., `Top-Left` Beat 1, `Top-Right` Beat 2, and `Bottom-Left` Beat 3 in the default 3+1 structure) MUST stay anchored to `End_A` (`image_4` Top-Right) as **one continuous unbroken shot** — preserve identical left/right architecture, lighting, and landmark positions across those panels so the video model never swaps walls or teleports background props mid-shot.
  - Whenever a character turns, pivots, or interacts with `HERO_PROP` on Camera A, keep screen direction spatially consistent with the previous panel (never rotate a character backwards relative to the other character or break the 180-degree axis).
  - On any **180-degree reverse cut to Camera B** (e.g., `Bottom-Right` Beat 4), explicitly anchor the background to `End_B` (`image_4` Top-Left) so the video model renders the verified opposite side of the set instead of hallucinating a new location.

- **2.2 — Download & Visual Audit:**
  Save to `PROJECT_DIR/storyboard/storyboard_4panel.png` and audit all 4 panels. If 1–2 panels need fixes (prop scale, tighter framing, missing background landmark), run an in-place surgical edit passing the storyboard `prompt_id` + only the needed reference sheet(s) before proceeding to Step 3.

## Step 3: Run the 5-Reference `Seedance 2.5 Draft` Video (`480p`)

Use the pre-wired workflow template shipped at **`workflows/seedance25_draft_5ref_workflow.json`** (do not rebuild from scratch):

- **3.1 — Stage All 5 Sheets into Comfy Cloud Input Storage:**
  - For any sheet generated during this session, call `use_previous_output(prompt_id, output_index: 0)`.
  - For any starter sheet reused from local disk (`characters/`, `props/`, `setting/`, `storyboard/`), upload it via `upload_file(file_path, client_os)`.
  - Collect the 5 Comfy Cloud input filenames (`img1`..`img5`: Character 1, Character 2, Hero Prop, Set Sheet, 4-Panel Storyboard).
- **3.2 — Populate the Local Workflow Template (`workflows/seedance25_draft_5ref_workflow.json`):**
  Clone `workflows/seedance25_draft_5ref_workflow.json` to a working copy (e.g., `PROJECT_DIR/workflows/active_seedance25_draft_workflow.json`) and inject:
  - Node `795` (`LoadImage 1`): `img1` (replaces `REPLACE_WITH_CHAR1_SHEET_IMAGE.png`)
  - Node `788` (`LoadImage 2`): `img2` (replaces `REPLACE_WITH_CHAR2_SHEET_IMAGE.png`)
  - Node `796` (`LoadImage 3`): `img3` (replaces `REPLACE_WITH_PROP_SHEET_IMAGE.png`)
  - Node `797` (`LoadImage 4`): `img4` (replaces `REPLACE_WITH_SET_SHEET_IMAGE.png`)
  - Node `798` (`LoadImage 5`): `img5` (replaces `REPLACE_WITH_STORYBOARD_IMAGE.png`)
  - Node `789` (`ByteDance2ReferenceNodeV2`):
    - `model`: `"Seedance 2.5 Draft"`
    - `model.resolution`: `"480p"`
    - `model.ratio`: `ASPECT_RATIO` *(explicit `"16:9"` or `"9:16"` — never `"adaptive"` if the storyboard is square)*
    - `model.duration`: `DURATION_SECONDS`
    - `model.generate_audio`: `true`
    - `model.task_type`: `"reference"`
    - `model.prompt`: Structured `Key: Value` prompt derived from the active `User Variables` / Creative Brief, using an explicit **Single-Take Shot Grouping Rule** — wrap consecutive same-camera beats into **`Shot 1 (ONE Single Unbroken Continuous Camera A Take, ZERO Cuts / ZERO Set or Prop Swaps)`** *(e.g., `0.0s - 7.2s` covering Beats 1–3 in the default 10s scene)* so the model never treats a beat timestamp boundary as a jump cut, and declare each intentional camera cut explicitly *(e.g., **ONLY ONE hard cut in the entire clip** at `Shot 2: 7.2s - 10.0s — 180-Degree Reverse Cut to Camera B` anchored to `End_B`)*. Also include explicit `Strictly 1x normal real-time playback speed (NO slow motion, NO speed ramping)`, `full-frame continuous video (never render a 2x2 split-screen)`, 180-degree reverse cut geography, and `Audio:` design.
- **3.3 — CRITICAL DEVEX GUARDRAIL (`widgets_values_named`):**
  - Comfy Cloud's server-side save-to-API converter gives **`widgets_values_named` priority over `widgets_values`**.
  - **You MUST update BOTH `widgets_values` AND `widgets_values_named`** on all 5 `LoadImage` nodes, `ByteDance2ReferenceNodeV2`, and `SaveVideo`, and verify zero `REPLACE_WITH_*` placeholders remain before uploading.
- **3.4 — Upload & `$0.00` Dry-Run Spend Quote:**
  Upload via `save_workflow(workflow_path, client_os, name)` and run the returned credential-free `PUT` command. Then call `run_saved_workflow(workflow_id, include_workflow: true)` **WITHOUT `confirm: true`** to fetch the exact Comfy Cloud credit quote. Present the credit quote + Comfy Cloud Canvas URL (`https://cloud.comfy.org/#<workflow_id>`) and wait for **`confirm`**.
- **3.5 — Execute, Verify Compiled Graph & Download to Project Root:**
  On `confirm`, call `run_saved_workflow(workflow_id, include_workflow: true, confirm: true)`. Immediately inspect the returned `Converted API workflow` to verify all 5 image filenames, `model.duration`, `model.ratio`, and `model.prompt` converted cleanly (if any placeholder or stale input leaked through, call `cancel_job` immediately!). Poll `wait_for_job(prompt_id, max_wait_seconds: 150)` (re-calling if `timed_out: true`) -> call `get_output` -> save:
  - Draft video directly to **`PROJECT_DIR/scene_draft_480p.mp4`** *(project root for easy playback)*
  - Draft task ID to `PROJECT_DIR/workflows/draft_task_id.txt`

## Step 4: Review Your Draft, `1080p` Open-Source Upscale & Exact Cost Receipt

### Seedance 2.5 Tiers & Upscale Path Reference

| Path / Tier | Supported Resolutions | Typical Cost (`10s`) | Purpose |
|---|---|---|---|
| **`Seedance 2.5 Draft` + `SeedVR2 7B Sharp`** | **`480p` → `1080p`** | **`~$1.85`** (`$1.48` + `$0.37`) | **Recommended headline path** — exact Draft motion + audio upscaled to crisp `1080p` on Comfy Cloud GPU (~28× cheaper upscale than native `1080p` API). |
| **`Seedance 2.5 Draft`** | **`480p` only** | **`~$1.48`** | Cheapest preview pass; outputs a `draft_task_id` valid for 7 days. |
| **`Seedance 2.5 Flash`** | **`480p`, `720p` only** | **`~$2.18`** (`720p`) | Faster standalone tier (cannot render `1080p` or `4k`). |
| **`Seedance 2.5`** *(Full / `DraftToFinal`)* | **`480p`, `720p`, `1080p`, `4k`** | **`~$9.50`** (`1080p`) / **`~$15.23`** (`4K`) | Native ByteDance regeneration for hero `4K` shots. |

- **4.1 — Draft Satisfaction Check:**
  Ask the user to watch **`PROJECT_DIR/scene_draft_480p.mp4`** with sound on and confirm whether they are satisfied with the motion, blocking, and audio (or want to iterate on the prompt/storyboard first).
- **4.2 — 100% CLI Final Render Upgrade (Zero Browser UI Needed):**
  Once the user approves their `480p` draft, ask which final upgrade path they want (always state the expected cost and wait for **`confirm`** before running):
  - **Option A (Recommended) — Open-Source `1080p` Upscale via Locked `SeedVR2 7B Sharp` (`~77 credits` / `~$0.37`):**
    Preserves the *exact* approved `480p` draft motion and native audio at crisp `1920x1080` using the flat, pre-tuned workflow shipped at **`workflows/seedvr2_7b_sharp_1080p_upscale_workflow.json`** (`seedvr2_ema_7b_sharp_fp16.safetensors`, `batch_size: 41`, `temporal_overlap: 4`, `uniform_batch_size: true`, `prepend_frames: 4`, `color_correction: "wavelet"`, zero 96-frame truncation):
    1. Stage the Step 3 video via `use_previous_output(draft_prompt_id, output_index: 0)` (or `upload_file` on `PROJECT_DIR/scene_draft_480p.mp4`) to get its Comfy Cloud `.mp4` filename.
    2. Clone `workflows/seedvr2_7b_sharp_1080p_upscale_workflow.json` to `PROJECT_DIR/workflows/active_seedvr2_upscale_workflow.json` and replace `REPLACE_WITH_DRAFT_480P_VIDEO.mp4` in **BOTH `widgets_values` AND `widgets_values_named`** on Node `18` (`LoadVideo`).
    3. Upload via `save_workflow(workflow_path, client_os, name)` -> wait for user **`confirm`** -> execute via `run_saved_workflow(workflow_id, include_workflow: true)`.
    4. **Timeout Guardrail:** A 10-second `1080p` GPU upscale takes ~4–5 minutes (`~280s` on `rtx_pro_6000`). Always poll `wait_for_job(prompt_id, max_wait_seconds: 150)` and re-call if `timed_out: true` so MCP clients do not hit a 3-minute tool timeout.
    5. Call `get_output` and download the finished `1080p` video directly to **`PROJECT_DIR/scene_final_1080p.mp4`** *(project root)*.
  - **Option B — Native ByteDance `DraftToFinal` (`1080p` `~$9.50` or `4k` `~$15.23`):**
    Preserves the *exact* approved `480p` draft performance (valid for 7 days). Submit a clean 2-node API workflow via `submit_workflow` *(use alphanumeric node IDs like `draft_to_final` and `save_video`)*:
    - Node `draft_to_final`: `ByteDance2DraftToFinalVideoNode` (`draft_task_id`: value from `PROJECT_DIR/workflows/draft_task_id.txt`, `resolution`: `"1080p"` or `"4k"`, `watermark`: `false`)
    - Node `save_video`: `SaveVideo` (`video`: `["draft_to_final", 0]`, `filename_prefix`: `"video/final_render"`, `format`: `"auto"`, `codec`: `"auto"`)
    First call without `confirm: true` for the exact quote -> wait for `confirm` -> poll `wait_for_job(max_wait_seconds: 150)` -> download final `.mp4` to **`PROJECT_DIR/scene_final_1080p.mp4`** (or **`PROJECT_DIR/scene_final_4k.mp4`**).
  - **Option C — Lower-Cost `720p` Standalone (`Seedance 2.5 Flash` or `Seedance 2.5`):**
    Clone `PROJECT_DIR/workflows/active_seedance25_draft_workflow.json`, update BOTH `widgets_values` AND `widgets_values_named` on `ByteDance2ReferenceNodeV2` to `model: "Seedance 2.5 Flash"` (or `"Seedance 2.5"`) and `model.resolution: "720p"`, upload via `save_workflow`, dry-run for the exact quote, wait for `confirm`, and download to **`PROJECT_DIR/scene_final_720p.mp4`** *(note: generates a fresh take at `720p` rather than locking the `480p` draft motion)*.
  - **Option D — Keep `480p` Draft Only:** Skip upscale and proceed straight to `4.3`.
- **4.3 — Billing Receipt & Final Handoff:**
  1. Call **`get_billing_activity`** on `comfy-cloud` and collect `credits_used` for every completed `prompt_id` from this session.
  2. Print a clean **Per-Job Cost Breakdown Table** (`Model`, `Credits`, `USD` at `~211 credits = $1.00 USD`), with subtotals for `Seedream 5.5` sheets, `Seedance 2.5 Draft` video renders, and `SeedVR2 7B Sharp` GPU upscales, plus the grand total.
  3. List all saved local file paths under `PROJECT_DIR` (highlighting `scene_draft_480p.mp4` and `scene_final_1080p.mp4` right at the project root) plus the reopenable Comfy Cloud Canvas URLs (`https://cloud.comfy.org/#<workflow_id>`).
