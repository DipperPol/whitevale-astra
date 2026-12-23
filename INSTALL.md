<a href="README.md"><img src="assets/cover.png" width="100%" alt="Astra 6.3 in Motion. A traveller walks beneath a stone bridge in the clouds."></a>

# From install to your first five seconds

Make a moving Blender shot that goes from grey clay to wireframe, colour and final light. Start with one action you can recognise in silhouette. In [Whitevale](README.md#how-i-used-it-in-whitevale) it was a footstep. Here you can try a ball hitting a floor.

[Install](#1-install-the-tools) · [Check Blender](#3-check-blender) · [Copy the prompt](#4-build-your-first-shot) · [Cloud GPU](#5-optional-higgsfield-gpu) · [Export](#6-export-the-mp4)

**What you're getting.** This repo contains the guide, reusable prompts, timing and stills. The working folder comes from [Astra 3D Studio by 0xCodez](https://github.com/0xCodez/astra-3d-studio). You'll create your own editable Blender scene. Whitevale’s original scenes are not included.

## 1. Install the tools

1. Download [T3 Code](https://t3.codes/download) for your computer. On the Welcome screen, set up **Codex** and sign in with ChatGPT. In an existing installation, use **Settings → Providers → Add provider → Codex**. [T3's sign-in guide](https://t3.codes/docs/providers-codex) covers both routes.
2. Install desktop [Blender](https://www.blender.org/download/) **4.5 LTS or newer** with Cycles. On Mac, move Blender to Applications. On Windows, use the standard installer. Launch Blender once, then quit. This [Blender workflow](https://github.com/0xCodez/astra-3d-studio/blob/main/docs/blender.md) uses the Python that ships with Blender.
3. Install [Git](https://git-scm.com/install/) for the download and [FFmpeg](https://ffmpeg.org/download.html) for the MP4. Skip tools you already have.

**macOS** · In Terminal, if you use [Homebrew](https://formulae.brew.sh/formula/ffmpeg), run

```sh
brew install git ffmpeg
```

**Windows** · In PowerShell, if you use WinGet, run

```powershell
winget install --id Git.Git --exact
winget install --id Gyan.FFmpeg --exact
```

Open a fresh terminal so it picks up the new commands. Check that each prints its version. You can skip Git if you use the ZIP in step 2.

```sh
git --version
ffmpeg -version
ffprobe -version
```

**Access.** I used GPT-6.3 Astra in T3 Code. Choose it if your account offers it, or use a coding model that can write files and run Blender locally. Your provider handles model access and usage. You can do the whole Blender test without renting a GPU.

## 2. Get the studio

In a folder where you keep projects, run these two lines in Terminal or PowerShell.

```sh
git clone --depth 1 https://github.com/0xCodez/astra-3d-studio.git
cd astra-3d-studio
```

Prefer a ZIP? [Download the studio](https://github.com/0xCodez/astra-3d-studio/archive/refs/heads/main.zip), extract it and open a terminal in the folder containing `AGENTS.md`, `START_HERE.md` and `adapters/`. You can skip Git this way.

Keep this terminal open. Add **that same folder** as a local project in T3 Code. The [studio's web interface](https://github.com/0xCodez/astra-3d-studio/blob/main/START_HERE.md) has its own Node.js setup. The Blender steps here run directly.

## 3. Check Blender

Run the block for your system from the studio folder. It checks Cycles and loads the studio's Blender adapter. The final `--help` stops before rendering.

**macOS · Terminal**

```sh
BLENDER="/Applications/Blender.app/Contents/MacOS/Blender"
"$BLENDER" --background --factory-startup --python-exit-code 1 --python-expr "import bpy; bpy.context.scene.render.engine='CYCLES'; print('CYCLES READY')" --python adapters/blender/study.py -- --help
```

**Windows · PowerShell**

```powershell
$blender = Get-ChildItem "$env:ProgramFiles\Blender Foundation\Blender *\blender.exe" |
  Sort-Object LastWriteTime -Descending |
  Select-Object -First 1 -ExpandProperty FullName
if (!$blender) { throw "Set the variable to the full path of blender.exe" }
& $blender --background --factory-startup --python-exit-code 1 --python-expr "import bpy; bpy.context.scene.render.engine='CYCLES'; print('CYCLES READY')" --python adapters/blender/study.py -- --help
```

**Success** means you see `CYCLES READY` followed by `usage: study.py`. If Blender lives elsewhere, set `BLENDER` or `$blender` to its executable path. If `study.py` is missing, check that your terminal is inside `astra-3d-studio`.

## 4. Build your first shot

In T3 Code, start a thread in the studio project. Paste this prompt. For a different subject, use the [blank brief](README.md#try-it-with-your-own-idea) and replace the bounce cues with your own action.

```text
A red rubber ball bounces down three limestone steps in a courtyard.
Use Blender Python and Cycles. Read AGENTS.md and START_HERE.md.
Use one local Blender scene, one moving camera and one timeline.
Set 24 fps and frames 1–120. Keep gravity and floor contact believable.

Save the script and an editable .blend in work/first-shot/.
Use relative asset paths. Make a folder renders/first-shot/.
Show frame 50 at 960 x 540 in grey clay, with mesh edges,
with base colours and with the final lighting.
Use the same geometry, camera and pose in all four views.
Show me the frames around the first bounce as well.
Stop for review. No cloud rentals, uploads or other agents.
```

**Look at the ball's edge.** Compare all four images at frame 50. If the ball jumps as you switch views, match the cameras and animation time before rendering. At impact, check the last frame in the air, the contact and the rebound.

<a href="assets/timing.png"><img src="assets/timing.png" width="100%" alt="Whitevale timing. Each twelve-frame sweep reveals another stage, followed by a hold with continuous movement."></a>

When you're happy with the previews, paste this in the same thread for a **local** render. For a cloud render, read the [GPU section](#5-optional-higgsfield-gpu) first.

```text
Use the approved scene. Render locally at 960 x 540 for the first cut.
Keep the action and camera moving for all 120 frames.
Reveal each pass from the top of the image down to the bottom.
Blend matching frames of the outgoing and incoming passes.

Frames 1–8      Grey clay
Frames 9–20     Reveal the mesh
Frames 21–44    Hold the mesh for one second
Frames 45–56    Reveal the base colours
Frames 57–80    Hold the colours for one second
Frames 81–92    Reveal lighting, reflections and atmosphere
Frames 93–120   Hold the finished shot

Save the combined RGB frames as renders/first-shot/frames/0001.png
through 0120.png. Synthesize a soft hit at each visible bounce.
Save five seconds of stereo audio as renders/first-shot/mix.wav
at 48 kHz. Verify 120 consecutive PNGs and the audio duration.
Stop before encoding. Do not overwrite an existing sequence.
```

The timing graphic marks **elapsed frames**, starting at zero. The prompt uses Blender's frame numbers, starting at one. Both cover the same five seconds.

## 5. Optional Higgsfield GPU

I used one NVIDIA L40S for Whitevale. Choose hardware after you know how much memory your scene needs. If you finished the local render, [skip to export](#6-export-the-mp4).

1. Sign in to [Higgsfield GPU](https://higgsfield.ai/gpu). If your coding client supports a remote MCP connector, use [Higgsfield’s connection guide](https://higgsfield.ai/mcp) and sign in through the browser. Confirm that your current thread can list GPUs and access Blender Studio. If the tools are missing, use the GPU dashboard or keep rendering locally.
2. Save the Blender file with its assets, scripts and any external caches. Reopen a copy from another folder to catch missing textures. Check which files will leave your computer.
3. Before starting a paid machine, check the live hourly rate and set a maximum spend. Ask for a quote first.

```text
Check Higgsfield GPU availability for Blender Studio.
List one suitable GPU, its hourly rate and any extra charges.
List exactly which files this scene needs. Do not rent or upload yet.
```

4. Once you've approved the rate and files, start **one** machine. Time a representative frame at the intended resolution with all required passes. Estimate render credits with `seconds per frame × frame count × hourly rate / 3600`. Allow for setup and transfers. If the estimate fits, use the same timeline and file names above on the remote machine instead of the local render instruction.
5. Download the frames, audio and any revised source files. Check the first and last frames, count the sequence, stop the machine and verify that the rental has ended. Encode locally.

## 6. Export the MP4

From the studio root, run these commands in Terminal or PowerShell. [FFmpeg](https://ffmpeg.org/ffmpeg-formats.html#image2-1) reads the numbered PNGs at 24 fps. The `-n` flag protects an existing output.

```sh
cd renders/first-shot
ffmpeg -n -framerate 24 -start_number 1 -i "frames/%04d.png" -i mix.wav -t 5 -c:v libx264 -crf 16 -pix_fmt yuv420p -c:a aac -b:a 192k -ar 48000 -movflags +faststart first-shot.mp4
ffprobe -v error -show_entries stream=codec_type,width,height,r_frame_rate,nb_frames,duration,sample_rate -of default=nw=1 first-shot.mp4
```

**Check the result.** The video stream should show `24/1`, `120` frames and `5.000000` seconds. The audio should last five seconds at `48000` Hz. Play it once with sound and once muted. The bounce should read either way.

| If you see this | Try this |
| --- | --- |
| A tool works in Terminal but T3 can't find it | Restart T3 after installation. Give the agent the full path to the executable you tested. |
| A double outline during a reveal | Compare the two source passes at the same frame and resolution. Check that motion blur matches. |
| FFmpeg cannot find the sequence | Check that the current folder contains `mix.wav` and `frames/0001.png`. Look for missing numbers or an extra filename prefix. |
| The first cut feels rushed | Preserve the full second of mesh and the full second of colour. Keep moving throughout both holds. |

**Ready for a bigger shot?** Render to a fresh folder at 2560 × 1440. In Whitevale each step took 15 frames at 96 BPM. I could cut every eight steps, exactly five seconds apart. [See the four locations and copy the general brief →](README.md#try-it-with-your-own-idea)

*Checked on macOS with Blender 5.3.1, [Astra 3D Studio](https://github.com/0xCodez/astra-3d-studio/tree/1d816abe0d856c2ac40818a4912c6ee3f1b3d5f7) and FFmpeg 8.1.1. The checks covered loading the Blender adapter and encoding 120 existing Whitevale frames with audio. The Windows commands are provided for PowerShell and haven't been run on a Windows machine.*
