Version 3.7.0-beta.3 (changes since 3.7.0-beta.2)
==============

New features:
- Added the measured force in grams of load cell probes to the status panel, with the raw readings moved into the tooltip
- Probe trigger highlighting uses the reported force where there is one, and negative probe thresholds are supported
- The object model browser can request verbose fields, and obsolete fields whenever a deprecated node is selected
- Added a delete option to the macro list context menu
- Added a setting to scroll panels into view on scroll
- The Settings page restores the tab that was used last
- Added a button to return to the device list when running inside the FindMyDuet app
- Added links to URLs in the object model browser documentation
- Multi-file analysis in the input shaping plugin handles recordings with different sample rates and lengths, and axis names come from the recorded file
- Updated the G-code documentation (M575 F, M915 alternatives)

Plugins and architecture:
- Added `registerModelPatch` and `patchModel` so plugins can augment incoming object model updates
- Added `registerCodeInterceptor` so plugins can rewrite or answer codes sent by DWC
- Externalized the Vuetify composables so external plugins can use them
- Standalone plugin builds install missing dependencies declared in the plugin `package.json` and remove them again afterwards; in-tree plugins report the missing packages instead
- Stable builds ship their sourcemaps as `srcmaps.zip` and plugin builds as `<id>-<version>-srcmap.zip`, with `scripts/resolve-stack.js` to decode minified stack traces offline
- Documented the new plugin hooks, npm dependencies and sourcemap handling in `PLUGINS.md`

Changed behaviour:
- Renamed the Boards settings tab to Infrastructure to match its caption
- The firmware installer looks up IAP and WiFi binaries on the mainboard instead of scanning every board
- SBC reboot and shutdown buttons are disabled while a print is active
- Object model key queries are applied as authoritative updates, so values missing from a response are reset to null

Bug fixes:
- Filament changes only unloaded the old filament, because RRF discards codes that arrive while a message box is waiting to be acknowledged
- The temperature chart threw when a heater or sensor disappeared from the object model, stranding the reconnect after an emergency stop or firmware update
- Dialogs opened and closed in a background tab flashed up when it was reactivated
- The connection dialog fell back to "please stand by" while it was closing
- Custom values were not applied when confirming temperature and spindle inputs, and preset values were applied while typing
- Version checks did not handle prerelease suffixes
- Failed firmware uploads reported the wrong error message
- The G-code viewer camera was reset when a job started
- The printing file position jumped ahead of the code being executed
- Plugins with styles required a `package.json` to build, and stale chunks could end up in the package ZIP

