# AROS Bluetooth stack â€” implementation plan

Started 2026-08-18. Workspace: `/home/kalamatee/claude/bt` (this directory holds the plan, the
running status log and reference notes; sources live in the AROS tree, see "Where the code
lives"). Common setup: `../AROS-RISCV-COMMON.md` (symlinks `AROS` and
`build-opensbi-riscv64-gcc16` are in this directory). Build target: `opensbi-riscv64`.

Companion documents:

- `STATUS.md` â€” running log of what is done / in progress / next; updated every work session.
- `POSEIDON-MAP.md` â€” the factual survey of Poseidon (poseidon.library, usbhardware.device,
  usb classes, Trident, shell commands) that this design mirrors, with file references.
- `API.md` â€” the bluetooth.library / btclass public API as it is being written (function list,
  tags, methods, events), kept in sync with the headers.
- `aros-bluzing/` â€” clone of https://github.com/JJDSNT/aros-bluzing (the starting point). Its
  portable protocol core is imported into the AROS tree; the rest (its `bluetooth.library`
  skeleton, manager task, BTScan) is superseded by this design.

## 1. Goal

Turn the aros-bluzing work into a Bluetooth subsystem for AROS whose *component model and
inter-component communication* replicate the USB subsystem (Poseidon):

| USB (Poseidon)                                   | Bluetooth (this work)                                   |
|--------------------------------------------------|---------------------------------------------------------|
| `poseidon.library` (`psd*` API)                   | `bluetooth.library` (`bt*` API)                          |
| USB host controller = `usbhardware.device` unit (`pciusb.device`, `pcixhci.device`, `vusbhci.device`) opened by the stack, one task per hardware | Bluetooth radio = `bluetoothhci.device`-style unit (`usbbluetooth.device` from the existing Poseidon `bluetooth.class`, a virtual `vbthci.device` for testing, later UART) opened by the stack, one task per hardware |
| `psdAddHardware("pcixhci.device", 0)`             | `btAddHardware("usbbluetooth.device", 0)`                |
| `PsdDevice` (USB device on the bus) with configs/interfaces/endpoints enumerated from descriptors | `BtDevice` (remote Bluetooth device: discovered, registered/bonded, connected) with services/endpoints enumerated from SDP records / GATT |
| `PsdPipe` on an endpoint; `psdSendPipe`/`psdDoPipe`/`psdWaitPipe` â€” message to the hardware task, replied to the caller's port | `BtPipe` on a device endpoint (L2CAP PSM / fixed channel / GATT characteristic); `btSendPipe`/`btDoPipe`/`btWaitPipe` â€” same message flow through the hardware task |
| USB classes `SYS:Classes/USB/*.class` (`usbGetAttrsA/usbSetAttrsA/usbDoMethodA`, `UCM_*`) bound to devices/interfaces by `psdClassScan` | Bluetooth classes `SYS:Classes/Bluetooth/*.class` (`btcGetAttrsA/btcSetAttrsA/btcDoMethodA`, `BCM_*`) bound to devices/services by `btClassScan` |
| Trident (`Prefs/Trident`)                          | `Prefs/Bluetooth` â€” same page layout: Hardware, Devices, Classes, Options, Config, Errors + popups |
| `AddUSBHardware`, `AddUSBClasses`, `PsdStackLoader`, `PsdDevLister`, `PsdErrorLog` | `AddBTHardware`, `AddBTClasses`, `BTStackLoader`, `BTDevLister`, `BTErrorLog` |
| `ENVARC:Sys/poseidon.prefs` (IFF `PSLC`/`PSBC`)    | `ENVARC:Sys/bluetooth.prefs` (IFF, same structure: stack cfg with hardware+class list, class cfg forms, per-device cfg forms; plus registered-device records and keys) |
| `psdAddEventHandler` / `PsdEventNote` (`EHMB_*`)   | `btAddEventHandler` / `BtEventNote` (`BEHMB_*`)         |
| `psdAddErrorMsg`, `psdAllocVec`, `psdCopyStr`, `psdSpawnSubTask`, IFF cfg APIâ€¦ | same helper set with `bt` prefix |

The protocol engine (HCI, L2CAP, SDP, ATT/GATT, SMP, HID parsing â€¦) is the portable core from
aros-bluzing, run *inside the per-hardware task* of bluetooth.library. It is an implementation
detail of the library â€” classes and applications only see the `bt*` API, exactly as USB classes
only see `psd*`.

