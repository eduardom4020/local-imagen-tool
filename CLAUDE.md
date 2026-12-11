# CLAUDE.md: working on local-imagen

Notes for Claude sessions that use, extend or debug this plugin. `README.md` is the user-facing manual. This
file covers how the plugin works inside, the workflows the user expects, the rules that must not be broken, and
the lessons learned the hard way. Read it before changing the plugin or running a precision image job.

> This is a public repository. Keep machine paths, user names, project data, images and secrets out of every
> file and commit. Machine-specific details belong in the user's own notes or memory, not here.

## 1. What the plugin is

`local-imagen` is a Claude Code plugin that generates and edits game concept art on the user's own GPU. It has
these parts:

- **An MCP server**, `plugins/local-imagen/server/server.py`. A single file, run with `uv run --script`. It
  talks to a local **ComfyUI** (Docker) running **FLUX.2 klein 4B**, with Apache-2.0 weights.
- **A depth LoRA** (RefControl, Apache 2.0) for pose-guided generation and redraws.
- **A Blender pose renderer**, `server/blender/pose_render.py`. It runs in a small CPU-only Docker image built
  from the official Blender tarball, or in a host Blender. It draws an artist's mannequin, a depth map and a
  per-part colour pass.
- **The `image-picker` agent**, `agents/image-picker.md`. It renders the candidates, judges them privately,
  and returns only the pick. Candidates must never reach the user's chat.
- **The shell bridge**, `server/mcp_call.py`. It calls one tool through a fresh server process. Use it when
  the session's loaded MCP tools are stale or missing. It runs the code on disk, with `--session <id>` to keep
  state between calls.
- **The setup skill**, `skills/local-imagen-setup` with `scripts/setup.py`. It installs the backend, the
  models and Blender on a new machine.

Machine settings live in `~/.local-imagen/config.json`: the data home, the docker dir and an optional
`blender_path`. The server writes `~/.local-imagen/bridge.json` (the python and mcp_call paths for the bridge).
Inside the data home:
- `sessions/<id>/` holds candidates, selected picks, poses and sims for each image session;
- `projects.json` lists the projects;
- `outputs/` holds one-off images.

Game projects live in their own folders. Each has `project.json`, `GUIDE.md`, `guide/<kind>/<entry>/` and
`outputs/<date>/`.

## 2. Rules the user expects (do not break)

1. **Projects:**
   - At the first image request of a conversation, list the projects and ask which one, unless the user
     named it.
   - Carry nothing between projects.
   - The project guide is the only source of truth.
2. **Three modes, chosen by the user.** At the first new-image request, ask (with the project question) whether
   to use **Local** (`make_image`: local llama.cpp planner + judge, almost no Claude tokens), **Local + Claude
   check** (the same, then Claude opens only the 512 px `check:` copy and looks for drawing mistakes), or
   **Claude as judge** (the image-picker flow below). Keep the answer for the conversation. In the Local modes the
   main conversation calls `make_image` itself and shows the pick with `SendUserFile`, never opening the full
   image.
   Never remove or bypass the Claude-judged tools: both modes must keep working.
3. **Candidates stay private:**
   - The main conversation never calls `generate_image`, `edit_image` or `draw_simulation` itself. It
     delegates to the image-picker and shows only the picked image, with one or two lines.
   - `approve_image` runs only when the user says they like the pick.
   - End with one short line saying the image session is still up.
4. **Style guide edits come from chat:** write only what the user said or approved. Looks go in
   `description`, personality and meaning in `concept` (never sent to the model), and design history in `notes`.
5. **Speed:** every character image uses a mannequin pose guide **and** the depth model by default (speed
   `full`). Lower it one step only when the user asks for faster images:
   - `set_speed('fast')` turns depth off;
   - `set_speed('fastest')` also skips the mannequin.
