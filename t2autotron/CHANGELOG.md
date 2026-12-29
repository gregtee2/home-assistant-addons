## [2.1.284] - 2026-12-29
### Added
- **Sub-Graph rename & resize:** Added an explicit ✏️ Rename button next to the Sub-Graph title and a bottom-right ↘ drag handle to resize Sub-Graph nodes. Size is stored in `properties.width`/`height`, persisted through `serialize()`/`restore()`, and respects the height needed for exposed sockets. New Sub-Graphs now start at 240×160.

## [2.1.283] - 2026-12-29
### Fixed
- **Sub-Graph enter/exit navigation:** Prevented concurrent Sub-Graph transitions and node/group duplication on exit, fixed locked/unlocked Backdrop group restoration, preserved boundary exposed ports on exit, and paused auto-save while inside a Sub-Graph.

## [2.1.282] - 2026-12-29
### Fixed
- **Station weather history on HA Ingress:** Fixed double-prefixed `/api/hassio_ingress/<token>` URLs that caused `History request failed (404)` in the Station History viewer on the Home Assistant add-on.

## [2.1.281] - 2026-12-29
### Added
- **Station weather history:** Store Ambient readings with hourly/daily summaries, expose history/backfill APIs, and add a full-screen interactive chart viewer with live updates.
- **Weather history fixes:** Correct rain aggregation, serialize duplicate-safe writes, limit startup backfill, and protect/cap manual backfill requests.

## [2.1.280] - 2026-12-28
### Fixed
- **Forecast Logic (browser + backend):** Socket listeners now always read live settings, keep daily and hourly results without wiping each other, and ignore hourly payloads from other days (e.g. clicking another day in the 5-Day Forecast panel). Fixed `hourlyDayOffset` window anchoring so future-day offsets evaluate that day's hours, and fixed percentage handling so `1%` rain chance stays `1%` instead of `100%`.
- **Rain Suspend (browser + backend):** Track `rain` and `hold` rising edges independently so one active input never masks the other; persist `lastRain`/`lastHold` alongside `suspendUntil` in the backend so restarting mid-rain does not extend the pause; fixed local default state directory to `v3_migration/Saved_Graphs`; added live on-screen status redraw when suspension changes.
- **Clip Tray & Validation:** Deleted clips now stay deleted across relay polls until their content changes; both the background poller and clip routes now load `node-catalog.json` automatically (and the add-on Docker image ships it) for full node/socket validation.
- **Sample Sprinkler Clip:** Forecast Logic now only holds watering for that day while actual rain triggers the 3-day suspension (`triggerMode: "rain"`); removed duplicate copy in `tools/`.

## [2.1.279] - 2026-12-28
### Fixed
- Forecast Logic and Rain Suspend output sockets now render on the right side of the node (label-first, flex-end), matching every other node; inputs stay socket-first on the left.

## [2.1.278] - 2026-12-28
### Fixed
- Insert Clip now pastes immediately: the paste function was only published after the first keypress, so clicking a clip before pressing any key showed "Editor is not ready yet".

## [2.1.277] - 2026-12-28
### Added
- **Forecast Logic node** (browser + 24/7 backend engine): precipitation-probability thresholds from the same forecast services the 5-Day Forecast panel uses — daily max over N days and hourly max over the next N hours, with boolean and raw-% outputs.
- **Rain Suspend node** (browser + backend engine): latches a suspension for N days (or hours) on the rising edge of rain or a forecast hold; the backend persists `suspendUntil` to disk so suspensions survive restarts.
- **Insert Clip**: Dock button that lists agent-authored graph fragments ("clips") and pastes them as disconnected islands offset from the live graph — nothing is auto-wired. Clips arrive via a token-protected desktop relay (new `clip_relay_url` / `clip_relay_token` add-on options) that the add-on polls, validating every clip against the node catalog before it enters the tray. Direct `POST /api/engine/clips` submission is also supported.

## [2.1.276] - 2026-12-28
### Fixed
- HA Generic Device dropdown no longer shows ghost devices: HA keeps "restored" states for entities whose integration is gone (e.g. leftover `valve.*` entries from an old setup) — those now get filtered out of the device list instead of 404ing when selected, and duplicate dropdown entries for the same entity are deduped. (Rain Bird zones are `switch.*` entities; use the Switch filter.)

## [2.1.275] - 2026-12-28
### Added
- HA Generic Device now supports HA **valve** entities (e.g. RainBird irrigation zones): valves appear in the device dropdown with a new "Valve" filter, and on/off triggers send `valve.open_valve` / `valve.close_valve` instead of `turn_on` / `turn_off`, in both the browser and the 24/7 backend engine.

## [2.1.274] - 2026-12-22
### Fixed
- Blank graph after returning to a backgrounded browser tab (proper fix): on startup the editor now actually restores the freshest saved graph — local copy or the server's last-active copy, whichever is newer — instead of skipping restore whenever a local copy existed. Works in the Home Assistant add-on panel too. Save and Import now stamp a timestamp so freshness comparison is meaningful, and the "graph loading" flag is only treated as stale after 15s so a genuine in-progress load is never saved half-done.

## [2.1.273] - 2026-12-22
### Fixed
- Blank graph after returning to a backgrounded browser tab: the tab-hide "save my graph" backup could be silently skipped when the load-in-progress flag was stuck (background tabs throttle timers), and the startup restore skipped the server copy whenever any local copy existed. The backup push now clears a stale flag and retries, and startup now restores the freshest available graph (local vs. server, compared by timestamp) so a discarded or reloaded tab never lands on a blank canvas.

## [2.1.272] - 2026-12-14
### Fixed
- All-in-One Color Control: the backend engine node now derives its color from the node's RGB sliders instead of a stale legacy `hueShift` property, so colors set in the browser (e.g. Red/Green sconce scenes) no longer shift to amber when the browser closes and the backend takes over.

## [2.1.271] - 2026-12-14
### Fixed
- Hue Light Node: the "Transition (ms)" control is now actually applied — color changes and on/off commands now send the transition time to the Hue Bridge (previously it only took effect when the browser was closed and the backend engine took over).
- HA Generic Device Node: HSV color memory (`lastHsvInfo`) is only recorded after a turn-on command with color is confirmed sent successfully, so failed sends are properly retried instead of being marked as delivered.

## [2.1.270] - 2026-12-04
### Improved
- Smoother Pan & Zoom on large graphs: defers background graph re-evaluation and node DOM updates while actively panning/zooming (flushes immediately when you stop), adds GPU layer promotion (`will-change: transform`) and node layout containment (`contain: layout style`), and disables hardcoded `EDITOR_DEBUG` logging.
- Faster Glowing Wires: replaced SVG `blur()`/`drop-shadow()` CSS filters with pure layered translucent SVG strokes for zero-rasterization neon glow (and keeps subtle live wire tinting visible in Performance Mode).

## [2.1.269] - 2026-12-04
### Added
- Live Glowing Wires: connections now glow and animate with flowing energy pulses when active, tint HSV/Kelvin color wires with the live color flowing through them, and automatically disable glow/animation in Performance Mode.