## 2. What exists today (facts)

- `AROS/rom/usb/classes/bluetooth/` â€” Poseidon `bluetooth.class` (Chris Hodges). Binds USB
  interfaces class 0xE0/0x01/0x01, spawns a task per binding, exposes `usbbluetooth.device`
  units with the command set of `compiler/include/devices/bluetoothhci.h`:
  `BTCMD_QUERYDEVICE`, `BTCMD_WRITEHCI` (control transfer, synchronous inside the class task),
  `BTCMD_READACL`/`BTCMD_WRITEACL` (bulk, queued), `BTCMD_ADDMSGPORT`/`BTCMD_REMMSGPORT`
  (HCI events delivered as `struct BTHCIEventMsg` messages to the registered port; the receiver
  must `ReplyMsg`), `CMD_FLUSH`/`CMD_RESET`, SCO commands defined but not implemented. Its class
  config already carries `cdc_StackAuto` ("start stack automatically") and `cdc_DefaultUnit`.
  It is built for opensbi-riscv64 (`Classes/USB/bluetooth.class` is in the current build).
- `AROS/compiler/include/bluetooth/{hci,l2cap,sdp,rfcomm,avdtp,assignednumbers}.h` â€” Chris
  Hodges' protocol constant headers (`struct BTHCICommand/BTHCIEvent/BTHCIACLData`, opcodes,
  event ids, error codes). `devices/bluetoothhci.h` includes `bluetooth/hci.h`.
- `AROS/rom/usb/trident/MasonIcons/MI_Class_Bluetooth.c` â€” Trident already has a Bluetooth
  class icon (usable for the prefs program too).
- aros-bluzing (`aros-bluzing/`): portable core (`core/`, `protocols/`, `profiles/`,
  `include/bluetooth/*.h`) with 1700 host-side test checks: HCI codec + command queue with
  credits/timeouts + controller bring-up state machine; unified device registry (inquiry + LE
  advertising); L2CAP framing/reassembly/signaling/connection-oriented channels (initiator
  only) + fixed channels; SDP codec + client; ATT codec + GATT client; SMP codec + crypto
  toolbox + central pairing (legacy + SC); bond store TLV format; HID report descriptor parser +
  normalized input; HOGP client; H4 framing; vendor-init skeleton. AROS side: an
  `input.device` bridge, a `usbbluetooth.device` transport adapter, a manager process, a
  library exporting only `BT_GetAPIVersion`, a BTScan Zune app that links the core statically.
  Missing in the core: ACL connection management (Create Connection / LE Create Connection,
  connection complete/disconnect handling, per-connection L2CAP instances, ACL TX flow control
  via Number Of Completed Packets), acceptor role, Classic SSP pairing, remote name request,
  RFCOMM, HIDP.
- Header clash: aros-bluzing's `include/bluetooth/hci.h` shadows the AROS
  `<bluetooth/hci.h>` that `devices/bluetoothhci.h` needs. Resolved by importing the core
  headers under `btcore/` (see Â§4).

## 3. Architecture

### 3.1 Objects (mirroring poseidon_intern.h)

