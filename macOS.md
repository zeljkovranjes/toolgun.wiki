# macOS

s&box has no macOS build: its engine is closed native code for Windows and
Linux x64 only. toolgun runs the Windows build under Wine on a Mac, in its own
Wine prefix, and sets it all up in one go:

```console
$ toolgun setup
$ toolgun project open ~/MyGame
```

`toolgun setup` (or **Set up s&box** in the [GUI](GUI)) does every step and
checks each one again. The only thing you do is sign in to Steam once, in the
window it opens, with **Remember me** ticked.

| Step | What toolgun does |
|---|---|
| Rosetta 2 | Installs it through the macOS password dialog when it is missing |
| Wine | Downloads Gcenx's Wine 11 build (x86-64 through Rosetta 2, Vulkan through its MoltenVK) into toolgun's settings folder |
| Prefix and Steam | Makes the prefix and installs Windows Steam in it: s&box's `SteamAPI_Init` needs a Steam of its own kind. Steam's sign-in window paints black under Wine, so toolgun puts a small wrapper in front of its web helper that starts it without the GPU |
| s&box | Installed by that Steam, with .NET from s&box's own redistributables |
| Hook | The [hook](Hook) with the Mac fixes below |

Everything lives under `~/Library/Application Support/toolgun/wine`.

## What the hook fixes on a Mac

| Problem | Fix |
|---|---|
| The renderer refuses the GPU: MoltenVK reports 1280 sampled images and 80 samplers per set, s&box asks for 65536 and 2048 | The two limits are raised in memory for Apple GPUs under Wine |
| Gizmo lines need a geometry shader, which Metal does not have; the failed pipeline was retried every frame | Gizmo lines draw with the solid material's shaders (one pixel wide), and a pipeline MoltenVK failed is not tried again |
| Steam signs the Mac out whenever the same account plays on another computer, and the editor quits with it | Steam starts offline once an account is remembered; the editor skips the 10 s wait for a web sign-in offline Steam cannot give |
| .NET's dynamic PGO compiles 12,000 methods more for no gain | Off under toolgun's Wine |

## Performance

testbox on an M1 MacBook Air with 8 GB, idle editor:

| | Before | After |
|---|---:|---:|
| Process start to editor window | 58 s | 46 s |
| Frame rate | 23 fps | 60 fps (vsync) |
| CPU | 180% | 115% |
| Memory (compressed included) | 6.25 GB | 5.1 GB |
| .NET heap | 1.8 GB | 0.84 GB |

## Limits

- Gizmo lines are one pixel wide, and component icons (camera, light, text) do
  not draw: both use geometry shaders.
- Online features (sign-in to s&box's services, workshop downloads) need Steam
  online with the account not playing on another computer.
- 8 GB works but swaps; 16 GB is comfortable.
- Wine started while the screen is locked gets no display: `toolgun setup`
  checks that the Mac is unlocked.
