# Earth Atmosphere Mod — Project Rules

1. Single-player integrated server & 1:1 Earth lock:
   - Run all simulation, world-start detection, saves, and /atmos commands on the logical server (which runs automatically inside local single-player worlds as well as dedicated servers). Save atmosphere state inside the local world save folder.
   - Accept 1:1 Earth worlds from Tellus (configured at 1:1m scale), TerraPlusPlus, or Terra 1 to 1. If Tellus real-time weather sync is active, override/disable it so AtmosphereEngine is the sole weather authority.
   - Account for map projection distortion (including Mercator sec(latitude) horizontal scaling at mid-latitudes) during the 1,000-block spawn check so 1:1 worlds at any latitude pass while vanilla seeds and scaled Earth maps (such as 1:100 to 1:1000) are rejected with a clear startup log message.

2. Pure physics, zero random storm spawners:
   - Never create scripted storm objects or random spawn/despawn timers during normal simulation ticks. Only explicit operator commands (/atmos inject and /atmos clear | /atmos killall) may perturb or reset grid fields.
   - Maintain a multi-level global grid (surface, 850 hPa, 500 hPa, 200 hPa) with seasonal solar heating, ocean heat transport (including Gulf Stream and Kuroshio warm currents), SST, land/lake masks, snow/ice cover, and real-world elevation.

3. All storm regimes emerge from grid fields:
   - Continuous high- and low-pressure systems spin oppositely by hemisphere via Coriolis force; decaying tropical cyclones retain advected moisture plumes that can track inland (including into the US Southwest) and trigger heavy terrain-driven rain.
   - Extratropical cyclones and nor'easters from baroclinic horizontal temperature contrasts and coastal land-sea gradients.
   - Tropical cyclones (hurricanes, typhoons, cyclones) from SST >= 26.5 C, vertical wind shear < 10 m/s, moist mid-level air, and nonzero Coriolis force; weaken naturally over land, cold water, high shear, or dry air.
   - Fronts, atmospheric rivers, and vertical precipitation profiles from temperature and moisture advection.
   - Convective cells (squall lines, supercells, hail, tornadoes) instantiated deterministically from cell CAPE and low-level shear/helicity, never RNG.

4. Vanilla Minecraft visuals grammar:
   - Keep flat blocky cloud layers, pixel-aligned particles, sky/fog darkening, and diegetic instruments with zero modern HUD clutter.

5. Diegetic weather blocks (vanilla 16x16 pixel style):
   - Cache (lat, lon) and elevation from ProjectionAdapter on placement; poll AtmosphereEngine every few real seconds, never every tick.
   - Doppler Radar Block: sweeps a configurable real-world radius (default 250 km = 250,000 blocks) straight from the global grid (working across unloaded chunks), respects elevation line-of-sight/terrain beam blockage, and renders reflectivity, phase (rain/snow/sleet/freezing rain), and radial velocity onto a chunky map-palette screen or connected item-frame map wall, supporting multi-radar mosaics.
   - Anemometer / Wind Vane Block: rotates cups by wind speed and vane by (u, v) direction; outputs comparator redstone (0-15) scaled to wind speed.
   - Barometer Block: shows sea-level pressure (hPa) and 3-hour tendency (falling/steady/rising) on a pixel dial with configurable redstone threshold output.
   - Rain Gauge / Thermometer Block: tracks accumulated precipitation, snow depth, surface temperature, and vertical phase profile; right-click prints a compact station report in chat.

6. Dramatic blocky storm visuals:
   - No smooth volumetric noise, soft billboard smoke, or photorealistic spheres. Build all storm structures from axis-aligned or cleanly rotated flat-shaded rectangular slabs/voxels with crisp face shading (bright tops, mid sides, dark undersides).
   - Map atmosphere layers and convective state to recognizable silhouettes: multi-tier cirrus/stratus decks, spiral hurricane rainbands with a stadium eyewall and clear eye, towering cumulonimbus anvils with lowered wall clouds, tiered shelf-cloud wedges on cold fronts, and rotating stacked-ring tornado funnels with surface-matched pixel debris.
   - Render distant storm structures straight from the global grid past normal chunk render distance.
   - Use hard-stepped storm sky tints (slate-gray overcast, subtle green-gray hail cores, backlit sunset anvils), tilted pixel-aligned rain/snow/hail particles, and jagged right-angle lightning bolts illuminating nearby cloud undersides.