## [2.1.268] - 2026-12-04
### Fixed
- HA Generic Device: Enforce State now polls live Home Assistant state every 60 seconds in both backend (24/7 headless) and frontend, and automatically re-arms devices stuck in a failed state.
- HA Generic Device: Backend turn-on now uses shared HSV/color-temperature normalization (fixing `brightness: 1` jumping to 255 and preventing invalid `hs_color` payloads in Kelvin mode); frontend turn-on now also passes `color_temp_kelvin`.
- HA Generic Device: Confirmation timeouts now scale with the configured transition time (`max(2.5s, transition + 1.5s)`) to prevent mid-fade false retries on slower lights.
- HA Generic Device: Backend Toggle mode checks live HA state before toggling, frontend runs trigger commands before HSV updates on rising edges, and effect exclusions match across `ha_` device ID prefixes.

## [2.1.267] - 2026-09-23
### Added
- Station Schedule rows: days, start and end time, speakers, station, volume, and announcement volume, sent to Audio Output through a single Program wire.
- Audio Output Program input: speakers start when their row begins and stop when it ends; lower rows win on overlaps; manual changes are kept until the next row; each row's announcement volume is used for TTS.

### Changed
- New Audio Output nodes hide per-speaker inputs (a Per-speaker inputs checkbox restores them); existing graphs keep theirs.

### Fixed
- Backend Audio Output now receives its wired inputs, so announcements and station inputs work while the browser is closed.

## [2.1.266] - 2026-09-23
### Fixed
- All-in-One Color: changing Kelvin no longer resets brightness to 255.
- All-in-One Color: Temperature, Tint, and Saturation now round-trip exactly with RGB at every brightness, not only at full brightness.
- Audio mixer no longer retries every 5 seconds forever when FFmpeg is missing; it warns once and stops, and other failures back off up to 5 minutes.
- Home Assistant power binary sensors are hidden from the Event Log.

## [2.1.265] - 2026-09-23
### Fixed
- Time of Day nodes now compute their ON/OFF state from the clock when a graph loads, instead of briefly reporting OFF and causing downstream devices to turn off and back on.
- Sunrise/Sunset nodes now recompute their state on load instead of restoring a stale ON/OFF value saved with the graph.
- Automation Trace confirms commands immediately when the device is already in the requested state, instead of waiting indefinitely.
- Home Assistant light groups and rooms are no longer recorded in the Automation Trace.

## [2.1.264] - 2026-09-23
### Fixed
- Event Log no longer shows the immediate command acknowledgement, which could report a light's pre-command state (for example a false "ON" before an OFF).
- Direct Kasa and Hue reports of a device a node just commanded through Home Assistant are no longer logged as separate external changes.
- Startup state snapshots from Kasa and Hue are no longer logged as device changes.
- Home Assistant light groups and rooms are omitted from the Event Log because their member lights are already listed.

## [2.1.263] - 2026-09-23
### Fixed
- Automation Trace now attributes browser-issued HA Generic commands to their actual source node instead of labeling them as manual UI control.
- Follow-up Home Assistant state echoes are correlated with their originating T2AutoTron command instead of appearing as separate external events.
- Opposite state changes during the correlation window remain visible as external device or integration changes.

## [2.1.262] - 2026-09-22
### Fixed
- Deleted HA Generic nodes now clean up timers and Home Assistant listeners instead of continuing to run in the background.
- Preserved zero-millisecond transitions in saved graphs and backend commands.
- Syncing a newly selected device no longer temporarily replaces the node's full device list.

## [2.1.261] - 2026-09-22
### Fixed
- HSV Control now passes through its connected HSV input, while preserving Scene HSV priority and slider fallback.
- Corrected All-in-One Color temperature/tint controls so RGB colors round-trip consistently.
- Forecast temperatures now show Celsius alongside Fahrenheit, including Home Assistant sensors configured in Celsius.

### Changed
- Refined the All-in-One Color controls and output preview without changing the HSV device-output contract.
- Improved Automation Trace readability for command targets and device confirmations.

## [2.1.260] - 2026-09-22
### Changed
- Removed the redundant Selected Node inspector now that Trace Map and Graph Health provide the useful navigation and diagnosis views.
- Moved Graph Health beside Trace Map and Show All in the editor toolbar.
- Graph Health now highlights affected nodes with a prominent red outline when focusing a warning.

## [2.1.259] - 2026-09-21
### Fixed
- Trace Map now follows only upstream data flow into the selected node, avoiding unrelated downstream branches and wireless fan-out.

## [2.1.258] - 2026-09-21
### Added
- Trace Map controls to zoom to a selected node's connected path or the full graph, with temporary dashed links for matching Sender/Receiver wireless channels.

## [2.1.257] - 2026-09-21
### Fixed
- Event Log group navigation now reliably restores all Backdrop group tiles after loading a graph instead of intermittently showing only All.

## [2.1.256] - 2026-09-21
### Added
- Automation Trace filters for All, Completed, Waiting, and Observed command stories.

## [2.1.255] - 2026-09-21
### Fixed
- Automation Trace now identifies commands sent directly from the user interface as Manual control instead of offering a non-working graph-node jump.

## [2.1.254] - 2026-09-21
### Changed
- Command Trail is now an Automation Trace that groups each verified command as source node, device command, and Home Assistant confirmation.
- Unrelated Home Assistant changes are displayed separately as observed state updates, so they are not mistaken for T2 commands.

## [2.1.253] - 2026-09-21
### Added
- Node Inspector: click a node to review its current saved configuration without opening or expanding the node.
- Command Trail: recent backend commands and confirmations are shown beside the Event Log, with source-node navigation when available.

## [2.1.252] - 2026-09-21
### Fixed
- Event Log now hides raw sensor readings and technical binary-sensor updates such as power consumption, cloud connectivity, battery, and problem status.
- Immediate Home Assistant API command echoes now carry their T2AutoTron source, preventing them from being labeled External before the correlated HA update arrives.

## [2.1.251] - 2026-09-21
### Fixed
- Event Log now preserves backend command correlation, so scheduled T2AutoTron device changes are shown as app-triggered instead of External.

## [2.1.250] - 2026-09-16
### Fixed
- HSV Modifier now passes its input color through unchanged when disabled by its checkbox, Enable input, or Enable Buffer.
- HA Device State Output now exposes a Boolean `Open / On` output for trigger and Enable connections. Garage door states map Open to true and Closed to false.

## [2.1.249] - 2026-09-16
### Fixed
- Fix HA ingress shared-logic loading so HA Generic trigger commands work in the add-on UI. The loader now uses the ingress-aware API URL instead of a root-relative path.

## [2.1.248] - 2026-09-15
### Fixed
- Correct the Docker shared-logic source path. The previous image copied `/build/shared`, but the root repository stores shared logic under `/build/v3_migration/shared`, causing `DeviceLogic` module startup failures.