6. **The pose simulator workflow.** This applies to every request that creates or edits a character's
   position, grip or placement, or adds a character to a scene:
   1. `simulate_pose` in the scene: over the character for an edit, or where the new one stands.
   2. Show the preview and ask whether the placement and every detail are right.
   3. Refine with the user, adding detail parts as they ask: hands and fingers, pelvis, feet, eyes, and
      accessories such as the sword or scabbard.
   4. Only when the user says "draw it": run `attention_mask`, show it, then the image-picker calls
      `draw_simulation`.
7. **Never paste, trace or blend mannequin pixels into a picture. Never blur, smudge or inpaint-fill areas.**
   A region that must change is redrawn from scratch by the model, guided by depth, inside an exact mask.
8. **Edits from the user's marks:**
   - Red marks are areas to change.
   - A green line or loop next to a red mark means "move it here".
   - The user may also mark with other colours on a preview, such as blue, purple or pink. Read the intent
     (attention point, "remove only this", a face construction guide) and map it onto the picture yourself.
9. **Destructive steps:**
   - `clear_session` discards every unapproved pick. If the user liked an unapproved image, back it up or
     ask before clearing.
   - Commit, push, tag or release only when the user asks. Scan the diff for private data first.

## 3. Tool map (MCP)

- **Projects:**
  - `list_projects`, `create_project`, `use_project`, `project_overview`, `set_project_info`;
  - `move_project`, `register_project`, `remove_project`, `set_default_projects_folder`.
- **Style guide:**
  - `guide_list`, `guide_show`, `guide_set`, `guide_delete`;
  - `guide_add_reference`, `guide_remove_reference`.
- **Generation:**
  - `make_image(request, project, entries, aspect, seed, candidates, rounds)`: Local mode, the whole loop on
    local models; returns text only;
  - `generate_image(prompt, entries, project, pose, pose_mode='' -> follows the speed, dry_run)`;
  - then `pick_candidate`, `show_candidates` (only when the user asks), `approve_image`, `discard_image`,
    `list_pending`.
- **Session:** `set_candidate_count`, `set_speed`, `clear_session(stop)`, and the ad-hoc references
  `attach_reference`, `detach_reference`, `clear_references`, `list_references`.
- **Global styles (one-off images only):** `save_style`, `use_style`, `list_styles`, `delete_style`.
- **Backend:** `backend_status`, `start_backend`, `stop_backend`, `blender_status`, `setup_blender`.
- **Pose guides:**
  - `render_pose(pose, view/azimuth/elevation/distance, heads, depth, detail, show, parts, save_to)`.
  - **Detail parts:**
    - `hands`: jointed fingers, set per arm by `hand` (fist, grip, relaxed, open or point) or by
      `fingers` (`{"index": [mcp, pip, dip], ..., "thumb": wrap|open|relaxed}`);
    - `feet`: leg key `toes`;
    - `pelvis`: a belt line, a front marker and hip bones;
    - `eyes`: head key `gaze` `{up, left}`, which aims the pupils independently of the head.
  - **Props:**
    - `sword`: hand, grip, length, `two_handed` (IK puts the other hand on the grip);
    - `scabbard`: side, angle, spread, length, sheathed.
- **Edits:**
  - `find_marks(image)`;
  - `edit_image(instruction, image, marks, source, entries, strength, guide, guide_strength, fresh, mask)`;
  - for the green-mark moves, also `redraw_strength` and `reach`.
- **Pose simulator:**
  - `simulate_pose(pose, scene, place, detail, show, ...)` places the mannequin in the scene. `place` takes:
    - `{"anchors": {point: [x, y]}}` (2+ points, plus `"rotate": true` if needed), or one point plus `height`;
    - `{"box": [...]}`;
    - `{"scale", "offset"}`.

    The preview includes a 50 px grid and lists the mannequin's points in scene pixels.
  - `attention_mask(simulation, parts, old, old_parts, extra, exclude, grow, connect)`.
  - `draw_simulation(simulation, instruction, entries, project, mask='auto')`.

Anchor points (mannequin joints in render pixels, mapped into the scene):
- `root`, `spine`, `chest`, `neck`, `head`, `crown`, `chin`, `nose`;
- for each side `<side>_`: `shoulder`, `elbow`, `wrist`, `hand_tip`, `fist` (detailed hands), `hip`,
  `knee`, `ankle`, `toe`;
