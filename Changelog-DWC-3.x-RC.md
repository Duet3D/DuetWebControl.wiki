Version 3.7.2-rc.1 (in preparation, changes since 3.7.1)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.2-rc.1
- RepRapFirmware 3.7.2-rc.1

New features:
- The volume menu of the Jobs and Explorer pages lists every volume again and mounts unmounted ones, as in 3.6. It can also eject every volume but the first one; in SBC mode this applies to USB drives mounted automatically by DuetPi and needs the DuetPi Management Plugin
- Ctrl+Click in the G-code editor jumps from a variable to its declaration and opens macro and job files named in the code. Object model paths open in the Object Model Browser while that plugin is loaded, and links are underlined only while Ctrl is held
- Axis and extruder labels show in their tooltip whether the motors are enabled, at idle current or disabled
- Added pinch-to-zoom to the G-code viewer, and a long press on the view cube resets the camera
- Panel settings can be opened by a long press on a collapsed panel title
- Updated the G-code documentation and auto-completion

Plugins and architecture:
- Updated `@duet3d/objectmodel` to 3.7.4-alpha.3, `@duet3d/connectors` to 3.7.3, `@duet3d/monacotokens` to 3.7.2-alpha.4 and `@duet3d/gcodeviewer` to 3.7.4
- The software BOM is generated correctly on Windows

Changed behaviour:
- Escape closes dialogs that have a cancel or close button, and the rename dialog selects the file name without its extension
- The device list button in the app bar is replaced by a Back to app menu entry when running inside the FindMyDuet app, and connection messages there name the machine instead of its IP address
- Job tiles are laid out two per row on phones, the feed hold controls in the title of the movement panel show only their icons and the temperature chart no longer offers a Webcam tab on small screens
- File list breadcrumbs scroll to the current directory
- The G-code viewer keeps the model clear of its buttons and the fullscreen temperatures, and hides those temperatures on phones

Bug fixes:
- File and macro lists showed an error instead of "Drive is not mounted" for an unmounted volume, and did not refresh when a volume other than the first one was mounted or unmounted
- A directory change requested while a file or macro list was loading was dropped, and so was a changed start directory of the macro list
- The tile view of file lists showed "no files" for missing directories and failed loads
- The feed hold controls were not translated to German, Dutch, Russian and Ukrainian
- Firmware updates could overwrite a binary with a similarly named one from the same ZIP file, for example `WiFiModule_esp32.bin` with `WiFiModule_esp32c5.bin` on STM32 boards
- The job status line overflowed on phones
- Touch drags on the G-code viewer also scrolled the page, and its page opened the soft keyboard on touch devices
- The overlays of the fullscreen G-code viewer blocked the view cube

Version 3.7.1-rc.1 (changes since 3.7.0)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.1-rc.1
- RepRapFirmware 3.7.1-rc.1

