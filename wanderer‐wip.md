# Wanderer WIP (`AROS-WandererWIP`) - system overview

Scope: this is the entry document for the work-in-progress Wanderer rewrite found in
`AROS-WandererWIP/workbench/system/Wanderer` (real path `/mnt/d/git-repos/AROS-WandererWIP`). It describes the WIP as a
system in its own right at the overview level and points to the four detailed documents that cover its subsystems.
The current AROS implementation is described separately in `current-aros.md` and
`current-aros-classes-and-tools.md`; the two are compared in `comparison.md`.

Status: DRAFT (Phase 0)

Detailed documents for the WIP:

| Document | Covers |
|---|---|
| `wanderer-wip-app.md` | `main.c`, `globals.*`, `config.h`, `debug.h`, `locale.*`, top-level `mmakefile.src`, `Class_App/` (application class, Configset, LocationList, named objects, plugin loader, app menu, About, ARexx, workbench.library glue, `filesystems.c`) |
| `wanderer-wip-iconlist.md` | `Class_Iconlist/` (the four generic Zune modules `Icon.mui`, `IconFamily.mui`, `Iconlist.mui`, `IconlistView.mui`, the `WandererIconlist`/`WandererIcon` subclasses, the image backfill module, `_old/`, and the `developer/debug/test/Zune/iconlist` tests) |
| `wanderer-wip-window-menu-prefs-localsource.md` | `Class_Window/` (+ `MUI_Panelgroup`), `Class_Menu/`, `Class_Prefs/` (+ prefs file format), `Class_LocalSource/` (LocalSource, RootList, DirectoryList) |
| `wanderer-wip-plugins-prefs-tools.md` | `Plugins/*` (incl. the `systray.library` inside screentitletray), the integrated `Prefs/` editor, `Tools/*`, `Icons/`, `Images/`, `Env/`, `Catalogs/` |
| `history.md` | provenance of the WIP (SVN-era branch, 2025 revival), the upstream delta it lacks |
| `build-system.md`, `dependencies.md` | build targets and external dependencies of both trees |

---

## 1. What the WIP is

**[FACT]** The WIP is a re-architecture of Wanderer, not an incremental change. Every core source file of the
current implementation is deleted in the WIP working tree (`wanderer.c`, `iconwindow*.c`, `wandererprefs*.c`,
`filesystems*.c`, `appobjects.c`, `panel_*.c`, `support.c`, `Classes/*`), and the functionality is redistributed over
six class directories, a plugin directory and an integrated preferences editor (scratchpad `wip-status.txt`;
`history.md` section 2.2).

**[FACT]** Nothing of the WIP layout has ever been committed to any git ref. The WIP repository's committed HEAD is
upstream master 2309085d45 (2025-10-27); the Wanderer work is entirely uncommitted. `$Id` keywords in the files point
to SVN revisions r49403/r49405 (2014-08-16, NicJA) that are not on trunk, and file timestamps show a revival between
2025-08-27 and 2025-10-27 (`history.md` section 2). **[INFERENCE]** The design dates from 2013-2014, plugin code from
2009-2012, and the 2025 work reformatted and extended it without importing upstream's 2014-2026 fixes.

**[FACT]** The WIP builds and links on pc-x86_64 (`build-pc-x86_64-wand-gcc16`, built 2026-09-01): `Wanderer`
(274 KB), four Zune modules (`Icon.mui`, `IconFamily.mui`, `Iconlist.mui`, `IconlistView.mui`), seven plugin
modules (`.wxt`), three tray items, the new `Prefs/Wanderer` editor, seven Tools, icons, images, env files and
catalogs (`wanderer-wip-plugins-prefs-tools.md` section 0). **[OPEN QUESTION]** Whether it runs and to what degree it
is usable has not been verified in this phase; the source review shows that most user-facing operations are stubs
(section 4 below).

---

## 2. Architecture in one page

