# macOS

s&box has no macOS build. toolgun runs its Windows build on a Mac under Wine,
and sets everything up in one go:

```console
$ toolgun setup
$ toolgun project open ~/MyGame
```

`toolgun setup` (or **Set up s&box** in the [GUI](GUI)) installs what is
missing and checks each step. The only thing you do is sign in to Steam once,
in the window it opens, with **Remember me** ticked. Everything goes into
`~/Library/Application Support/toolgun/wine`.

## Performance

testbox on an M1 MacBook Air with 8 GB:

| | Without toolgun's fixes | With them |
|---|---:|---:|
| Start to editor window | 58 s | 46 s |
| Frame rate | 23 fps | 60 fps |
| Memory | 6.25 GB | 5.1 GB |

## Limits

- Gizmo lines are one pixel wide, and component icons (camera, light, text) do
  not draw: Metal has no geometry shaders.
- Steam runs offline on the Mac, so s&box's online features (workshop
  downloads, sign-in to its services) need Steam online with your account not
  playing on another computer at the same time.
- 8 GB of memory works but swaps; 16 GB is comfortable.
- Keep the Mac unlocked while s&box starts.