## [2.1.247] - 2026-09-15
### Fixed
- Include the shared logic directory in the container image. This fixes startup failure with `Cannot find module '../../../shared/logic/DeviceLogic'` and restores the Home Assistant ingress UI.

## [2.1.246] - 2026-09-15
### Fixed
- Bind the web listener before slow device, weather, camera, and backend-engine startup so Home Assistant ingress can load the UI while integrations initialize.

## [2.1.245] - 2026-09-15
### Fixed
- **HA Generic external override handling**: manual ON/OFF changes made in Home Assistant are now respected when Enforce State is disabled.
- HA Generic command delivery now tracks desired, observed, pending, confirmed, retrying, and failed states across frontend/backend handoff.
- Fresh HA confirmation, bounded retries, stale-command protection, and request timeouts prevent old graph intent from restoring devices after manual changes.
- Backend takeover and graph reload now preserve current HA state and avoid replaying one-shot triggers.

### Changed
- Added regression coverage and shared command-contract documentation for frontend and backend HA Generic behavior.

## [2.1.244] - 2026-09-06
### Changed
- Rollback release to the previous 2.1.242 implementation for troubleshooting.
- The 2.1.243 runtime hardening changes are temporarily reverted while the Kasa/HA regression is investigated.

## [2.1.242] - 2026-06-13
### Fixed
- **HA Generic Device HSV safety**: Color/HSV updates now verify the current Home Assistant state before sending `turn_on` with color data
  - Prevents stale internal state from turning scheduled-off lights back on overnight
  - Applies to both backend/headless engine control and browser-side node control

## [2.1.241] - 2026-03-13
### Changed
- **Rollback to v2.1.237 codebase** for addon stability
- Versions 2.1.238-2.1.240 (security hardening, logging, tests) need more local testing before addon deployment

## [2.1.237] - 2026-01-12
### Fixed
- **Color mismatch during frontend/backend handoff**: When browser closes and backend takes over, colors now sync immediately
  - Problem: Timeline colors advance continuously, but after handoff devices kept the old frontend color
  - Backend was waiting for "significant change" before sending, causing visible color gaps
  - Added `forceHsvResync()` that clears throttle state on all device nodes during handoff
  - Devices now immediately update to current timeline color when backend takes over

## [2.1.236] - 2026-01-09
### Added
- **HAThermostatNode**: New node for controlling Home Assistant climate/thermostat entities
  - Supports Nest, Ecobee, Honeywell, and any HA climate entity
  - Visual temperature ring display with current/target temperatures
  - Mode buttons: Off, Heat, Cool, Auto
  - Temperature slider with live updates
  - Real-time state updates via Socket.IO
  - Inputs: target_temp (number), hvac_mode (string) for automation
  - Outputs: current_temp, target_temp_out, hvac_mode_out, hvac_action, humidity
  - Backend engine support for 24/7 operation
  - Comprehensive tooltips for all inputs/outputs

## [2.1.234] - 2026-01-09
### Added
- **Oklab Color Space**: Timeline Color node now uses Oklab interpolation for perceptually uniform gradients
  - Red→Green transitions go through vibrant yellows instead of muddy browns
  - Canvas preview and actual output both use Oklab for consistency
  - Falls back to RGB if shared logic not available
- **Shared Logic Infrastructure**: Added `/api/shared-logic/` endpoint and loader plugin
  - Frontend plugins can now use same calculation functions as backend
  - ColorLogic.js now includes `rgbToOklab`, `oklabToRgb`, `mixColorsOklab`

### Fixed
- **ColorLogic.js property names**: `rgbToHsv()` now returns both `{h,s,v}` and `{hue,sat,val}` for backwards compatibility
  - Fixes saturation:null bug in Timeline Color custom mode

## [2.1.233] - 2026-01-07
### Improved
- **Chatterbox TTS Setup Guide**: Added step-by-step setup instructions in the ChatterboxPanel
  - Shows when agent is not running to help users get started
  - Includes settings to configure and ad blocker warning
- **Moved PUBLIC_URL to Chatterbox TTS section** in Settings (was under ElevenLabs)
  - Better hints: shows correct URL for addon vs desktop mode
  - Chatterbox Server and Audio URL now grouped together

## [2.1.232] - 2026-01-07
### Added
- **Version display in Control Panel**: Header now shows running version (e.g., "v2.1.232")
  - Helps users verify which version is actually running after updates

## [2.1.231] - 2026-01-07
### Added
- **TTS audio served via HA /local/ path**: Audio files now saved to `/config/www/tts/` in addon mode
  - HomePod and other speakers can now fetch TTS audio without authentication
  - Added `map: config:rw` volume mount to access HA config folder
  - Set PUBLIC_URL to `http://homeassistant.local:8123` for this to work

## [2.1.230] - 2026-01-07
### Fixed
- **Agent download URLs for ingress**: Download buttons now use `apiUrl()` for proper ingress path handling
  - Files download correctly when accessing T2 through HA ingress proxy

## [2.1.229] - 2026-01-07
### Fixed
- **Agent download endpoint missing**: The `/api/agent/download/:file` endpoint was not implemented, causing download buttons to fail
  - Added `agentRoutes.js` to serve `t2_agent.py` and `start_agent.bat` files
  - Files now download properly from the ChatterboxPanel

## [2.1.225] - 2026-01-07
### Added
- **ChatterboxPanel in Control Panel**: New collapsible panel for controlling local Chatterbox TTS
  - Shows agent status (running/stopped) when Local Agent is running
  - Start/Stop buttons to control Chatterbox process
  - Download links for t2_agent.py and start_agent.bat when agent not running
  - Allows addon users to control Chatterbox running on their desktop

## [2.1.224] - 2026-01-07
### Added
- **Local Agent for Chatterbox control**: Python HTTP server that lets addon control Chatterbox
  - New endpoint: `/api/agent/download/:file` for downloading agent files
  - t2_agent.py - Standalone Python server (runs on desktop, controls local Chatterbox)
  - start_agent.bat - Windows batch file to launch the agent

## [2.1.223] - 2026-01-07
### Added
- **Chatterbox URL config option**: Addon can now point to a remote Chatterbox TTS server
  - Add `chatterbox_url` in addon configuration (e.g., `http://192.168.1.47:8100`)
  - Allows Pi addon to use Chatterbox running on a more powerful desktop machine
  - Leave empty to use default localhost (if running Chatterbox locally)

## [2.1.222] - 2026-01-07
### Fixed
- **HADeviceFieldNode missing from backend engine**: Timeline Color nodes using HA sensor values (temperature, humidity, etc.) were stuck on default colors in headless mode
  - Root cause: HADeviceFieldNode was marked as UI-only (null) in BackendNodeRegistry
  - Added full backend implementation that reads sensor values from HA via bulkStateCache
  - Timeline Color nodes in numerical mode now correctly receive input values
  - Fixes: "Bar Lamp: Engine sending Purple (279°) but light showing Green (145°)"