```
BtBase (bluetooth.library base)             â‰™ PsdBase
  bt_Hardware  list of BtHardware           â‰™ ps_Hardware
  bt_Classes   list of BtClass              â‰™ ps_Classes
  bt_ErrorMsgs, bt_EventHooks, bt_EventReplyPort, event handler task
  bt_ConfigRoot IFF forms (prefs), config lock, PBase read/write lock, mem pool
  bt_GlobalCfg (log levels, popup policy, discovery defaults, subtask pri â€¦)

BtHardware (one radio)                      â‰™ PsdHardware
  bth_DevName/bth_Unit, bth_Task, bth_TaskMsgPort (pipes/ctrl msgs in),
  bth_DevMsgPort (HCI device IORequest replies), bth_EventMsgPort (BTHCIEventMsg in),
  bth_TimerMsgPort, driver info from BTCMD_QUERYDEVICE (BTA_* tags),
  local info from HCI bring-up (BD_ADDR, HCI/LMP version, manufacturer, features,
  buffer sizes, local name), state (offline/starting/ready/scanning/error), flags
  (BR/EDR, LE, dual), bth_Devices list of BtDevice, bth_Core (portable core instance:
  controller, cmd queue, per-connection L2CAP, SDP/GATT/SMP clients, timers)

BtDevice (remote peer, keyed by BD_ADDR+type) â‰™ PsdDevice
  bd_Hardware, bd_Address/AddrType, bd_Name, bd_ClassOfDevice, bd_Appearance, bd_RSSI,
  bd_Flags (BDF_CLASSIC, BDF_LE, BDF_DISCOVERED, BDF_REGISTERED (persistent), BDF_BONDED,
  BDF_CONNECTED, BDF_ENCRYPTED, BDF_SERVICESKNOWN, BDF_DEAD â€¦), bd_ConnHandle, bd_Role,
  bd_IDString (for prefs: "BT:xx:xx:xx:xx:xx:xx"), bd_Services list of BtService,
  bd_DevBinding + bd_ClsBinding (class holding the device binding), bd_Lock, use count,
  bd_LastSeen, security keys held via the core bond store (never exposed through GetAttrs)

BtService (one SDP service record / one GATT primary service) â‰™ PsdInterface
  bsv_Device, bsv_UUID (16/32/128), bsv_Name, bsv_Protocol (L2CAP/RFCOMM/ATT),
  bsv_RecordHandle (SDP) or handle range (GATT), bsv_IDString, bsv_SvcBinding + bsv_ClsBinding,
  bsv_Endpoints list of BtEndpoint

BtEndpoint (something a pipe can be allocated on) â‰™ PsdEndpoint
  bep_Service, bep_Type (L2CAP PSM / L2CAP fixed CID / RFCOMM channel / GATT characteristic),
  bep_IsIn (direction, so an L2CAP channel appears as an IN and an OUT endpoint, a GATT
  characteristic as IN (notify/indicate) and/or OUT (write)), bep_PSM/bep_Channel/bep_Handle,
  bep_MTU, bep_Properties

BtPipe                                       â‰™ PsdPipe
  bp_Msg (Message: PutMsg to bth_TaskMsgPort, ReplyMsg to bp_MsgPort), bp_Device, bp_Endpoint
  (NULL = default/request pipe), bp_MsgPort, bp_Data/bp_Length/bp_Actual/bp_Error, bp_Flags,
  bp_AbortPipe, request setup (for the default pipe: request code + params, like psdPipeSetup)

BtClass                                      â‰™ PsdUsbClass (class library node)
BtErrorMsg, BtEventHook, BtEventNote, BtIFFContext, BtAppBinding â‰™ Psd equivalents
```

Locking mirrors Poseidon: `btLockReadPBase/btLockWritePBase/btUnlockPBase` for the object
lists, `btLockReadDevice/btLockWriteDevice/btUnlockDevice` per device. The hardware task takes
the write lock when it mutates the device/service lists; classes and the prefs program read
under the read lock â€” no IPC for queries, exactly like Poseidon.

### 3.2 Communication paths (the part that must look like Poseidon)

1. **Stack â†” radio driver**: exec device I/O (`struct IOBTHCIReq`, `BTCMD_*`) issued only by
   the hardware task: `BTCMD_WRITEHCI` for commands, `BTCMD_WRITEACL`/`BTCMD_READACL` (several
   reads kept pending), events via `BTCMD_ADDMSGPORT` â†’ `struct BTHCIEventMsg` on
   `bth_EventMsgPort` (replied after processing). This is the `usbhardware.device` /
   `pDeviceTask` relationship.
2. **Client â†’ stack (I/O)**: `btSendPipe(pp, data, len)` fills the pipe and `PutMsg`s it to
   `bth_TaskMsgPort`; the hardware task feeds it into the core (L2CAP channel write, queued
   read, GATT read/write request, SDP query â€¦) and `ReplyMsg`s the pipe to `bp_MsgPort` when the
   transfer completes (`btWaitPipe`/`btDoPipe`/`btGetPipeActual`/`btGetPipeError` as in
   Poseidon; `btAbortPipe` posts an abort message the same way `psdAbortPipe` does).
3. **Client â†’ stack (control)**: `btStartDiscovery(bth, tags)`, `btStopDiscovery(bth)`,
   `btConnectDevice(bd)`, `btDisconnectDevice(bd)`, `btPairDevice(bd, tags)`,
   `btUnpairDevice(bd)`, `btRegisterDevice(bd)`/`btUnregisterDevice(bd)` â€” the library posts a
   control message to the hardware task (same port as pipes, tagged as a control message) and,
   for the synchronous variants, waits for the reply. Nothing but the hardware task touches the
   HCI device or the core state machines.