- `pelvis_front`, `sword_guard`, `sword_pommel`, `sword_tip`, `scabbard_top`.

## 4. How the pipelines work

**`generate_image`**
- Composes the prompt from the guide entries: each description, plus "Must show". The checklist from
  must_have and never goes to the picker.
- Picks references, at most 4. In guide mode the order is attached refs, then the pose guide, then characters
  and creatures, style, locations and props.
- **`pose_mode='guide'`:** the mannequin is sent as a pose reference, and full-body character and style
  references are cropped to head and chest. Otherwise FLUX copies their pose.
- **`pose_mode='depth'`:**
  - Image 1 is the depth map (`<stem>-depth.png` next to the pose png), followed by the full character
    references. Other references are dropped (their descriptions stay).
  - The trigger word `refcontrol` is added and the depth LoRA is loaded.
- A character request with no pose is refused (`POSE_REQUIRED`) unless the speed is `fastest` or
  `pose="none"`. `none` is for images a single mannequin can't pose: several characters, a face close-up, or
  Blender not set up.

**`make_image` (Local mode)**
- Takes a file lock (`locks/local-pipeline.lock`), so only one local run uses the GPU at a time.
- **Plan:** the llama.cpp model gets the request, each entry's name, concept and checklist (not its looks: the
  server adds those) and the pose presets. It returns JSON: a scene prompt of at most 60 words, a preset, facing,
  camera and a sword flag. The sword flag is forced on when the request names a drawn sword, because the 9B
  model often drops it. Heads come from the entry's description (`"7 heads"`), default 7.
- **Render:** `render_pose` (unless the speed is `fastest` or there are several characters), then
  `generate_image`, so prompts, references and the depth model are exactly the Claude-judged ones.
- **Judge (v1.10.0):** one call per candidate at `judge_size` (896 px) with `--image-min-tokens 1024`, best pose
  match first. Every call starts with the same prefix (request, scene prompt, checklist, up to 2 character
  references), which llama.cpp reuses from its prompt cache. JUDGE_SCHEMA: `problems` first (with the yes/no
  checks first the 9B model set all of them to false), then `checklist_ok`, `request_ok`, `matches_reference`,
  `anatomy_ok`, `no_artifacts`, `score`; temperature 0. Rank = score - 3 per failed check; acceptable = all
  checks pass and score >= 6. A clean candidate with score >= `judge_good` (8) stops the round. With a drawn sword,
  `_judge_checklist` drops the guide's sheathed/scabbard clauses (otherwise every candidate failed them).
  Before, the model saw all candidates at 512 px in one call: it couldn't see small mistakes, and on the CPU encoder
  it took ~9 min for 6 candidates. Measured on 6 candidates: 140 s with the encoder on the GPU (about 20 s each),
  360 s when it fell back to the CPU; it picked the same candidate as the old judge.
- **Retry:** if nothing is acceptable, the planner rewrites the prompt from the problems and a new request
  renders (`local_rounds`, default 2). The best request wins; the others are closed. `pick_candidate` stores the
  winner.
- **Readable mannequin (`_render_readable_pose`):** what the image-picker does by eye. About 49 small parts-pass
  renders in one Blender run (7 camera azimuths x the preset's arms or 3 placements of each free arm, i.e. not
  holding a sword), each scored by `_readability`: hidden elbows/knees, limbs over the torso or head, foreshortened
  limbs, hands/feet mostly hidden, figure small in the frame. The best is rendered full size with depth. Ties go to
  the preset's arms. With flying_kick it chose azimuth 20 + a guard arm, Claude's own choice.
- **Pose sentence (`_describe_pose`):** each limb's bend and direction, sword grip, airborne, camera, from the
  chosen spec; appended to the planner's scene prompt (the planner no longer describes limbs, up to 90 words of
  face, setting and light). This replicates the picker's long limb-by-limb prompts.