## [2.1.221] - 2026-01-07
### Changed
- **Complete CSS centralization for theming**: All node background gradients now use centralized CSS variables
  - Removed 40+ instances of hardcoded inline background styles from plugin files
  - Added shared CSS utility classes (.node-bg-gradient, .node-section-bg, etc.)
  - Theme changes now require editing only ONE file (node-theme.css) instead of 40+ plugin files
  - All nodes maintain consistent hover glow effects
  - Improved maintainability and theme customization

## [2.1.208] - 2026-01-06
### Fixed
- **REFRESH button not refreshing device states**: The 🔄 Refresh button on HAGenericDeviceNode only refreshed the device dropdown list, not the actual device states
  - Now fetches both device list AND current states for all selected devices
  - Useful for forcing a state sync after overnight sessions

### Added
- **Debug logging for kitchen device state updates**: Temporary logging to diagnose state display issues

## [2.1.207] - 2026-01-06
### Fixed
- **Hue/WiZ Effect restore turning lights back ON at midnight**: When effect deactivated (trigger→false), effect nodes were restoring lights to their "previous" ON state, overriding the downstream turn_off command
  - Effect nodes now only clear the effect, NOT restore on/off state
  - On/off is exclusively handled by downstream HAGenericDeviceNode
  - Added debug logging for falling edge detection to diagnose future issues
  - Fixes: "Office Floor Lights: Engine says OFF, HA says ON"

## [2.1.206] - 2026-01-06
### Added
- **State Machine per-state timers**: States can now auto-advance after a duration
  - Format: `idle,armed,triggered:120,cooldown:30` (state:seconds)
  - Use `:timeout` condition in transitions: `triggered→cooldown:timeout`
  - UI shows countdown timer on active timed states
  - New `remaining` output shows seconds left on timer
  - New `is_<stateName>` boolean outputs for each state (e.g., `is_idle`, `is_triggered`)

## [2.1.205] - 2026-01-06
### Fixed
- **State Machine node missing socket labels**: Input/output sockets now show their labels (Trigger, Reset, Set State, State, Index, Changed)

## [2.1.204] - 2026-01-06
### Fixed
- **Debug Dashboard false Color Mismatch for Hue Effects**: Lights under Hue Effect control (Candle, Fire, etc.) were flagged as "Color Mismatch"
  - Engine now tracks which lights have active effects via `isEffectActive` flag
  - Device-states API adds `effectOverride: true` for effect-controlled lights
  - Dashboard skips color comparison for lights with effect override

## [2.1.203] - 2026-01-06
### Fixed
- **HALockNode showing UNKNOWN in Debug Dashboard**: Lock devices were not reporting expected state
  - Added specific HALockNode handling in `/api/engine/device-states` endpoint
  - Dashboard now includes locks in device lookup (was only checking lights/switches)
  - Properly handles "locked"/"unlocked" states instead of just "on"/"off"

## [2.1.202] - 2026-01-06
### Fixed
- **Backend WeatherLogicNode field name mismatch**: Backend expected `solar_radiation` but weatherService returns `solarradiation`
  - Fixed all weather field mappings: `solarradiation`, `tempf`, `windspeedmph`, `hourlyrainin`, `eventrainin`, `dailyrainin`
  - Solar-based triggers (e.g., "House Lights ON when solar < 40 W/m²") now work correctly in headless mode
  - Also fixed threshold logic to use "in-range" check (value between low and high) matching frontend behavior

## [2.1.201] - 2026-01-05
### Fixed
- **Backend TimeRangeNode output mismatch**: Backend engine output `active` but graph expected `isInRange`
  - Time-based conditions with logic gates (AND/OR) now work correctly in headless mode
  - Also added support for frontend property format (`startHour`, `startMinute` vs `startTime`)

## [2.1.196] - 2026-01-04
### Fixed
- **TTS Triple-Play Bug**: Clicking TTS test button once would play announcement 2-3 times
  - Chatterbox WAV files now auto-delete after 30 seconds (was accumulating indefinitely)
  - Added `enqueue: 'replace'` to HA play_media to replace queued audio instead of adding to queue
- **TTS Stream Double-Pause on Denon AVR**: Stream would pause twice after TTS
  - Fixed redundant `changeCallback()` triggers in EventAnnouncer interval
  - Removed unnecessary forceStop when resuming stream
  - Added 1.5s settling delay for AVR devices before sending play command
- **Frontend editor-active not sent on page refresh**: Backend engine would control devices even with frontend open
  - Now sends `editor-active` even if socket is already connected when useEffect runs

## [2.1.194] - 2026-01-04
### Fixed
- **ID matching audit: Fixed 3 more HA nodes**
  - `HADeviceFieldNode` - now uses `isSameDevice()` for socket updates
  - `HADeviceStateOutputNode` - now uses `isSameDevice()` for socket updates  
  - `HADeviceAutomationNode` - now uses `isSameDevice()` for socket updates
  - Kasa nodes already handled correctly (both use `kasa_` prefix)

## [2.1.193] - 2026-01-04
### Added
- **Centralized DeviceRegistry in deviceManagers.js**
  - Single source of truth for all device ID operations
  - `getAllDevicesFlat()` - Get all devices from all sources in one array
  - `findDeviceById()` - Find device across HA/Kasa/Hue/Shelly by any ID format
  - `getDeviceSource()` - Determine if device is HA, Kasa, Hue, or Shelly
  - `getDeviceApiInfo()` - Get correct API endpoint for any device
  - Backend now has canonical ID utilities that frontend can also use

## [2.1.192] - 2026-01-04
### Added
- **ID normalization utilities in T2HAUtils**
  - `normalizeDeviceId()` - Ensures consistent ha_ prefix
  - `stripDevicePrefix()` - Removes prefix for API calls  
  - `isSameDevice()` - Compares IDs ignoring prefix differences
  - Prevents future ID format mismatch bugs

## [2.1.191] - 2026-01-04
### Fixed
- **HA Generic Device: Socket update ID matching**
  - Fixed issue where socket state updates weren't applied to some devices
  - Socket sends `light.xxx` but node stored `ha_light.xxx` - matching now handles both formats
  - Devices now correctly show ON/OFF state from real-time HA updates

## [2.1.190] - 2026-01-03
### Fixed
- **HA Generic Device: Optimistic state update with command lock**
  - Device nodes now show correct state immediately after sending commands
  - Previously, nodes would briefly show wrong state (e.g., "off" right after turning light "on") due to Zigbee latency
  - Now uses optimistic update: UI trusts the command we sent, ignores stale HA state for 3 seconds
  - Confirmation fetch after 2.5s verifies actual device state

## [2.1.189] - 2026-01-03
### Added
- **Sync-on-Close: Graph automatically syncs to backend when you switch tabs or close browser**
  - Uses `visibilitychange` event to push current graph state before you leave
  - Backend hot-reloads the graph and continues automation seamlessly
  - Works around browser restrictions that block traditional `beforeunload` events
  - Maximum data loss reduced from "everything since last save" to "few seconds since last tab switch"

