<img src="assets/cover.png" width="100%" alt="Astra 6.3 in Motion — Blender and Higgsfield GPU. A white-haired traveller crosses a meadow beneath a bridge in the clouds.">

**[Full installation guide · Mac & Windows →](INSTALL.md)** &nbsp; · &nbsp; [Copy the prompt](#try-it-with-your-own-idea) &nbsp; · &nbsp; [See Whitevale](#how-i-used-it-in-whitevale)

**Turn your own Blender shot into a moving breakdown.** Start with a grey model, reveal the mesh, bring in the materials, then let the light change the scene. The camera and subject keep moving through all four stages.

<img src="assets/workflow.png" width="100%" alt="GPT-6.3 Astra in T3 Code plans the shot and writes Blender Python. Blender handles the scene and animation. A Higgsfield GPU runs Cycles. FFmpeg combines frames and sound.">

## Try it with your own idea

Fill in the three brackets and give this brief to **GPT-6.3 Astra** in [T3 Code](https://t3.codes/) or your coding workspace.

```text
Build a five-second Blender shot at 24 fps.
[Subject] is [doing one action] in [a place].

Pick one camera move. Show me the same moment in clay,
wireframe, materials and final light before rendering the shot.
Keep the camera, pose and frame number identical across passes.

Start with 8 frames of clay. Reveal each new pass from the top
down over 12 frames. Hold the full wireframe for 24 frames,
the materials for 24 frames and the finished look for 28 frames.
Keep the action moving during every hold.

Sync one sound to a visible contact. Check the timing locally
before using a cloud GPU. Export an MP4 with sound.
```

**Check the overlap.** At frame 50, compare wireframe 50 with materials 50. The silhouette should line up. If the camera or pose changes, fix that before blending the two images.

**Render a test first.** I ran [Blender](https://www.blender.org/) Cycles on an NVIDIA L40S through [Higgsfield GPU](https://higgsfield.ai/gpu). You can use local hardware too. For a cloud render, time a representative frame, check the rate, save your results and confirm the machine has stopped.

## How I used it in Whitevale

The first cut revealed the materials so quickly that I could barely see the wireframe. I gave the wireframe and the materials one full second each. The girl kept walking.

<a href="assets/timing.png"><img src="assets/timing.png" width="100%" alt="Five seconds at 24 fps. Hold clay for 8 frames, sweep for 12, hold wire for 24, sweep for 12, hold materials for 24, sweep for 12, hold final light for 28."></a>

**The trick was in her feet.** At 96 BPM, one beat takes 15 frames. I put a footstep on each beat. Eight steps fill exactly five seconds, so I could change the whole world on a heel strike at 5, 10 and 15 seconds.

### Four places, one continuous walk

| 01 · Waterside Arcade | 02 · Bell Garden |
|:--|:--|
| [![Stone arches framing a distant castle, with the traveller between two reflecting pools](assets/whitevale/01-arcade.jpg)](assets/whitevale/01-arcade.jpg) | [![Sunlit grass and wildflowers beneath the stone bridge in Bell Garden](assets/whitevale/02-bell-garden.jpg)](assets/whitevale/02-bell-garden.jpg) |
| **03 · Temple of Seven Winds** | **04 · High Meadow** |
| [![The traveller follows a line of pennants to a red and gold temple](assets/whitevale/03-seven-winds.jpg)](assets/whitevale/03-seven-winds.jpg) | [![Sheep grazing near the traveller, with a high aqueduct rising out of the clouds](assets/whitevale/04-high-meadow.jpg)](assets/whitevale/04-high-meadow.jpg) |

Open any still at **2560 × 1440**. Each comes from the same point in its five-second shot, half a second before it ends.

**Final edit** · 20 seconds · 24 fps · 480 frames · 32 steps · Stereo sound · [FFmpeg](https://ffmpeg.org/)

---

Whitevale by [DipperPol](https://github.com/DipperPol) · Built with the [Astra 3D Studio](https://github.com/0xCodez/astra-3d-studio) workflow by 0xCodez.