- **Candidates:** `local_candidates` (6) per round in make_image.
- **Pose check fallback:** joints DWPose can't read on the mannequin (tilted or airborne poses) are compared with
  Blender's positions instead, aligned on Blender's torso, at 1.5x tolerance, when the candidate's detection has
  confidence 0.6 or more.
- **Sheet mode (`judge='sheet'`):** planning as above, then one round = mannequin (first round only), render,
  pose gate with re-rolls, and a contact sheet of the passing candidates (`sessions/<id>/sheets/<rid>-partial.jpg`,
  red PARTIAL banner, numbered tiles). The plan is stored in `S["local_plans"][rid]`; `retry_of` + `feedback`
  rewrites the prompt locally and renders a new round with the same mannequin. `finalize_image` upscales the pick
  with Real-ESRGAN (`upscale_model`, default RealESRGAN_x4plus, downloaded into the container on first use) to
  2x; `approve_image` files that final version. First live test: 2 rounds (3 and 2.5 min) plus 15 s to finalize.
- **Pose gate:** candidates whose pose check fails never reach the judge; if none passes, new seeds are rendered
  with the same prompt (`pose_rerolls`, 2), then the closest two are judged and the result is marked not
  acceptable. When the request draws a sword the guide describes as sheathed, `ONE_SWORD_TEXT` is appended to
  the prompt (FLUX otherwise often draws a drawn sword plus a hilt in the scabbard).
- **Inspection (`local_inspect`, on by default with `mmproj_gpu`, reorders only):** after judging, the best-ranked candidates
  (up to 2) are checked zoomed in: one call per quarter ("anything wrong here?") plus one whole-picture call
  that lists sword hilts and the scabbard size. Score = flagged quarters + 2 for extra hilts + 1 for a long
  scabbard; below 2 passes. Measured twice on one known-bad image and five approved ones: the bad image scored
  highest both times (2 and 6), but 1-3 good images also reached 2 or more. A "verify this claim" second pass
  rejected the real mistakes too. That's why it never rejects, and why the **Local + Claude check** mode exists:
  Claude looking at one 512 px copy costs about 500 tokens and catches these reliably.
- **GPU:** `llm.gpu_layers` 0 (default) runs the LLM on the CPU, so ComfyUI keeps FLUX loaded. With
  `llm.mmproj_gpu` (default) only the vision encoder goes on the GPU; `_on_gpu` then counts the server as a GPU
  user, so it is stopped before every render and started again to judge (about 7 s). If it can't load there (no
  room), `_llm_acquire` starts it with `--no-mmproj-offload`. `_llm_json` restarts it once if another session's
  render stopped it mid-call. The judge log is appended (`logs/llama-judge.log`, rotated at 20 MB).
- **Progress:** the `make_image` tool wraps `_make_image_body` in `_with_progress`: `_step()` names the phase,
  a heartbeat sends `report_progress` every 20 s (the client aborts a call silent for 30 min), and the phase
  timings go into the result (`timings:`) and the server log. With `gpu_layers` above 0, the LLM and ComfyUI swap (`/free`, then the LLM restarts). Every
  llama-server on the GPU is paused before rendering (command line saved in `backend.json`
  `paused_llama`) and restarted afterwards, also by `stop_backend`. Servers started by the plugin carry
  `--alias local-imagen-judge` and are only stopped, never restored.

**`fix_image` (corrected regeneration, local modes)**
- `_find_marks_any`: the original is found with `_locate_sources` (SIFT, also in screenshots) among this session's
  picks and candidates and the project's outputs; the marked image is warped onto it and the marks are the big,
  coloured differences (any colour). Closed loops are filled.
- `_recipe_of` / `_recipe_pose`: the request (session) or the approved image's .json; the mannequin from
  `pose_recipe` (saved by `generate_image` since v1.9.0) or the pose named in its references.
- The original mannequin is re-rendered at the same camera with parts + depth. Under each mark, body parts with 8%
  or more of the mark's pixels are added whole; `_grow_into_extras` adds anything drawn outside the mannequin's
  silhouette that touches the mark (one test: a mark on an extra boot grew to the whole extra leg; without it 3/6
  results left a stump or turned it into a fist).