### Fixed
- **Device sync settling delay (v2.1.187)**: Lights now go directly to correct state on graph load without ON→OFF flicker

## [2.1.172] - 2026-01-02
### Fixed
- **Audio Output: Station changes now stick ("Last Write Wins")**
  - Previously, changing station via UI dropdown would be overridden by automation input on next tick
  - Now uses edge detection: automation input only applies when its VALUE changes, not every tick
  - Change station via Station Selector node OR UI dropdown - whichever you touch last wins!
- **Audio Output: Apple devices (HomePod) now properly change stations**
  - Apple devices ignore new stream commands if already playing
  - Added `forceStop` parameter - stops current stream, waits 300ms, then starts new stream
  - Station changes via automation now use forceStop for reliable switching
- **Audio Output: UI section states now persist across save/load**
  - Expanded/collapsed state of IO, Speakers, Stream, and TTS sections now saved with graph

### Added
- **Audio Output: 🌲 Nature Sounds preset button**
  - One-click access to 6 curated ambient/sleep sound stations (all Apple-compatible MP3)
  - NATURE RADIO SLEEP, MyNoise Pure Nature, Ambi Nature Radio, Nature Radio Rain, Epic Lounge, Radio Art
- **Audio Output: Browse Streams is now the default Add Station mode**
  - Clicking "Add Station" now opens the search/browse view instead of manual URL entry

## [2.1.162] - 2026-01-01
### Fixed
- **CRITICAL: Devices now properly turn off in add-on mode**. Fixed 4 discrepancies between browser and backend engine:
  - Backend now has `coerceBoolean()` to interpret `"false"` (string), `0`, `null` as proper `false`
  - Fixed edge detection - uses explicit rising/falling edge like frontend
  - Fixed reconcile incorrectly pre-setting lastTrigger from device state
  - Fixed warmup period (first 1 second) dropping commands - now queues and executes after warmup

### Added
- Inject node now has optional `Value Override` input socket - connect another node's output to dynamically set the inject value

## [2.1.160] - 2025-12-31
### Fixed
- Inject node Pulse Mode now works correctly with scheduled triggers and all payload types
- Pulse uses latch mechanism - value stays pending until actually read by downstream nodes
- Fixed timing issue where Rete engine was missing 500ms pulse window
- Text String and String Concat nodes now have proper backgrounds (were transparent)

## [2.1.159] - 2025-12-31
### Fixed
- Event Announcer events list no longer flickers every second
- Only re-renders when event data actually changes

## [2.1.158] - 2025-12-31
### Fixed
- Event Announcer node now has proper background (was transparent)
- Fixed node height flickering - events section now has stable height
- Empty state message shown when no events scheduled

## [2.1.157] - 2025-12-31
### Added
- Event Announcer now has a Priority Message input socket for ad-hoc announcements
- Ad-hoc messages jump ahead of scheduled events with 3-second cooldown
- Visual feedback shows purple indicators when announcing priority messages
- Change detection prevents duplicate announcements of same message

## [2.1.156] - 2025-12-31
### Added
- Event Announcer now shows preview of next 3 upcoming events in the node UI
- Preview updates in real-time with countdown timers

## [2.1.155] - 2025-12-31
### Fixed
- **Event Announcer Add-on Browser Fix**: Frontend now requests events from backend via socket
  - Added `request-upcoming-events` socket handler
  - Frontend Event Announcer merges events from both frontend registry AND backend engine
  - Works in both add-on browser AND headless mode

## [2.1.154] - 2025-12-31
### Fixed
- **Event Announcer Headless Mode**: UpcomingEventsNode now works in HA add-on without browser open
  - Added scheduled events registry to backend engine
  - TimeOfDayNode and SunriseSunsetNode now register their upcoming events with the engine
  - Event Announcer can now read scheduled events in headless mode for 24/7 TTS announcements

## [2.1.153] - 2025-12-31
### Added
- **Backend Engine: TextStringNode** - Outputs static text in headless mode
- **Backend Engine: StringConcatNode** - Combines strings with separator/prefix/suffix in headless mode  
- **Backend Engine: UpcomingEventsNode** - Event Announcer works 24/7 without browser
- **Backend Engine: TTSAnnouncementNode** - Now supports multi-speaker and ElevenLabs in headless mode

## [2.1.152] - 2025-12-31
### Fixed
- **Denon/AVR TTS Queue Clear**: Improved Denon fix to also call `clear_playlist` before playing TTS. This fully clears the queue instead of just stopping playback.

## [2.1.151] - 2025-12-31
### Added
- **Text String Node**: New utility node that outputs a static text string. Useful for fixed messages or labels.
- **String Concat Node**: New utility node that combines up to 4 text inputs with configurable separator, prefix, and suffix. Great for building dynamic TTS messages.
- **Weather Logic Summary Text Output**: Weather Logic node now has a "Summary Text" output for TTS announcements (e.g., "Temperature is 55 degrees, humidity 93 percent...")

### Fixed
- **Weather Logic Rain Graphs**: Fixed rain rows showing "No Data" even when rain values were present. Switched from logarithmic to linear scale for small values.
- **Denon/AVR TTS Repeat Bug**: Added media_stop before play_media and enqueue='replace' to prevent receivers from queueing/repeating announcements.

## [2.1.150] - 2025-12-31
### Added
- **ElevenLabs TTS Integration**: TTS Announcement node now supports ElevenLabs AI voices (Charlotte, etc.) in addition to HA's built-in TTS services
- ElevenLabs API key and PUBLIC_URL settings in Settings panel

### Fixed
- **ElevenLabs Model Update**: Changed from deprecated `eleven_monolingual_v1` to `eleven_multilingual_v2` for free tier compatibility
- **TTS Socket Listener Stacking**: Fixed bug where test button would fire multiple times (stacking announcements)
- **Kasa TCP Timeout Spam**: Silenced the tplink-smarthome-api library's internal stack trace logging for device timeouts

# Changelog

## [2.1.147] - 2025-12-31

### Added
- **Sync New Device on Add**: When you add a new device to an HA Generic Device node, it now automatically syncs to match the current trigger state. If the trigger is ON but the new device is OFF, the device will be turned ON immediately. This only applies to "Follow" mode and only when adding new devices - manual changes to existing devices are still respected.

## [2.1.146] - 2025-12-30

### Added
- **Startup State Reconciliation**: Engine now queries actual HA device states before starting, then compares to what the graph expects. Devices already in the correct state won't receive unnecessary commands at startup. This prevents spurious OFF commands to devices that are already OFF, and reduces startup API spam.

### Changed
- **Engine Start is Async**: The `start()` method now awaits state reconciliation before processing the first tick. This adds ~1-2 seconds to startup but ensures clean state.

## [2.1.145] - 2025-12-30

### Fixed
- **Reduced Addon Log Noise**: Removed excessive per-tick logging from engine nodes. Previously, nodes like SplineTimelineColorNode, HADeviceStateNode, and HADeviceAutomationNode were logging every 100ms (70,000+ lines/day). Now only essential events are logged. Debug logs can still be enabled via `VERBOSE_LOGGING=true` environment variable.
- **BulkStateCache Log Frequency**: Reduced "Cache refreshed" log from every 30 seconds to every 10 minutes.

