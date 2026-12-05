# Shader quality

Shader quality gives an s&box shader quality tiers that follow the player's video
settings, the way the sbox.game tutorial "Writing shaders that respond to Quality
Settings" does it by hand. It reads a `.shader` (HLSL in the VFX wrapper), its
project includes, or a Shader Graph `.shdrgrph`, finds what makes it expensive
(sample loops, raymarch steps, blur kernels, noise octaves, parallax steps,
optional features, triplanar and noise helpers with a cheaper twin) and writes a
tiered copy beside it: Lowest, Low, Medium and High, where High is the shader as
written. The original is never changed.

```console
$ toolgun shader quality Assets/shaders/my_effect.shader --bench
```

Open it from **Tools** in the toolgun window, or **Shader quality** under Tools
in the sidebar.

## 1. Read a shader

![Reading a shader](images/shader-open.gif)

**Choose file...** (or drop the file on the window). Each part that a tier can
change is listed with where it is set (a `#define`, a constant, a number in the
loop or an attribute) and its value per tier. Below it, the texture reads and
loop passes per pixel at each tier.

Those counts follow only what the entry point (`MainPs`, `MainCs`, a Shader
Graph surface's `Evaluate`) actually calls, through every include it can find:
a function nothing calls counts nothing, of an `if` and its `else` only the
dearer branch counts, and a loop whose count is only known at run time (lights,
probe volumes) counts once. BoBiCo reads 638 textures per pixel at High and 458
at Lowest by that count. They are a guide to what a tier removes, not a
prediction of milliseconds.

## 2. Choose the tiers

![Choosing the tiers](images/shader-tiers.gif)

Type a count per tier, tick a feature on or off per tier, and pick how the
shader gets its tier:

- **Combo**: a `DynamicCombo( D_<NAME>_QUALITY, 0..3 )`, one variant per tier,
  so counts are fixed when it compiles and loops unroll. Features can turn off.
  The combo counts down from High, so a draw that sets nothing gets High.
- **Attribute**: one variant that reads the tier at run time. A count held in a
  local (`int samples = Quality * 4;`) is capped where it is set, so a step or
  an average worked out from it stays in step with the passes the loop runs.

Shader Graph surfaces (Slang) take the tier as a specialization constant
instead: each tier's pipeline keeps only its own branch.

Your edits are kept in a sidecar file beside the shader (`<shader>.quality`)
and survive the next run.

### Which video setting it follows

| Setting | Convar it reads | Lowest | Low | Medium | High |
|---|---|---|---|---|---|
| Post processing (post effects, UI) | `r_dof_quality` | Off (0) | Low (1) | Medium (2) | High (3) |
| Ambient occlusion | `r_ao_quality`, `r_ao_resolution` | Off (`r_ao_quality` 0) | Low (resolution 4) | Medium (resolution 3) | High (resolution 2) |
| Texture quality (materials, skies) | `r_max_anisotropy` | the convar only | Low (4) | Medium (8) | High and Ultra (16) |
| Shadow quality | `r.shadows.csm.maxcascades` | Low (1) | Medium (2) | High (3) | Ultra (4) |
| Volumetric fog | `r_enable_volume_fog`, `volume_fog_width` | Off | Low (60) | Medium (120) | High (192) |
| Water quality | `r.water.detail` | the convar only | Low (0) | Medium (1) | High and Ultra (2) |
| Convar only | none | | | | |

Every shader also gets its own convar, `<name>_quality`: -1 (the default)
follows the setting, 0 to 3 forces a tier. When the s&box running the game has
no such video convar (sbox-public has none for the fog), the tier stays High.

## 3. Write, measure and tune

![Writing and measuring](images/shader-write.gif)

**Write tiers** (Ctrl+Enter) writes the tiered shader (`<shader>_quality.shader`,
and tiered copies of the project includes it changes), the sidecar, the C# that
picks the tier (`Code/ShaderQuality/<Name>Quality.cs` and a system that sets
it on every scene), and with **Bench** ticked an editor tool. With
**Point the project's materials at it**, materials using the original shader
switch to the tiered one.

To measure: in the s&box editor press Play, then **Editor > toolgun > Measure
<shader> tiers**. It draws each tier for 250 frames at 1920x1080 with s&box's
GPU profiler on, then the frame without the shader, then High again, and saves a
picture of each. Back in toolgun the **Measured in s&box** table shows each
tier's GPU time, its spread, and its SSIM and PSNR against High's picture.

**Tune from bench** (`--tune`) moves a tier's counts one step: up where it saves
nothing measurable or looks too far from High (SSIM floors 0.98, 0.95 and 0.90),
down where it saves and still looks close to High. Measure again after tuning.

## What it measured

Six shaders, each its own test scene in s&box (RTX 2080 Ti, 1920x1080, 250
frames per tier). The times are the median and quartiles of the GPU pass the
shader draws in, read from the bench's per-pass profile.

| Shader | Pass | High | Medium | Low | Lowest |
|---|---|---|---|---|---|
| atmosphere_sky (stock sky) | Sky | 0.541 ms | 0.433 ms | 0.330 ms | 0.227 ms |
| my_effect (the tutorial's radial blur) | MyEffect | 0.181 ms | 0.140 ms | 0.127 ms | 0.125 ms |
| hud_glow (stock HUD glow) | AfterPostProcess | 0.151 ms | 0.144 ms | 0.127 ms | 0.121 ms |
| BoBiCo (community toon shader, parallax on) | Opaque Forward | 1.108 ms | 0.923 ms | 0.749 ms | 0.789 ms |
| rock_layers (Shader Graph triplanar) | Opaque Forward | 0.814 ms | 0.874 ms | 0.924 ms | 0.883 ms |
| advancedwater (WaterTool) | Opaque Forward | 0.074 ms | 0.074 ms | 0.074 ms | 0.076 ms |

![The sky's tiers](images/shader-tiers-atmosphere_sky.png)

The sky's raymarch: 0.54 ms at High to 0.23 ms at Lowest, with quartiles a few
hundredths of a millisecond wide. The pictures barely move (SSIM 0.9989, 0.9984
and 0.9892); Lowest's sky is slightly darker near the top.

![The tutorial effect's tiers](images/shader-tiers-my_effect.png)

The tutorial's blur: 0.18 ms to 0.13 ms. Its brightness stays the same at every
tier; fewer samples show as a doubled edge on fine detail (the text at the top
right).

![The HUD glow's tiers](images/shader-tiers-hud_glow.png)

![BoBiCo's tiers](images/shader-tiers-bobico.png)

BoBiCo's parallax: 1.11 ms at High, 0.92 at Medium, 0.75 at Low. Lowest is no
faster than Low.

![The Shader Graph rock's tiers](images/shader-tiers-rock_layers.png)

## Honest notes

- **toolgun's own verdict is more cautious than the table above.** It adds up
  every GPU pass whose time changes when the shader is taken away, which in a
  real frame includes screen-space reflections, contact shadows and the
  post-process stage, and it holds each saving against how far High moved when
  measured again at the end. On these runs that noise (0.1 to 0.8 ms) is larger
  than most savings, so it reports "none measurable" for every tier and tunes
  accordingly. The sky's High measured again came out at 1.20 ms in its Sky pass
  against 0.54 ms the first time, in both runs; we have not found why.
- **BoBiCo's pictures are not a fair comparison.** In its test scene the panels
  come out a flat grey at every tier (probably the dirt heightmap, mipmapped
  across the whole floor, averaging to grey), so SSIM is 1.0 and says nothing about how
  parallax looks at each tier. Its times do differ by tier.
- **The rock is not measurably faster.** Its Lowest tier swaps the triplanar
  reads for the axis each surface faces most (15 texture reads to 5) and the
  Voronoi noise for value noise. The picture changes (the walls darken), but the
  Opaque Forward pass does not get cheaper on this GPU.
- **The water shows nothing** in its test scene: every tier's picture is the
  same as the frame without it, and its pass costs 0.074 ms at every tier, so
  there is nothing to compare. Its only parts are noise helpers with no texture
  reads.
- **The HUD glow's Medium and Lowest** look further from High (SSIM 0.89 and
  0.90) than their 0.01 to 0.03 ms savings are worth. `--tune` raised its Low
  blur taps from 3 to 4 (SSIM 0.94, under Low's 0.95 floor).
- **Nothing set means High.** The combo counts down from High, so a draw that
  sets no tier (the editor's own viewport, a material nobody applies the tier
  to) gets the shader as written. The in-editor check could not show it in a
  picture: in one run the "follows the settings" and "nothing set" pictures
  matched each other but not the forced-High one, and in the last run the
  panel was flat grey at every tier.
