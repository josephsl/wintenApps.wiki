# Windows 10 App Essentials Changelog #

This page lists release changelogs for Windows 10 App Essentials add-on.

## Supported Windows 10 releases

For each Windows 10 release, Windows 10 App Essentials provides support for at least twelve months.

* Windows 10 Version 1507 (build 10240): September 2015-November 2016
* Windows 10 Version 1511 (build 10586): December 2015-June 2017
* Windows 10 Version 1607 (build 14393): July 2016-December 2017
* Windows 10 Version 1703 (build 15063): March 2017-June 2018
* Windows 10 Version 1709 (build 16299): August 2017-present
* Windows 10 Version 1803 (build 17134): March 2018-present
* Windows 10 Redstone 5: under development

For each version entry, minor versions (such as 18.06.1) are included under major release (18.06, for example).

## Version 18.07

* Requires Windows 10 Version 1709 or later.
* Added UIA active text position change event (Redstone 5) to list of events to be tracked in debug mode.
* NVDA will play a tone and log a message when encountering a dialog (through use of IsDialog property (Redstone 5) or after consulting a list of known dialog class names).
* Modern keyboard: Reduced unnecessary verbosity when working with modern keyboard and its features. These include no longer announcing "Microsoft Candidate UI" when opening hardware keyboard input suggestions and staying silent when certain touch keyboard keys raise name change event on some systems.
* Settings: More messages about Windows Update status are announced, especially if Windows Update encounters errors.
* Settings: in Version 1803 and later, headings are announced when using object navigaiton to review screen content.
* Settings: in Settings/Update and Security/Recovery/Reset, initial progress messages and content changes are announced.

## Version 18.06

* Various fixes included in this add-on are now part of NVDA. These include no more announcement of "unknown" when opening quick link menu (Windows+X), announcing notifications from newer apps releases and so on.
* In Windows 10 Redstone 5 builds with Sets enabled, when switching between Sets tabs, NvDA will announce name and position of the tab you are switching to.
* NVDA will no longer announce Start menu size text when changing screen resolutions or orientation.
* NVDA will announce various dialogs as "dialog".
* Calculator: NVDA will announce unit conversion values in recent Calculator releases.
* Microsoft Edge: NVDA will announce more notifications, including Reading View availability.

## Version 18.01

* Requires Windows 10 Version 1703 or later.

## Version 17.07

* Requires Windows 10 Version 1607 or later.

## Version 16.12

* Requires Windows 10 Version 1511 or later.
* In time pickers in Alarms and Clock and similar controls, control labels and values are announced when moving focus to them.
* Added support for Groove Music and Windows Defender (Redstone 2).
* Groove Music: Appearance of suggestions while searching for tracks is now recognized.
* Windows Defender (UWP for Insiders): Button labels will be announced.

## Version 16.11

* Skype Preview: You can use Alt+number row keys to locate (and move to) contacts list (1), conversations (2) or chat edit field (3). NVDA will warn you if it cannot find these elements, and you need to select the correct tab (radio button) in order to move to the desired part of Skype Preview.
* Skype Preview: Settings combo box labels are now announced (seen in November 2016 release).
* Settings: NVDA will no longer play error tones or not say things when announcing certain information from Settings/Update and Security/Windows Update.
* Windows Store: Support for November 2016 version of Windows Store.

## Version 16.10

* NVDA can now recognize UIA live region changed event as name change events.
* In Start menu, top search suggestion is brailled.
* NVDA will announce reminder confirmation from Cortana.
* Position information in context menus is no longer announced.
* Mail and calendar: "edit" and "read-only" are no longer announced.
* Microsoft Edge: Address bar suggestions are now recognized.
* Settings: Search status such as announcement of when no results are available are announced.

## Version 16.09