### Added
- **Command Tracking System**: New `/api/engine/commands` endpoint tracks all device commands with origin info (T2AutoTron, HA User, HA Automation, External). Helps answer "who changed that device and why?" Tracks both outgoing commands and incoming state changes with correlation.

## [2.1.144] - 2025-12-30

### Added
- **Device Audit System**: Engine now automatically compares its intended device states vs actual HA states every 5 minutes. Mismatches are logged to help debug "wrong state" issues. Check addon logs for `[AUDIT]` entries showing any devices that aren't matching expectations.
- **Audit API Endpoints**: Added `/api/engine/audit` to run an on-demand audit, and `/api/engine/audit/tracked` to see what devices are being tracked.

## [2.1.143] - 2025-12-29

### Fixed
- **WiZ Effect 400 Errors**: Fixed 400 Bad Request errors when triggering WiZ effects via Home Assistant.

## [2.1.142] - 2025-12-29

### Added
- **WiZ Effect Speed Control**: Added speed slider for animated WiZ effects (Ocean, Fireplace, Party, etc.) where applicable.

## [2.1.141] - 2025-12-29

### Improved
- **WiZ Effect Input Socket**: Replaced cycle mode with `effect_name` input socket for scheduled effect changes. Connect a Switch or Timeline node to change effects at different times (e.g., Ocean at 9pm, Fireplace at 10pm).

## [2.1.140] - 2025-12-29

### Added
- **WiZ Effect Cycle Mode**: Added optional cycling through effects on each trigger.

## [2.1.139] - 2025-12-29

### Improved
- **WiZ Effect Visual Preview**: Added animated color preview bar that shows what the selected effect looks like (flicker for Fireplace, waves for Ocean, strobing for Party, etc.). Changes in real-time as you select different effects.
- **Fixed Output Socket Alignment**: Output sockets now correctly appear to the right of labels (HSV Out, Active, Applied).

## [2.1.138] - 2025-12-29

### Added
- **WiZ Effect Node (Full)**: Frontend plugin for WiZ light effects! Select your WiZ lights, pick from 35+ effects (Fireplace, Ocean, Party, Christmas, Club, etc.), and trigger them on schedules or events. Works just like the Hue Effect node but for WiZ bulbs.

## [2.1.137] - 2025-12-29

### Added
- **Backend WizEffectNode**: WiZ Effect node for triggering built-in WiZ scenes (Fireplace, Ocean, Party, Christmas, etc.) via Home Assistant. Works in headless 24/7 mode just like HueEffectNode. Supports 35+ effects including Candlelight, Club, Deep dive, and more.

## [2.1.136] - 2025-12-29

### Fixed
- **Kasa Offline Log Spam Eliminated**: Fixed massive log spam where Kasa devices were incorrectly marked as "offline" every few seconds when they were just turned off. The library's UDP discovery events were unreliable - now we only detect offline via TCP polling failures. Devices must fail 3+ consecutive polls before being logged as offline (once).
- **Duplicate Notification Logs Removed**: Silenced "Skipped duplicate ON/OFF" log messages that cluttered the console.

## [2.1.135] - 2025-12-29

### Added
- **Backend HueEffectNode**: Hue Effect nodes now work in headless 24/7 mode. The engine can trigger Hue effects (candle, fire, prism, etc.) on schedules without the UI. Previously, Hue Effect nodes only worked when the browser was open.

## [2.1.134] - 2025-12-29

### Fixed
- **Backend Engine Label Mappings**: Added missing label-to-node mappings for `HA Lock Control` → `HALockNode`, `Stock Price` → `StockPriceNode`, and marked `HA Device Field` and `Hue Effect` as UI-only. Previously these nodes were skipped on engine startup with "Skipping unregistered node type" warnings.

## [2.1.133] - 2025-12-29

### Fixed
- **Engine Auto-Start Env Var**: Fixed mismatch between `ENGINE_AUTOSTART` (set in run.sh) and `ENGINE_AUTO_START` (checked in code). Now accepts both variants.
- **Auto-Start Diagnostic Logging**: Added detailed startup logs to diagnose when engine doesn't auto-load graph. Look for `[Engine] Auto-start check:` in addon logs to see exactly why engine did/didn't start.

## [2.1.132] - 2025-12-22

### Added
- **Lock Telegram Notifications**: HALockNode now sends Telegram notifications when lock state changes are verified. Messages include: `🔒 *Front Door* locked at 10:00 PM` or `⚠️ *Front Door* failed to lock after 3 attempts!`
- **Telegram Send API**: New `POST /api/telegram/send` endpoint for sending custom Telegram messages

## [2.1.131] - 2025-12-22

### Fixed
- **Lock Node Pulse Mode**: Fixed HALockNode not responding to first pulse. The "don't act on first value" logic was blocking pulse-triggered commands. Now correctly treats `undefined → false/true` as a valid state change.
- **Lock Command Verify & Retry**: Lock node now verifies command success after 5 seconds and automatically retries up to 3 times if the lock didn't respond. Provides console feedback with ✅/❌/🔄 status.

## [2.1.128] - 2025-12-22

### Fixed
- **Inject Node Pulse Mode (Backend)**: Backend engine now fully supports pulse mode and scheduled triggers. Previously the backend had a stripped-down InjectNode that lacked schedule time, day-of-week, and pulse mode support - causing scheduled automations to fail in headless mode.
- **Lock Node Pulse Detection**: HALockNode now properly resets trigger state when input returns to undefined, enabling reliable pulse-based automation.

## [2.1.122] - 2025-12-21

### Fixed
- **New Entity Auto-Discovery**: Entities added to Home Assistant after server start are now automatically discovered via WebSocket. Previously required server restart to see new devices.

## [2.1.121] - 2025-12-21

### Added
- **HA Lock Control Node**: New node for controlling smart locks (Kwikset, Schlage, August, etc.) via Home Assistant. Features Lock/Unlock buttons, real-time status display (🔒/🔓), device search, and trigger input for automation (true=unlock, false=lock). Outputs `state` and `is_locked` for logic gates.
- **Lock Domain Support**: HA Device Field node now supports lock entities with state, is_locked, and is_unlocked fields
- **Additional Device Domains**: Climate, Vacuum, and Camera entities now available in HA Device Field node

## [2.1.120] - 2025-12-21

### Added
- **Theme Presets System**: 6 built-in themes (Tron, Midnight, Sunset, Forest, Monochrome, High Contrast) with instant switching - no reload required!
- **Custom Theme Save**: Create your own color schemes and save them with custom names for later recall
- **Categorized Theme Editor**: Theme settings now organized into 5 categories:
  - 🎨 Core Colors (Primary, Background, Surface, Text)
  - 🚦 Status Colors (Success, Warning, Error)
  - 🔌 Socket Colors (Boolean, Number, String, HSV, Object, Light)
  - ✨ Node Glow Colors (per-category glow colors)
  - 📐 Editor (Border/Glow/Grid opacity sliders)
