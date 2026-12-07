Version 3.7.1 (in preparation, changes since 3.7.0)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.1
- RepRapFirmware 3.7.1

New features:
- Added support for feed hold (`M25.1`) and the `held` machine status: a feed hold button under the pause button in the job control panel (shown in CNC mode by default, configurable in the panel settings), optional feed hold and stop buttons next to the emergency stop button, and feed hold, resume and abort controls in the title of the movement panel. While a job is held the job control panel offers cancel and abort buttons, and held macros can be aborted
- Added CAN bus indicators and a bus change warning to the board list
- Added cleanup of obsolete web files after a DWC update, including those left behind by DWC 3.6 (#509)
- Added Dutch, Ukrainian and Russian translations, completed the German one and corrected several mistranslated German strings
- Added a combined Requested / Top Speed reading to the status panel and an option to hide the webcam in the chart panel
- Added a context menu to the empty area of the Jobs and Explorer file lists and the full path as a tooltip to Explorer tabs, and directories in the editor title are clickable
- Added file loading progress to the G-code viewer
- Added the `K` parameter of `M581` and `M581.1` to the G-code auto-completion

Plugins and architecture:
- Panel title slots take the width left by the title so their content can be centred or right-aligned
- Object model updates pass on the query scope of the connector, and `job.file.fileName` may be `null`
- Updated `@duet3d/objectmodel` to 3.7.3, `@duet3d/connectors` to 3.7.2, `@duet3d/monacotokens` to 3.7.1, `@duet3d/gcodeviewer` to 3.7.2 and `monaco-editor-core` to 0.58.0
- Updated the other dependencies
- Releases come with a software BOM that complies with BSI TR-03183-2 and lists every delivered file with its SHA-512 hash and the packages bundled into it. The `npm run sbom` script has been removed

Changed behaviour:
- The UI is frozen while a feed hold has stopped a move sent from DWC, apart from the buttons whose codes the firmware treats as urgent
- Large buttons mode enlarges buttons, list items, inputs, selection controls, tabs and tables across the whole UI instead of a few panels
- The filament menu in the tools panel stays available during a print, with only the edit option enabled
- G-code file info is loaded in the current sort order of the file list
- Camera inertia is off by default in the G-code viewer
- The job times panel is titled Time Remaining / Elapsed while a job is running
- Clicking a firmware binary in the file explorer downloads it instead of opening it in the editor
- Firmware updates are postponed while a job or another update is running
- PanelDue firmware is installed on its own before the main board, so a failing PanelDue update no longer stops the others

Bug fixes:
- Explorer tabs did not follow renamed, moved or deleted files
- G-code files sometimes opened without highlighting
- Jog buttons were disabled at the axis limits with `M564 S0`
- The window title did not show a progress of 0%
- The incompatible versions warning could appear between the boards of a multi-board firmware update
- The status, tools and temperature chart panels of the status container lost their settings when DWC was reloaded on another page
- The G-code viewer camera stopped following a live print after the first layer change, and the view cube flickered while the camera followed a print or a viewer setting was changed
- Firmware binaries in the firmware directory could not be installed from their context menu
- PanelDue firmware uploaded together with main board firmware was not installed in SBC mode, and backup copies such as `Duet3Firmware_MB6HC.bin.bak` were treated as firmware binaries
- The firmware update dialog lost its text while fading out
- Verbose object model fields such as the WiFi firmware file name were lost a minute or two after connecting

Version 3.7.0 (changes since 3.6.3)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.0
- RepRapFirmware 3.7.0

New features:
- Completely rewritten on Vue 3, Vuetify 4, Pinia, Vue Router 5 and Vite (replacing the Vue 2 / Vuetify 2 / Vuex / Vue CLI stack)
- DWC now ships with a service worker that caches the app and auto-updates after a redeploy
- All panels are now customisable, with per-component settings persisted across sessions
- File Explorer and Monaco editor are now tabbed and routable, with a multi-volume URL scheme (`/Explorer/[tab]/[volume]/[path]`), deep-linking via `?path=`, back/forward directory history and auto/list/tiles view modes
- Added recursion support to various file explorer commands
- Added right-click context menus, ZIP download of folders and automatic ZIP extraction on upload
- Added thumbnail, G-code stream and embedded G-code viewer to the Job Status page
- Codes and object model fields can be looked up by pressing `F4` or the corresponding lookup button
- Added hover info to G-codes, G-code parameters and object model values
- Added firmware install and DWC self-update from the Infrastructure settings tab, including SSL certificate (`.crt`/`.key`) upload; `.deb` upload is gated to SBC mode
- Added a plugin install wizard with manifest and permission preview, triggered by uploading a plugin ZIP
- Made the main navigation menu resizable
- Added MCU temperature and free RAM columns to the Boards table
- Chart data can be downloaded and custom values can be displayed, with hover info and units in the temperature chart
- Added a Run button to the file editor that saves the file and executes it via `M98` (#493)
- Added editor options to display spaces and tabs (#479) and to replace tabs with spaces on save with a configurable number of spaces (thanks jaysuk)
- Added back the indent comments feature
- Added "Copy Path" to the file list context menu (thanks jaysuk)
- Added a delete option to the macro list context menu
- Added Duplicate to the context menu of the filaments directory, which copies the files of a filament to a new one
- New Directory creates a filament with empty `load.g`, `config.g` and `unload.g` when it is used in the filaments directory
- Added global "Numeric inputs" and "Lockable sliders" settings to Settings -> Behaviour, the latter offering Always, Only on mobile and Disabled
- Added a setting to define when the config.g reset prompt is shown
- Added a setting to scroll panels into view on scroll and another to further control the auto-scroll behaviour
- Added an optional power button to the Tools panel that turns off every heater which is not off yet
- Added shutdown and reboot buttons to Settings -> About in SBC mode (#480)
- Added a copy button to event log entries
- Added middle-click support to tabs and tab rearranging via drag and drop
- Added more move steps for xl/xxl breakpoints (#481)
- Extrusion factors can now be set with one decimal (#486)
- Truncated message content is now displayed in notifications (#503)
- Firmware and DSF updates keep the updating status across the connection loss they cause and report start and completion in the event log
- The connection dialog shows the SBC upgrade progress and message (`M997 S2`)
- The Settings page restores the tab that was used last
- Added a button to return to the device list when running inside the FindMyDuet app
- Added the measured force in grams of load cell probes to the status panel, with the raw readings moved into the tooltip
- Probe trigger highlighting uses the reported force where there is one, and negative probe thresholds are supported
- The object model browser can request verbose fields, and obsolete fields whenever a deprecated node is selected
- Added links to URLs in the object model browser documentation
- Added a Motor Analysis tab to the input shaping plugin that records constant-speed moves per motor and analyzes vibrations at multiples of the full-step frequency, with per-run summaries, findings, a speed sweep view and a configurable chart and table summary
- Added a Record Motor Profile wizard that derives motor-isolating moves from the core kinematics matrices and records them once per configured speed
- Added a Tune Motor dialog that minimizes the vibration harmonics of a motor, via `M970.3` in phase stepping mode or the driver's sine table (`M569.2`) in step/dir mode, for local and CAN-connected drivers alike and for drivers in closed loop and assisted open loop mode
- Merged the Current Settings tab and the input shapers panel into the Input Shaping tab, which shows the current shaper response while no profile is selected
- Multi-file analysis in the input shaping plugin handles recordings with different sample rates and lengths, and axis names come from the recorded file
- Updated the G-code documentation and the editor's knowledge of it (`M575 F`, `M915` alternatives, `M601`, the `M950` T and K values, and no longer `M301`, `M304` and `M573`)

G-code viewer:
- Ported to the `@duet3d/gcodeviewer` library, which renders the Babylon scene in a web worker via OffscreenCanvas
- Split the configuration into one sidebar per category (View, Colors, Quality, Inspection and Settings), each with its own button
- Added support for belt printers with a selectable gantry angle
- Added an option to treat `G1` without an extrusion parameter as cutting for CNC and laser files
- Added workplace origin markers for files that set offsets with `G10 L2` or `G10 L20`
- Added a configurable feed rate range with its own gradient colours
- Added specular highlighting and high quality rendering with an optional nozzle diameter override
- Added a tool marker that follows the reported axis positions while a job is being followed
- Added trail colour and duration settings for freshly printed segments
- Added a ruler with millimetre tick labels along the bed edges and a configurable interval
- Added a highlight for the line currently being executed in the G-code stream
- Added buttons to add and remove extruder colours and to reset every viewer setting
- The camera follows the print upwards while it is in its default position, so tall objects do not grow out of frame
- The viewer and the G-code stream follow the executed file position, so neither runs ahead of the print any more
- Unprinted geometry is hidden by default and uses progress mode at 5% opacity when shown
- Tool colours follow the heater colours and start with four extruders
- Changed the simulation speed steps to 1x, 10x, 50x, 100x, 500x and 1000x
- Playback controls are disabled in the embedded viewer, the dedicated page owns playback
- The render loop is suspended while the viewer is hidden, and the job view keeps its tabs alive instead of reloading the job on every switch
- Every viewer setting is stored in the plugin cache

Plugins and architecture:
- Extracted the backend communication layer into the standalone `@duet3d/connectors` package
- Reimplemented the G-Code Viewer, Height Map, Input Shaping and Object Model browser as built-in plugins
- Rewritten plugin API exposed via `window.DWC` (now including `window.DWC.version` and a shared event bus) to make version dependencies less critical
- Plugins can now register settings tabs (`registerSettingTab`), Job View tabs (`registerJobViewTab`), context-menu items, embeddable components, custom layouts (`registerLayout`) and themes (`registerTheme`)
- Added `registerModelPatch` and `patchModel` so plugins can augment incoming object model updates
- Added `registerCodeInterceptor` so plugins can rewrite or answer codes sent by DWC
- Externalized the Vuetify composables so external plugins can use them
- Standalone plugin builds install missing dependencies declared in the plugin `package.json` and remove them again afterwards; in-tree plugins report the missing packages instead
- Stable builds ship their sourcemaps as `DuetWebControl-srcmaps.zip` and plugin builds as `<id>-<version>-srcmap.zip`, with `scripts/resolve-stack.js` to decode minified stack traces offline
- Documented the new plugin hooks, npm dependencies and sourcemap handling in `PLUGINS.md`
- Updated the Duet3D packages to 3.7.0 and `monaco-editor-core` to 0.57
- Releases ship a CycloneDX software BOM as `DuetWebControl-sbom.json`, written by `npm run sbom`

Changed behaviour:
- The G-code viewer loads the file for rendering while the job status follows the progress
- Moved the machine and software overview from Settings -> Machine-Specific to the renamed Infrastructure tab
- Migrated various global settings to panel and component-specific settings and cleaned up obsolete ones (#481), and removed the per-panel numeric input and lockable slider settings in favour of the global ones
- Settings and cache now use schema-versioned upgrade chains and a cross-session three-way merge, so concurrent sessions or devices no longer overwrite each other's changes
- Object model key queries are applied as authoritative updates, so values missing from a response are reset to null
- The firmware installer looks up IAP and WiFi binaries on the mainboard instead of scanning every board
- WiFi server and PanelDue binaries as well as the DSF and DWC update bundles are recognised when the browser renamed the download, and `dsf-update-*.zip` bundles are handed to the plugin service like `dsf-update.zip`
- `.crt` and `.key` are supported system files in standalone mode, and config.g and system paths are recognised in the default system directory as well as in the one reported by the machine
- The turn-everything-off button stops running spindles as well and is hidden instead of disabled when it cannot be used
- Axis jog buttons are disabled when the axis is at its limits
- SBC reboot and shutdown buttons are disabled while a print is active
- Renaming or deleting a loaded filament asks for confirmation because its unload macro is no longer found afterwards
- Job status columns are capped to the page height, so a tall column scrolls instead of stretching the G-code viewer past the viewport
- Open files with equal filenames show their parent directory in a pill
- Layer chart tooltips trigger anywhere above a layer instead of only on the data point
- Sending `M999` or `M999 B-1` no longer raises an error notification because the resulting disconnect is expected
- `M292` no longer waits for G-code replies
- The first HTTP retry after a 503 response waits like the following ones, and the default retry delay is 100 ms instead of 200 ms
- Failed loads of lazily loaded UI parts are reported as an error notification, and a failed editor setup is retried the next time an editor opens
- The recording dialogs of the input shaping plugin list the accelerometers from `sensors.accelerometers` by their `M955` number and board, and the sampling rate is taken from the object model instead of querying `M955`

Bug fixes:
- Filament changes only unloaded the old filament, because RRF discards codes that arrive while a message box is waiting to be acknowledged
- Thumbnails and file info were not updated after a file had been overwritten via the RRF API (#488)
- The temperature chart threw when a heater or sensor disappeared from the object model, stranding the reconnect after an emergency stop or firmware update
- Custom values were not applied when confirming temperature and spindle inputs, and preset values were applied while typing
- Version checks did not handle prerelease suffixes
- Failed firmware uploads reported the wrong error message
- The printing file position jumped ahead of the code being executed
- `DuetScreen.bin` was offered as a PanelDue firmware update although a DuetScreen is updated from its own SD card
- The firmware install file picker returned an empty file list in Chromium-based browsers, so the upload never started (PR #518)
- Freshly written accelerometer files could be downloaded without their trailer in SBC mode
- Accelerometer recordings in the input shaping plugin passed a board address to `M956 P` instead of the accelerometer number RRF 3.7 expects
- The centre frequency field of the input shaping plugin accepted 10-1000 Hz instead of the 4-400 Hz `M593 F` allows, and rejected fractional values
- Motor profile directions and step factors were wrong on core kinematics whose matrix is not symmetric, such as markForged and CoreXZ
- Buttons that send a code showed neither its reply nor its error, so a failed homing attempt from the Movement panel reported nothing
- The WiFi server version was listed on boards that report a disabled WiFi interface without a module fitted, like an MB6HC v1.02 or later
- Dialogs opened and closed in a background tab flashed up when it was reactivated
- The `skip` keyword was upper-cased in the code input
- Plugin route overrides could not be keyed on the Explorer and Jobs catch-all paths because the generated router typings spelled them differently than the router records (#520)
- Fixed chamber heater control
- Fixed some features outside secure contexts

Version 3.6.4 (changes since 3.6.3)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.4
- RepRapFirmware 3.6.4

New features:
- The G-code editor highlights the `skip` meta keyword

Plugins and architecture:
- Updated `@duet3d/objectmodel` to 3.6.4 and `@duet3d/monacotokens` to 3.6.3

Bug fixes:
- The `skip` keyword was upper-cased in the G-code console input
- Several object model fields never matched what RepRapFirmware reports, so the Object Model Browser showed them under the wrong name or not at all: `move.kinematics.segmentation.minSegLength`, filament monitor sensitivity and calibration factor, current loop and ADS131 channel 0 sensor types, DueX driver sensors and the `initFailed` network state

Version 3.6.3 (changes since 3.6.2)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.3
- RepRapFirmware 3.6.3

New features:
- Added "Run Macro" context menu option to System Files list

Bug fixes:
- Fixed minor bugs in the IS and Height Map plugins
- Right-click behaviour was partially incorrect in file lists
- Added missing translations
- Fixed service worker (bug resulted in web page not auto-refreshing on localhost in SBC mode or when connected via HTTPS)

Version 3.6.2 (changes since 3.6.1)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.2
- RepRapFirmware 3.6.2

New features:
- Extrusion units are now dynamic (i.e. either `in` or `mm` depending on current config)
- Allow uncritical menu items to be hidden
- Tool grouping criteria can be changed
- Mixing options on the dashboard can be turned off for tools with multiple extruders
- Added decimal separators to OSK
- If daemon.g is running when it is edited, a message is shown to highlight that a restart may be required

Changed behaviour:
- If bed/chamber heaters have diverging state/active/standby values, those items are no longer displayed as a group even if configured
- Active/standby controls for single bed/chamber groups use first heater's taget values

Bug fixes:
- If a message box was open before a reconnect event, it wasn't automatically displayed again (thanks blaggacao)
- Fixed variable scope in "Indent Comments" feature
- Fixed display of nested arrays in the OM browser

Version 3.6.1 (changes since 3.6.0)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.1
- RepRapFirmware 3.6.1

New features:
- Updated Chinese translations (thanks @JiaZun)

Changed behaviour:
- Only up to 3 decimal points can be displayed for axis coordinates (limited by RRF OM)
- Code input boxes are no longer cleared when the connection is lost

Bug fixes:
- When indenting G-code lines, the indentation could be wrong if the line contained embedded semicolons

Version 3.6.0 (changes since 3.5.4)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.0
- RepRapFirmware 3.6.0

New features:
- Added support for webcam streams via WebRTC using `ws://` and `wss://` prefixes
- Negative temperatures are now supported in the temperature chart. The minimum is determined from the heater monitor objects (low temp conditions) and from the dropdown items as configured in DWC
- Sliders can be locked or unlocked in mobile views (#495)
- Added prompt when deleting files
- Ask for files to be forcefully overwritten on conflict (#472)
- When the filament change dialog opens, it is no longer unloaded before a new filament is selected
- When the filament is being changed, the prompt between unload and load can be deactivated on the `Settings -> General -> Behaviour` panel
- Added back wide-band option to IS plugin
- Enable comment toggling with Ctrl+/
- Merged tabs for integrated and external plugins into single list
- Moved connector and syntax highlighting files to separate libraries
- Added new "Reassign Filament" option to filament drop-down to overwrite the currently loaded filament without running unload/load macros
- Added new script to build plugins with file lists
- Added support for `auto` and `auto-major` values in `rrfVersion` when building plugins using plugin build scripts
- Added support for new `job.timesLeft.toPause` estimate (`M73 C`)

Changed behaviour:
- WiFi server binaries are no longer renamed on upload to avoid installation of unsuitable binaries
- DWC should reload itself automatically when a DSF version change is detected

Bug fixes:
- Fixed duplicate code sending when returning from msgbox
- File timestamps were not correctly transmitted when uploading files in SBC mode
- Display of `customInfo` in the object model browser was not working
- Object model browser documentation was no longer working (v3.6-beta only)
- Values of `plugins[].data` were not correctly updated
- Temperature presets for combined heaters were incorrect
- Fixed minimum for extrusion factor inputs
- Fixed "Indent Comments" and "GCode Reference" buttons when editing G-code
- Fixed webcam when using static image URLs
- Fixed invalid DSF version fields in build scripts
- "Operation cancelled" is no longer displayed when installing system update ZIPs
- Filament and tool change controls are disabled when the machine is busy printing
- Message boxes do not print dedicate outputs of `M292` any more

Version 3.5.4 (changes since 3.5.3)
=============

Compatible versions:
- DuetSoftwareFramework 3.5.4
- RepRapFirmware 3.5.4

Bug fixes:
- Fixed minimum value for extrusion factor inputs
- Fixed "Add spindle RPM" functiionality

Version 3.5.3 (changes since 3.5.2)
=============

Compatible versions:
- DuetSoftwareFramework 3.5.3
- RepRapFirmware 3.5.3

New features:
- Password for protected machines can be saved (thanks @Infraviored)
- Triggered endstops are displayed in CNC mode as well
- CAN address of expansion boards is shown in the electronics list

Bug fixes:
- `tools[].retraction` wasn't part of the object model

Version 3.5.2 (changes since 3.5.1)
=============

Compatible versions:
- DuetSoftwareFramework 3.5.2
- RepRapFirmware 3.5.2

New features:
- Various improvements in the syntax highlighting files
- Made delay between AJAX retries configurable, reduced default delay from 2s to 200ms, and made standalone mode connecto to retry on CONN_RST

Changed behaviour:
- Modified when G-code reply is queried (only on HTTP status 503) and reworked
- Try to use inofficial location.reload(true) call (might help with DWC reloads after updates)

Bug fixes:
- "Show all layers" wasn't visible after the second layer (only after the 30th layer)
- Fixed version check for prereleases
- Fixed custom precision of Z coordinates
- Map handling in the Object Model Browser wasn't working
- Fixed bad E-STOP animations on msgbox changes
- Warning or error message about incompatible software versions could show up while updating expansion board firmware

Version 3.5.1 (changes since 3.5.0)
=============

There were no changes in this release. If you are upgrading from v3.4 or older, please read the next section.

Version 3.5.0 (changes since 3.4.6)
=============

Compatible versions:
- DuetSoftwareFramework 3.5.0
- RepRapFirmware 3.5.0

Upgrade notes:
- Accelerometer plugin is no longer included, so a warning on first load may show up. Use the Input Shaping plugin instead
- Internet Explorer 11 and probably older iOS/Safari versions are no longer supported
- It is highly improbable that plugins built for DWC v3.4 can be loaded with v3.5 due to an upgrade from Webpack 4 to 5
- All external DWC plugins targeting v3.4 will NOT work with v3.5

API changes:
- Added "auto-major" version placeholder to plugin buidl script to reference e.g. `3.5` instead of `3.5.0`
- Internal `download` action has got an extra parameter to flag if the file may be downloaded from the root web directory
- External plugins in `src/plugins` are automatically included so they can be added as git submodules (but not when DWC core is built)
- Added automatic import support for `dwc-src` subdirectory in plugin folders (preferred alternative to `src`)
- Added new Vuex machine action to perform custom HTTP requests for third-party plugins
- Users can now provide custom translation strings in the format `<i18n.key>#arg1(#arg2...)#` from RRF (echo, M291, etc)

New features:
- Files ending with .g.bak are now displayed with syntax highlighting
- E-STOP button can now be used even when a message box is open
- Syntax highlighting for menu files and board.txt file used on STM32 (thanks jaysuk)
- Support for HTTP session keys instandalone mode so the G-code reply shows up on all sessions from a single IP address
- Addition of new button to indent comments following G/M/T-codes in G-code files
- Introduced new setting to enable/disable the webcam using a switch
- Added Dutch translations
- Input shaping profiles show damping factor in list if applicable
- Code editor shows ruler at column 255 to indicate maximum G-code length
- Added support for recursive delete operations
- Implemented new dialog informing users about incompatible software versions (may be disabled in the settings)
- Added new context menu action to duplicate filaments (only applicable to `config.g`, `load.g`, and `unload.g`)
- Dark theme and locale is applied depending on system settings on first DWC load
- Warning message is shown if no more than 5% free space is available upon connecting
- All software versions are enumerated on the Machine Settings page
- Ported every component to TypeScript
- Moved over to the new [@duet3d/objectmodel](https://www.npmjs.com/package/@duet3d/objectmodel) TypeScript definition of the object model
- Upgraded all packages except Vue 2 and ChartJS to the latest versions (including Webpack 5)
- Multiple bed heaters can be grouped as a single one using a new machine-specific setting
- Added missing translations where applicable using i18n-ally
- Added new setting to customize auto-switching to the Job Status page on job start (thanks MintyTrebor)
- Added extrusion rate / volumetric flow rate (toggling between is possible by clicking on the label)
- Message boxes with confirmation can be dismissed again globally
- Added build time to the hover title of the Duet Web Control version on the settings page

Changed behaviour:
- Installing DuetWebControl.bin is no longer supported due to incompatibilities with new SBC update code `M997 S2` (Bookworm-based DuetPi only)
- When RRF plugins containing `daemon.g` are updated, that file is renamed to `daemon.g.bak` instead of deleting it
- Previously reset faulted heaters no longer require a countdown
- Monaco editor is automatically disabled on mobile devices due to touch incompatibilities
- Auto-completion is disabled in the Monaco editor
- Local storage is automatically cleared if full
- Update object cancel dialogs to clearly define the action
- Error dialog is shown if the software versions are incompatible (major/minor version mismatch)
- Warning notification is shown if not all software versions are equal (patch version mismatch)
- Moved plugin menu items to the Plugins category
- Removed `M561` option from compensation menu
- Replaced previous code editor with Monaco (same component as in VS Code) including new G-code highlighting
- Tools, beds, and chambers can be grouped as single items
- Added several new icons to the tools panel
- Plugins are loaded asynchronously to improve initial loading speed drastically especially in standalone mode
- In SBC mode `dsf-update.zip` containing .debs or single .deb files can be uploaded if `RootPluginSupport` is enabled in `config.json`
- When a start-up error occurs, it is now displayed as a notification and log item upon (re-)connect
- Volumetric flow is displayed by default in FFF mode
- "Connecting..." dialog is no longer persistent in PWA mode in case third-party plugins offer extra functionality
- When a file has been simulated, instead of simulating the file again the file can be started instead

Bug fixes:
- Fixed spurious JS error messages in the console caused by items in the tool/heater list
- Colons in filenames could result in file operation errors
- File edit dialog no longer asked for confirmation when closing after changes
- Downgraded monaco code editor due to incompatibilities with Chromium on Debian Buster
- Version check was partially broken in the install plugin dialog
- Upload button in mobile view was not round
- Code editor was not focused automatically when the editor opened
- Fixed alignment of axis position label in msgbox
- Fixed rendering bug affecting hangprinter anchors
- Fixed support for boards[].wifiFirmwareFileNameUpdating
- `move.axes` can be queried sequentially to support up to 30 configured axes
- Refreshing the G-code filelist with only 1-2 files could lead to occasional update stalls
- Object model browser did not display referenced `<see cref="..."/>` properties
- `M291 S4` with too many choices created a button row that did not wrap
- Fixed minor gap between babystep buttons on certain screen sizes
- `daemon.g` is renamed to `daemon.g.bak` before it is uploaded
- Added some margin between the print control buttons
- Temperature chart may update only once per second which hopefully addresses unexpected slow-downs
- Input shaping plugin required invisible axes to be homed as well
- `DuetAPI.xml` (OM browser reference) is downloaded as a plain file from the root web directory
- Added back missing code editor features like Ctrl+F search and F1 overlay
- Fixed syntax highlighting of variable names starting with capital letters
- File lists no longer refresh automatically while multi-file uploads are in progress
- Reset prompt did not show up if the machine remains halted
- Download as CSV/Text wasn't working under certain circumstances
- Fixed sorting in filaments dialog
- Fixed workplace number index in CNC UI
- Automatic saving of G/M/T codes from input fields was not working under certain conditions
- Fixed syntax highlighting for repeated G2/G3 codes (Fanuc-style) and for T-1
- OSK could overlap on the editor
- Filename parsing of damping factor was only partially working in the input shaping plugin (since 3.5.0-beta.3)
- Profile list of IS plugin could become excessively large
- Improved error handling if saving to local storage is not supported
- Fixed minimum of damping factor input in IS plugin
- Pause/Cancel buttons were not disabled when cancelling a print
- Default message box value was not updated correctly
- Minor fixes in the G-code syntax highlighting
- Input shaping selection with multiple boards was not working
- Line numbers could be truncated in very large files
- Thumbnail cache of subdirectories was cleared on refresh
- File list would not load completely if a file was deleted while fileinfo was obtained
- Fixed tool fan on the Job Status page
- Fixed control of bed and chamber heaters with diverging heater/slot numbers
- Fixed spurious G-code hangs in standalone mode
- Fixed display of driver IDs in the object model browser
- Message box for OK-only did not send `M292`
- Extra sensor options did not relate to correct indices
- `default` property of message boxes did not allow correct type changes (e.g int -> string)
- Error messages could start with two "Error" prefixes
- CNC movement panel did nnot display correct feedrates
- Fixed axis position display in CNC mode
- It is no longer necessary to run newer NodeJS versions with the `--openssl-legacy-provider` option
- Changed text color of the selected node in the object model browser to white in dark mode

Version 3.4.6
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 to 3.4.5 as well.**

Compatible versions:
- DuetSoftwareFramework 3.4.6
- RepRapFirmware 3.4.6

New features:
- Updated various translations
- Added special i18n string formats for OEM substitutions

Bug fixes:
- Fixed length check in file edit dialog
- OSK could overlap the code editor
- Minor fixes for fileinfo caching
- Sorting on filaments dialog was not working correctly

Version 3.4.5
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 to 3.4.4 as well.**

Bug fixes:
- "Turn everything off" button could generate too long G-code potentially breaking this feature in standalone mode

Version 3.4.4
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 to 3.4.3 as well.**

New features:
- Last modified timestamps are now passed to file upload requests in SBC mode

Bug fixes:
- Timestamps in ISO8601 format did not contain leading zeros

Version 3.4.3
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 to 3.4.2 as well.**

New features:
- Empty file uploads must be confirmed (extra safety check to avoid potential issues with `config.g`)

Version 3.4.2
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 and 3.4.1 as well.**

New features:
- Added support for VSCode and for i18n-ally extension
- If rr_gcode returns a non-zero err value, the code is no longer awaited and a warning is printed (standalone mode)
- Updated Chinese translations (thanks ningjiazun)
- Updated Spanish translations (thanks ajtudela)
- Added Ukranian translations (thanks ctaras)

Bug fixes:
- Fix macro list icon size (thanks ctaras)
- Fixed some translations using new i18n-ally support
- Copy button on object model browser was no longer aligned
- Code input could exceed the maximum allowed buffer size in standalone mode (255 chars)
- Files with apostrophes in the filename were not correctly invoked
- Delete menu item showed up twice on the Filaments page
- Help links pointed to outdated documentation
- G-code viewer did not display temps correctly if the tool list contained gaps
- Fixed tool inputs for Chrome on Android
- Disabled translation prompt that showed up in Chrome browsers

Version 3.4.1
=============

**If you are upgrading from a version older than 3.4.0, please read the upgrade notes for 3.4.0 as well.**

New features:
- Added support for inch display units (thanks MZachmann)

Bug fixes:
- Added missing support for iOS 9 devices (yet untested)
- Disabled CodeMirror text editor for iOS devices due to selection bug
- Certain colours of the charts were not updated when switching to dark theme
- Webcam rotation/flip options were broken
- `Content-Type` header was incorrectly set in HTTP requests for Duets in standalone mode
- Job progress did not use filament information if available
- Added missing values to the object model
- Custom move steps for extra axes (e.g. U, V) were not properly loaded from the settings

Version 3.4.0
=============

New features:
- Added Polish translations (thanks Chri55) and Japanese translations (thanks nyarurato)
- Greatly improved performance for object model updates
- Plugins may now register custom i18n data
- Added controls from DWC-CNC fork
- Added support for password protection to SBC connections
- Added search/replace/goto dialog to the G-code editor dialog (see [here](https://codemirror.net/demo/search.html) for the key mapping)
- Prompt after editing config.g asks users to either reset or rerun config.g
- Added new bottom navigation menu for mobile devices and made margins smaller depending on the screen size
- Added back "Install Updates" button for standalone mode users
- Selected nodes on the object model browser can be copied using a new button
- Added new npm run build-plugin script allowing users to build external plugins easily (see also the new [plugin guide](https://github.com/Duet3D/DuetWebControl/wiki/Third-Party-Plugins))
- Added support for JPEG/PNG/QOI thumbnails for both SBC and standalone mode
- Sensor temperatures are now displayed per layer in the tooltip of the layer chart (if available)
- Replaced old notification system with a new one preventing potential overlap of the E-STOP button
- Small icon menu can be enabled on demand in the settings
- Added back options to allow users to specify which tool change macros are supposed to be executed
- Users can choose if the current or file timestamp should be used for file uploads (only in standalone mode)
- Sliders can be replaced with numeric inputs on demand

Changed behaviour:
- Old-style rr_status requests are no longer supported
- Built-In/Third-Party Plugins are now called Integrated/External Plugins
- Heightmap plugin is now based on BabylonJS (removes dependency to ThreeJS)
- Increased default number of extrusion factor sliders from two to six
- Modified default extruder feedrates to match values on PanelDue
- When the controller is halted and the Reset button is displayed, the connection dialog can be dismissed
- Added message to firmware update prompt advising users to install firmware updates over DWC in SBC mode only on explicit request (only on Duet)
- Reduced height of navigation menu items in desktop mode
- Resume button is no longer enabled while a print is being paused
- Removed auto-sleep button. Invoke M1 or a custom macro in your end G-code if you want to turn off the heaters at the end of a print
- Default delay before settings/cache elements are saved is greatly reduced
- Homing buttons are enabled unless the corresponding axes are homed or movement without homing is permitted (see M564)
- Webcam content is disabled when the webcam page is hidden
- Filaments menu item is only visible in FFF mode
- DWC can connect to http://localhost (alternative to http://[hostname])
- Made "Install Updates" button visible in SBC mode for non-Duet boards
- Made bottom navigation bar optional and changed navigation menu again for smartphones
- Tool state is now modified using `M568` instead of `G10`
- Document title is put into braces when the machine is disconnected
- Syntax highlighting is always enabled unless the OSK plugin is enabled
- Minor changes to the look of the main menu in desktop mode
- Invalid JSON from RRF is always logged to the console in standalone mode
- Thumbnail data is explicitly checked after receipt in standalone mode

Bug fixes:
- Order of displayed extruders depended on toggle order
- Auto-completion drop-down list could overlap the code input
- OM values `boards[].mcuTemp`, `boards[].v12`, and `boards[].vIn` were not nullable
- Webcams could not have an indefinite update intervals (0ms) which could conflict with MJPG streams
- Layer stats were not properly regenerated after reconnecting to a Duet in standalone mode
- Non-default system directory was not correctly loaded after connecting
- Connecting dialog was briefly hidden before it was displayed again on reconnects
- Object model patches could delete certain properties that should remain existent
- Upload progress bar remained active for empty files even after the file had been completely uploaded
- Webcam stream was not actively interrupted when the page was deactivated
- File edit dialog could throw an exception under certain circumstances
- During updates/resets boards[0] was not fully available but DWC attempted to access a property from it

Changes since 3.4-rc2:
- Changed the way non-blocking button G-codes are sent to RRF/DSF (e.g. movement or babystepping codes)
- Updated translations and documentation links for docs.duet3d.com
- Plugin install dialog asks users to reload the page if DWC plugins were updated
- Bug fix: "Ignore file timestamp on upload" wasn't working as expected in standalone mode

Version 3.3.0
=============

Upgrade notes since version 3.2:
- Saved G-codes from the inputs are no longer saved on the Duet to avoid excessive SD card wear
- This will be the last DWC version that remains compatible with old-style status responses

Compatible versions:
- DuetSoftwareFramework 3.3.0
- RepRapFirmware 2 or newer (1.2x may work but untested)

Bug fixes:
- Layers chart was only cleared when the layer variable was set
- Plugin upgrades were not working in standalone mode

Version 3.2.2
=============

Compatible versions:
- DuetSoftwareFramework 3.2.2
- RepRapFirmware 2 or newer (1.2x may work but untested)

Bug fixes:
- Auto-indentation used spaces regardless of last line indentation type
- Fixed reset prompt for 0:/sys/board.txt (for STM and LPC users only)
- Upload errors for dwc-settings and dwc-cache are no longer displayed
- Spindle RPM inputs didn't wait for code to finish
- Failed uploads for DWC system files are no longer shown
- On-Screen Keyboard hid lower end of the text editor
- When DWC reconnected in standalone mode due to HTTP 401, the `rr_connect` request was malformed

Version 3.2.0
=============

Compatible versions:
- DuetSoftwareFramework 3.2.0
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Apart from the tool fan the first three fans are displayed by default
- Reduced extrusion slider step size from 5% to 1%

Bug fixes:
- When an error occurred during a plugin installation, the upload button became unusable
- New code editor was always disabled in Chrome-based browsers due to touchscreen detection
- Standard editor always displayed end of the file
- Sometimes the heightmap could not be shown and only a black frame was displayed

Version 3.1.1
==============

Compatible files:
- DuetSoftwareFramework 2.0.0 or newer
- RepRapFirmware 2 or newer (1.2x may work but untested)

Bug fixes:
- Downloading filaments did not work
- When opening large files in DWC, a timeout exception could be thrown
- When connected in SBC mode, the kinematics key could be incorrectly updated
- Duplicate notifications were not closed again automatically
- Display messages from M117 were displayed multiple times

Version 3.1.0
==============

Compatible files:
- DuetSoftwareFramework 2.0.0 or newer
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- When installing expansion board updates, DWC waits for the status to become not 'Updating' before moving on to the next one

Bug fixes:
- Mesh edit dialog sent wrong M-code when using delta kinematics
- Resetting the speed and extrusion factors worked even when the UI was frozen
- Datetime was not updated after a firmware reset
- When returning from a filament directory on the Filaments page, the "Create Filament" button was no longer visible