# local-imagen-tool: local image generation for Claude Code

A Claude Code plugin that gives Claude its own image generator, running on your NVIDIA GPU:

- **imagen MCP server**: ComfyUI in Docker with **FLUX.2 klein 4B** (Apache 2.0). It takes about 9 s per
  image on an RTX 4060 laptop GPU.
- **Game projects with a style guide**: each project holds a guide of named entries: styles, characters,
  creatures, locations, props, poses, cameras, or any kind you need. Each entry has a fixed description,
  must-show / never checklists and reference images. You manage it by chatting with Claude. Images are generated
  from entry names, so the same wording and references are used every time.
- **Private best-of-N**: every request renders 3 candidates (configurable). The **image-picker** agent judges them
  out of sight against the guide's checklist, and you only see the best one. Approve it and it is filed in the
  project. You can ask to see the candidates.
- **Isolated sessions**: every Claude session has its own image session. Switching projects carries nothing over,
  and two sessions can work at the same time, even on the same project.
- **Pose guides**: Blender draws a grey mannequin in the exact pose and camera angle. The picker uses it for
  action and acrobatic shots, so limbs stay in the right place. The pose comes from presets or joint angles, and
  you can save poses to the guide.
- **Edits from red marks**: mark what's wrong in red on an image (even on a screenshot of a page) and only
  that part is redrawn. The rest stays exactly as it was.
- **Local mode (`make_image`)**: a llama.cpp vision model on your own machine writes the prompt, picks the
  mannequin pose and judges the candidates, so Claude spends almost no tokens per image. Claude asks which mode
  you want at the first image request.
- **Setup skill + script**: builds ComfyUI, downloads the model and checks that everything works on a new machine.

## Install (any machine)