- **Live Preview**: All color changes apply instantly as you pick them
- **Transparent Settings Overlay**: Can see UI behind settings panel while choosing themes

### Fixed
- **Theme Color Picker**: Individual color picker overrides now work correctly and apply in real-time
- **UI Panel Theming**: Dock, Favorites Panel, and Forecast Panel now all respect theme colors

## [2.1.119] - 2025-12-21

### Fixed
- **HA Device Field Node Serialization**: Node now properly saves/restores all settings (device, field, filters) when copy/pasting or saving graphs. Uses same serialization pattern as HA Device State Output node.

## [2.1.118] - 2025-12-21

### Added
- **HA Device Field Node**: New simplified node that combines HA Device State Output + HA Device Automation into one easy-to-use package. Pick a device, pick a field (like `state`, `is_home`, `zone`), get the value. Perfect for presence detection! Includes type filter (Light, Switch, Sensor, Person, Device Tracker) and letter filter (ABC, DEF, etc.) to quickly find devices.

## [2.1.117] - 2025-12-21

### Fixed
- **Debug Dashboard False Positives**: Color mismatches are now only flagged when the light is actually ON. Previously, the dashboard would report "Engine sending Green, light shows Red" for lights that were OFF - which is expected behavior (HSV commands to OFF lights are harmless and ignored by HA).

## [2.1.116] - 2025-12-20

### Fixed
- **Comparison Node Re-evaluation**: The Comparison node now properly re-evaluates when you type in the Compare Value field. Previously, typing a new value wouldn't trigger the comparison to run - you had to reconnect a wire to force it. Now it updates instantly as you type.

## [2.1.115] - 2025-12-20

### Added
- **Device Tracker & Person Entity Support**: You can now use your iPhone (or any phone with HA Companion App) for presence detection! Select "Device Tracker" or "Person" in the HA Device State Output filter dropdown. New fields available: `state` (returns "home"/"not_home"), `zone` (current zone name), and `is_home` (boolean for logic gates). Perfect for "turn on lights when I get home" automations!

## [2.1.114] - 2025-12-20

### Fixed
- **Node Drag Improvements**: Multiple nodes can now be dragged from anywhere on their body, not just the title bar. Fixed: Weather Logic, Sunrise/Sunset, Time of Day, Color Gradient, and Spline Timeline Color nodes. Interactive controls (sliders, checkboxes, dropdowns) still work normally.

## [2.1.113] - 2025-12-20

### Fixed
- **Nested Backdrop Size Check**: Fixed bug where dragging a small (unlocked) backdrop inside a larger (locked) backdrop would incorrectly drag the parent too. Now only larger backdrops can "contain" smaller ones - a child can't capture its parent!

## [2.1.112] - 2025-12-20

### Fixed
- **Nested Backdrop Groups**: Backdrop nodes can now be nested inside other backdrop nodes! When you move the outer group, the inner group (and all its contents) now moves with it. Previously, nested backdrops would get left behind when moving the parent group.

## [2.1.111] - 2025-12-20