7. Surface feedback, flash flooding, acoustics, clock rules, and operator commands:
   - Lock storm motion to real elapsed UTC seconds, unaffected by sleeping or /time set. Save AtmosphereEngine state in the world directory and advance offline gaps with fixed stable substeps.
   - Couple surface effects to grid fields: reversible coastal storm surge from pressure drop + onshore wind, snowpack/ice glaze accumulation and melt, wind push on entities/projectiles/boats, and dry-wind fire risk. Gate destructive block damage behind a gamerule defaulting to false.
   - Track surface soil saturation and infiltration capacity (reduced on steep rock, frozen ground, and drought-hardened soil). Route excess runoff (intense rainfall + rapid rain-on-snow melt minus infiltration) downhill along the 1:1 Earth elevation gradient so valleys, canyons, and arroyos experience delayed, reversible muddy flash-flood crests even when rain fell upstream.
   - Add roof-occlusion sound checks and speed-of-sound thunder delay (~3 s per km).
   - Provide operator commands (permission level 2+, usable in local single-player with cheats enabled):
     * /atmos inspect — prints column pressure, wind, shear, CAPE, SST, elevation lapse rate, and precipitation phase/SLR at the player's coordinates.
     * /atmos map — exports a global PNG snapshot of pressure, wind, and precipitation.
     * /atmos step <hours> — advances physics using fixed stable substeps.
     * /atmos speed <multiplier> — sets the live simulation time scale (default 1.0 = real-time UTC seconds; saved per world) using fixed stable physics substeps so high multipliers never cause numerical instability.
     * /atmos inject <type|random> [lat lon | here] [intensity] — stamps a physically balanced pressure, wind, temperature, and moisture anomaly for the requested regime (tropical_wave, hurricane, noreaster, cold_front, warm_front, atmospheric_river, blizzard, ice_storm, lake_effect, supercell, tornado) into the grid fields so it still evolves and decays under normal atmospheric physics.
     * /atmos clear (alias: /atmos killall) — resets all global grid anomalies and sub-grid convective cells back to the current date's baseline seasonal climatology.

8. Altitude lapse rate, snow types, foliage sway, and wind acoustics:
   - Adjust cell temperature to exact block/player Y altitude (1 block = 1 meter on 1:1 Earth) using moisture-dependent lapse rates (~6.5 C/km moist, up to ~9.8 C/km dry).
   - Resolve precipitation phase and snow liquid-water ratio (SLR) per column altitude: dry powder snow (~15:1 to 20:1+ SLR in -12 C to -18 C air), heavy wet snow (~5:1 to 8:1 SLR near -2 C to 0 C), sleet, and freezing rain glaze.
   - Client foliage sway: bend grass, ferns, flowers, crops, and leaves along the interpolated (u, v) wind vector using a traveling gust wave with crisp vertex offsets.
   - Layered wind audio: crossfade open-plain/ridge whistle, forest leaf rustle, corner/eave howl, and roof-occluded indoor rumble scaled by wind speed, gustiness, and air density.

9. Edge cases and compatibility:
   - Wrap longitude seamlessly across the +/-180 degree antimeridian and apply polar filtering above 75 degrees latitude so shrinking cell widths never blow up.
   - Disable vanilla random rain, clear, and thunder timers so AtmosphereEngine owns all weather state.
   - Trigger tight stepped cloud-deck/whiteout fog when player Y sits inside saturated low cloud or heavy blowing snow.
   - Expose a client config toggle for custom foliage vertex sway for shader/performance-mod compatibility.

10. Orographic lift and rain shadows:
    - Compute terrain slope from the 1:1 Earth elevation field and vertical motion w_oro = u * dh/dx + v * dh/dz in each grid cell.
    - On windward slopes (w_oro > 0), cool lifted air at the moist lapse rate (~6.5 C/km), condense excess moisture into orographic rain/snow, and subtract precipitated water directly from the advected moisture field.
    - On leeward slopes (w_oro < 0), suppress condensation and warm descending air at the dry adiabatic lapse rate (~9.8 C/km) so downwind regions dry out naturally and generate warm, gusty downslope winds (such as Chinooks).

11. Mesoscale boundary-layer details (blocky Minecraft grammar):
    - Evaporative downdrafts & outflow boundaries: evaporate part of rain falling through dry sub-cloud air to cool the air, render mid-air disappearing rain streaks (virga), and spread cold outflow gusts outward; kick up blocky pixel dust walls (haboobs) over dry soil/sand and add lift where outflow boundaries collide.
    - Nocturnal drainage & inversions: pool cold air in low basins on calm clear nights to form trapped blocky valley fog that breaks up with daytime mixing or wind.
    - Downwind smoke plumes: advect smoke concentration from active dry-wind fires along the lower-level wind vector, rendering stepped haze layers and orange-red blocky sun/sky tinting downwind.
