# Hive Changelog
All notable changes to Hive will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- [Button to set 'Identity' dynamic mappings](https://github.com/christophe-calmejane/Hive/issues/148)
- Network Graph window (View menu) displaying the network topology inferred from the gPTP information exposed by the entities (AsPath, grandmaster, propagation delay), with grandmaster and error indicators
  - One tab per network (Primary/Secondary, following Milan redundancy AVB interface indices)
  - Entity selection synchronized with the Discovered Entities list
  - Stream connections displayed on the edges they transit through, with the accumulated bandwidth they reserve on the link (SR class aware, following the Milan computation rules)
  - Talker to Listener stream path highlighting (click an edge, or right-click to pick a single stream)
  - Interconnected networks detection (clock identity seen in multiple networks, grandmaster following another grandmaster)
  - Entities reporting the clock identity of their grandmaster as their own placed using the clock identity deduced from their AsPath, and flagged with a warning badge
  - Entities reporting an AsPath that doesn't start with their grandmaster (most probably outdated) flagged with a warning badge (an entity bug, its AsPath change was not notified), or with an information badge when the controller doesn't get live updates from the entity, their AsPath being used last so it can no longer detach a part of the network from its grandmaster
  - Entities the controller doesn't get live updates from displayed like in the Discovered Entities list: hatched background when the subscription to their unsolicited notifications is lost (or removed by the entity), italic name when they don't support them
  - Deterministic topology inference: the same network gives the same graph whatever the platform and the discovery order of the entities
  - View panned by left-dragging anywhere but on a node, including over the edges and their labels (a click on an edge still highlights its streams)
  - Clicking an entity in the graph selects it without scrolling the view (only a selection made outside of the graph brings the entity into view), so the switch group of the clicked entity is no longer dragged along
  - Layout lock toggle (locked by default) preventing the nodes from being moved by mistake when selecting an entity
- Event Journal recording important network events to a crash-safe database file for after-show analysis (entities online/offline, stream connections, error counters, media clock lock, gPTP changes, link status, latency and redundancy issues)
  - Event Journal window (View menu) displaying the live session with severity/category/entity/time filters, regex search and per-severity colors
  - Timeline strip plotting events per category over time (zoom/pan, hover details with time since previous occurrence, click to select in the table), making recurring problems and their spacing directly visible
  - Journal files can be exported while recording (File > Export menu) and reopened later in standalone viewer application (File > Open Event Journal), with `.hej` file extension association
  - CSV export from the viewer (all events or only the filtered ones)
  - Redundant controller events: transport error on one of the controller interfaces, and entities lost/recovered on one of their redundant interfaces
  - Stream data loss detection from the `FRAMES_RX` counter increments of the connected stream inputs (frames missing during an interval, independently of what the device reports through `Stream Interrupted`)
  - Diagnostic recording level (toggle in the Event Journal window, remembered across sessions) adding the events needed for deep analysis, hidden by default in the viewers
  - Markers: what the operator heard or did, written from the Mark button of the journal (custom text or quick markers) or `Tools > Add Event Journal Marker...` (`Ctrl+Shift+M`), drawn as labeled ticks on the timeline
- Journal Analyser tool (`tools/JournalAnalyser`): standalone application analyzing an Event Journal file without running Hive, with the journal viewer and timeline, standalone Entity Inspector windows opened by double-clicking an event, and the Network Graph, the entities being loaded from a network state file into a virtual controller
  - Twin of the network at the selected event: the entities are rebuilt from the snapshots and the change tracking events of the journal as they were at that time (time cursor on the timeline, Follow Selection and Latest in the Replay toolbar), so the Entity Inspector and the Network Graph show the network as it was when the event happened
  - Findings: the analysis of the journal computed on load (session shape, event breakdown, topology from the gPTP paths and grandmasters at the end of the session, media clock unlocks grouped into hits, rack incidents, storms and port sweeps with their periodicity, system wide events, both planes coincidences, clock domain and link durations, packet loss and controller side counters, operator actions, stream data losses with their localization), shown as a report whose times are links to the events, and exported as a Markdown file (File > Export Report)
  - Entities reporting the clock identity of their grandmaster as their own mapped to their rack with the clock identity deduced from their AsPath, and listed in the topology findings
  - Entities reporting an AsPath that doesn't start with their grandmaster (most probably outdated) mapped with the hops above its first element taken from an up to date AsPath, and listed in the topology findings as a device bug, or as merely not up to date when the controller no longer got live updates from the entity
- Redundant controller mode
  - Secondary network interface selection in the toolbar, creating a controller operating on both networks at once (automatic command failover, per-interface unsolicited notifications subscriptions)
  - Entity statistics (Entity Descriptor) additionally displayed per network interface (Primary/Secondary), each interface maintaining its own counters and AECP average response time
  - Per-interface 'Subscribed to Unsol' state in the Entity Descriptor
  - An entity is only flagged as unsubscribed from unsolicited notifications (hatched in the Discovered Entities list) when no interface holds a subscription anymore, and a controller transport error is only fatal when both interfaces failed
- [Display cable length estimation based on prop delay](https://github.com/christophe-calmejane/Hive/issues/181)
- Missing EntityCapabilities flags
- Missing AvbInterface and AvbInfo flags
- Invalid and dangling audio mappings displayed in red in the Dynamic Mappings list of the Entity Inspector, with a tooltip telling what does not exist (Stream, Audio Cluster, Audio Cluster channel, or stream channel in the current format of the Stream)

### Changed
- [Enhanced connection matrix red color with MSRP Failure status](https://github.com/christophe-calmejane/Hive/issues/149)
- Vendor names now also resolved from the IEEE MA-M (OUI-28) and MA-S/IAB (OUI-36) registries, not just MA-L (OUI-24), including for the identifiers built from a MAC address (EUI-48 or MAC-48 encapsulated in an EUI-64, like most gPTP clock identities and EntityIDs)
- Entity connection summaries also report Channel connections that are only missing their Talker dynamic mappings
- Updated WinSparkle to 0.9.4, Windows updates are now signed using EdDSA (ed25519) instead of DSA

### Fixed
- Channel Based Routing matrix displaying a Listener Channel as connected to every Channel of the Talker Entity, instead of the Talker Channel it is actually connected to
- 'Collapsed by default' connection matrix setting not applied in Channel Based Routing mode
- Entity connection summaries now computed in Channel Based Routing mode (Entity-Entity and Entity-Channel intersections were always displayed as not connected)
- Channel Based Routing intersections no longer reporting the errors of the Stream connection carrying them (MSRP failure, wrong domain, stream format mismatch, interface down, latency error) nor their Media Locked state, in the matrix colors and in the tooltip
- Connection matrix taking a very long time to populate on large networks while displayed in Stream Based Routing mode
- User feedback when failing to save the log file
- Memory usage climbing to several GB on macOS during an enumeration of many entities with a verbose log level, the log entries and the journal events being now inserted in their views by batch (every insertion rebuilt the accessibility elements of the whole table, and the journal timeline)
- [Localized strings now fetched from the configuration being inspected instead of the active one](https://github.com/christophe-calmejane/Hive/issues/178)
- Crash when opening the Device Details dialog of an entity having a mapping to a Stream Input that does not exist
- Compatibility Change Events (and the related warning in the Discovered Entities list) missing the compatibility changes detected at the end of the enumeration of an entity
- No error reported when failing to load a `.json` file (Virtual Entity or Network State)
- Assert when displaying a flag or a value not defined by the specification (reserved bit, out of specification device), now displayed with its raw value
- Unknown vendors displayed with an OUI zero filled to 8 digits instead of 6 (eg. `0x00480BB2` instead of `0x480BB2`)
- Stream Input dynamic information still displaying the MSRP Failure Code and Bridge ID of a registration failure that is over (the connection matrix rightly no longer reporting it)
- Discovered Entities column headers being truncated when the UI font is larger than the default, columns are now at least as wide as their header text
- Missing taskbar icon on linux Wayland sessions, caused by the splashscreen being closed before the main window was shown (also reduces the startup time by about one second)
- Compilation with Qt 6.11 and later, caused by the use of the deprecated `QStyle::State_Editing` flag

## [1.4.0] - 2025-12-19
### Added
- Possibility to set the application appearance (light, dark, system) from the View menu
- Support for both 1722.1 and Milan 1.2 Stream Output Counters
- Support for Presentation Time Offset configuration in Stream Output descriptor
- Device compatibility reporting
  - Warning indicators for devices that have had compatibility change events
  - Compatibility Change Events window (in Entity Descriptor Diagnostics)
- Added Milan 1.3 support:
  - System Unique ID extended and System Name
  - Bind/Unbind Milan mechanism
  - Signal Presence indicators in StreamOutput descriptor

### Changed
- Using AVDECC Library internal Channel Connection Manager for channel based routing

### Fixed
- [Possible string overflow when using max length names](https://github.com/christophe-calmejane/Hive/issues/185)
- Incorrect AEM checksum values on some platforms

## [1.3.1] - 2025-04-18
### Added
- Support for TIMING, PTP_INSTANCE and PTP_PORT descriptors
- Support for Fast Device Enumeration (when cache is enabled)
- [Possibility to modify the presentation time of each stream from Device Details Dialog](https://github.com/christophe-calmejane/Hive/issues/151)
- Possibility to refresh a virtual entity
- Support for SERIAL Protocol Interface (by Luke Howard)
- Support for LOCAL SOCKET Protocol Interface (by Luke Howard)
- Added Milan 1.2 support:
  - System Unique ID
  - Media Clock Reference Info (in ClockDomain descriptor)
- Controlled Entity enumeration status:
  - Is using AEM Cache
  - Is using Fast Device Enumeration

### Changed
- [Channel Mappings Editor should display the redundant stream name instead of the primary name](https://github.com/christophe-calmejane/Hive/issues/130)
- [[MacOS Native] Workarkound for macOS AVB Framework bug](https://github.com/christophe-calmejane/Hive/issues/179)
- Reworked Milan Compatibility logo to handle different versions of Milan

### Fixed
- CONTROL descriptors not properly enumerated in JACKS
- Incorrect dynamic mappings in some rare case
- Crash when a device fails to properly enumerate STRING descriptors
- Incorrect dynamic mappings visualization for devices with multiple stream ports
- [Can't open dynamic mappings editor in Inspector if not selecting audio unit first](https://github.com/christophe-calmejane/Hive/issues/159)
- Virtual entities locales correctly loaded for all configurations
- Fast Device Enumeration not properly working for some devices
- Fast Device Enumeration usable without using the AEM Cache (reduces enumeration time)
- AEM Cache working correctly for devices with multiple configurations
- [Dark mode text readability for first launch popup window](https://github.com/christophe-calmejane/Hive/issues/160)
- [Control Selector String not properly rendered](https://github.com/christophe-calmejane/Hive/issues/166)

## [1.3.0] - 2023-09-26
### Added
- Selection of an entity from the connection matrix (context menu)
- [Mac Address field in entities list](https://github.com/christophe-calmejane/Hive/issues/38)
- [ClockDomain locked state in entities list](https://github.com/christophe-calmejane/Hive/issues/133)
- Support for JACK Inputs and JACK Outputs
- Support for CONTROLs at non-configuration level
- Support for CONTROL_SELECTOR type for CONTROL descriptors
- Preliminary support for Virtual Entities modification
- [File association to directly load ANS and AVE files](https://github.com/christophe-calmejane/Hive/issues/146)
- New command line parameters to load ANS and AVE files
- New icons for ANS and AVE files
- Possibility to remove a virtual entity (DEL key in Entities list)
- Entity Descriptor displays the current status for unsolicited notifications registration
- [Entry in the entities list context menu to force reload a single entity](https://github.com/christophe-calmejane/Hive/issues/145)
- [New column in entities list showing error/warning status](https://github.com/christophe-calmejane/Hive/issues/155)
- New diagnostics for CONTROL descriptors, when the current value is out of min-max bounds
- [Support for Dark Mode](https://github.com/christophe-calmejane/Hive/issues/39)
- Clicking on an Entity-Entity crosspoint in the matrix expands/collapses both entities
- Display of Entity AEM Checksum (in Entity Descriptor)
- Detection of invalid *descriptor_counts* field in CONFIGURATION descriptor

### Changed
- Complete rework of the `entities list`
- Updated AVDECC library to v4.0
- Defaulting to Qt "fusion" style, can be changed with command line parameter `-style <style name>`

### Fixed
- Current selection in list of entities lost when changing the filter
- [Network Interfaces combobox displays errors and selected interface in bold](https://github.com/christophe-calmejane/Hive/issues/128)
- Refresh issue for ClockSource, MemoryObject, AvbInterface, AudioCluster, Control, ClockDomain, AssociationID custom names
- Possible crash for entities with more than 1 configuration, when using full device enumration
- Always display CONTROL descriptor even if the ControlDataType is not supported by the library
- CONTROL values updated by the device itself didn't update properly
- Possible crash for entities returning an out-of-bounds MemoryObject length value
- [Files can be loaded/saved from/to UTF8 path](https://github.com/christophe-calmejane/Hive/issues/156)
- Crash when displaying vendor specific control values
- Opening the Dynamic Mappings editor from the matrix only showed the first STREAM_PORT, it now shows all STREAM_PORTs
- `Clear All Dynamic Mappings` correctly clears redundant mappings for virtual entities

## [1.2.9] - 2023-01-13
### Added
- Option to hide (meaningless) connections between CRF and Audio streams
- Matrix shortcuts
  - CTRL+L: Expand Listeners
  - CTRL+SHIFT+L: Collapse Listeners
  - CTRL+T: Expand Talkers
  - CTRL+SHIFT+T: Collapse Talkers
- Option to display Entity Connection Summary (squares) using color code (see Legend screen for more details)
- Option to collapse all connection matrix headers for new entities
- [Redundant stream name now based on underlying stream names, when possible](https://github.com/christophe-calmejane/Hive/issues/126)
- [Popup message after critical error on the network interface](https://github.com/christophe-calmejane/Hive/issues/124)
- [Possibility to be in offline mode](https://github.com/christophe-calmejane/Hive/issues/127)
- Option for Hive to advertise itself on the network so other Controllers (or entities) can detect it
- Option for selecting a sub part of Hive's controller EID
- [Display of _unknown_ diagnostics counters](https://github.com/christophe-calmejane/Hive/issues/131)
- Connection matrix displays entities to which Hive is not registered for unsolicited notifications (red label)
- Displaying _Milan Info_ if available, even if device has been deemed not _Milan Compatible_
- New statistics counter: Loss of unsolicited notifications for Milan devices

### Changed
- Connection matrix _Redundant Intersection_ now indicates _Media Locked_ status if both streams are connected/bound but one has _Interface Down_ status

### Fixed
- Crash when loading an entity with no CONFIGURATION descriptor
- [Using _npcap_ when both _npcap_ and _winpcap_ are available](https://github.com/christophe-calmejane/Hive/issues/65)
- No ProtocolInterface selected in rare occasion
- AudioCluster localized named not always used in CBR matrix
- Unecessary error message when loading an ANS file containing an entity without an entity model

## [1.2.8] - 2022-04-26
### Added
- [Automatically _fixing_ invalid mapping when changing stream input format](https://github.com/christophe-calmejane/Hive/issues/44)
- [New matrix color code (grey) for stream format incompatibility (ie. no format exist in listener's list that would fit for the talker's current format)](https://github.com/christophe-calmejane/Hive/issues/29)
- [Button to clear errors for all entities](https://github.com/christophe-calmejane/Hive/issues/77)
- [Button to remove all active connections](https://github.com/christophe-calmejane/Hive/issues/107)
- Search filter for discovered entities (currently only by name)
- [Support for UTF8 Control values](https://github.com/christophe-calmejane/Hive/issues/113)
- [Support for Array Control values](https://github.com/christophe-calmejane/Hive/issues/114)
- Possibility to push a news feed to Hive for important notices
- Warning popup for _Media Clock Management Dialog_ domain SampleRate changes that conflict with entity current StreamFormat settings
- Distinction between _Milan Compatible_ and _Milan Certified_ devices using new icons
- Steam Input Diagnostic: Detection of MSRP latency greater than Talker's presentation time
- Milan Redundancy Warning Diagnostic: Detection of both cables connected to the same network
- Added _Milan Warning_ Protocol Compatibility value, for Milan devices that have non-critical specification implementation errors

### Changed
- [Control descriptors now use a SpinBox instead of a ComboBox for improved performance and usability](https://github.com/christophe-calmejane/Hive/issues/116)
- All editable fields (text, combobox, spinbox) now restore the previous value in case the entity rejects the new one
- Using color inverted icons for Protocol Compatibility when highlighted with a dark color
- Using AVDECC Library v3.2.3

### Fixed
- First entity might be automatically inspected (but not selected) when Hive goes to foreground
- Currently highlighted entity in connection matrix incorrect when an entity comes online or offline
- Adapting listener's format to talker's format from the matrix (contextual menu)
- [No values displayed to signed Linear Control Values](https://github.com/christophe-calmejane/Hive/issues/115)
- _Device Details Dialog_ tab 'Stream Format' showing redundant streams and incorrectly handling format changes when applying
- _Device Details Dialog_ 'Receive'/'Transmit' tables to correctly update channel connections when entity comes online or offline
- Combobox fields always properly restore previous value in case of command failure
- [Localized configuration name not correct for some multi-configurations devices](https://github.com/christophe-calmejane/Hive/issues/123)

## [1.2.7] - 2021-12-24
### Added
- [New 'Matrix' layout with only the connection matrix displayed by default](https://github.com/christophe-calmejane/Hive/issues/109)
- Command line option to specify the application settings file to use
- Currently selected entity is highlighted in connection matrix
- _Device Details Dialog_ tab 'Stream Format' for simplified user access to stream format settings

### Changed
- Discovered Entities list is now dockable, with show/hide option from the View menu
- Application settings are now saved in the .ini format (whatever the platform)
- If the currently selected entity goes offline, active selection is removed instead of randomly choosing another entity

### Fixed
- [Main window's size not properly restored on macOS](https://github.com/christophe-calmejane/Hive/issues/108)
- Default sort entities list column is EntityID instead of Logo (which is not sortable)

## [1.2.6] - 2021-07-22
### Changed
- [Minimum required macOS version set to 10.13 (required by Qt 5.15)](https://github.com/christophe-calmejane/Hive/issues/103)

## [1.2.5] - 2021-07-21
### Added
- More color explanation in the Connection Matrix legend
- Visualization of a Connected and Media Locked stream in Connection Matrix intersection (same information than the header arrow), Milan Only
  - Can be enabled/disabled in Settings
- Confirmation dialog when trying to disconnect a Media Locked stream whose Talker is not visible on the network
- [Possibility to sort entities by column](https://github.com/christophe-calmejane/Hive/issues/81)
- Possibility to change AssociationID for devices supporting it
- Support for ANS files loading (only to create virtual entities)

### Fixed
- Matrix being refreshed more than required
- [Unhandled exception causing crash](https://github.com/christophe-calmejane/Hive/issues/101)
- Entity properly show identification if discovered while actively identifying
- [Frequent app hang when multiple Milan entities are on the network and streaming](https://github.com/christophe-calmejane/Hive/issues/104)
- _Device Details Dialog_ 'Receive'/'Transmit' tables to correctly show connections resulting from connections of a single talker stream to multiple listener streams on a receiving device
- _Device Details Dialog_ 'Receive'/'Transmit' tables to show correct connection status WrongDomain when domain numbers mismatch
- [AssociationID field not always accurately displayed](https://github.com/christophe-calmejane/Hive/issues/45)

## [1.2.4] - 2021-04-02
### Added
- New CLI tool to dump AEM from entities: AEMDumper
- Support for Control Descriptors (only Linear Values for now)
- Support for Controller to Entity Identification (right-click an entity in the list)
- [Added a daemon on macOS to setup pcap access rights for non-root execution](https://github.com/christophe-calmejane/Hive/issues/50)
- Automatic view scrolling when dragging a channel mapping near the edges of the window (Dynamic Mappings Editor View)

### Changed
- macOS minimum version is now 10.12 (due to Qt update)
- Using macOS PKG installer instead of simple DMG
  - **WARNING**: When upgrading from a DMG version of Hive, you will have to manually close and erase the previous version

### Fixed
- Slightly improved Firmware Update Dialog
- Application not properly closing during self-update on windows
- Application not properly restarting after self-update on windows
- [AVB domain incompatibility checks for gPTP domain number](https://github.com/christophe-calmejane/Hive/issues/98)
- [Using a timestamped filename when saving the log file](https://github.com/christophe-calmejane/Hive/issues/99)
- Added a popup error message if the pcap driver is not properly installed
- [Changing more than 63 mappings at the same time doesn't cause an error](https://github.com/christophe-calmejane/Hive/issues/95)

## [1.2.3] - 2020-09-14
### Added
- [Displaying a message with shell command to run, if network interface cannot be opened](https://github.com/christophe-calmejane/Hive/issues/88)
- Error message when a critical error occurs on the active network interface
- [Configurable automatic entities discovery delay](https://github.com/christophe-calmejane/Hive/issues/87)
- [Scroll logger view to selected item whenever the filter changes](https://github.com/christophe-calmejane/Hive/issues/92)

### Changed
- No longer clearing talker mapping when the removing the last (CBR matrix) channel connection
- Using AVDECC Library v3.0.2

### Fixed
- [CBR matrix not refreshing](https://github.com/christophe-calmejane/Hive/issues/89)
- [Deadlock on linux when shutting down pcap interface](https://github.com/christophe-calmejane/Hive/issues/90)

## [1.2.2] - 2020-05-25
### Added
- Legal notices for each third party resource
- [Possibility to disconnect an Input Stream connected to an offline talker](https://github.com/christophe-calmejane/Hive/issues/6)
- [Highlighted currently selected item in comboBox](https://github.com/christophe-calmejane/Hive/issues/82)
- [Possibility to edit dynamic mappings from the connection matrix headers context menu](https://github.com/christophe-calmejane/Hive/issues/85)

### Changed
- Small rework of About Dialog
- Using AVDECC Library v3.0.1
- macOS Native is now restricted to macOS Catalina and later

### Fixed
- Full Entity State loading issue (connection state was not properly loaded)
- [Crashed when using macOS Native ProtocolInterface](https://github.com/christophe-calmejane/Hive/issues/76)
- USB-C and Thunderbolt Network interfaces enumeration issues on macOS Catalina

## [1.2.1] - 2019-11-21
### Fixed
- Windows updater not ignoring winPcap reinstallation

## [1.2.0] - 2019-11-21
### Added
- Detection of arriving and departing network interfaces (and link status)
- [Collapse/Expand all buttons for connection matrix](https://github.com/christophe-calmejane/Hive/issues/51)
- [Sort connection matrix by EntityID](https://github.com/christophe-calmejane/Hive/issues/59)
- Major performance improvements
- Smart connections in Connection Matrix
- Support for drag&drop of json virtual entity files
- Color theme selection in Settings
- Controller Statistics (displayed in Entity Node)
- Utilities toolbar for quick access to Media Clock Management and Settings
- [WinPcap included in Windows Installer](https://github.com/christophe-calmejane/Hive/issues/14)
- Device Firmware Update multi-selection window
- Channel Based Routing (Alternate Connection Matrix), with CTRL-M shortcut to switch routing modes
- Main Menu shortcuts
- [_Error Counters_ now display the count since last acknowledge](https://github.com/christophe-calmejane/Hive/issues/62)
- [_Statistics Error Counters_ are displayed as errors](https://github.com/christophe-calmejane/Hive/issues/62)
- A few options to visually configure the connection matrix arrows
- [Display of StreamOutput _Streaming State_](https://github.com/christophe-calmejane/Hive/issues/66)
- [Display of SteramInput _Media Locked State_](https://github.com/christophe-calmejane/Hive/issues/66)
- Displaying the currently active ClockSource in the AEM Tree
- Considering MediaUnlocked StreamInput counter changes as errors (only when the stream is connected)
- [Detection for WinPcap driver to be installed and started](https://github.com/christophe-calmejane/Hive/issues/69)
- [Grey out stream input counters if there is no connection](https://github.com/christophe-calmejane/Hive/issues/57)
- Option to export the json EntityModel of a device (.aem file)
- Option to enumerate and display the full Static Model

### Changed
- Always reselecting the last selected Descriptor when reinspecting an Entity
- [Moved ProtocolInterface selection to the Settings](https://github.com/christophe-calmejane/Hive/issues/58)
- Automatically Locking the Entity when opening the Dynamic Mappings Editor
- All exported files are now using MessagePack (JSON binary) file format
- Using SHIFT modifier while choosing one of the Export feature will dump the file in readable JSON format
- Improved software update with automatic download and install
- Entities in a Full Network State dump are always sorted by descending EntityID

### Fixed
- [Splashscreen displayed on the same screen than Hive will be shown](https://github.com/christophe-calmejane/Hive/issues/20)
- Refresh issue when gPTP changes for some non-milan devices
- [Red text no longer applied when item is selected (fixed by using a colored box around the item)](https://github.com/christophe-calmejane/Hive/issues/68)
- [Possible crash when failed to properly enumerate a device](https://github.com/christophe-calmejane/Hive/issues/71)
- [_Arrow Settings_ immediately refresh the Connection Matrix when changed from the Settings Window](https://github.com/christophe-calmejane/Hive/issues/72)
- [WrongFormat error now has priority over InterfaceDown in Redundant Stream Pair Summary](https://github.com/christophe-calmejane/Hive/issues/73)
- _Device Details Dialog_ Receive/Transmit tab refresh issues

## [1.1.0] - 2019-05-21
### Added
- _Device Details Dialog_ for basic device configuration and information
- _Media Clock Master ID_ and _Media Clock Master Name_ columns in entity list
- _Media Clock Management Dialog_ for simple media clock distribution setup
- Keyboard shortcut to refresh the controller (CTRL-R)
- Button to refresh the controller (next to the Interface selection dropdown)
- Entity Identify notifications (from entity to controller)
- Entity and Full Network export as readable json
- Strings descriptor displayed
- Entity descriptor counters

### Changed
- Only displaying _Ethernet_ kind interfaces
- Displaying the type of ethernet adapter on macOS

### Fixed
- Possible deadlock when trying to match stream formats
- [Random crash during application exit](https://github.com/christophe-calmejane/Hive/issues/56)
- StreamInput counters not properly displayed (as sub-nodes of the Counter node)
- Possible crash in EntityModelInspector when an entity goes offline/online again

## [1.0.11] - 2019-02-14
### Added
- Numerical values for _StreamFlags_, _StreamFlagsEx_, _ProbingStatus_ and _AcmpStatus_
- [Highlighting entities that have increments in error counters](https://github.com/christophe-calmejane/Hive/issues/31)

### Fixed
- Milan Certification version properly displayed (as x.y.z.w value)
- Only flagging as Milan, devices with protocol_version 1
- Correctly restoring collapsed streams in connection matrix, when expanding an entity

## [1.0.10] - 2019-02-04
### Added
- Windows binary code-signing
- Version clearly saying _beta_, when it's a beta build

### Fixed
- [New version popup hidden behind splash-screen](https://github.com/christophe-calmejane/Hive/issues/49)
- Possible crash when powering-up a device
- Possible crash when using _macOS native interface_ with a Milan compatible device

## [1.0.9] - 2019-02-02
### Added
- Support for _Locking/Unlocking_ an entity
- Detection and display of _Milan compatible_ devices
- Display of _AS Path_ in AVB Interface descriptor
- Display of the AVB Interface _link status_ (when available)
- Button to disconnect (unbind) a _ghost talker_ from Stream Input descriptor
- Possibility to connect a non-redundant stream to a redundant one (one of the pair)
- Milan GetStreamInfo extended information
- Milan StreamOutput counters
- Detection of devices not supporting _Acquire_ and/or _Lock_ commands
- Display of the current dynamic mappings without having to edit them, in StreamPort descriptor
- Button to clear all dynamic mappings in StreamPort descriptor
- Tooltip when the mouse is over a _flags field_ of a descriptor
- Basic entity filtering in connection matrix
- Confirmation dialog when clearing the debug log
- Possibility to apply log filters to the saved output
- [Automatic check for new version can now check for BETA releases](https://github.com/christophe-calmejane/Hive/issues/46)

### Changed
- Icon when an entity is acquired by Hive (changed color from orange to green)
- Changed the colors in the Connection Matrix (see Legend)
- Logger configuration menus does not close automatically

### Fixed
- Upload firmware progression always set to 100% upon successfull completion
- Connection matrix refresh issues
- Possible crash if a toxic entity is on the network
- Exclusive Access not refreshed in Entity Descriptor information
- [Entity Model Inspector focus lost when a new entity is detected](https://github.com/christophe-calmejane/Hive/issues/19)
- [[macOS] Forcing light mode until full dark mode is supported by Qt](https://github.com/christophe-calmejane/Hive/issues/39)
- [Restoring previous ComboBox value if the command failed (Configuration/SamplingRate/ClockSource)](https://github.com/christophe-calmejane/Hive/issues/18)
- Incorrect connection established between 2 redundant streams when clicking on a non-connectable box
- Automatically selecting the Entity descriptor when inspecting a new entity ([for now](https://github.com/christophe-calmejane/Hive/issues/22))
- Partial deadlock (in background tasks) when editing channel mappings, sometimes leading to the impossibility to apply the mappings
- Possible crash upon loading after having changed ProtocolInterface and/or NetworkInterface multiple times
- _Current Stream Format_ field not properly refreshed
- EntityID column always displayed (instead of the Logo column)
- [Entity logo scaled to fit](https://github.com/christophe-calmejane/Hive/issues/48)

## [1.0.8] - 2018-10-30
### Fixed
- Possible crash if an entity goes online and offline almost at the same time
- [Redundant streams out of sync (cannot always connect/disconnect)](https://github.com/christophe-calmejane/Hive/issues/35)
- [Restoring previous ComboBox value if the command failed (StreamFormat/SamplingRate)](https://github.com/christophe-calmejane/Hive/issues/18)
- Showing not fully compliant entities

## [1.0.7] - 2018-10-03
### Added
- [SetName for AudioUnit, AvbInterface, ClockSource, MemoryObject, AudioCluster and ClockDomain](https://github.com/christophe-calmejane/Hive/issues/7)
- AvbInterface, ClockDomain and StreamInput Counters
- Support for firmware update
- [Option to invert the talkers and listeners in connection matrix](https://github.com/christophe-calmejane/Hive/issues/13)
- [Full ChangeLog accessible from the Help menu](https://github.com/christophe-calmejane/Hive/issues/24)

### Changed
- Updated la_avdecc to v2.7.1
- [Using something more lightweight (and faster) than QtWebEngine for ChangeLog](https://github.com/christophe-calmejane/Hive/issues/21)

### Fixed
- [Memory Object length changes not properly notified](https://github.com/christophe-calmejane/Hive/issues/30)
- [Image/Logo possible invalid size](https://github.com/christophe-calmejane/Hive/issues/29)
- [Image/Logo background garbage](https://github.com/christophe-calmejane/Hive/issues/26)
- [Acquired state properly initialized](https://github.com/christophe-calmejane/Hive/issues/8)
- Connection matrix highlighting issues
- Optimize the code for ConnectionMatrixModel::ConnectionMatrixModelPrivate::refreshHeader

## [1.0.6] - 2018-08-08
### Added
- [Display missing basic entity information](https://github.com/christophe-calmejane/Hive/issues/11)

### Removed
- ["Access" information from all descriptors but Entity](https://github.com/christophe-calmejane/Hive/issues/3)

### Changed
- CRF StreamFormat reports 0 instead of 1 for the count of channels it has

### Fixed
- Incorrect StreamOutput channel dynamic mappings
- Possible crash in avdecc library

## [1.0.5] - 2018-08-06
### Added
- [Support for dynamic mappings on StreamOutput](https://github.com/christophe-calmejane/Hive/issues/9)

### Fixed
- [Crash when changing active configuration](https://github.com/christophe-calmejane/Hive/issues/15)
- [Incorrect dynamic mappings sent when adding/removing them](https://github.com/christophe-calmejane/Hive/issues/12)

## [1.0.4] - 2018-07-30
### Added
- [Display entity's logo image in the entity list](https://github.com/christophe-calmejane/Hive/issues/10)
- Support for manufacturer and entity images download in Memory Object descriptors
- Automatic check for new version

## [1.0.3] - 2018-07-17
### Added
- Support for Memory Object descriptors
- Settings menu

### Fixed
- [Matrix connections contextual menu not always correct](https://github.com/christophe-calmejane/Hive/issues/4)
- [Descriptor name randomly change in entity inspector](https://github.com/christophe-calmejane/Hive/issues/5)

## [1.0.2] - 2018-06-18
### Fixed
- [Possible crash using "macOS native interface"](https://github.com/christophe-calmejane/Hive/issues/1)

## [1.0.1] - 2018-06-09
### Fixed
- Issue when a device returns 0 as the total number of dynamic maps

## [1.0.0] - 2018-06-03
- First public version