4. **Stack â†’ everyone (events)**: `btSendEvent(BEHMB_*, param1, param2)` posts `BtEventNote`s
   to registered `BtEventHook` ports (via the event handler task, as Poseidon does). Events:
   ADDHARDWARE/REMHARDWARE, HARDWAREREADY/HARDWAREDOWN, DISCOVERYSTART/DISCOVERYSTOP,
   ADDDEVICE/REMDEVICE (discovered/forgotten), DEVICEUPDATE (name/RSSI/services),
   DEVICEREGISTERED/DEVICEUNREGISTERED, DEVICECONNECTED/DEVICEDISCONNECTED,
   PAIRINGREQUEST (needs user input: PIN / passkey display / numeric compare / consent â€”
   answered with `btPairingReply`), ADDCLASS/REMCLASS, ADDBINDING/REMBINDING, ADDERRORMSG,
   CONFIGCHG.
5. **Stack â†’ classes**: `btcDoMethodA` calls from the library on binding attempts and life
   cycle: `BCM_AttemptDeviceBinding`, `BCM_ForceDeviceBinding`, `BCM_ReleaseDeviceBinding`,
   `BCM_AttemptServiceBinding`, `BCM_ForceServiceBinding`, `BCM_ReleaseServiceBinding`,
   `BCM_DeviceConnected`, `BCM_DeviceDisconnected`, `BCM_OpenCfgWindow`,
   `BCM_OpenBindingCfgWindow`, `BCM_ConfigChangedEvent`, `BCM_DOSAvailableEvent`,
   `BCM_LocaleAvailableEvent`. Bindings are attempted when a device becomes *registered*
   (bonded/paired or explicitly registered by the user) â€” that is the Bluetooth equivalent of a
   USB device being plugged in â€” and again for every registered device at stack start
   (`btClassScan`). Classes then keep IN pipes pending; a disconnected device makes I/O fail
   with `BTIOERR_NOTCONNECTED` unless the pipe asks for auto-connect (`BPA_AutoConnect`), and
   incoming reconnections from registered devices are accepted by the hardware task.
6. **Radio hot-plug**: `bluetooth.class` (Poseidon) gains a small hook: when a unit comes
   online and `cdc_StackAuto` is set it opens `bluetooth.library` and calls
   `btAddHardware("usbbluetooth.device", unit)`; on release, `btRemHardware`. Static radios
   (virtual, UART) come from `bluetooth.prefs` via `BTStackLoader` / `AddBTHardware`, exactly
   like `PsdStackLoader` / `AddUSBHardware`.

### 3.3 The hardware task (â‰™ pDeviceTask, but it hosts the protocol engine)

Wait mask: `bth_TaskMsgPort` (pipes + control), `bth_DevMsgPort` (IORequest completions),
`bth_EventMsgPort` (HCI events), timer port (core timer expiries), CTRL_C.

Start-up: open device unit â†’ `BTCMD_QUERYDEVICE` (product/manufacturer/versionâ€¦) â†’ register
event port â†’ keep N `BTCMD_READACL` pending â†’ run the core bring-up (Reset, Read Local
Version/Features/Buffer Size, Read BD_ADDR, Set Event Mask, Write Local Name, LE Read Buffer
Size â€¦) â†’ mark ready, add to `bt_Hardware` under write lock, signal the creator, send
`BEHMB_ADDHARDWARE`. Then loop: dispatch pipes/control to the core; feed events/ACL into the
core; the core's outputs (device found/updated, connection up/down, channel data, pairing
callbacks, transmit requests) update the object lists under write lock, complete pipes, and
raise events. Shutdown mirrors Poseidon: deny new requests, abort/flush device I/O, reply all
pipes with `IOERR_ABORTED`, remove from list, close device.

The portable core is used as-is where it fits (HCI codec, cmd queue, controller, L2CAP,
SDP/GATT/SMP clients, HID parser, bond store) and extended where the stack needs more
(connection manager, ACL routing per handle, acceptor role, Classic pairing/SSP, remote name,
NOCP flow control). Its transport is the exec device (the aros-bluzing `usb_transport.c`
adapter, rewritten against `devices/bluetoothhci.h`).

### 3.4 Persistence (`ENVARC:Sys/bluetooth.prefs`, IFF like poseidon.prefs)