* Requires NVDA 2016.3 for optimal experience, and will not run on Windows releases earlier than 7 Service Pack 1 in consideration for users who would like to upgrade to Windows 10.
* In certain search fields, suggestions will appear as you enter search terms. NVDA will notify you via sound when suggestions appear. You can also use up and down arrow keys to move through suggestions. Examples of this enhancement include search field in Settings app.
* Fixed a long standing issue where NVDA kept announcing gibberish when you were talking to Cortana.
* Added support for Mail and Calendar, Maps, MSN Weather, and Windows Store.
* Mail and Calendar: NVDA no longer announces "read-only" for Calendar's appointment name field and Mail's message content.
* Maps: Fixed an issue where one could not use TAB key to move between controls.
* MSN Weather: Recognition of tabs and ability to use up and down arrow keys to read forecast for each day (contributed by Derek Riemer).
* Settings: When checking for updates in Settings/Update and security/Windows Update, update progress messages such as "downloading" are announced once instead of repeated as percentage changes.
* Skype Preview: Reduced verbosity of chat messages, as well as ability to move navigator object to a chat item when Control+NVDA+number row is pressed just like Skype for Desktop.
* Skype Preview: Fixed an issue when pressing Control+NVDA+number row where it did nothing or played error tones.
* Windows Store: After checking for app updates, app names in list of apps to be updated are labeled correctly.

## Version 16.08 (Anniversary Celebratory Edition)

* Introduced localizations.
* Added support for new Cortana command Windows+Shift+C).
* Basic support for Skype Preview (UWP) app.
* Skype Preview: NVDA will announce who is typing while chatting, and partial return of Control+NvDA+number row commands to read chat history.
* Settings: When combo box items are changed, NVDA will no longer announce items multiple times.

## Version 16.07

* Initial support for Windows 10 Version 1607 (Anniversary Update).
* Laid the foundation for localization into other languages.
* Newer version of Microsoft Edge (part of Anniversary Update) is supported.
* Cortana listening mode command has changed in Insider build 14383 (it is now Windows+Shift+C).

## Version 16.06

* Code repository and releases moved to GitHub.
* Uninstall dialog for UWP apps is recognized as a proper dialog.
* Added support for Bank of America UWP app, Redstone 1 version of Calculator, and improved support for microsoft Edge.
* Bank of America: Button labels are now announced.
* Microsoft Edge: Notifications from Edge are now announced.

## Version 16.05

* Certain dialogs are now recognized as proper dialogs. These include Insider Preview dialog (settings app) and new-style UAC dialog in build 14328 and later.

## Version 16.04

* Insider Hub has been renamed to Feedback Hub in Redstone 1.
* Added support for looping selectors in Redstone 1.

## Version 16.03

* When minimizing windows (Windows+M), "pane" is no longer announced (noticeable if using Insider Preview builds) for Redstone 1/Version 1607.
* Added support for Cortana.
* Cortana: Textual responses from Cortana are announced in most situations.
* Cortana: NVDA will try to stay silent when voice interaction command (Windows+C) is pressed.

## Version 16.02

* In context menus for Start Menu tiles, submenus are properly recognized.
* Added support for Settings app.
* Settings: Certain information such as Windows Update progress is now reported automatically.

## Version 15.12

This is the first stable version of Windows 10 App Essentials add-on.

* Initial support for Windows 10 Version 1511 (November Update).
* Fixed an issue where certain combo box items, notably some combo boxes in Settings app were not announced.

## Version 15.11

* Added Windows 10 Controls global plugin.
* Added support for looping selectors for selecting time in Windows Update, Alarms and Clock and others.
* Added a patch in app module handler to allow loading app modules for executables with a dot in the middle of the name.
* Added support for Alarms and Clock, TeamViewer Touch, universal app version of Twitter.
* Alarms and clock: Time picker values are announced. This also affects the control used to select when to restart to finish installing Windows updates.
* Calculator: Pressing Numpad Enter will let NVDA announce calculation results.
* TeamViewer Touch: Lables for buttons are announced.
* Twitter: Button labels are announced.

## Version 15.09

This is the first testing release of Windows 10 App Essentials add-on. Although version text is shown as "15.9", it is named "15.09" in this document for consistency with future releases.

* Initial public release on Windows 10 Version 1507.
* Added support for modern Calculator and Insider Hub (Windows insiders only).
* Calculator: When ENTER is pressed, NVDA announces calculation results.
* Insider Hub: Meant to be used by Windows Insiders running an Insider build.
* Insider Hub: Labels for radio buttons are announced.

## Insider Hub (prerelease/Version 15.08)

Originally known as "Insider Hub" and meant to provide support for Insider Hub app, used by Windows Insiders.
