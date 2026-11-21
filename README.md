# World Map

A standalone Vintage Story world map and minimap for cylindrical worlds, Earth maps and ships. Zoom from the whole world
down to a harbour without loading screens, pan east or west across Cylinder World's seam without a jump, and read
latitude and longitude anywhere. Fast Map is not required.

> **In development (0.x).** This page describes version 0.5.5. The mid-distance view is experimental. Changes per
> version are in [CHANGELOG.md](CHANGELOG.md).

Download: [GitHub releases](https://github.com/Temporal-Poets-Society/VS-Wmap-mod/releases) or
[Mod DB](https://mods.vintagestory.at/wmap). More help: the [wiki](https://github.com/Temporal-Poets-Society/VS-Wmap-mod/wiki).

## What it does

Two styles, switched instantly:

- **Chart**: a nautical chart drawn automatically from the terrain. Parchment with darkened edges, sepia ink
  coastlines, offshore waterlines, stippled shallows, tinted shelves and depth contours (dense to 20 blocks, dotted
  beyond), land contours every 10 blocks, pen hatching on highland slopes, rivers from Earth's own courses, sea ice, a
  graticule with equator, tropics and polar circles, edge labels, a compass rose and a scale bar in sea miles.
- **Terrain**: a topographic map with hill shading and bathymetry, land coloured by climate with Earth (desert sand,
  steppe, grassland, forest, tundra, snow; rock and snow on high ground), by elevation otherwise.

Two modes:

- **Game**: the chart fills in only where you have been. Everything else is blank parchment with the graticule.
- **Creative**: the whole predicted world, for building and checking worlds.

The map follows your game mode: creative mode opens the Creative map, survival returns to the Game chart. The
**Creative / Game** button switches between them in creative mode, or anywhere with the server's `wmap` privilege or
its `AllowAllPlayers` setting. Being the server's admin (or a single-player host) is not enough: switch to creative, or
grant yourself `wmap`.

Also:

- **HUD minimap** in the same style, with the same exploration and a player heading arrow.
- **Far terrain**: with Earth, the world on the horizon past your view distance, out to 8 km.
- **Paper maps** carry what you have discovered to another player.
- **Winds**: with the Sea mod, a **Jonas barometer** shows worldwide weather and monthly prevailing winds on the map
  and minimap.
- **Waypoints and automatic markers**: the game's own waypoints on the atlas, and optional markers made when you harvest
  or look at things.

Sextant fixes, surveying, a captain's chart table and course following are planned, not implemented.

## Requirements and compatibility

- **Vintage Story 1.22.0 or later**; built and tested against 1.22.7. Other versions and mod combinations are
  unverified.
- Install on **both server and clients**. Client and server need the same World Map version.
- **Worlds made with World Map before 0.5.4 are not supported**: start a new world.

All other mods are optional and found at world start; without any of them World Map maps the terrain you have
recorded around you.

| Mod | What World Map uses |
| --- | --- |
| [Earth](https://mods.vintagestory.at/earth) | The predicted world chart: terrain, river courses, climate colours, latitude and longitude (including the Pacific seam and its sea gutter). Needed for far terrain. Earth's weather gives the barometer its air pressure. |
| [Cylinder World](https://github.com/Temporal-Poets-Society/VS-Cworld-mod) | The seam, polar ice and walls. Without Earth: an approximate continent/ocean mask with invented heights (no relief, no far terrain) and a linear latitude/longitude. |
| [Sea](https://github.com/Temporal-Poets-Society/VS-Sea-mod) | Winds (Sea 0.4.0 or later, with Earth or another registered wind provider) and the far sea's shading. |
| Astra Terra | The local solar time in the coordinates box. |
| Terra Prety and other terrain generators | Not predicted. With Cylinder World, Wmap still reads the installed ocean-map generator, so Terra Prety's continents appear approximately, without heights. Set `PredictTerrain: false` if the mask misleads. |
| Farseer | If installed, World Map leaves far terrain to it. |
| Fast Map | Not required; running both has not been playtested. |
| Other mods' map layers | Drawn on the atlas and minimap (ships, creatures, Prospect Together's chunks), with their hover text. |

Without Earth or Cylinder World, ordinary worlds show X/Z coordinates. For the integration points other mods can use,
see [For mod authors](#for-mod-authors).

## Install and open

1. Quit the game, copy `wmap_<version>.zip` into your Vintage Story data directory's `Mods` folder (on Windows
   `%APPDATA%\VintagestoryData\Mods`), replacing any previous World Map ZIP, and restart. Keep the ZIP intact.
2. For multiplayer, install the same ZIP on the server and every client.
3. Enter a world and press **M** (or your remapped world-map key), or type **`.wmap`**. **`.wmap vanilla`** opens the
   game's original map.

The atlas starts in **Chart**, centred on and following the player at 2 blocks per GUI pixel. Panning, zooming and
style changes last while the atlas window exists; a new session starts in this view again.

The HUD minimap keeps the game's player tracking, hover text and waypoint markers; F6 toggles it and Ctrl+F6 changes
its corner as usual. Set `ReplaceMinimap` to `false` and restart to keep vanilla terrain and player icons there.

The first time a world with Earth or Cylinder World starts, the server charts the whole world once in the background.
On a 204,800 × 102,400 ring this took about 70 seconds on a 16-thread desktop. The status line shows progress, and
close-up detail works meanwhile. The result is cached; each client downloads it once (about 12.5 MiB for that ring).

## Controls

| Control | Action |
| --- | --- |
| M / `.wmap` | Open or close the atlas |
| F6 / Ctrl+F6 | Toggle the HUD minimap / change its corner |
| Ctrl+Shift+V | Coordinates box in the top left corner: latitude, longitude and local time, then heading and the world's UTC time. The game's block coordinates stay on Ctrl+V |
| Ctrl+Shift+F / `.wmap far on\|off` | Far terrain on or off (also the atlas's **Far view** button) |
| Left drag | Pan; stops following |
| Mouse wheel | Smooth zoom around the cursor. Your own waypoints shrink as you zoom out; automatic markers and prospecting readings fade out between 4 and 16 blocks a pixel (a pinned one stays) |
| Right-click | Add a waypoint there with the game's own dialog. On a waypoint: edit it; on a prospecting reading: delete it. In creative mode: a small menu with the position, **Add waypoint…** and **Teleport here** (needs the `tp` privilege) |
| Space / Follow | Centre on yourself and follow |
| Home / Whole world | Fit the world |
| Chart / Terrain | Switch style |
| Creative / Game | Switch between the whole predicted world and the game chart (in creative mode or with permission) |
| Show | What the atlas draws: your waypoints, automatic markers, prospecting readings, other mods' layers |
| Ores | Show only the prospecting readings that mention one ore, coloured by its strength |
| Auto-mark | Make waypoints automatically when harvesting (starting to break or pick) and/or when sneaking while looking at something; and which kinds: berries, mushrooms, surface ore, wild beehives, resin, fruit trees, clay, translocators, traders. The server makes the marker unless one of the same name is near |
| Day / Night | Shade the night side of the world, with the line where day turns to night |
| Winds | With Sea: weather now, prevailing winds now, or prevailing winds for January to December; Off hides them |
| Ore heat | Creative map only, when enabled: see [Ore heat maps](#ore-heat-maps) |
| ° / °′ | Decimal degrees or degrees and minutes |
| Esc | Close |

Your position and the cursor position are shown below the map. Hovering a prospecting reading shows its full text, as
on the game's map.

Other commands:

- `/wmapore [ore]` (server, players with the full map): the ore heat map at your column beside the prospecting pick's
  own reading there, for one ore or all.
- `.wmap mid` (mid-distance view): what it draws and its GPU time; `.wmap mid recorded|terraces|lights [on|off]`
  switches a part live.
- `.wmap fardebug albedo|lit|off`: shows far land's colour alone, or lit without haze.

## Exploration

In the Game chart the map reveals what you have seen. By default (`ExploreBySight`) that is a small circle around you
(`SightCircle`, 64 blocks) and whatever your eye can see over the ground, all around you, out to `SightDistance`
(2048 blocks). Small hidden patches enclosed by what you see, such as the back of a hill or a hollow, are charted with
it up to the area of a `SightHoleSize` square (256 blocks). Mountains hide what lies behind them, so sailing the
Adriatic charts Italy's coast but not the Tyrrhenian side.

On a world with geography the planet is round: ground sinks below the horizon with distance (`PlanetScale`). On a
256,000-block ring, from a deck 5 blocks above the sea, the sea's horizon is about 640 blocks off, a low coast shows to
about 1,300 blocks, a 50-block hill to about 2,700 and a 150-block mountain to about 4,100. Line of sight looks over the
world chart's heights (no forests, buildings, fog or night) and needs predicted terrain; without it, or with
`ExploreBySight` off, the map charts everything within `ExploreRadius` (1536 blocks) of where you have been. It is the
same for every player whatever their view distance.

Nearby loaded terrain is recorded every four blocks, and block by block where it differs from the prediction (story
locations, your digging and building), ignoring trees and plants. Recorded terrain draws over the prediction wherever
you have been, so a wrong prediction is corrected locally.

**The unexplored map is for creative only.** The server casts every player's line of sight and keeps what they have
charted in the world save. A player without the full map receives the world chart, detail and far terrain only for land
they have seen, so a modified client cannot uncover the rest. The same holds in single-player survival. Creative
players, the `wmap` privilege and `AllowAllPlayers` get the whole predicted map.

## Winds

With the Sea mod installed, the map can show its winds.

**The Jonas barometer** is a clockwork weather glass with glowing cups that turn to winds nobody has felt yet. Carrying
one in your hotbar or backpack lets the atlas and HUD minimap show winds across the whole world, over explored and
unexplored terrain. Without a barometer or another mod's wind-sight grant, the Game chart hides winds. On an Earth world
the barometer also reads the air pressure where you stand and whether it rose or fell over the last three hours
("Barometer: 1004 hPa, falling"); a falling glass comes before Earth's storms and fronts.

Craft it from 2 brass ingots, plain glass, a Jonas oscillator, a Jonas valve, a Jonas spring and a temporal gear:

| | | |
| --- | --- | --- |
| brass ingot | plain glass | brass ingot |
| oscillator (Jonas frame) | valve (Jonas part) | spring (Jonas frame) |
| | temporal gear | |

Pick a layer from the **Winds** list above the map:

- **January … December**: the prevailing wind of that month from the provider registered with Sea (Earth supplies its
  climate and weather on Earth worlds). Dashed lines mark changes between easterly and westerly belts.
- **Prevailing now**: the same for today's date.
- **Weather now**: what is actually blowing (gusts left out). It refreshes every quarter of a game hour.

Arrows fly with the wind, like on a pilot chart. They grow longer and heavier with strength and carry one feather pair
per step: light, moderate, strong; a small circle marks a calm. With the cursor over the map, the position line reads
the wind there in knots, with its Beaufort name and belt. Without a registered wind provider, prevailing winds are
calm.

## Far terrain

Past the game's view distance, World Map draws the world as a low, hazy 3D landscape out to `FarTerrainDistance` (8192
blocks): coasts, islands and mountain ranges on the horizon, the sea as a flat plane at the water's surface. It is lit
by the game's sun and fades into the game's sky colour and weather fog. It starts slightly inside the point where the
game fades out its own chunks, so real terrain covers it where both exist. It wraps across Cylinder World's seam and,
on worlds with geography, follows the planet's curve: from Athens you see the islands and Crete's mountains, not Africa.

Out to `NearBandDistance` (1536 blocks) it is drawn from 4-block detail tiles, so the hills, cliffs, valleys and coasts
nearest the real chunks have their real shape and height; beyond that, from the world chart. Land and sea take the
game's own climate tints for grass, leaves and water, forests stand about 8 blocks above the ground, and high ground
turns to scree, rock and snow by its climate.

It needs Earth (Cylinder World alone gives only coastlines with invented heights). In survival it shows only land you
have seen: what you have charted, and what lies in your line of sight out to 8192 blocks. It shows predicted terrain,
not structures or player edits. Detail is limited by the chart: about 25 blocks per texel on a 204,800-block ring, 49
on Earth's default 1:100 ring, 489 at 1:10. World Map raises the game's camera far plane (normally 3000 blocks) while
far terrain is drawn.

### Mid-distance view (experimental)

Far terrain's near band also shows what you recorded where you have been, so a town, a harbour or your own base is
there past your chunks:

- **Recorded terrain** (`MidDistanceRecorded`): every chunk the game has loaded, out to your view distance, with the
  game's colours and block light; recorded structures are drawn as blocks at their height.
- **Terraces** (`MidDistanceTerraces`): from where your chunks fade out to `TerraceDistance` (768 blocks), two-block
  cells at whole-block heights with walls. With a view distance of 1024 or more there are none.
- **Distant lights** (`MidDistanceLights`): recorded lit places (torches, lanterns, lighthouses) as glows at night, out
  to `LightDistance` (3072 blocks).

It cannot show overhangs, bridges and arches, thin things (masts, poles, fences), ships and creatures, other players'
building since you last passed, or textures. Client only; needs far terrain.

## Paper maps

A **blank map** is crafted from eight parchments around an ink and quill (the quill is kept). Hold it and right-click:
give the map a title and tick what to draw: your **charted area**, **recorded terrain**, **waypoints**, **automatic
markers** and **prospecting readings**. The map holds everything you have discovered of those as it is when you draw
it; it does not change as you explore further.

Hand it to another player. Holding it, they right-click and tick what to copy into their own atlas. Waypoints and
readings become theirs, and those they already have are not copied twice; the charted area and terrain fill in only
where they have recorded nothing themselves. A drawn map with a blank map in the crafting grid makes a copy; the drawn
one is kept, and copies share one snapshot.

The map's content is kept in the world save (`wmap-map-<id>`); the item carries only its id, title, who drew it and
what it holds. A map is at most `PaperMapMaxMiB` (16 MiB); the most travelled test worlds needed 2–3 MiB.

## Ore heat maps

A tool for checking ore generation, not part of normal play: off by default (`OreHeatMaps: false` in the server's
`wmap.json`). When enabled, **Ore heat** on the Creative map colours the map by one ore, using the world's own deposit
generators through the game's API, for the same deposit the prospecting pick asks about. Never shown on the Game chart.

- **One ore**: about how many blocks of that ore a chunk column holds, from 1 (blue) to 10,000 (red) on a logarithmic
  scale, and what the prospecting pick's density reading would say there.
- **Ores the pick lists**: how many ores a density reading there would list. Offered only where the generators answer
  the pick's own reading (Earth).

Zoomed in, each cell is one chunk; zoomed out, cells grow. The server works the map out in tiles, every ore at once,
and stores them with the world's map tiles. With vanilla's generators a cell is known only where the server has that
chunk loaded. `/wmapore` compares a cell with the pick where you stand.

## Configuration

`ModConfig/wmap.json` is created on first load. Restart after editing it.

World setting: under **Customize > Earth**, **Wmap: explore by sight** (`wmapExploreBySight`), on by default for new
worlds. The saved world value overrides the `ExploreBySight` server setting; it may be changed after creation (restart
the world to apply it).

| Setting | Default | Meaning |
| --- | --- | --- |
| `AllowAllPlayers` | `false` | Server: the full (Creative) map for everyone |
| `PredictTerrain` | `true` | Server: predict terrain from Earth or Cylinder World. `false` charts recorded terrain only |
| `WorldChartSize` | `8192` | Server: largest side of the world chart (512–8192). 4096 uses a quarter of the memory |
| `BakeThreads` | `0` | Server: chart workers; 0 uses half the processors, at below-normal priority |
| `DiskCacheMiB` | `512` | Detail-tile cache per world (64–4096) |
| `CacheRevision` | `1` | Server: increment to rebuild all predictions |
| `ExploreBySight` | `true` | Server: chart the Game map by line of sight instead of the circle. An old `wmap.json` may hold `false` |
| `ExploreRadius` | `1536` | Server: blocks charted around a player without line of sight (32–4096) |
| `SightDistance` | `2048` | Server: blocks line of sight reaches at most (512–16384); the planet's curve usually ends it sooner |
| `SightCircle` | `64` | Server: blocks always charted around a player with line of sight (16–1536) |
| `SightHoleSize` | `256` | Server: enclosed hidden patches up to the area of a square this wide are charted too (0–1024; 0 off) |
| `PlanetScale` | `1` | Server: the planet's radius for line of sight and far terrain, as a multiple of the world's circumference / 2π (0–16). Larger shows farther; `0` is flat |
| `AutoMarks` | `true` | Server: make automatic markers for players who ask |
| `AutoMarkLimit` | `1000` | Server: automatic markers a player may have (10–10000) |
| `PaperMaps` | `true` | Server: players draw and read paper maps |
| `PaperMapMaxMiB` | `16` | Server: largest paper map (1–256 MiB); the drawer is told to leave out recorded terrain above it |
| `OreHeatMaps` | `false` | Server: ore heat maps on the Creative map and `/wmapore` |
| `BarometerRange` | `3000` | Legacy (500–12000); no longer limits the worldwide wind display |
| `ShareWorldChart` | `true` | No longer used |
| `DevelopmentMode` | `true` | Client: the Creative map is on; set from the game mode whenever it changes |
| `DefaultStyle` | `0` | Client: 0 chart, 1 terrain |
| `DecimalDegrees` | `false` | Client: coordinate format |
| `ReplaceMinimap` | `true` | Client: draw World Map terrain in the HUD minimap |
| `RightClickTeleport` | `true` | Client: in creative mode, a right-click on the atlas offers Teleport here |
| `ResidentTiles` | `384` | Client: detail tiles kept in memory (128–768) |
| `AtlasPages` | `2` | Client: 2048² detail pages on the GPU, 16 MiB each (1–4) |
| `DetailBias` | `1` | Client: 1 draws detail up to one texel per pixel, 0 halves detail work |
| `ObservedRadiusChunks` | `4` | Client: loaded-terrain recording radius (1–8) |
| `RecordObservedTerrain` | `true` | Client: record nearby loaded terrain |
| `AutoMarkOnUse` / `AutoMarkOnSneak` | `true` | Client: mark when you start harvesting or breaking / when you look at something while sneaking |
| `AutoMarkKinds` | all | Client: kinds marked automatically (the Auto-mark list) |
| `ShowWaypoints`, `ShowAutoMarks`, `ShowProspecting`, `ShowOtherLayers` | `true` | Client: the Show list |
| `ProspectingOre` | `""` | Client: the ore filter; empty shows every reading |
| `CoordinatesHud` | `true` | Client: the coordinates box in the top left corner (Ctrl+Shift+V) |
| `CoordinatesHudTime` | `true` | Client: the clocks in that box. Local: Astra Terra's local solar time where installed, else the solar time at Earth's or the map's longitude, else the game's hour. UTC: the solar time at longitude 0, shown only where it differs from the local clock |
| `DayNightOverlay` | `false` | Client: shade the night side on the atlas |
| `WindLayer` | `1` | Client: remembered wind layer; 0 off, 1 weather now, 2 prevailing now, 3–14 January–December |
| `FarTerrain` | `true` | Client: draw far terrain past the view distance |
| `FarTerrainDistance` | `8192` | Client: blocks to the far terrain's horizon (2048–16384) |
| `FarTerrainDetail` | `1` | Client: far terrain mesh, 0 low, 1 normal, 2 high |
| `FarTerrainNearBand` | `true` | Client: draw far terrain from 4-block detail tiles out to `NearBandDistance` |
| `NearBandDistance` | `1536` | Client: blocks to the near band's outer edge (768–1536) |
| `FarTerrainClimate` | `true` | Client: the game's climate colours and forest canopy on far terrain |
| `MidDistanceRecorded` | `true` | Client (experimental): draw recorded terrain and structures in far terrain |
| `MidDistanceTerraces` | `true` | Client (experimental): terraces out to `TerraceDistance` |
| `MidDistanceLights` | `true` | Client (experimental): recorded lights as glows at night out to `LightDistance` |
| `TerraceDistance` | `768` | Client (experimental): blocks to the terraces' outer edge (256–768) |
| `LightDistance` | `3072` | Client (experimental): blocks within which recorded lights are drawn (1024–3584) |

## Memory and storage

The world chart is 128 MiB of video memory at 8192 × 4096, plus 43 MiB of mipmaps (`WorldChartSize: 4096` needs a
quarter). Detail pages add 16 MiB each, including one HUD minimap page. Far terrain adds about 1.6 MiB of mesh buffers
(2.6 MiB with the near band) and the near band and climate tiles 12.4 MiB of textures; the exploration mask is about
27 MiB, the latitude/longitude lookup 8 MiB, and the mid-distance view about 30 MiB. Charting needs roughly 300 MiB of
temporary server memory once.

Under the game's `Wmap` data folder, `server/<hash>` and `client/<hash>` hold the world chart and detail tiles:
disposable caches, removed after two weeks unused. `observed/<hash>` holds your recorded terrain; back it up if it
matters. What each player has charted is kept in the world save (`wmap-charted-<player>`).

## For mod authors

- **Wind sight**: another mod (for example a ship with a mounted barometer) grants wind sight by setting the player
  entity's watched string attribute `wmapWindSight` on the server to a short description of the source, such as
  "the Santa Maria's binnacle", and removing it when it no longer applies. World Map clears it when a player joins.
- **Wind instruments**: an item counts as a wind instrument when its attributes set `wmapWindInstrument: true`.
- **Far sea shading**: World Map's far-terrain shader programs declare the uniforms `seaNightFloor`, `seaSkyReflect`,
  `seaWaveCount` and `seaWave[24]` and shade the far sea with them (night floor, sky reflected by Fresnel, wave normals
  fading out with distance). A water mod sets them when the game uses those programs; Sea does. Without one they stay
  zero.
- **Map layers**: other mods' native map layers are drawn on the atlas and minimap, and their hover text reaches the
  atlas's hover box.
- **Integrations** with Earth, Cylinder World, Sea and Astra Terra are made by reflection at world start; a missing or
  changed member is named in the log.

**How it draws.** The server samples the world's terrain generator once into an 8192 × 4096 world chart whose texels
store meaning, not colour: distance to the coast, height relative to the sea, ice, and distance to the nearest river.
The client uploads it as one mipmapped, wrap-around OpenGL texture, and a shader draws the chosen style per screen
pixel, so the seam is continuous and switching style never re-renders tiles. Finer 128 × 128 detail tiles are sampled
on demand by the server and cached on both sides. Predictions never generate chunks.

## Known limitations

- Predictions cannot reproduce every later generation pass, structure or player edit, and they are not a source of
  navigable depth for ships.
- Cylinder World's seasonal sea ice is not shown by season; sea ice follows its static Arctic rule.
- Other terrain generators are not predicted; Terra Prety appears flat and approximate, without far terrain.
- Graticule labels sample the geography along the map edges; very close to Earth's Pacific shear they can sit a few
  pixels off their lines.
- Physical charts, sextant fixes, routes and the captain's table are not implemented. The atlas's Show filters and zoom
  fading do not apply to the HUD minimap, which the game draws. Automatic markers know the game's own blocks only:
  other mods' berries or ores are not marked.
- A paper map that is burned or lost leaves its content in the world save. Maps cannot yet be previewed on the atlas
  before copying, cut to an area, or copied waypoint by waypoint. The terrain on a map comes from the drawer's client
  and is checked for format only, so a modified client could draw false terrain; the charted area comes from the
  server's record.
- The mid-distance view's lights have no rhythm (a lighthouse does not flash).
- A strip of the world under 4 blocks wide at its east or south edge (a ring that is not a multiple of 4 blocks) gets no
  four-block recording at the coarser levels.

## Build and test

Windows, .NET 8 SDK and .NET 10 runtime, Vintage Story 1.22.7:

```powershell
.\tools\Prepare-References.ps1 -GamePath "$env:APPDATA\Vintagestory"
dotnet build Wmap.csproj -c Release          # writes release\wmap_<version>.zip
dotnet run --project tests/WmapTests/WmapTests.csproj -c Release
```

The core suite checks the distance transform against brute force, the seam, encodings, codecs, the bake, rivers and
detail selection.

`tools/Run-Smoke.ps1` (after `dotnet build tests/SmokeMod/SmokeMod.csproj -c Release`) starts an isolated local server
with the companion mods, bakes the real world chart and runs client, permission, GUI and polar checks, and renders the
production shader in a hidden OpenGL context. It takes the companion packages from your `Mods` folder or from
`-EarthZip`, `-CylinderZip`, `-HydrologyZip`, `-SeaZip` and `-AstraZip`, and reads its server configuration
from an Earth checkout in a sibling folder named `Earth` (`testserver/serverconfig.json`). Never install the smoke-test
mod in a normal world: it shuts its server down when done.

To design or tune a style without starting the game, `python tools\shader-preview\serve.py [raster]` serves a browser
preview of `src/Client/Shaders/map.frag` against a world raster from an Earth smoke run (the newest one by default).
Press R after editing the shader; S switches style, D switches mode, and the URL keeps the view.

## Credits and licence

World Map is by Andris.

**AI disclaimer:** All code in this mod was created using AI tools. The ideas and design are mine, and I have put extensive work into testing, refining and improving the mod.

It is licensed under the GNU General Public License v3.0; see [LICENSE](LICENSE).