Requirements: an NVIDIA GPU (8 GB+), Docker with GPU access (Docker Desktop on Windows; Docker Engine + NVIDIA
Container Toolkit on Linux), [uv](https://docs.astral.sh/uv/), and about 30 GB of disk. On macOS, Docker can't
reach the GPU: run ComfyUI natively (it uses Metal) and set it up with `setup.py --external-url`.

```
claude plugin marketplace add eduardom4020/local-imagen-tool
claude plugin install local-imagen@local-imagen-tool
```

Then start Claude Code and say **"set up the local image generator"**. The setup skill checks the prerequisites
and runs `plugins/local-imagen/scripts/setup.py`. It builds the image, downloads the model and builds the
Blender pose-renderer image (15-30 min the first time). Restart Claude Code when it finishes.

To use a ComfyUI you already run, use `setup.py --external-url http://host:8188` (no Docker needed).

## Use

Just talk to Claude. At the first image request of a conversation, Claude asks which project you're working on
unless you've already named it. The choices are an existing project, a new one, or a one-off image without a
project.

- "List my projects." / "New project *Ember Tactics*, put it in my game repo's `art` folder."
- "Add a character *Aldric*: young knight, short silver hair, blue tabard; he always has a scar on his left cheek
  and never wears a helmet." / "Use this image as Aldric's reference."
- "Aldric's concept: proud and stubborn, fights defensively behind his shield, the scar is from his first
  duel." Concepts are never sent to the image model: the picker uses them to choose poses and expressions
  that fit (a text-to-image model would draw story words literally).
- "Add a style *watercolor* with these images and make it the default." / "Add a camera *tactics*: isometric 3/4
  view from above."
- "Draw Aldric guarding the gate of Frost Keep, tactics camera."
- "I like it, save it as aldric_gate and use it as a reference for Aldric." / "Show me the candidates."
- "Switch to project *Space Game*." / "Clear the session."

## Two modes: local judge or Claude as judge

At the first image request of a conversation, Claude asks which mode to use. The answer holds for the rest of
the conversation; say "switch to local mode" or "use Claude as judge" to change it.

| Mode | How it works | Claude tokens per image |
|---|---|---|
| **Local** | Claude calls `make_image` once. A llama.cpp vision model writes the prompt, chooses the pose preset, judges the candidates and picks one; only the picked path and a one-line note come back. | very few |
| **Local + Claude sheet** | The local model only plans (prompt, mannequin). Candidates that pass the pose check come back as one contact sheet marked PARTIAL, shown in your chat; Claude judges it, picks one or sends feedback for another round, then `finalize_image` upscales the pick 2x (Real-ESRGAN) as the FINAL image. | about 1,000-1,500 per round, plus the final |
| **Claude as judge** | The `image-picker` subagent writes the prompt, builds the pose, looks at every candidate and picks. | many (every image is viewed) |

Local mode needs a GGUF vision model and `llama-server` from [llama.cpp](https://github.com/ggml-org/llama.cpp),
set in `config.json`:

```json
"llm": {"server": "<path>/llama-server", "model": "<path>/model.gguf", "mmproj": "<path>/mmproj.gguf"}
```

A 9B model with a vision projector (for example Qwen3.5-9B Q4_K_M) works. By default (`gpu_layers: 0`) it runs
on the CPU next to ComfyUI, so FLUX stays loaded on the GPU and nothing is swapped. On an RTX 4060 laptop with a
16-core CPU, planning takes about 15 s and judging 3 candidates about 40-50 s. With `gpu_layers` above 0 the LLM
and ComfyUI take turns on the GPU instead; that only pays off when ComfyUI reloads FLUX quickly.

Only the small vision encoder (`mmproj`, about 0.9 GB) goes on the GPU by default (`mmproj_gpu: true`); the language
model stays on the CPU. The judge checks each candidate on its own at full size (about 20 s each on that laptop,
about 60 s each when the encoder has to fall back to the CPU) and stops early when one passes every check with a
high score. `make_image` sends progress updates while it runs, so long runs don't hit the client's tool timeout.

A small local judge catches clear failures (a missing element, a broken checklist item, gross anatomy problems,
signatures) but is less reliable than Claude on fine details such as fingers or the exact grip on a sword. Use
**Local + Claude check** when those matter. Edits from marks and the pose simulator always use Claude as judge.

**Corrections (`fix_image`).** Mark what's wrong on a picture this tool made (any colour: a loop around an area
or strokes over it, even on a screenshot) and say what to fix, e.g. "extra leg here, and make him look fierce", or
just ask "raise the kicking leg". The picture is drawn again from its own recipe (prompt, references, mannequin,
camera) and stays the same picture: only the fix region is redrawn, and it covers the marks, the whole wrong
structure they touch (an extra leg is redrawn whole, not left as a stump), the body parts under them and, for a
pose change, the limb's old and new place. A local model turns your words into prompt changes and mannequin
changes. 6 candidates per round come back on a PARTIAL sheet (whole pictures on top, the fixed area below,
"before" first) for Claude to judge; `fix_image(retry_of=..., feedback=...)` runs another round from the
original. In tests the rest of the picture stayed at 0.996 similarity; an expression fix worked 6/6, an extra leg
was removed in 6/6, and a raised kick followed the changed mannequin 6/6. Each round takes about 6-7 minutes.

**Pose check.** Every image drawn from a mannequin is checked against it: a small pose detector (DWPose, Apache
2.0, downloaded on first use, about 130 MB, runs on the CPU in a fraction of a second) finds the drawn figure's
elbows, wrists, knees and ankles and compares them with the mannequin's, after lining up the torsos. A limb more
than `pose_tolerance` (0.5 torso lengths) away counts as off. Joints the detector can't see clearly on the mannequin
itself (a leg hidden behind the body) are not judged. `generate_image` lists the result per candidate for the
picker; `make_image` only lets matching candidates reach its judge and renders new seeds (up to `pose_rerolls`, 2)
when none matches. In tests on one running pose, about half of the candidates matched; the rejected ones had
the sword sheathed instead of in hand, a second sword, or a different stance.

`local_inspect` (on by default when the vision encoder runs on the GPU) is a local check: the model looks at
each zoomed quarter of the best candidates and lists sword hilts. In tests it flagged a known-bad image, but also
1-3 of 5 good ones, so it only reorders candidates and adds a warning to the note (about 40-70 s a candidate).

Other llama.cpp servers that hold the GPU (for example a local assistant) are paused while ComfyUI renders and
restarted with the same command line afterwards, the same way Ollama models are unloaded and reloaded.

## Projects

New projects go to `<your Documents folder>/local-imagen-projects/` by default. On Windows that's the real
Documents folder, even if OneDrive moved it; on macOS `~/Documents`; on Linux the XDG Documents folder. If there's
no Documents folder, they go to `<home>/projects`. You can:
- create a project in any folder you like;
- move a project later;
- change the default folder;
- register a project folder copied from another computer or cloned from git.

```
<project>/
  project.json                 name, description, default style
  GUIDE.md                     readable overview of the guide (regenerated on every change)
  guide/<kind>/<entry>/        entry.json (description, concept, must_have, never, tags, notes, refs, examples) + refs/*.png
  outputs/<date>/              approved images, each with a JSON file (prompt, seed, entries, references)
```

All paths inside a project are relative, so a project folder works on any OS and can be versioned with git.

### Sessions and isolation
- Claude Code starts one MCP server process per session, and each process is its own image session. A session's
  working state (open project, attached references, candidates, picks waiting for approval) lives in
  `<home>/sessions/<id>/`.
- `use_project` drops everything of the previous project. If images are still waiting for approval, it asks you to
  approve or discard them first.
- Sessions can edit the same guide at the same time: writes are atomic and file-locked.
- Moving or removing a project is refused while another session has it open.
- ComfyUI is stopped only when no other session is still using it. The Ollama models it unloaded are reloaded
  at that point.

## Editing marked images

To fix part of an image, mark it in red (for example with the pen in the Claude app's image editor), attach
it, and say what to change. Claude edits only the marked areas and keeps the rest exactly as it was. It does
not draw a new image.

- **Marks:** `find_marks` finds the red marks. A loop marks what it encloses, and a scribble marks what it
  covers.
- **Finding the original:** it matches each mark to the original image it was drawn on, at full resolution.
  That works even when you marked a screenshot of a page, such as a character-guide PDF with several images.
  Originals are searched in the session's picks and the project's outputs, docs and guide references.
- **The edit:** `edit_image` repaints each marked area in a crop around it at about 1 MP, so small things like
  hands get detail. It pastes the result back with a soft edge.
  - It makes candidates as usual, and the picker judges them on before/after crops.
  - `approve_image` files the edited version next to the original.
  - Use `strength` 1.0 to redraw anatomy or objects, or 0.4-0.7 for colour or detail changes.
- **Attachment location:** Claude Code keeps chat attachments in `~/.claude/uploads`. `image="latest"` uses the
  newest one.
- **Green = where it should go.** Draw a green line next to a red mark to show the position and direction the
  red-marked thing should have, for example where a sword should hang. A green loop moves it there without
  turning it.
  - It's a real redraw in two model steps, not a cut-and-paste:
    1. **Remove:** the model takes the thing out and draws what was behind it, such as the belt, sash or
       clothing.
    2. **Put back:** the thing goes back on the green mark. The end nearer to the line keeps its place, such
       as a hilt at the belt or a hand. The model redraws the whole connected region (for a sword at the
       belt, the hips and belt) so it is attached and the picture makes sense.
  - The model only ever sees clean pictures, because it copies its references almost pixel for pixel. Where
    the old place was over plain background, it is restored to the exact background beforehand.
  - Outside those areas nothing changes.
  - Name the thing in the instruction and say how it attaches, for example "his sheathed sword, hanging from
    his belt on a buckled strap".
  - Two settings: `reach` (default 0.3) sets how much of the body around the attachment is redrawn, and
    `redraw_strength` (default 0.9) sets how freely it is redrawn.
- **Pose simulator and attention mask.** Every request that creates or edits a character's position
  (a pose, a grip, where someone stands, adding a character to a picture) goes through a 3D simulation first:
  1. `simulate_pose` places the Blender mannequin in the scene. For an edit it goes over the character it
     changes; for a new character, where it should stand. Placement uses anchor points in scene pixels, a
     box, or scale and offset.
  2. The preview (scene + blue mannequin, with a grid and the anchors) is shown to the user, who confirms the
     placement and details or asks for refinements. Claude simulates again until the user approves.
  3. On request, Claude adds 3D detail parts (`detail`): jointed hands and fingers (fist, grip, relaxed, open,
     point, or per-finger angles), hinged feet, and a pelvis that shows its rotation. Accessories are props
     (sword, scabbard). `show` renders a close-up of only some parts, which can then be anchored on the
     picture, for example the hands on a drawn sword grip.
  4. When the user says to draw it, `attention_mask` works out every region the change affects: the new
     parts, the parts that connect to them, the old pose (`old=` another simulation) and extra areas.
     `draw_simulation` then redraws only that mask, from scratch, following the mannequin's depth map. For a
     new image it generates with the depth model. Nothing is blurred or pasted.
- **Guided redraw (precision work with a mannequin):** `edit_image(guide=<depth map>, strength=1.0)`.
  - The guide is a depth map (near = bright), the same size as the picture, of a Blender mannequin placed
    exactly where something must go. For example, two hands in a correct two-handed grip, lined up with the
    sword and bracers already in the picture.
  - The marked area is drawn from scratch with the depth LoRA, following the guide. The model is never shown
    the original inside the mark, so it can't copy the old shape. The mannequin is never pasted into the
    picture, and nothing is blurred.
  - Why this exists: a plain edit copies what is inside the mark very closely, even at strength 1.0. It can
    clean up a shape, but it can't change one much.

## Pose guides (Blender)

Image models easily mix up limbs in action poses: crossed legs, doubled hands, odd arm angles. A pose guide
fixes most of that. `render_pose` uses Blender to draw a plain grey artist's mannequin in the pose you want, at
the camera angle you want. `generate_image(pose=...)` then sends it as the pose reference. Every full-length
character, creature or style reference is cut down to head and chest at the same time, because FLUX.2 klein
copies the pose of any full-body figure it is shown.

- **Presets:** stand, idle, walk, run, jump, leap, crouch, kneel, sit, sit_ground, lunge, guard, slash, overhead,
  flip, slide, land, wave, lie.
- **Action presets with their own dramatic camera:** aerial_slash, dash_strike, leap_strike (two-handed),
  rising_slash, hero_landing (sword planted), backflip, iai_draw, flying_kick, dodge_back, reverse_guard.
- **Adjusting:** any joint can be changed with readable angles: spine bend/twist, head nod/turn, arm and leg
  `aim` (forward / up / out), elbow and knee bend, wrist.
- **Sword:** held normally or in a reverse grip, one-handed or two-handed. For two hands, the second arm is
  placed on the hilt automatically.
- **Left-handed versions:** `mirror` flips any pose.
- **Figure:** proportions are set in heads (`heads=7`), plus build, shoulders and hips.
- **Camera:** views are front, three-quarter, side and back. The figure faces left or right, and camera height
  and perspective can be changed.
- **Outputs:** a depth map on request, and the 2D joint positions in a JSON file.
- **Keeping poses:** "Save this pose as *the draw*" stores it in the project guide as a pose entry. It can be
  re-rendered from any angle and used as `entries=["pose/the draw"]`.
- **Depth mode (the default):** `generate_image(pose=...)` uses the
  [RefControl depth LoRA](https://huggingface.co/thedeoxen/refcontrol-FLUX.2-klein-4B-reference-depth-lora)
  (Apache 2.0, 92 MB; `setup.py` downloads it).
  - Image 1 is the pose's depth map (`render_pose` writes it by default), and image 2 is the character's full
    reference.
  - It follows the silhouette even more tightly than the mannequin guide, and identity holds.
  - In our tests, props such as a sheathed sword can come out weaker. `pose_mode="guide"` sends the mannequin
    as a plain pose reference instead.

**Every character image uses a pose guide.** By default, every image with a character is drawn from a
mannequin pose guide with the depth model. A character request without a pose is refused, except with
`pose="none"`, which is for images one mannequin can't pose: several characters, a face close-up, or Blender
not set up. Ask Claude for faster images and it lowers the session speed one step at a time with `set_speed`:

| Speed | Pose guide | Depth model |
|---|---|---|
| `full` (default) | yes | yes |
| `fast` | yes | no: the mannequin is sent as a plain pose reference |
| `fastest` | no | no |

`set_speed("full")` or `clear_session` goes back to the default.

**Where Blender comes from:** a small Docker image, `docker/Dockerfile.blender`. It downloads the **official
portable Linux build** of Blender (5.2 LTS) from download.blender.org and checks its SHA-256, so nothing is
installed on your computer.
- Renders run on the CPU, so they never take GPU memory from FLUX. A render takes about 5-15 s.
- `setup.py` builds the image (`--skip-blender` leaves it out, `--blender-only` adds it to an existing install).
  You can also just ask Claude to "set up Blender for poses", which calls the `setup_blender` tool.
- For another Blender release, use `setup_blender(version="5.3.0")`. The checksum is fetched from
  download.blender.org.

**Without Docker** (for example with an external ComfyUI), install Blender yourself and point the plugin at it:
1. Get Blender 4.2 or newer from https://www.blender.org/download/. There are three ways:
   - The Windows `.zip` or the Linux `.tar.xz` are portable: unpack them anywhere.
   - On macOS, drag Blender into Applications.
   - Or use a package manager: `winget install BlenderFoundation.Blender`, `brew install --cask blender`,
     or `snap install blender --classic`.
2. Ask Claude to run `setup_blender(path=...)` with the Blender executable. That is
   `...\blender.exe` on Windows, `/Applications/Blender.app/Contents/MacOS/Blender` on macOS, or
   `.../blender` on Linux. The plugin checks the executable and saves it as `blender_path`.
3. `blender_status` shows which Blender is in use. Running `setup_blender()` again goes back to the Docker image.

## Configuration: `~/.local-imagen/config.json`

| Key | Default | Meaning |
|---|---|---|
| `home` | `~/.local-imagen` | machine data: `sessions/`, `library/`, `outputs/` (one-off images), `styles.json`, `projects.json` |
| `projects_root` | `<Documents>/local-imagen-projects` | default folder for new projects (also settable by chat) |
| `docker_dir` | `<home>/docker` | the docker-compose project (copied there by setup) |
| `comfyui_url` | `http://127.0.0.1:8188` | ComfyUI address |
| `manage_docker` | `true` | `false` = ComfyUI is run some other way (no start/stop) |
| `ollama_url` | `http://127.0.0.1:11434` | Ollama models are unloaded from the GPU while generating and reloaded on stop |
| `candidates` | `3` | candidates per request |
| `model` | FLUX.2 klein 4B files | override the `unet` / `text_encoder` / `vae` file names |
| `blender_path` | unset | a Blender on this computer for `render_pose` (set by `setup_blender(path=...)`); unset = Docker image |
| `blender_image` | `local/imagen-blender:latest` | the Blender Docker image |
| `llm` | unset | local mode: `server`, `model`, `mmproj` (paths), `port` (8093), `ctx` (8192), `gpu_layers` (0 = CPU), `threads` (8), `mmproj_gpu` (true: vision encoder on the GPU), `image_min_tokens` (1024), `extra_args`, or `url` of a llama-server you run yourself |
| `judge_size` | `896` | local mode: long side, in pixels, of each candidate the judge sees |
| `judge_good` | `8` | local mode: a candidate that passes every check with this score ends the judging early |
| `local_rounds` | `2` | local mode: judge rounds before settling for the best candidate so far |
| `local_inspect` | `true` with `mmproj_gpu` | local mode: zoomed check for drawing mistakes (reorders, never rejects) |
| `pose_tolerance` | `0.5` | pose check: how far (in torso lengths) a limb may be from the mannequin's |
| `pose_rerolls` | `2` | local mode: re-renders with new seeds when no candidate follows the mannequin |
| `local_candidates` | `6` | local mode: candidates per round |
| `upscale_model` | `RealESRGAN_x4plus.pth` | `finalize_image`: the upscaler (`RealESRGAN_x4plus_anime_6B.pth` gives crisper line art) |

Environment variables override the file (`LOCAL_IMAGEN_HOME`, `LOCAL_IMAGEN_PROJECTS`, `COMFYUI_URL`,
`COMFYUI_DOCKER_DIR`, `COMFYUI_MANAGE_DOCKER`, `OLLAMA_URL`, `LOCAL_IMAGEN_CANDIDATES`, `LOCAL_IMAGEN_BLENDER`,
`LOCAL_IMAGEN_BLENDER_IMAGE`).

## Update / remove
```
claude plugin marketplace update local-imagen-tool && claude plugin update local-imagen@local-imagen-tool
claude plugin uninstall local-imagen@local-imagen-tool
```
Your projects, the data in `~/.local-imagen`, and the Docker image/volume `comfyui_comfyui-models` are kept until
you delete them.

## Layout
```
.claude-plugin/marketplace.json
plugins/local-imagen/
  .claude-plugin/plugin.json      manifest
  .mcp.json                       starts server/server.py with uv
  agents/image-picker.md          private best-of-N judge
  skills/local-imagen-setup/      install / verify / troubleshoot
  server/server.py, mcp_call.py   MCP server + shell bridge (pass --session <id> to keep a session across calls)
  server/blender/                 pose_render.py (runs inside Blender: mannequin, posing, render) + poses.json presets
  scripts/setup.py                machine setup (stdlib only)
  docker/                         Dockerfile, docker-compose.yml, download_models.py, Dockerfile.blender
```

## Licences
- Plugin code: yours to share.
- FLUX.2 klein 4B: Apache 2.0, so images can be used commercially.
- Blender: GPL, downloaded from blender.org when the image is built (not bundled here). Its renders are yours.
- Check the rights on any reference images you add.