### Fixed
- **WeatherLogicNode Canvas Freeze**: Fixed bug where dropping a Weather Logic node in the add-on would freeze the canvas (couldn't move or delete). Was caused by accessing undefined output sockets before the node fully initialized. Added defensive checks to prevent crash.

## [2.1.110] - 2025-12-20

### Added
- **Ambient Weather Test Connection**: Added "Test Connection" button to the Ambient Weather settings section. Now you can verify your API Key, Application Key, and MAC Address are working before saving. Shows current temperature and humidity on success.

## [2.1.109] - 2025-12-20

### Fixed
- **HueEffectNode Light Discovery in Add-on**: Fixed bug where HueEffectNode couldn't discover Hue lights when running in the HA add-on environment. Was using raw `fetch()` instead of `window.apiFetch()` which handles the HA ingress URL correctly.

## [2.1.108] - 2025-12-20

### Fixed
- **Group Navigation Zoom Centering**: Fixed issue where clicking a group button didn't properly center the viewport on the group. Now uses manual zoom calculation for accurate centering.
- **Console Log Spam**: Removed debug logging from DeviceStateControl that was spamming the browser console.
- **Improved BackdropNode Detection**: Group buttons now detect backdrops more reliably using triple-check method.

## [2.1.107] - 2025-12-20

### Added
- **Group Navigation Buttons**: Quick-jump buttons in Event Log header for each Backdrop group. Click to zoom the canvas to that group. Buttons auto-update when groups are created, renamed, recolored, or deleted. Great for navigating large graphs!

## [2.1.106] - 2025-12-20

### Added
- **HueEffectNode**: New node to trigger built-in Hue light effects (candle, fire, prism, sunrise, etc.). Select multiple lights, wire inline with your color flow. Effects take priority over HSV commands automatically.
- **Smart HSV Exclusion**: When HueEffectNode is active, its selected lights are automatically excluded from downstream HSV commands via metadata. Other lights in the same HA Generic Device continue receiving colors normally.
- **HSV Passthrough Pattern**: HueEffectNode sits inline in color flow (Timeline → HueEffect → HA Device). Passes HSV through when inactive, runs effect when triggered.

## [2.1.105] - 2025-12-20

### Fixed
- **Reduced API Spam**: Removed 60-second forced update that was sending unnecessary commands every minute per device (~60 API calls/hour per light). Engine is now reliable enough that this LiteGraph-era workaround is no longer needed. Commands only sent when color actually changes.

## [2.1.104] - 2025-12-19

### Added
- **Debug Dashboard Button**: Added 🔍 Debug Dashboard button to Control Panel. Opens the debug dashboard in a new tab - no more remembering IP addresses or ports.

## [2.1.103] - 2025-12-19

### Fixed
- **HADeviceAutomationNode Not Working in Engine**: Backend engine was instantiating the wrong node class for "HA Device Automation" nodes. Registry mapped to `HAGenericDeviceNode` instead of `HADeviceAutomationNode`, causing numerical Timeline Color nodes to receive `null` values. Now correctly creates the field-extraction node.

## [2.1.102] - 2025-12-19

### Fixed
- **LOG_LEVEL Crash**: Add-on would crash on startup if `.env` had an invalid `LOG_LEVEL` value. Now accepts any string instead of crashing.

## [2.1.101] - 2025-12-19

### Fixed
- **Telegram Spam Fix**: Telegram notifications now only send on ON/OFF state changes, not on every brightness/color/HSV change. Previously, continuous color cycling would flood Telegram with thousands of messages per day.
- **Cleaner Telegram Messages**: New format: `💡 *Living Room* turned *OFF*` instead of verbose multi-line updates.
- **Debug Logging Gated**: HSV summary and recovery logs now only appear when `VERBOSE_LOGGING=true` in `.env`.

## [2.1.100] - 2025-12-19

### Fixed
- **HADeviceStateNode Retry Logic**: Instead of just keeping stale data on poll failure (band-aid), now actively retries failed polls with exponential backoff. First poll is immediate, then retries at 1s and 3s delays. Also adds 10-second fetch timeout to prevent hanging connections.
- **Dynamic Poll Backoff**: When HA polls fail, the node gradually increases poll interval (up to 30s) to reduce load on a struggling HA server, then returns to normal speed once connection recovers.
- **Error Categorization**: Poll failures now categorize error types (AUTH_FAILED, ENTITY_NOT_FOUND, TIMEOUT, DNS_FAILED, etc.) for better debugging.
- **Recovery Logging**: Console shows clear "✅ Recovered" message when connection comes back after failures.

## [2.1.99] - 2025-12-19

### Fixed
- **Numerical Mode "Goes to Sleep" Bug**: Timeline Color nodes in numerical mode were stopping after hours in headless engine mode. Root cause: if HADeviceStateNode's API poll failed once, it would overwrite the cached state with `null` and downstream nodes would get no data. Now keeps last known good state on poll failures.
- **Added Diagnostic Logging**: Engine now logs health check every 10 minutes. HADeviceStateNode, HADeviceAutomationNode, and SplineTimelineColorNode now log warnings when inputs go null (helps diagnose data flow issues).

## [2.1.98] - 2025-12-19

### Fixed
- **Brightness Bar 39% Bug**: Color bars in HAGenericDeviceNode and KasaLightNode now render correctly. Previously showed 39% when brightness was 100% due to Rete's RefComponent not calling the custom component. Fixed by rendering the bar inline instead of through RefComponent.

## [2.1.97] - 2025-12-19

### Fixed
- **HAGenericDeviceNode HA-Only Refactor**: Removed ~120 lines of unused Kasa/Hue direct API code. Node now only speaks Home Assistant format - HA handles device translation.
- **Auto-Refresh Removal**: Removed 30-second polling interval from HAGenericDeviceNode. With 20 nodes, that was 2,400 API calls/hour for no reason. Real-time updates come via WebSocket push instead.
- **Brightness Scale Fix**: Fixed double-normalization where 100 was divided by 255 again (100/255=39%).

## [2.1.94-96] - 2025-12-19

### Fixed
- **Memory Leaks in HA Nodes**: Socket listeners now properly cleaned up on component unmount
- **DelayNode Memory Leak**: Countdown interval now cleaned up via destroy() method

## [2.1.93] - 2025-12-18

### Added
- **Download Graph Feature**: New "📥 Download Graph" button lets you export the current graph as a JSON file. Also added download buttons to the Load Graph modal for saved graphs. Perfect for backing up or transferring graphs between Pi and Windows.

## [2.1.92] - 2025-12-18

### Fixed
- **Timeline Color Broken After Performance Fix**: Restored engine update interval for Timeline Color nodes. The performance fix in v2.1.91 accidentally removed the engine updates - now has dedicated interval when timer/preview is active.

## [2.1.91] - 2025-12-18

### Fixed
- **Memory Leak / Performance**: TimeRangeNode, DayOfWeekComparisonNode, and SplineTimelineColorNode now only trigger changeCallback when their output values actually change. Reduced redundant calls from 100+/second to only when needed.

## [2.1.90] - 2025-12-18

### Fixed
- **AND Gate 30-Second Delay**: TimeRangeNode and DayOfWeekComparisonNode now have continuous update intervals. Previously, these nodes only updated when you changed a slider - now they tick automatically (1 second for TimeRange, 1 minute for DayOfWeek) so downstream logic gates respond instantly.

## [2.1.89] - 2025-12-18

### Added
- **Stock Price Node**: New node fetches real-time stock quotes from Yahoo Finance. Outputs symbol, price, change amount, change percent, and up/down indicator.
- **Timeline Color Negative Values**: Numerical mode now supports negative values (e.g., -5 to +5 for stock market mood lighting)

### Fixed
- **CORS for Stock API**: Added backend proxy `/api/stock/:symbol` to avoid Yahoo Finance CORS blocks

## [2.1.77] - 2025-12-18

### Fixed
- **Device Timeline Empty**: Debug Dashboard now finds actual log categories instead of obsolete names

## [2.1.76] - 2025-12-18

### Fixed
- **Update Button False Positive**: "Check for Updates" no longer shows false positives in add-on

## [2.1.75] - 2025-12-18

### Fixed
- **HSV-Only Device Display**: Dashboard correctly shows HSV-only nodes as ON when sending colors

## [2.1.73] - 2025-12-18

### Added
- **Device States API**: New `/api/engine/device-states` endpoint for comparing engine vs HA state
- **Debug Dashboard Split View**: Separates anomalies from expected activity notes

## [2.1.68] - 2025-12-17

### Fixed
- **Kasa Discovery in Add-on**: Added `host_network: true` so Kasa UDP broadcasts work in Docker

## [2.1.64-67] - 2025-12-17

### Fixed
- **HA Device Dropdown Race Condition**: Multiple fixes for dropdowns showing empty after graph load
  - Added RAF timing and retry logic (up to 10 retries)
  - Added HTTP fallback if socket cache is empty
  - Added delayed engine processing after graph load

## [2.1.61] - 2024-12-17

### Added
- **24/7 Backend Engine** - Automations now run on the server continuously, even when browser is closed
- **Save Modal** - Named graph saves with file browser
- **Socket-based device cache** - Faster graph loading (reduced from 2+ minutes to ~10 seconds)
- **Engine status indicator** - Shows running/stopped state in Control Panel
- **Uptime tracking** - See how long the engine has been running

### Fixed
- Graph loading performance (deferred API calls during restore)
- Timeline Color nodes now work in headless mode
- Zigbee light flashing reduced (increased command throttling to 3s)
- Import path fix for SaveModal component

### Changed
- Disabled auto-load for HA ingress (now uses manual "Load Last" button)
- Improved device caching across all HA nodes

## [2.1.58] - 2024-12-16

### Fixed
- Debug dashboard light display
- Color indicators for lights
- HA device log spam reduced

## [2.1.55] - 2024-12-14

### Fixed
- CORS issues for HA add-on ingress mode
- 400/404 errors on device API calls in add-on
- Server early exit issue (keep-alive interval added)

### Added
- Add-on mode detection for CORS handling

## [2.1.0] - 2024-12-13

### Added
- Initial Home Assistant add-on release
- Ingress support for sidebar access
- Automatic Home Assistant API token via Supervisor
- Persistent graph storage in /data/graphs
- Multi-architecture support (amd64, aarch64, armv7)

### Features from T2AutoTron 2.1.0
- Visual node-based automation editor
- Home Assistant entity control
- Philips Hue integration (direct bridge API)
- TP-Link Kasa integration (direct local API)
- Shelly device support (via HA)
- Real-time device state updates via Socket.IO
- Auto-save and graph management
- Plugin system for custom nodes (50+ included)
- Favorites panel for quick node access
- Backdrop nodes for visual organization
- Settings panel with connection testing