New features:
- Added a feed hold button (`M25.1`) under the pause button in the job control panel, shown in CNC mode by default and configurable in the panel settings
- Added optional feed hold and stop buttons next to the emergency stop button
- Added feed hold, resume and abort controls to the title of the movement panel. The feed hold button is enabled while the machine is busy or moving, and the resume and abort buttons replace it while the machine is held
- Added cancel and abort buttons to the job control panel while a job is held, and an abort button for held macros
- Added the `held` machine status
- Added CAN bus indicators and a bus change warning to the board list
- Added cleanup of obsolete web files after a DWC update, including those left behind by DWC 3.6 (#509)
- Added Dutch, Ukrainian and Russian translations and completed the German one
- Added a combined Requested / Top Speed reading to the status panel
- Added an option to hide the webcam in the chart panel
- Added a context menu to the empty area of the Jobs and Explorer file lists
- Added the full path as a tooltip to Explorer tabs
- Added file loading progress to the G-code viewer
- Directories in the editor title are clickable
- Added the `K` parameter of `M581` and `M581.1` to the G-code auto-completion

Plugins and architecture:
- Panel title slots take the width left by the title so their content can be centred or right-aligned
- Updated `@duet3d/objectmodel` to 3.7.2-rc.3, `@duet3d/connectors` to 3.7.1-rc.1, `@duet3d/monacotokens` to 3.7.1-rc.2 and `@duet3d/gcodeviewer` to 3.7.2
- Updated the other dependencies

Changed behaviour:
- The UI is frozen while a feed hold has stopped a move sent from DWC, apart from the buttons whose codes the firmware treats as urgent
- Large buttons mode enlarges buttons, list items, inputs, selection controls, tabs and tables across the whole UI instead of a few panels
- The filament menu in the tools panel stays available during a print, with only the edit option enabled
- G-code file info is loaded in the current sort order of the file list
- Camera inertia is off by default in the G-code viewer
- The job times panel is titled Time Remaining / Elapsed while a job is running

Bug fixes:
- Explorer tabs did not follow renamed, moved or deleted files
- G-code files sometimes opened without highlighting
- Jog buttons were disabled at the axis limits with `M564 S0`
- The window title did not show a progress of 0%
- Several German strings were mistranslated or untranslated
- The notification for a failed plugin stop reported a failed plugin start
- The incompatible versions warning could appear between the boards of a multi-board firmware update
- The status, tools and temperature chart panels of the status container lost their settings when DWC was reloaded on another page
- The G-code viewer camera stopped following a live print after the first layer change
- The view cube of the G-code viewer flickered while the camera followed a live print or a viewer setting was changed

Version 3.6.5-rc.1 (in preparation, changes since 3.6.4)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.5-rc.1
- RepRapFirmware 3.6.5-rc.1

Plugins and architecture:
- Updated `@duet3d/objectmodel` to 3.6.6, `@duet3d/connectors` to 3.6.1 and `@duet3d/monacotokens` to 3.6.4
- Updated the other dependencies that remain compatible with Vue 2. Webpack is held at 5.99.7 so that plugins built for earlier 3.6 versions keep loading

Changed behaviour:
- PanelDue firmware is installed on its own before the main board, so a failing PanelDue update no longer stops the others

Bug fixes:
- The incompatible versions warning could appear between the boards of a multi-board firmware update
- PanelDue firmware uploaded together with main board firmware was not installed in SBC mode
- Backup copies such as `Duet3Firmware_MB6HC.bin.bak` were treated as firmware binaries

Version 3.6.4-rc.1 (changes since 3.6.3)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.4-rc.1
- RepRapFirmware 3.6.4-rc.1

Bug fixes:
- The `skip` keyword was upper-cased in the G-code console input

Version 3.7.0-rc.2 (changes since 3.7.0-rc.1)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.0-rc.2
- RepRapFirmware 3.7.0-rc.2

New features:
- The Tune Motor dialog supports drivers in closed loop and assisted open loop mode, which are tuned via `M970.3` with a free phase
- Added TOOLINDX to the boards that support motor waveform tuning
- The G-code editor knows `M601` and the values of the `M950` T and K parameters, and no longer offers `M301`, `M304` and `M573`

Plugins and architecture:
- Updated `@duet3d/objectmodel` to 3.7.0-rc.6 and `@duet3d/monacotokens` to 3.7.0-rc.2
- Updated the other dependencies

Changed behaviour:
- The recording dialogs of the input shaping plugin list the accelerometers from `sensors.accelerometers` by their `M955` number and board, record with the selected one and wait for its run to complete; motor profile filenames carry the accelerometer number instead of a board address
- The frequency sweep of the current shaper extends past the configured centre frequency instead of ending at 90 Hz
- Failed loads of lazily loaded UI parts are reported as an error notification, and a failed editor setup is retried the next time an editor opens
- The job G-code stream and the G-code viewer report editor load failures instead of spinning forever

Bug fixes:
- Accelerometer recordings in the input shaping plugin passed a board address to `M956 P` instead of the accelerometer number RRF 3.7 expects
- The centre frequency field of the input shaping plugin accepted 10-1000 Hz instead of the 4-400 Hz `M593 F` allows, and rejected fractional values
- The code stream of the G-code viewer was never syntax highlighted
- Toggling the theme loaded the full Monaco editor, adding 110 kB (gzipped) to the download
- The G-code editor described the `M955` and `M956` parameters with the pre-3.7 syntax and `M308 U` as a unit string instead of a temperature offset

Version 3.7.0-rc.1 (changes since 3.7.0-beta.3)
=============

Compatible versions:
- DuetSoftwareFramework 3.7.0-rc.1
- RepRapFirmware 3.7.0-rc.1

New features:
- Added a Motor Analysis tab to the input shaping plugin that records constant-speed moves per motor and analyzes vibrations at multiples of the full-step frequency, with per-run summaries compared at equal absolute frequencies, findings and a speed sweep view
- Added a Record Motor Profile wizard that derives motor-isolating moves from the core kinematics matrices and records them once per configured speed
- Added a Tune Motor dialog that minimizes the vibration harmonics of a motor, via `M970.3` in phase stepping mode or the driver's sine table (`M569.2`) in step/dir mode, for local and CAN-connected drivers alike
- Added a chart and table summary view with configurable unit and number of harmonics to the motor analysis tab
- Merged the Current Settings tab and the input shapers panel into the Input Shaping tab, which shows the current shaper response while no profile is selected
- Added Duplicate to the context menu of the filaments directory, which copies the files of a filament to a new one
- New Directory creates a filament with empty `load.g`, `config.g` and `unload.g` when it is used in the filaments directory

Plugins and architecture:
- Moved the shared accelerometer helpers of the input shaping plugin into a composable
- Updated `@duet3d/motionanalysis` to 3.7.0-rc.1 so the estimated shaper effect accounts for damping, and the remaining Duet3D packages to their 3.7.0-rc versions

Changed behaviour:
- The motor waveform tuning tab is only shown when the driver supports it
- Motor analysis results are kept in memory, so switching views does not recompute them
- Motor analysis findings are graded by absolute displacement instead of harmonic ratios
- Motor profile speeds are limited to the frequencies the accelerometer can resolve, and its sampling rate is taken from the object model instead of querying `M955`
- Added 400 Hz to the default motor recording speeds and limited the selectable number of harmonics to 8, higher orders carry no actionable information
- Recording dialogs size collections from the accelerometer's actual sampling rate and skip the settle dwell in SBC mode
- Motion analysis charts render the frequency and damping a profile was recorded with while the input fields mirror the object model, and estimating the shaper effect is disabled for recordings made with input shaping enabled
- Chart scales are kept while comparing recordings
- `M292` no longer waits for G-code replies
- The first HTTP retry after a 503 response waits like the following ones, and the default retry delay is 100 ms instead of 200 ms
- Renaming or deleting a loaded filament asks for confirmation because its unload macro is no longer found afterwards

Bug fixes:
- The G-Code Viewer gauges kept scheduling d3 transitions that never completed, piling up until the browser tab locked up
- The G-Code Viewer framed the bed while a job was heating up and did not zoom in when a job started
- The wrong heater was shown for the bed on RRF 3.6, the G-Code Viewer overlay showed no bed and chamber gauges on firmware without `bedHeaterMapping`, and it labelled beds and chambers by padded mapping slots
- A cancelled job re-uploaded under the same name and started again kept showing the previous version in the G-Code Stream and the G-Code Viewer
- The firmware install file picker returned an empty file list in Chromium-based browsers, so the upload never started (PR #518)
- Shaper parameter fields were oversized
- Sub-order motor findings were graded at frequencies without a full-step reference, turning low-frequency noise into misleading displacements
- The tune result hint mentioned M970 in step/dir mode
- Motor profile speeds were limited to a fraction of what the accelerometer can analyze
- Apply chips of the input shapers were never shown
- The Home All button in the recording dialogs did not indicate progress and was misaligned
- Recording dialogs could be dismissed while collecting
- Freshly written accelerometer files could be downloaded without their trailer in SBC mode
- WiFi server and PanelDue binaries as well as the DSF and DWC update bundles were only recognised under their exact file names, so a download renamed by the browser like `DuetWiFiServer (1).bin` did not start an update
- `DuetScreen.bin` was offered as a PanelDue firmware update although a DuetScreen is updated from its own SD card
- Various layout and truncation issues on the analysis tabs

Version 3.6.3-rc.1 (changes since 3.6.2)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.3-rc.1
- RepRapFirmware 3.6.3-rc.1

New features:
- Added "Run Macro" context menu option to System Files list

Bug fixes:
- Fixed minor bugs in the IS and Height Map plugins
- Right-click behaviour was partially incorrect in file lists
- Added missing translations

Version 3.6.2-rc.1 (changes since 3.6.1)
=============

Compatible versions:
- DuetSoftwareFramework 3.6.2-rc.1
- RepRapFirmware 3.6.2-rc.1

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

Version 3.6.0-rc.3 (changes since 3.6.0-rc.2)
==================

Compatible versions:
- DuetSoftwareFramework 3.6.0-rc.3
- RepRapFirmware 3.6.0-rc.3

New features:
- Added support for new `job.timesLeft.toPause` estimate (`M73 C`)

Bug fixes:
- Filament and tool change controls are disabled when the machine is busy printing
- Message boxes do not print dedicate outputs of `M292` any more

Version 3.6.0-rc.2 (changes since 3.6.0-rc.1)
==================

Compatible versions:
- DuetSoftwareFramework 3.6.0-rc.2
- RepRapFirmware 3.6.0-rc.2

New features:
- Added new "Reassign Filament" option to filament drop-down to overwrite the currently loaded filament without running unload/load macros
- Added new script to build plugins with file lists
- Added support for `auto` and `auto-major` values in `rrfVersion` when building plugins using plugin build scripts

Bug fixes:
- Fixed webcam when using static image URLs
- Fixed invalid DSF version fields in build scripts
- "Operation cancelled" is no longer displayed when installing system update ZIPs

Version 3.6.0-rc.1 (changes since 3.5.4)
==================

Compatible versions:
- DuetSoftwareFramework 3.6.0-rc.1
- RepRapFirmware 3.6.0-rc.1

Changed behaviour:
- WiFi server binaries are no longer renamed on upload to avoid installation of unsuitable binaries
- DWC should reload itself automatically when a DSF version change is detected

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

Bug fixes:
- Fixed duplicate code sending when returning from msgbox
- File timestamps were not correctly transmitted when uploading files in SBC mode
- Display of `customInfo` in the object model browser was not working
- Object model browser documentation was no longer working (v3.6-beta only)
- Values of `plugins[].data` were not correctly updated
- Temperature presets for combined heaters were incorrect
- Fixed minimum for extrusion factor inputs
- Fixed "Indent Comments" and "GCode Reference" buttons when editing G-code

Version 3.5.3-rc.1 (changes since 3.5.2)
==================

Compatible versions:
- DuetSoftwareFramework 3.5.3-rc.1
- RepRapFirmware 3.5.3-rc.1

New features:
- CAN address of expansion board is displayed in the electronics panel in the settings

Bug fixes:
- Axes with triggered endstops were not displayed the status panel in CNC mode
- Improved check for incompatible versions

Version 3.5.2-rc.1 (changes since 3.5.1)
==================

Compatible versions:
- DuetSoftwareFramework 3.5.2-rc.1
- RepRapFirmware 3.5.2-rc.1

Changed behaviour:
- Try to use inofficial location.reload(true) call when reloading the UI to avoid cache issues
- Retry AJAX requests after delay on CONN_RST in standalone mode

New features:
- Made delay between AJAX retries configurable and reduced default from 2s to 200ms

Bug fixes:
- Fixed bad E-STOP animations on msgbox changes
- Map handling in the Object Model Browser was broken
- Improved G-code syntax highlighting
- "Show all layers" option was only shown after the 30th layer
- Fixed custom precision of Z coordinates
- Fixed version check for prereleases

Version 3.5.0-rc.4 (changes since 3.5.0-rc.3)
==================

Compatible versions:
- DuetSoftwareFramework 3.5.0-rc.4
- RepRapFirmware 3.5.0-rc.4

API changes:
- Added "auto-major" version placeholder to plugin buidl script to reference e.g. `3.5` instead of `3.5.0`

New features:
- Files ending with .g.bak are now displayed with syntax highlighting
- E-STOP button can now be used even when a message box is open

Changed behaviour:
- Installing DuetWebControl.bin is no longer supported due to incompatibilities with new SBC update code `M997 S2` (Bookworm-based DuetPi only)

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

Version 3.5.0-rc.3 (changes since 3.5.0-rc.2)
==================

Compatible versions:
- DuetSoftwareFramework 3.5.0-rc.3
- RepRapFirmware 3.5.0-rc.3

Bug fixes:
- `M291 S4` with too many choices created a button row that did not wrap
- Fixed minor gap between babystep buttons on certain screen sizes

Version 3.5.0-rc.2 (changes since 3.5.0-rc.1)
==================

Compatible versions:
- DuetSoftwareFramework 3.5.0-rc.2
- RepRapFirmware 3.5.0-rc.2

Changed behaviour:
- Internal `download` action has got an extra parameter to flag if the file may be downloaded from the root web directory

New features:
- `daemon.g` is renamed to `daemon.g.bak` before it is uploaded
- Added some margin between the print control buttons

Bug fixes:
- Temperature chart may update only once per second which hopefully addresses unexpected slow-downs
- Input shaping plugin required invisible axes to be homed as well
- `DuetAPI.xml` (OM browser reference) is downloaded as a plain file from the root web directory
- Added back missing code editor features like Ctrl+F search and F1 overlay
- Fixed syntax highlighting of variable names starting with capital letters

Version 3.5.0-rc.1 (changes since 3.5.0-beta.4)
=================

Compatible versions:
- DuetSoftwareFramework 3.5.0-rc.1
- RepRapFirmware 3.5.0-rc.1

New features:
- External plugins in `src/plugins` are automatically included so they can be added as git submodules (but not when DWC core is built)
- Added automatic import support for `dwc-src` subdirectory in plugin folders (preferred alternative to `src`)

Changed behaviour:
- When RRF plugins containing `daemon.g` are updated, that file is renamed to `daemon.g.bak` instead of deleting it
- Previously reset faulted heaters no longer require a countdown

Bug fixes:
- File lists no longer refresh automatically while multi-file uploads are in progress
- Reset prompt did not show up if the machine remains halted
- Download as CSV/Text wasn't working under certain circumstances
- Fixed sorting in filaments dialog

Version 3.4.6-rc.1
=================

Compatible versions:
- DuetSoftwareFramework 3.4.6-rc.1
- RepRapFirmware 3.4.6-rc.1

New features:
- Updated various translations
- Added special i18n string formats for OEM substitutions

Bug fixes:
- Fixed length check in file edit dialog
- OSK could overlap the code editor
- Minor fixes for fileinfo caching
- Sorting on filaments dialog was not working correctly

Version 3.4.2-rc3
=================

Compatible versions:
- DuetSoftwareFramework 3.4.2-rc3
- RepRapFirmware 3.4.2-rc3

There are no changes since v3.4.2-rc3.

Version 3.4.2-rc2
=================

Compatible versions:
- DuetSoftwareFramework 3.4.2-rc2
- RepRapFirmware 3.4.2-rc2

New features:
- Improved VSCode support
- Updated Chinese translations (thanks ningjiazun)

Bug fixes:
- Reverted browserlist changes because it renders external plugins incompatible
- Fixed some translations using new i18n-ally support

Version 3.4.2-rc1
=================

Compatible versions:
- DuetSoftwareFramework 3.4.2-rc1
- RepRapFirmware 3.4.2-rc1

New features:
- Added support for VSCode and for i18n-ally extension
- If rr_gcode returns a non-zero err value, the code is no longer awaited and a warning is printed (standalone mode)

Bug fixes:
- Copy button on object model browser was no longer aligned
- Code input could exceed the maximum allowed buffer size in standalone mode (255 chars)
- Files with apostrophes in the filename were not correctly invoked
- Delete menu item showed up twice on the Filaments page
- Help links pointed to outdated documentation
- G-code viewer did not display temps correctly if the tool list contained gaps
- Fixed tool inputs for Chrome on Android
- Disabled translation prompt that showed up in Chrome browsers

Version 3.4.1-rc2
=================

Compatible versions:
- DuetSoftwareFramework 3.4.1-rc2
- RepRapFirmware 3.4.1-rc2

Changed behaviour:
- Code editor with syntax highlighting is disabled on iOS devices to avoid input problems

Bug fixes:
- Job progress did not use extruder totals if applicable
- Unnecessary HTTP header key was passed to JSON requests
- Rotary delta configurations set a wrong kinematics type in the object model

Version 3.4.1-rc1
=================

Compatible versions:
- DuetSoftwareFramework 3.4.1-rc1
- RepRapFirmware 3.4.1-rc1

New features:
- Added support for custom precision (up to 0.001mm) and for displaying the coordinates in inch (thanks @MZachmann)
- Updated French translations (thanks @Erinell)

Bug fixes:
- Some chart colours were incorrect in dark mode
- Certain enum values were missing from the object model
- Restoring the move steps for additional axes was not working

Version 3.4-rc2
===============

Compatible versions:
- DuetSoftwareFramework 3.4-rc2
- RepRapFirmware 3.4-rc2

New features:
- Added support for JPEG thumbnails

Changed behaviour:
- Minor changes to the look of the main menu in desktop mode
- Invalid JSON from RRF is always logged to the console
- Thumbnail data is explicitly checked after receipt in standalone mode

Bug fixes:
- In SBC mode, /machine/connect was not repeatedly called on reconnect
- Webcam stream was not actively interrupted when the page was deactivated
- File edit dialog could throw an exception under certain circumstances
- During updates/resets boards[0] was not fully available but a property was accessed

Version 3.4-rc1
===============

Compatible versions:
- DuetSoftwareFramework 3.4-rc1
- RepRapFirmware 3.4-rc1

New features:
- Added support for thumbnails for both SBC and standalone mode
- Sensor temperatures are now displayed per layer in the tooltip of the layer chart (if available)
- Replaced old notification system with a new one preventing potential overlap of the E-STOP button
- Small icon menu can be enabled on demand in the settings
- Added back options to allow users to specify which tool change macros are supposed to be executed
- Users can choose if the current or file timestamp should be used for file uploads
- Sliders can be replaced with numeric inputs on demand

Changed behaviour:
- Resume button is no longer enabled while a print is being paused
- Removed auto-sleep button. Invoke M1 or a custom macro in your end G-code if you 
- Default delay before settings/cache elements are saved is greatly reduced
- Homing buttons are enabled unless the corresponding axes are homed or movement without homing is permitted (see M564)
- Webcam content is disabled when the webcam page is hidden
- Filaments menu item is only visible in FFF mode
- DWC can connect to http://localhost (alternative to http://[hostname])
- Made "Install Updates" button visible in SBC mode for non-Duet boards
- Made bottom navigation bar optional and changed navigation menu again for smartphones
- Tool state is now modified using M568 instead of G10
- Document title is put into braces when the machine is disconnected
- Syntax highlighting is always enabled unless the OSK plugin is enabled

Bug fixes:
- Non-default system directory was not correctly loaded after connecting
- Connecting dialog was briefly hidden before it was displayed again on reconnects
- Object model patches could delete certain properties that should remain existent
- Upload progress bar remained active for empty files even after the file had been completely uploaded
- When a menu category was collapsed and then expanded again, all the other categories collapsed

Version 3.3-rc3
===============

Compatible versions:
- DuetSoftwareFramework 3.3-rc3
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Job progress indicator now uses job.rawExtrusion instead of move.extruders[].rawPosition if possible
- Changed caption of Third-Party Plugins to Machine-Specific Plugins

Bug fixes:
- Overflow confirmation of Accelerometer plugin did not display translated message
- Fixed selection problem on the Accelerometer page
- Fixed issue where global variables could be hidden on the OM browser after a reconnect
- Reset prompt after expansion board update was shown even if the mainboard was updated
- Layer chart was not immediately cleared when a new print was started
- Cache for simulated files was not properly cleared

Version 3.3-rc2
===============

Compatible versions:
- DuetSoftwareFramework 3.3-rc2
- RepRapFirmware 2 or newer (1.2x may work but untested)

New features:
- .deb packages can be installed if support for package management and root plugins is enabled in DSF

Bug fixes:
- Global variables were not cleared on disconnect
- Added new `Disconnected` state to indicate when DWC is not connected to RRF

Version 3.3-rc1
===============

Compatible versions:
- DuetSoftwareFramework 3.3-rc1
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- DWC does not ask for a firmware reset if the mainboard was updated as well

Bug fixes:
- Arrow icon next to the code input was misleading
- Status panel stopped updating if Z-probes contained gaps in the OM
- Global variables were not properly updated in the DWC object model

Version 3.2-rc2
=================

Compatible versions:
- DuetSoftwareFramework 3.2.0-rc2
- RepRapFirmware 2 or newer (1.2x may work but untested)

Bug fixes:
- New code editor has been disabled on touch devices for now due to incompatibilities
- Extra sensors were labelled as heaters in the temperature chart
- Change callbacks in the tool input component didn't check changed values properly
- Simulation state wasn't recorded correctly in the job estimations panel
- When connected in SBC mode multiple concurrent reconnect attempts could be started
- Fixed G3 in the GCode Viewer

Version 3.2-rc1
=================

Compatible versions:
- DuetSoftwareFramework 3.2.0-rc1
- RepRapFirmware 2 or newer (1.2x may work but untested)

Changed behaviour:
- Added new dialog for up- and downloads of multiple files (similar to DWC1)
- When an expansion board firmware update is performed, DWC asks for controller reset once done
- Integrated new G-Code viewer plugin (thanks Sindarius)

Bug fixes:
- Print control buttons could show wrong captions during (paused) simulations
- Code input could keep previously selected suggestion even if it differs
- Sometimes code promises were not resolved in the correct order in standalone mode
- When M997/M999 were sent from code inputs, file upload errors for DWC files could be seen