Version 3.7.0-beta.2 (changes since 3.7.0-beta.1)
==============
New features:
- Added a Run button to the file editor that saves the file and executes it via M98 (#493)
- Added an editor option to display spaces and tabs (#479)
- Added an editor option to replace tabs with spaces on save with a configurable number of spaces (thanks jaysuk)
- Added a setting to define when the config.g reset prompt is shown
- Added "Copy Path" to the file list context menu (thanks jaysuk)
- Added global "Numeric inputs" and "Lockable sliders" settings to Settings -> Behaviour, the latter offering Always, Only on mobile and Disabled
- Added an optional power button to the Tools panel that turns off every heater which is not off yet
- Added shutdown and reboot buttons to Settings -> About in SBC mode (#480)
- Added a copy button to event log entries
- Added hover info to the temperature chart and support for units in custom chart data
- Added a new setting to further control the auto-scroll behaviour
- Added back the indent comments feature
- Added middle-click support to tabs and tab rearranging via drag and drop
- Added more move steps for xl/xxl breakpoints (#481)
- Extrusion factors can now be set with one decimal (#486)
- Truncated message content is now displayed in notifications (#503)
- Firmware and DSF updates keep the updating status across the connection loss they cause and report start and completion in the event log
- The connection dialog shows the SBC upgrade progress and message (M997 S2)

G-code viewer:
- Ported to the @duet3d/gcodeviewer library, which renders the Babylon scene in a web worker via OffscreenCanvas
- Split the configuration into one sidebar per category (View, Colors, Quality, Inspection and Settings), each with its own button
- Added support for belt printers with a selectable gantry angle
- Added an option to treat G1 without an extrusion parameter as cutting for CNC and laser files
- Added workplace origin markers for files that set offsets with G10 L2 or G10 L20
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
- Every setting is stored in the plugin cache

Changed behaviour:
- Moved various settings from global to per-component settings and cleaned up obsolete ones (#481)
- Removed the per-panel numeric input and lockable slider settings in favour of the global ones
- The turn-everything-off button stops running spindles as well and is hidden instead of disabled when it cannot be used
- Axis jog buttons are disabled when the axis is at its limits
- Job status columns are capped to the page height, so a tall column scrolls instead of stretching the G-code viewer past the viewport
- Open files with equal filenames show their parent directory in a pill
- Sending M999 or M999 B-1 no longer raises an error notification because the resulting disconnect is expected
- config.g and system paths are recognised in the default system directory as well as in the one reported by the machine
- dsf-update-*.zip bundles are handed to the plugin service like dsf-update.zip
- Added .crt and .key to the supported system files in standalone mode
- Layer chart tooltips trigger anywhere above a layer instead of only on the data point

Bug fixes:
- Thumbnails and file info were not updated after a file had been overwritten via the RRF API (#488)
- Obsolete samples were displayed in the temperature chart
- Temperature chart recording failed in some situations and behaved incorrectly on mobile devices
- Fixed the height map, which also threw while disposing before the bed existed
- Ctrl+S stopped working after changing the page
- Fixed the Upload&Start button
- The last visible message box was not opened again on reconnect
- Editing move steps on message boxes opened duplicate edit dialogs
- The multiple file upload dialog was not dismissed automatically on the firmware update prompt
- The turn-everything-off button appeared for heaters in fault, offline or tuning state
- A failed system package install was reported when the backend restarted mid-request
- Clipboard failures in the event log were only written to the console instead of being reported
- The Monaco editor showed a modified state when the file was not actually modified
- Fixed some features outside secure contexts
- Added a work-around for recurring settings toasts
- Fixed chamber heater control
- Fixed the G-code viewer on reconnect, a finished job rendering at 0% instead of 100%, and several sidebar layout and colour input glitches

Version 3.7.0-beta.1 (changes since 3.6.3)
==============
New features:
- Completely rewritten on Vue 3, Vuetify 4, Pinia, Vue Router 5 and Vite (replacing the Vue 2 / Vuetify 2 / Vuex / Vue CLI stack)
- DWC now ships with a service worker that caches the app and auto-updates after a redeploy
- All panels are now customisable, with per-component settings persisted across sessions
- Chart data can be downloaded and custom values can be displayed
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
- Added various settings and introduced sub-routes for settings tabs

Plugins and architecture:
- Extracted the backend communication layer into the standalone `@duet3d/connectors` package
- Reimplemented the G-Code Viewer, Height Map, Input Shaping and Object Model browser as built-in plugins
- Rewritten plugin API exposed via `window.DWC` (now including `window.DWC.version` and a shared event bus) to make version dependencies less critical
- Plugins can now register settings tabs (`registerSettingTab`), Job View tabs (`registerJobViewTab`), context-menu items, embeddable components, custom layouts (`registerLayout`) and themes (`registerTheme`)

Changed behaviour:
- G-code viewer loads the file for rendering, job status follows progress
- Moved machine/software overview from Settings -> Machine-Specific to Settings -> Infrastructure
- Migrated various global settings to panel/component-specific settings
- Settings and cache now use schema-versioned upgrade chains and a cross-session three-way merge, so concurrent sessions or devices no longer overwrite each other's changes

Version 3.6.2-beta.1 (changes since 3.6.1)
==============

New features:
- Extrusion units are now dynamic (i.e. either `in` or `mm` depending on current config)
- Allow uncritical menu items to be hidden
- Tool grouping criteria can be changed
- Mixing options on the dashboard can be turned off for tools with multiple extruders

Changed behaviour:
- If bed/chamber heaters have diverging state/active/standby values, those items are no longer displayed as a group even if configured
- Active/standby controls for single bed/chamber groups use first heater's taget values

Bug fixes:
- If a message box was open before a reconnect event, it wasn't automatically displayed again (thanks blaggacao)
- Fixed variable scope in "Indent Comments" feature

Version 3.6.0-beta.4 (changes since 3.6.0-beta.3)
==============

New features:
- Added support for webcam streams via WebRTC using `ws://` and `wss://` prefixes
- Negative temperatures are now supported in the temperature chart. The minimum is determined from the heater monitor objects (low temp conditions) and from the dropdown items as configured in DWC

Version 3.6.0-beta.3 (changes since 3.6.0-beta.2)
==============

New features:
- Sliders can be locked or unlocked in mobile views (#495)
- Added prompt when deleting files
- Ask for files to be forcefully overwritten on conflict (#472)
- When the filament change dialog opens, it is no longer unloaded before a new filament is selected
- When the filament is being changed, the prompt between unload and load can be deactivated on the `Settings -> General -> Behaviour` panel

Changed behaviour:
- WiFi server binaries are no longer renamed on upload to avoid installation of unsuitable binaries

Bug fixes:
- Object model browser documentation was no longer working (v3.6-beta only)
- Values of `plugins[].data` were not correctly updated
- Temperature presets for combined heaters were incorrect

Version 3.6.0-beta.2 (changes since 3.6.0-beta.1)
==============

New features:
- Added back wide-band option to IS plugin
- Enable comment toggling with Ctrl+/

Bug fixes:
- Fixed minimum for extrusion factor inputs
- Fixed "Indent Comments" and "GCode Reference" buttons when editing G-code

Version 3.6.0-beta.1 (changes since 3.5.3)
==============

New features:
- Merged tabs for integrated and external plugins into single list
- Moved connector and syntax highlighting files to separate libraries

Changed behaviour:
- DWC should reload itself automatically when a DSF version change is detected

Version 3.5.0-beta.4
==============

New features:
- Syntax highlighting for menu files and board.txt file used on STM32 (thanks jaysuk)
- Support for HTTP session keys instandalone mode so the G-code reply shows up on all sessions from a single IP address
- Addition of new button to indent comments following G/M/T-codes in G-code files
- Introduced new setting to enable/disable the webcam using a switch
- Added Dutch translations

Changed behaviour:
- Monaco editor is automatically disabled on mobile devices due to touch incompatibilities
- Auto-completion is disabled in the Monaco editor
- Local storage is automatically cleared if full
- Update object cancel dialogs to clearly define the action
- Error dialog is shown if the software versions are incompatible (major/minor version mismatch)
- Warning notification is shown if not all software versions are equal (patch version mismatch)

Bug fixes:
- Fixed workplace number index in CNC UI
- Automatic saving of G/M/T codes from input fields was not working under certain conditions
- Fixed syntax highlighting for repeated G2/G3 codes (Fanuc-style) and for T-1
- OSK could overlap on the editor
- Filename parsing of damping factor was only partially working in the input shaping plugin (since 3.5.0-beta.3)
- Profile list of IS plugin could become excessively large
- Improved error handling if saving to local storage is not supported
- Fixed minimum of damping factor input in IS plugin
- Pause/Cancel buttons were not disabled when cancelling a print

Version 3.5.0-beta.3
==============

New features:
- Input shaping profiles show damping factor in list if applicable
- Code editor shows ruler at column 255 to indicate maximum G-code length
- Added support for recursive delete operations
- Implemented new dialog informing users about incompatible software versions (may be disabled in the settings)
- Added new context menu action to duplicate filaments (only applicable to `config.g`, `load.g`, and `unload.g`)
- Dark theme and locale is applied depending on system settings on first DWC load
- Warning message is shown if no more than 5% free space is available upon connecting
- All software versions are enumerated on the Machine Settings page

Changed behaviour:
- Moved plugin menu items to the Plugins category
- Removed `M561` option from compensation menu

Bug fixes:
- Default message box value was not updated correctly
- Minor fixes in the G-code syntax highlighting
- Input shaping selection with multiple boards was not working
- Line numbers could be truncated in very large files
- Thumbnail cache of subdirectories was cleared on refresh
- File list would not load completely if a file was deleted while fileinfo was obtained
- Fixed tool fan on the Job Status page
- Fixed control of bed and chamber heaters with diverging heater/slot numbers
- Fixed spurious G-code hangs in standalone mode

Version 3.5.0-beta.2
==============

Upgrade notes:
- Accelerometer plugin is no longer included, so a warning on first load may show up. Use the Input Shaping plugin instead

New features:
- Replaced previous code editor with Monaco (same component as in VS Code) including new G-code highlighting
- Tools, beds, and chambers can be grouped as single items
- Added several new icons to the tools panel
- Plugins are loaded asynchronously to improve initial loading speed drastically especially in standalone mode
- In SBC mode `dsf-update.zip` containing .debs or single .deb files can be uploaded if `RootPluginSupport` is enabled in `config.json`
- When a start-up error occurs, it is now displayed as a notification and log item upon (re-)connect

Changed behaviour:
- Volumetric flow is displayed by default in FFF mode
- "Connecting..." dialog is no longer persistent in PWA mode in case third-party plugins offer extra functionality
- When a file has been simulated, instead of simulating the file again the file can be started instead

API changes:
- Added new Vuex machine action to perform custom HTTP requests for third-party plugins
- Users can now provide custom translation strings in the format `<i18n.key>#arg1(#arg2...)#` from RRF (echo, M291, etc)

Bug fixes:
- Fixed display of driver IDs in the object model browser
- Message box for OK-only did not send `M292`
- Extra sensor options did not relate to correct indices
- `default` property of message boxes did not allow correct type changes (e.g int -> string)
- Error messages could start with two "Error" prefixes
- CNC movement panel did nnot display correct feedrates
- Fixed axis position display in CNC mode

Version 3.5-b1
==============

Upgrade notes:
- Internet Explorer 11 and probably older iOS/Safari versions are no longer supported
- It is highly improbable that plugins built for DWC v3.4 can be loaded with v3.5 due to an upgrade from Webpack 4 to 5
- All external DWC plugins targeting v3.4 will NOT work with v3.5

New features:
- Ported every component to TypeScript
- Moved over to the new [@duet3d/objectmodel](https://www.npmjs.com/package/@duet3d/objectmodel) TypeScript definition of the object model
- Upgraded all packages except Vue 2 and ChartJS to the latest versions (including Webpack 5)
- Multiple bed heaters can be grouped as a single one using a new machine-specific setting
- Added missing translations where applicable using i18n-ally
- Added new setting to customize auto-switching to the Job Status page on job start (thanks MintyTrebor)
- Added extrusion rate / volumetric flow rate (toggling between is possible by clicking on the label)
- Message boxes with confirmation can be dismissed again globally
- Added build time to the hover title of the Duet Web Control version on the settings page

Bug fixes:
- It is no longer necessary to run newer NodeJS versions with the `--openssl-legacy-provider` option
- Changed text color of the selected node in the object model browser to white in dark mode

Version 3.4-b7
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b7
- RepRapFirmware 3.4-b7

New features:
- Added new bottom navigation menu for mobile devices and made margins smaller depending on the screen size
- Added back "Install Updates" button for standalone mode users
- Moved plugin tabs to a single page and added new "Install Plugin" button to "External Plugins" page
- Selected nodes on the object model browser can be copied using a new button
- Added new `npm run build-plugin` script allowing users to build external plugins easily (see also the new [plugin guide](https://github.com/Duet3D/DuetWebControl/wiki/Third-Party-Plugins))
- Added Japanese translations (thanks nyarurato)

Changed behaviour:
- Reduced height of navigation menu items in desktop mode

Bug fix:
- Webcams could not have an indefinite update intervals (0ms) which could conflict with MJPG streams
- Layer stats were not properly regenerated after reconnecting to a Duet in standalone mode

Version 3.4-b6
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b6
- RepRapFirmware 3 or newer

New features:
- Added search/replace/goto dialog to the G-code editor dialog (see [here](https://codemirror.net/demo/search.html) for the key mapping)
- Prompt after editing `config.g` asks users to either reset or rerun config.g

Changed behaviour:
- Modified default extruder feedrates to match values on PanelDue
- When the controller is halted and the Reset button is displayed, the connection dialog can be dismissed
- Added message to firmware update prompt advising users to install firmware updates over DWC in SBC mode only on explicit request

Version 3.4-b5
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b5
- RepRapFirmware 3 or newer

Changed behaviour:
- Added divider to "Control Heaters" dropdown between button and temp controls

Bug fixes:
- OM values `boards[].mcuTemp`, `boards[].v12`, and `boards[].vIn` were not nullable
- Upload of multiple system files was no longer working as expected

Version 3.4-b4
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b3
- RepRapFirmware 3 or newer

New features:
- Added support for password protection to SBC connections

Changed behaviour:
- Increased default number of extrusion factor sliders from two to six

Bug fixes:
- Order of displayed extruders depended on toggle order
- Auto-completion drop-down list could overlap the code input

Version 3.4-b3
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b3
- RepRapFirmware 3 or newer

Changed behaviour:
- Heightmap plugin is now based on BabylonJS (removes dependency to ThreeJS)

Bug fixes:
- When the sys directory was set without 0: at the start, the path was truncated on the System Files page

Version 3.4-b2
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b2
- RepRapFirmware 3 or newer

New features:
- Greatly improved performance for object model updates
- Plugins may now register custom i18n data
- Added controls from DWC-CNC fork

Changed behaviour:
- Old-style `rr_status` requests are no longer supported
- Built-In/Third-Party Plugins are now called Integrated/External Plugins

Version 3.4-b1
==============

Compatible versions:
- DuetSoftwareFramework 3.4-b1
- RepRapFirmware 2 or newer (1.2x may work but untested)

New features:
- Added preliminary Polish translations (thanks Chri55)

Version 3.3-b3
==============

Compatible versions:
- DuetSoftwareFramework 3.3-b3
- RepRapFirmware 2 or newer (1.2x may work but untested)

New features:
- Added new accelerometer plugin with frequency analysis
- Object model browser reads DSF API docs for property descriptions
- When PanelDueFirmware.bin is uploaded, DWC asks for update via M997
- Updated syntax highlighting for new G-code meta keywords
- Added global namespace to the object model

Bug fixes:
- In standalone mode no upload retries were attempted on upload errors
- Update prompts were not shown when files were uploaded via floating buttons
- Excessively long tool lists are queried using multiple requests (standalone mode)

Verson 3.3-b2
=============

Compatible versions:
- DuetSoftwareFramework 3.3-b2
- RepRapFirmware 2 or newer (1.2x may work but untested)

New features:
- Added new wizard for plugin installation
- Rewrote backend for layers chart in standalone mode

Bug fixes:
- When the "Decompressing" notification was dismissed too soon, an error message was written to the console
- Setting all tool temps worked only if the tools array didn't contain gaps (null items)
- New slicer time wasn't displayed correctly
- Default speed factor was 10000% instead of 100% (only when not connected)

Version 3.3-b1
==============

Compatible versions:
- DuetSoftwareFramework 3.3-b1
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Code reply notifications are no longer shown on the Console page
- Display menu has been moved to the System page and added new option for Firmware
- M568 is used for inactive tools to set the spindle RPM, otherwise fallback to M3/M4
- UI allows already loaded filaments be loaded into other extruders

New features:
- Added support for new heightmap format with variable axes
- Object model explorer shows live values (configuration changes may need manual refresh though)

Version 3.2.0-beta4
===================

Changed behaviour:
- Added new delay setting for SBC mode to reduce CPU usage on demand

Bug fixes:
- Job progress didn't show correct simulation status when the simulation was paused
- Pause/Resume button didn't show correct captions when the simulation was paused

Version 3.2.0-beta3
===================

Compatible files:
- DuetSoftwareFramework 3.2.0-b3 or newer
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Height Map plugin is loaded by default
- Last job duration is now displayed on the Job Status page
- Height Map plugin is automatically loaded if no settings could be loaded
- Changed default height map viewing angle

Bug fixes:
- Heightmap wasn't refreshed automatically
- Text editor wasn't automatically focused when editing a file

Version 3.2.0-beta2
===================

Compatible files:
- DuetSoftwareFramework 3.2.0-b2 or newer
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- robots.txt is no longer part of the SD package
- Plugins may inject their own plugins into the App component
- Added new on-screen keyboard plugin (primarily for Raspberry Pi touchscreens)

Bug fixes:
- When loading the settings from local storage, no plugins were started
- When loading the heightmap, only an error message could be seen
- Added missing "Starting" item to the status type enumeration
- When creating a new macro the new editor was not activated
- Visualizer wasn't displaying live G-code files correctly
- Fixes for the new code editor
- Made plugin loading more robust

Version 3.2.0-beta1
===================

Compatible files:
- DuetSoftwareFramework 3.2.0 or newer
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Plugins may now be loaded. Refer to the `plugins` directory for further details
- The Height Map has been moved to a built-in plugin (see Settings -> General -> Plugins)
- Increased maximum editor size from 16MiB to 32MiB
- JSON outputs are automatically formatted in the Code Console
- Replaced `/sys/dwc2-` JSON files with `/sys/dwc-` (rename them manually to restore your DWC settings)
- Option to revert to DWC1 has been removed

Bug fixes:
- Fixed some incompatibilities to RRFv2
- Code input occasionally required enter to be pressed twice to send a code
- Base URL as defined by compile options was not respected in the connectors
- Depending on the configuration inputs for bed/chamber heaters were disabled
- Under special circumstances the "Reset heater fault" dialog could never time out