```
FORM BTLC / BTBC (endian-tagged like PSLC/PSBC)
  FORM STKC  stack config: FORM BHWD (NAME, UNIT, OFFL) per hardware; FORM BCLS (NAME) per class;
             GCFG chunk (global cfg)
  FORM CLSC  per-class config: OWNR + FORM GCPD (class private data)
  FORM DEVC  per-device config: DVID (address string), NAME (custom name), FBND (forced binding),
             DREG (registered flag + address type + class of device + â€¦),
             FORM DCFG (OWNR + FORM DCPD class private data), FORM SCFG (service cfg: OWNR, SVID, FBND, FORM SCPD)
  FORM KEYS  bond keys (the aros-bluzing BTKD TLV blob) â€” never logged, never returned via GetAttrs
```
Same API family: `btLoadCfgFromDisk/btSaveCfgToDisk/btReadCfg/btWriteCfg/btFindCfgForm/
btNextCfgForm/btRemCfgForm/btAddCfgEntry/btRemCfgChunk/btGetCfgChunk/btAllocCfgForm/
btAddStringChunk/btMatchStringChunk/btGetStringChunk/btGetClsCfg/btSetClsCfg/btGetDevCfg/
btSetDevCfg/btSetForcedBinding/btGetForcedBinding/btParseCfg`.

## 4. Where the code lives (AROS tree, mirroring `rom/usb`)

```
rom/bluetooth/
  mmakefile.src                    kernel-bluetooth metatargets (+ opensbi-riscv64 binding)
  README.md
  bluetooth/                       bluetooth.library
     bluetooth.conf                genmodule; functionlist = the bt* API
     bluetooth.library.c           object model, attrs, locking, hardware add/rem, classes, events, errors, cfg
     hwtask.c                      per-hardware task + exec-device transport + core glue
     config.c                      IFF prefs (port of the poseidon cfg code)
     numtostr.c                    btNumToStr tables (error codes, CoD, UUIDs, HCI statusâ€¦)
     popo.gui.c (later)            popup window (new device / pairing request), like PoPo
     bluetooth_intern.h, bluetooth.library.h
     include/libraries/bluetooth.h public API (tags, types, events, cfg IDs)
     include/libraries/btclass.h   class API (BCGA_*, BCCA_*, BCBA_*, BCM_*)
     shellcommands/                AddBTHardware, AddBTClasses, BTStackLoader, BTDevLister, BTErrorLog
  stack/                           portable core from aros-bluzing â†’ linklib libbtcore.a
     include/btcore/*.h            (renamed from include/bluetooth/ to avoid the AROS header clash)
     core/ protocols/ profiles/    unchanged layout
     tests/ + Makefile.host        host-side test runner (make test) kept working
  hardware/
     vbthci/                       vbthci.device: virtual HCI radio (the aros-bluzing virtual controller
                                   as an exec device) â€” lets the whole chain run on the board without a dongle
  classes/
     btclass.conf                  shared conf template (like usbclass.conf)
     bthid/                        bthid.class: HID over GATT (HOGP) and HIDP â†’ input.device
     (later) btserial/ (RFCOMM SPP â†’ serial-like device), btaudio/ â€¦
  prefs/                           Prefs/Bluetooth (Zune; page structure of Trident)
  presets/ (if needed)
```
Includes: `compiler/include/libraries/bluetooth.h` and `libraries/btclass.h` (copied via the
includes mechanism used by `rom/usb`), `devices/bluetoothhci.h` unchanged (already exists),
`bluetooth/*.h` protocol headers reused (extended with LE opcodes/events as needed).

`rom/usb/classes/bluetooth/` gets the StackAuto â†’ `btAddHardware` hook.

## 5. Public API (summary â€” full list in API.md)

Function prefix `bt`, class entry points `btc`. Types for `btGetAttrsA/btSetAttrsA`:
`BGA_STACK, BGA_BTCLASS, BGA_HARDWARE, BGA_DEVICE, BGA_SERVICE, BGA_ENDPOINT, BGA_ERRORMSG,
BGA_PIPE, BGA_APPBINDING, BGA_EVENTNOTE, BGA_STACKCFG`. Tag prefixes: `BSA_` stack, `BCA_`
class, `BHA_` hardware, `BDA_` device, `BSVA_` service, `BEA_` endpoint, `BPA_` pipe,
`BEMA_` error msg, `BABA_` app binding, `BENA_` event note, `BGCA_` global cfg. Events
`BEHMB_*/BEHMF_*`. NumToStr types `BNTS_*`.