```
                      +------------------------------------------------------------+
                      |  Wanderer  (MUIC_Application subclass, Class_App)           |
                      |  - named-object registry ("Wanderer.Win.Workbench", ...)    |
                      |  - Configset tree: "Wanderer" > "Window" > {"Workbench",    |
                      |                                             "Location"}    |
                      |  - LocationList tree (root -> "Workbench" RootList -> ...)  |
                      |  - location handlers (LocalSource, plugin sources)          |
                      |  - plugin loader (Wanderer:Plugins/*.wxt, LVO 5 Initialise) |
                      |  - input handlers: command port (WB), notify port, timer    |
                      |  - WandererPrefs object (Class_Prefs)                       |
                      +---------+---------------------+-------------------+--------+
                                |                     |                   |
      MUIM_Wanderer_NewWindow   |                     |  WANDERER_CLASSINIT symbol set
                                v                     |  (WandererWindow 0, ImageBackFill 10,
      +-------------------------+----------+          |   RootList 110, DirectoryList 110,
      | WandererWindow (MUIC_Window)       |          |   LocalSource 120)
      |  location = LocationList object    |          v
      |  configset -> iconlist class,      |   +------+---------------------------------+
      |               menustrip, geometry  |   | Class_LocalSource                       |
      |  Top/Left/BottomGroup = PanelGroup |   |  LocalSource : location handler         |
      |  (plugin panels attach here)       |   |  RootList    : DOS volumes/devices      |
      |  backfill (image backgrounds)      |   |  DirectoryList : Examine/ExNext listing |
      +-------------------+----------------+   +-----------------------------------------+
                          |
                          v  pull: MUIM_Iconlist_Update
      +-------------------+----------------------------------------------+
      | WandererIconlist (subclass of Iconlist.mui, Class_Iconlist)        |
      |   Iconlist.mui  : view, layout, lasso, selection, dnd (source)     |
      |   IconFamily.mui: container of Icon objects                        |
      |   Icon.mui      : one MUI object per icon (ARGB pixel arrays)      |
      |   IconlistView.mui : scrollbars                                    |
      +--------------------------------------------------------------------+

      Class_Menu : WandererMenugroup/Menuitem -> MUI Menustrip (sections, IDs, hooks)
      Plugins    : drawernav, locationbar, statusbar, syssupport (functional UI);
                   networkbrowser, smbbrowser (skeletons); screentitletray (systray.library);
                   audio/test/thumbnail/userfolders (not built)
      Prefs/     : integrated prefs editor writing ENV:SYS/Wanderer/global.prefs (IFF PREF/WANR)
```

Key mechanisms (all **[FACT]**, details in the linked documents):

- **Application class** `Wanderer` (`Class_App/wanderer_app.c`, 22 methods, `MUIB_Wanderer = MUIB_RSVD|0x000F1000`).
  Public SDK header `Class_App/wanderer.h` installed as `<wanderer/wanderer.h>`.
- **Configset** (`Class_App/configset.c`): an in-memory registry per named scope holding implementation classes
  keyed by MUI class-name string, event-hook lists (string keys such as `"WandererWindow:Attach"`), a menu group and
  free-form attributes, with copy-on-create inheritance from the parent scope. It is not a persistence mechanism.
- **LocationList** (`Class_App/locationlist.c`, `MUIC_LocationList = "WandererLocation.mcc"`, a `MUIC_Family`
  subclass): the data source abstraction. Entries are `struct LocationNode` records carrying string/IPTR attributes
  (`"DosName"`, `"Size"`, `"Date"`, `"#ListObj"`, `"#Configset"`, ...). `RootList` and `DirectoryList` are subclasses.
- **Location handlers** (`MUIM_Wanderer_AddLocationHandler/GetLocationHandler`): map a location string to a
  LocationList object when a window is opened. `LocalSource` is the only built-in handler; its path resolution is a
  stub, so only volume roots resolve today (`wanderer-wip-window-menu-prefs-localsource.md` section 4.2).
- **Windows** (`Class_Window/wandererwindow.c`): created only by `MUIM_Wanderer_NewWindow(location)`; desktop vs
  drawer is decided by comparing the location with the named `"Wanderer.Location.Workbench"` list.
- **Icon lists** (`Class_Iconlist`): one MUI object per icon; population is pull-based from the window's
  LocationList in `WandererIconlist__MUIM_Iconlist_Update`.
- **Menus** (`Class_Menu`): a section-ordered entry tree per configset, materialised into a Zune Menustrip with
  `MUIA_UserData = ID` and `MUIM_Notify` hooks; plugins and classes contribute entries.
- **Plugins** (`Class_App/wanderer_plugins.c`, `plugin.h`): every file in `Wanderer:Plugins` is `OpenLibrary()`'d,
  checked for `struct WandererPluginBase.pluginCheckSum == "WANDERERPLUGIN"`, and its LVO-5 `InitialisePlugin(app)`
  is called. Plugins use the same public API as the built-in classes (configsets, named objects, menugroups,
  panels, location handlers).