- The local LLM (FIX_SYSTEM) gets the old scene prompt, the notes, what each mark covers and each limb's shape and
  where its hand/foot is (without that it raised the wrong leg), and returns the new scene prompt and pose changes
  from a small vocabulary (`_apply_pose_changes`, always applied to the original spec, also on retries).
- Region: marks + parts + extras + a moved limb's old and new parts, dilated 0.15 torso; strength map 1.0 inside,
  0.3 outside (with 4 steps the outside strength makes no visible difference; SSIM outside stays ~0.996).
- Render: `build_edit_workflow(no_context=True)` on the whole picture, the original as the start image, depth
  LoRA with the (new) mannequin's depth map, the character reference. The original is never a reference image.
- Checks per candidate: SSIM outside the region ("rest unchanged"), 1-SSIM inside ("fix area changed"), pose check.
- `_fix_sheet`: 7 columns (before + 6) x 2 rows (whole, fixed area), about 1,500 tokens.

**Pose check (`_pose_fidelity`, used by `generate_image` and `make_image`)**
- DWPose whole-body ONNX (`<home>/models/dw-ll_ucoco_384.onnx`, downloaded on first use) run with
  `cv2.dnn` on a 288x384 crop around the mannequin's `figure_bbox_px` (padded 25%).
- The reference is DWPose run on the mannequin render itself (cached as `dwpose_ref` in the pose json), not
  Blender's joints: the detector places hips about 0.15 torso lengths higher than the hip sockets, and comparing
  detection with detection cancels that. Joints it sees with confidence under 0.5 on the mannequin are not judged.
