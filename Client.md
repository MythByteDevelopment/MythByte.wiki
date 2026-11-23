# Client

The desktop client is a MonoGame DesktopGL game (`src/MythByte.Client`) that runs on Windows and Linux.

## Startup
`Program.cs` builds the generic host, calls `RegisterNetworking()` and `RegisterClient(configuration)`, resolves `MythByteGame` from DI and runs it on the main thread.

## Settings (`appsettings.json`, section `Client`)

| Setting | Default | Meaning |
|---|---|---|
| WindowWidth | 1280 | Start width of the window |
| WindowHeight | 720 | Start height of the window |
| Fullscreen | false | Start in fullscreen |
| TargetFramesPerSecond | 60 | Fixed update rate |
| StartMap | Content/Maps/start.tmj | Map loaded by the world screen, relative to the client folder |

Bound to `ClientOptions` and validated on start.

## Rendering
- Everything is drawn to a 1920 x 1080 render target (`VirtualScreen`).
- The target is drawn to the window with point sampling. `Letterbox.Fit` keeps 16:9 with black bars; windows of at least 1920 x 1080 use whole-number scales so pixels stay sharp.
- The window can be resized freely.
- Text uses the built-in 5 x 7 `PixelFont`.
- Images are PNG files copied to the output and loaded at runtime by `TextureCache` (`Texture2D.FromFile`), so no content pipeline is needed yet. Screens draw them through `ICanvas.Sprite(path, source, destination)`.
- Colours come from the sober medieval `Palette`.

## Controls

| Action | Keyboard | Gamepad |
|---|---|---|
| Up / Down / Left / Right | Arrows or WASD | D-pad or left stick |
| Confirm | Z or Enter | A |
| Back | X or Escape | B or Start |

Screens only ask for actions (`IInputService.IsDown` / `IsPressed`), never for keys.

## Screens
`ScreenManager` keeps a stack of screens.

- `Push` puts an overlay on top (pause menu); `Pop` removes it.
- `Replace` fades to black, swaps the whole stack and fades in again (0.25 s each way). During a fade no screen receives input.
- Only the top screen is updated; overlays are drawn on top of the screen below.

| Screen | What it does |
|---|---|
| Title | Name, blinking "Press Enter", version bottom right. Confirm starts, Back quits |
| World | Draws the start map, camera follows the player marker, arrows/WASD move one tile, Back opens the pause menu |
| Pause menu | Resume, Title Screen, Quit |

## Maps
Maps are made in [Tiled](https://www.mapeditor.org/) and stored in `src/MythByte.Client/Content/Maps`, tilesets in `Content/Tilesets`.

Rules for a map:
- Orthogonal, not infinite, 64 x 64 px tiles.
- Saved as Tiled JSON: maps as `.tmj`, tilesets as `.tsj` next to their PNG (embedded tilesets also work). In Tiled, keep the tile layer format on CSV so `data` is a plain array (not Base64).
- Object layers are allowed but not read yet.
- Map properties `spawnX` and `spawnY` (int) give the player's start tile.

| Layer | Drawn | Meaning |
|---|---|---|
| Ground | Yes | Floor tiles |
| Decoration | Yes, on top of Ground | Trees, rocks, fences, lanterns |
| Collision | No (hidden in Tiled) | Any tile blocks walking |
| Encounter | No (hidden in Tiled) | Any tile marks an encounter zone (used from US28) |

`TiledMapReader` (in `MythByte.Shared.Maps`) reads a map into a `TileMap` with a `System.Text.Json` source generator (`TiledJsonContext`); it removes Tiled's flip flags and throws a clear error for unsupported maps. The game server copies the same `.tmj` and `.tsj` files to its output, so client and server read the same collision and encounter data.

The placeholder tileset (`placeholder.png`) has grass, dirt, cobblestone, water, stone wall, tall grass, wood floor, tree, bush, flowers, rock, fence, lantern and two marker tiles for collision and encounter. It is temporary: US26 removes it together with `start.tmj` once the real tilesets (US06) and starting world exist.

## Camera
`Camera.TopLeft` centres the view on the player and clamps it to the map edges. A map smaller than the 1920 x 1080 view is centred. `MapRenderer` only draws the tiles inside the view.