- **Prefs** (`Class_Prefs/wandererprefs.c`): parses `ENV:SYS/Wanderer/global.prefs` (IFF `PREF`/`WANR`, 100-byte
  name header + little-endian `TagItem32` records: `wanderer:global`, `wanderer:screentitle`,
  `wanderer:viewsettings.<View>`) and re-parses on DOS notification.
- **Concurrency**: plain DOS processes via `CreateNewProcTags` (`MUIM_Wanderer_ThreadExecute`); no thread library.
  Directory listing, volume enumeration and the copy operation run in such processes.
- **Logging**: `log.resource` through `debug.h` (`wandLogInfo/Error/Debug`) when `AROS_USE_LOGRES` is defined;
  `aros/debug.h` `bug()` otherwise.

---

## 3. Directory map

| Directory | Built? | Content (see `source-structure.md` for the file-level inventory) |
|---|---|---|
| `Class_App/` | yes (except `wanderer_classes.c`, `enumeratorentry.c`) | application class, configset, locationlist, plugins, menu hooks, about, rexx, wb glue, filesystems |
| `Class_Iconlist/` | yes | `WandererIconlist`, `WandererIcon`, backfill; `MUI_Iconlist/` builds the four `.mui` modules; `_old/` unbuilt |
| `Class_LocalSource/` | yes (except `localicon.c`, empty `rootappicon.c`/`rootbackdrop.c`, `_old/`) | LocalSource, RootList, DirectoryList |
| `Class_Menu/` | yes (`_old/` unbuilt) | menugroup, menuitem |
| `Class_Prefs/` | yes (except `wandererprefsfont.c`) | WandererPrefs, support; `Env/` duplicate of `Env/` |
| `Class_Window/` | yes (`MUI_Panelgroup/` disabled via `mmakefile.sr_`) | WandererWindow, WandererPanel, window menu |
| `Plugins/` | 7 of 11 | see `wanderer-wip-plugins-prefs-tools.md` |
| `Prefs/` | yes | integrated prefs editor (replaces `workbench/prefs/wanderer`, which the WIP disables) |
| `Tools/` | yes | Delete (new), DiskInfo, ExecuteCommand, ExecuteStartup, Info, WBNewDrawer, WBRename |
| `Icons/`, `Images/`, `Env/`, `Catalogs/` | yes / yes / orphaned / yes | assets; `Env/` targets are unreachable, ENVARC files come from `Prefs/Env/` and plugin dirs |

---

## 4. Functional status summary

**[FACT]** (evidence in the detailed documents; matrix in `functionality.md`):

| Area | Status in the WIP |
|---|---|
| Start-up, desktop window with volumes, opening a volume root in a new window | works in principle (built; code path complete) |
| Opening sub-drawers by double-click | BLOCKED: `LocalSource__FindLocationPath` is a stub; app-level open handling is `#if (0)` |
| Icon rendering, layout, lasso, selection (mouse) | implemented on the new object model |
| Keyboard navigation | STUB (bodies commented; passes an `Object *` as a `struct List *`) |
| Drag & drop | drag source only; the whole drop side is `#if (0)`; copy-only file operation engine exists in `Class_App/filesystems.c` (2011-era code) |
| Window menu (Update, Select, Clear, Snapshot, Clean up, sort enable, group) | STUB (bodies `#if (0)`); only Icon/Detail view and All files work for drawers |
| Icon menu (Open, Rename, Information, Snapshot, Unsnapshot, Leave out, Put away, Delete, Format, Empty trash) | entries exist with NULL hooks or `#if (0)` bodies: STUB |
| New drawer, Open parent, Close, Find, hidden files toggle | missing |
| AppIcons, AppWindows, AppMenus (workbench.library) | AppIcons not implemented; AppWindow drop inert; Tools menu title only |
| WBHM message handling (OPEN/UPDATE/SHOW/HIDE/CLOSE) | present but OPEN/UPDATE cannot match windows (location compared as a string while it is an object) |
| `WorkbenchControlA` | patched via `SetFunction`, returns TRUE without doing anything, never restored |
| ARexx | 23 commands, all documentation-only stubs |
| Prefs (global.prefs, screen title, view backgrounds, iconlist config tags) | parsed and applied; shipped default files carry upstream attribute IDs that do not match WIP IDs |
| Hidden volumes | prefs editor writes the file; runtime never reads it |
| Plugins: locationbar, statusbar, drawernav, syssupport | UI present; statusbar counts wrong; drawernav navigation/dnd `#if (0)`; plugin prefs all hard-coded |
| Plugins: networkbrowser, smbbrowser | list skeletons; update threads do nothing |
| Plugin: screentitletray | requires WIP-only Decoration/intuition private extensions absent from the current tree |
| Shutdown/Reboot | old four-button requester, `SD_ACTION_COLDREBOOT`, `ColdReboot()`, undisposed halt window |
| Resource management at exit | configsets, named objects, handlers, plugins, prefs data never freed |