Function groups (1:1 with poseidon.conf where the concept exists):
memory/strings (`btAllocVec/btFreeVec/btCopyStr/btCopyStrFmtA/btSafeRawDoFmtA/btDelayMS/
btSpawnSubTask/btNumToStr/btBorrowLocksWait`), locking (`btLock*PBase/btUnlockPBase/
btLock*Device/btUnlockDevice`), hardware (`btAddHardware/btRemHardware/btEnumerateHardware/
btStartDiscoveryA/btStopDiscovery`), devices (`btGetNextDevice/btFindDeviceA/btAllocDevice/
btFreeDevice/btConnectDevice/btDisconnectDevice/btPairDeviceA/btPairingReplyA/btUnpairDevice/
btRegisterDevice/btUnregisterDevice/btGetRemoteName/btEnumerateServices`), services/endpoints
(`btFindServiceA/btFindEndpointA`), attrs (`btGetAttrsA/btSetAttrsA`), pipes (`btAllocPipe/
btFreePipe/btPipeSetup/btDoPipe/btSendPipe/btAbortPipe/btWaitPipe/btGetPipeActual/
btGetPipeError/btCheckPipe`), classes (`btAddClass/btRemClass/btClassScan/btReleaseDevBinding/
btReleaseSvcBinding/btClaimAppBindingA/btReleaseAppBinding/btUnbindAll`), errors
(`btAddErrorMsgA/btRemErrorMsg`), events (`btAddEventHandler/btRemEventHandler/btSendEvent`),
config (the `bt*Cfg*` set above).

## 6. Phases

Each phase ends with a riscv64 build, files mirrored to the staging tree, and STATUS.md updated.

- **Phase 0 â€” survey & plan** (this document, POSEIDON-MAP.md). âœ” when written.
- **Phase 1 â€” library foundation**: `rom/bluetooth/` skeleton in the tree; import the core as
  `libbtcore.a` (`btcore/` headers), keep its host tests green; `bluetooth.library` with the
  object model, locking, attrs, memory/string/subtask/error/event helpers, IFF config
  (ported from poseidon), class add/remove/scan (no classes yet), hardware add/remove with the
  hardware task performing HCI bring-up over the exec device and publishing hardware attributes;
  discovery (inquiry + LE scan) creating BtDevice objects with events; `vbthci.device`
  virtual radio; shell commands `AddBTHardware`, `AddBTClasses`, `BTStackLoader`,
  `BTDevLister`, `BTErrorLog`; `bluetooth.class` StackAuto hook. Deliverable: on the board
  (virtual radio; USB dongle when the owner has one) `AddBTHardware vbthci.device 0` â†’
  `BTDevLister` shows the radio and discovered devices; `bluetooth.prefs` round-trips.
- **Phase 2 â€” connections, services, pipes**: core additions (connection manager, ACL routing,
  NOCP flow control, acceptor role); L2CAP channels exposed as endpoints/pipes; SDP service
  enumeration â†’ BtService/BtEndpoint lists; GATT service discovery for LE devices; remote name;
  register/unregister with persistence; pairing (LE SMP via core; Classic SSP added) with
  `BEHMB_PAIRINGREQUEST`/`btPairingReply`; bond keys persisted; reconnection acceptance.
- **Phase 3 â€” classes and prefs**: `bthid.class` (HOGP first â€” the core has it â€” then HIDP)
  feeding `input.device`; `Prefs/Bluetooth` with Hardware/Devices/Classes/Options/Config/Errors
  pages, device actions (scan, pair, connect, forget, forced binding, class cfg windows), popup
  for pairing requests; per-class/per-device config windows.
- **Phase 4 â€” breadth**: RFCOMM + `btserial.class`, more vendor init, UART radio driver
  (`bluetoothhci.device` conforming), audio later.

## 7. Conventions and rules

- Follow `../AROS-RISCV-COMMON.md` (ISO-8859-1 sources, `grep -a`, no board names, `make -j12`
  from `build-opensbi-riscv64-gcc16`, mirror to the staging tree, no git state changes).
- Never start a build while another session builds in the same build directory (another session
  is currently building an LLVM toolchain in `pc-x86_64-smp-llvm20` â€” a different build dir).
- Sources are new files under `rom/bluetooth/` plus minimal touches to `rom/usb/classes/bluetooth`,
  `compiler/include`, `workbench/s/Startup-Sequence` (`AddBTClasses`/`BTStackLoader`), and the
  target metatargets. Keep provenance clean: the core is APL-compatible aros-bluzing code
  (clean-room per its project.md); nothing from BTstack/NimBLE.
- Keep STATUS.md, API.md and this file current at every step.