- The candidate's shoulders and hips are aligned onto the mannequin's (similarity fit), then elbows, wrists, knees
  and ankles are measured in torso lengths; only detections with confidence 0.45 or more count. Toes are left out
  (a raised foot's toe was matched to the other foot).
- Validated on 21 candidates of one running pose with a low sword: every failure was real (sword sheathed instead
  of held, a second sword, a different stance), and every pass followed the mannequin. Before the visibility rule,
  the far raised leg caused false failures.
- Experiments with the same pose, 6 seeds each: current settings, character reference cropped to head and chest,
  and depth LoRA 1.2 all matched 2 of 6. Selection plus re-rolls is what helps, not those settings.

**`edit_image`**
- Each mark or mask area is repainted in its own crop at about 1 MP and pasted back. The modes:
  - **Plain (red marks):** image 1 is the crop of the original, used as context. *FLUX copies image 1 almost
    exactly, even at strength 1.0,* so this mode cleans up but can't reshape anatomy.
  - **`fresh=True`:** no image-1 reference. The masked area starts from noise, and the unmasked latent gives
    the context. Use it for removals and real changes.
  - **`guide=<depth map>`:** a guided redraw. The depth LoRA is on and image 1 is the depth crop. There's no
    picture reference, so the area is drawn from scratch and follows the guide.
  - **`mask=<png>`** (an attention mask; needs `source=`): each connected white area becomes one crop.
    Sampling and paste-back stay **exactly** inside the mask, with a 1-2 px feather (`exact=True` in
    `_edit_once`). Plain marks still use a dilated, soft paste for clean edges. Never use that for
    attention masks: it spilled up to about 30 px outside and destroyed approved parts.
  - **Green moves:** two steps, remove then insert, with region redraws. See the README.

**`simulate_pose`**
- Calls `render_pose` with depth, parts, detail and show, at the scene's size.
- Fits a 2x3 placement matrix, by least squares from the anchors (scale + translation, or a Umeyama
  similarity with `rotate`).
- Warps the mannequin RGBA, the parts pass (nearest neighbour) and the depth into the scene.
- Writes `sims/<id>.png` (on white, usable as a `pose=` for new images), plus `-rgba`, `-parts`, `-depth`
  and `.json`. The overlay preview shows the mannequin in blue, a grid and the anchor rings. When the figure
  is small, it adds a close-up.

**`attention_mask`**
- Takes the chosen parts from the parts pass, plus the bits of neighbouring mannequin parts within `connect`
  px, plus the old pose's parts (`old=` another sim).
- Then grows the area, closes holes and removes `exclude` parts. `extra` areas (boxes or polygons) are added
  **after** the exclusion, so explicit user areas always count.

**`draw_simulation`**
- For a new image (no scene), it calls `generate_image(pose=sims/<id>.png, pose_mode='depth')`.
- For an existing scene, it builds an edit guide (the mannequin's depth remapped to 0.55-1.0, and 0.33 for
  the flat "rest of the picture" plane). It then calls `edit_image(mask=…, guide=…, strength=1.0)`.

**Sessions**
- Each MCP process is one image session. Subagents share their parent's process, so the picker sees the
  main conversation's sims and picks.
- Bridge sessions are named (`--session x`). Their state is in `sessions/x/session.json`.
- A sim or pick made in a bridge session has to be drawn or approved through the same bridge session.

## 5. Lessons learned (precision work)

**Edits and masks**
- **Redraw whole connected regions.** Patching a part in isolation (an arm, a sleeve, a chest detail) makes it
  clash with what's around it: a cape over a shoulder, a duplicated forearm, half an emblem. Find every
  affected part with the mannequin and redraw them together.
- **Masks must not cut through emblems or features.** Include them whole or keep clear of them. A loop through
  a sun crest left half a crest.
- **Thin masks fail:**
  - A strip under about 8 px wide comes back unchanged.
  - A long thin strip beside a sword makes the model invent an object: a ribbon, a feather, a second blade.
  - For a plain area such as sky, a deterministic retouch is clean and blur-free. Fit the background's smooth
    colour gradient (a quadratic per channel) from clean pixels nearby, and replace only the defect's pixels.
- **Locate defects in the pixels, not by guessing coordinates.** Use a gridded zoom (`grid every 10 px`, 4x),
  contrast against a median-filtered background, or a diff between versions. Masks built from estimated
  coordinates missed by 4-5 px twice.
- **Check every edit with a pixel diff:** no change outside the mask (max diff ≤ 2/255).

**The mannequin and depth**
- **What the model copies.** Mannequin pixels in the picture (even traced into line art) get copied. Ribbed
  capsule fingers came out as "quilted glove" fingers. Give the mannequin only as a depth guide.
- **Depth resolution.** At full-body scale the head is tiny in the depth map, so a subtle nod and the eye
  direction don't transfer. Fix them with a head-only guided redraw, since the crop gives the head about
  1 MP. Also say the gaze in the instruction.
- **Hands:**
  - Real hand proportions are smaller than drawn anime hands. Scaling the mannequin hands about 1.15-1.3x
    fills the drawn fists.
  - Drawn wrists close to a grip mean the hand is rolled about 50-60° around the grip.
  - Smooth palms (one ellipsoid, or a subdivided box) avoid shading ribs.
- **Crossed two-handed guards.** The off hand often can't reach (an IK warning). Bring the grip toward the
  body's centre, turn the chest toward the pommel side, or swap which hand is near the guard.
- **Faces.** The user draws construction lines: a vertical centre line (turn) and a curved eye line (nod and
  tilt). Overlay their strokes on the new preview to check the match. The chest twist adds to the head's
  turn, so compensate.
- **A drawn sword can be slightly bent.** Anchor the mannequin's straight sword on the drawn guard and pommel,
  then redraw the old blade and the new straight blade together, or the old one leaves a ghost.

**Pixel and colour details**
- **Blender:**
  - With an orthographic camera, use world position for depth, not "View Z Depth", which clamped to a
    constant.
  - Workbench flat colours are written as sRGB, so set `o.color` in linear values.
  - Turn the render dither off for ID passes.
  - A mirrored (left) hand needs its faces reversed.

**Tooling gotchas**
- **The loaded MCP process runs old code until `/reload-plugins`**, and the image-picker loads its
  instructions at session start. After editing the server, test through the bridge, which always runs the
  code on disk, and ask the user to reload.
- **Windows shells:**
  - Git Bash rewrites `/out`-style docker paths: set `MSYS_NO_PATHCONV=1`.
  - The Bash tool can mangle backslashes and quotes in heredocs. Write patch scripts with the Write tool and
    use forward slashes in JSON paths.
- **The pose validator** (`POSE_PARTS` and the props check in `_resolve_pose`) must learn every new pose key or
  prop, or simulations fail before Blender runs.

## 6. Developing the plugin

1. Edit the files in this repo. The user's machine installs the plugin from this folder.
2. Check: `python -m py_compile server/server.py`, plus `ast.parse` for `pose_render.py`.
3. Test through the bridge with a throwaway session id:
   - `generate_image(..., dry_run=True)` touches no GPU;
   - render tests need only Docker and Blender, on the CPU.
   - Delete the throwaway session folder afterwards, and never call `clear_session(stop=True)` from a test
     while another session is working.
4. Update, in the same change:
   - the server's `instructions` text (every Claude session reads it);
   - the tool docstrings;
   - `agents/image-picker.md`;
   - `README.md`;
   - this file, when workflows or lessons change.
5. Bump the version in **both** `.claude-plugin/marketplace.json` and
   `plugins/local-imagen/.claude-plugin/plugin.json`: minor for features, patch for fixes.
6. **Release, only when the user asks:**
   - scan the diff for paths, names and personal data;
   - commit with the repo-local no-reply author email;
   - push `main`;
   - tag or publish a GitHub release only if asked.

## 7. Status and open ideas

- v1.10.0: faster, sharper local judge (vision encoder on the GPU, one candidate per call at 896 px,
  short structured verdicts, early stop), progress updates and step timings in `make_image`.
- v1.9.0: `fix_image` corrected regeneration; `generate_image` saves `pose_recipe` with every
  request so pictures can be redrawn later.

- v1.8.0: the pose check and pose gate, the "Local + Claude check" mode, the experimental local inspection, the
  sword-arm choice in the planner, and `--disable-dynamic-vram` in the compose file. With ComfyUI's dynamic VRAM
  loader, on an 8 GB GPU with the depth LoRA, every candidate after the first stalled for 5-11 minutes; with the
  classic loader each takes 35-50 s. Existing installs need the new compose file copied to their docker dir.

- v1.7.0 adds Local mode (`make_image`) with a llama.cpp planner and judge, and pauses/restarts other
  llama-servers around ComfyUI. Measured with Qwen3.5-9B Q4_K_M on a 16-core laptop CPU: load about 6 s, plan
  13-30 s, judging 3 candidates 40-50 s. Measured on the GPU: judging takes about 13 s, but after ComfyUI's `/free`
  the next FLUX load took 6 minutes. That is why the CPU is the default.
  - The local judge's per-candidate reasons are often inaccurate (it described a running figure as standing),
    but its picks were sensible in the tests. Treat it as a filter for clear failures.
  - stable-diffusion.cpp (llama.cpp's sister project) supports FLUX.2 klein, but not the ComfyUI graphs used
    here (multi-reference latents, RefControl depth LoRA, differential-diffusion masks). Moving away from
    ComfyUI is an open idea, not done.
- v1.6.1 adds two things:
  - `attention_mask(exclude=...)`, with `extra` areas added after the exclusion;
  - exact mask edits: nothing changes outside an attention mask.
- v1.6.0 has the pose simulator, attention masks, detail parts and `draw_simulation`. v1.5.0 has the speed
  levels, guided and fresh redraws, and the "always mannequin + depth" default.
- Ideas not built yet:
  - fitting the mannequin to an existing character automatically (2D pose estimation, then IK); today
    Claude places it from anchors it reads off the gridded preview, and the user corrects it;
  - mannequins with several characters;
  - a `retouch_background` tool for the gradient-fit cleanup of plain areas (done by hand once);
  - a hands-only close-up with automatic anchoring on a detected sword;
  - better reach for the off hand in crossed grips.