---

## 5. Public interfaces the WIP defines

**[FACT]** Installed into the SDK by the WIP build (`bin/pc-x86_64/gen/include/`):

| Header | Installed as | Provided by |
|---|---|---|
| `Class_App/wanderer.h` | `<wanderer/wanderer.h>` | app class, LocationList API, `MUIB_Wanderer*` bases, object names, configset names |
| `Class_App/configset.h`, `plugin.h`, `locationhandler.h`, `enumerator.h` | `<wanderer/...>` | configset API, plugin ABI, location handler ABI, dead enumerator protocol |
| `Class_Menu/menu.h` | `<wanderer/menu.h>` | menugroup API, menu IDs and sections |
| `Class_Window/wandererwindow.h`, `wandererpanel.h` | `<wanderer/...>` | window attributes/methods, backfill ABI, panel class |
| `Class_Iconlist/wanderericon.h`, `wanderericonlist.h`, `iconlistbackfill.h` | `<wanderer/...>` | Wanderer-side iconlist attributes |
| `MUI_Iconlist/Icon_mui.h`, `IconFamily_mui.h`, `Iconlist_mui.h`, `IconlistView_mui.h` | `<mui/...>` | the generic class APIs (note: all derive their bases from `MUIB_WandererExtern` in `<wanderer/wanderer.h>`) |
| `Plugins/screentitletray/systray.h`, `systray_protos.h` | `<libraries/systray.h>`, `<proto/systray.h>` | the runtime `systray.library` created by the plugin |

**[SUSPECTED PROBLEM]** The current tree has moved away from publishing MUI class headers into the SDK
(upstream f99f9d9d98, 82895b6a51; see `history.md` section 4 and `build-system.md`). The WIP's `%copy_includes
path=mui` and its `.conf` `cdef` blocks conflict with that policy.

---

## 6. Provenance and versioning

- `Class_App/version.h`: `Wanderer 1.151 (29.08.2025)`; the current tree is at 1.7 (12.11.2025) with revision bumped
  per functional change (`history.md` section 7). The two numbering lines must be reconciled (`TODO`).
- `Catalogs/` is a git submodule checked out at an old commit (36c0d272cb, 2025-04-14) with only czech/french/german/
  italian catalogs and a locally modified `wanderer.cd` that lacks fifteen strings upstream added
  (`MSG_FAILED_*`, `MSG_IO_ERROR`, `MSG_SHUTDOWN_BODY2/BUTTONS2`, `MSG_WANDERER_FILEACCESS_DELETINGFILE`,
  `MSG_WANDERER_ERROR_FILE_OPERATION`) **[FACT]** (diff run in this phase).
- 207 of 355 source files under the WIP Wanderer directory contain Latin-1 bytes (the `(c)` sign in copyright
  lines) and 48 have CRLF line endings **[FACT]**; the current tree's Wanderer sources are ASCII/LF (14 headers still
  carry a Latin-1 byte). Upstream commit f8dfc5cabd converted string literals to `<aros/isoascii.h>` macros.

---

## 7. Open questions (WIP-level)

Consolidated with the per-document questions in `open-questions.md`. The ones that shape the whole migration:

1. **[OPEN QUESTION]** Is the WIP architecture (LocationList/Configset/plugins/one-object-per-icon) the intended
   target, with the current implementation's behaviour to be re-acquired on top of it? The task statement says the
   WIP is to be migrated, so this document assumes yes; but the amount of missing behaviour (section 4) means the
   "migration" is largely a re-implementation of features on the new architecture.
2. **[OPEN QUESTION]** Which identifier family survives: `IconList`/`MUIA_IconList_*` (current) or
   `Iconlist`/`MUIA_Iconlist_*` (WIP)? Two class sets with near-identical names cannot coexist in one SDK.
3. **[OPEN QUESTION]** Should the generic icon classes stay in `workbench/system/Wanderer` or move to
   `workbench/classes/zune` (they no longer depend on Wanderer except through `MUIB_WandererExtern`)?
4. **[OPEN QUESTION]** Is the runtime `systray.library` + Decoration extension design wanted at all in the current
   tree?
