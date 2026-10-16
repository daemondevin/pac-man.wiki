# Writing PAC-MAN Segments
 
A practical guide to adding a segment to PAC-MAN (PortableApps Compiler & Management): how segments are compiled and dispatched, how the rollback journal works, the rules every segment that touches the system must follow, how to wire a new segment into the build, and how to test it.
 
---
 
## Contents
 
1. [What a segment is](#1-what-a-segment-is)
2. [Anatomy of a segment file](#2-anatomy-of-a-segment-file)
3. [How hooks are compiled and dispatched](#3-how-hooks-are-compiled-and-dispatched)
4. [The launch lifecycle](#4-the-launch-lifecycle)
5. [The rules](#5-the-rules)
6. [The rollback journal](#6-the-rollback-journal)
7. [Journaling patterns](#7-journaling-patterns)
8. [Adding a new undo operation](#8-adding-a-new-undo-operation)
9. [Reading configuration](#9-reading-configuration)
10. [Wiring a new segment into the build](#10-wiring-a-new-segment-into-the-build)
11. [Privileges, WOW64 and the registry](#11-privileges-wow64-and-the-registry)
12. [Messages and debugging](#12-messages-and-debugging)
13. [NSIS pitfalls that have bitten this codebase](#13-nsis-pitfalls-that-have-bitten-this-codebase)
14. [Testing](#14-testing)
15. [Worked example: UserEnvironment](#15-worked-example-userenvironment)
16. [Template](#16-template)
17. [Review checklist](#17-review-checklist)
---
 
## 1. What a segment is
 
A segment is one `.nsh` file in `Other/Source/segments/`. Each segment owns one feature and contributes code to one or more points of the launcher's lifecycle (the *hooks*).
 
There are two kinds:
 
| Kind | Examples | Changes the system? | Journaled? |
|---|---|---|---|
| **PAL-inherited** | `Environment`, `FilesMove`, `RegistryKeys`, `RunLocally`, `Language` | Moves the app's own files and registry keys in and out of the portable `Data` folder | No: they keep PAL's own backup/restore behaviour |
| **PAC-MAN integration** | `Hosts`, `Services`, `RegDLL`, `Fonts`, `Symlinks`, `Associations`, `Firewall`, `Tasks`, `Drivers`, `Runtime` | Yes: they change Windows itself (hosts file, services, COM registrations, firewall, driver store) | **Yes**: every change goes through the rollback journal |
 
This guide is mostly about the second kind. A new segment that changes anything outside the app's own folders **must** use the journal. The sections on anatomy, dispatch, configuration and wiring apply to both kinds.
 
---
 
## 2. Anatomy of a segment file
 
```nsis
;=#
;
; PORTABLEAPPS COMPILER
; Developed by daemon.devin (daemon.devin@gmail.com)
;
; For support, visit the GitHub project:
; https://github.com/daemondevin/pac-man
;
; SEGMENT
;   Example.nsh
;   One line saying what the segment does.
;
; USAGE
;   [Activate]
;   Example=true
;
;   [Example1]
;   Key=value          what each key means, its default and its values
;
; HOW IT IS UNDONE
;   Which journal entries are recorded and what their undo does.
;
 
!ifdef SEGMENTS_EXAMPLE              ; 1. feature-flag guard around everything
 
!define EXAMPLE_SOMETHING `...`      ; 2. defines, prefixed with the segment name
 
Var ExampleName                      ; 3. variables, prefixed with the segment name
 
Function Example_DoOne               ; 4. helper functions, prefixed with the segment name
	; ...
FunctionEnd
 
${SegmentFile}                       ; 5. creates the ${SegmentXxx} hook openers for this file
 
${SegmentPrePrimary}                 ; 6. hooks: macro bodies, closed with !macroend
	; apply
!macroend
 
${SegmentPostPrimary}
	; undo: ${Journal::Rollback} Example
!macroend
 
!endif ; SEGMENTS_EXAMPLE
```
 
Points that matter:
 
- **The header is the documentation.** The `USAGE` and `HOW IT IS UNDONE` blocks are what other people read first; keep them exact. The README section for the segment is written from them (§10).
- **Wrap the whole file in the flag guard.** All segments are compiled in by a wildcard include (`!include Segments\*.nsh`), so the guard is what keeps a disabled segment out of the build entirely.
- **Functions go before `${SegmentFile}`, never inside a hook.** A hook is a *macro body*. It gets pasted into the middle of a lifecycle `Function`, and NSIS does not allow a `Function` inside a function.
- **Name everything with the segment's prefix** (`Example_`, `$Example...`, `EXAMPLE_`). Every segment shares one global namespace, and NSIS names are not case-sensitive in practice (§13).
- **One file, one feature.** If two features need the same helper, put it in `Journal.nsh` (for undo logic) or a shared header, not in one segment that the other reaches into.
---
 
## 3. How hooks are compiled and dispatched
 
### `${SegmentFile}` and the hook openers
 
`Segments.nsh` defines:
 
```nsis
!macro _CreateSegmentDef _TYPE
	!define Segment${_TYPE} "!macro ${__FILE__}_${_TYPE}"
!macroend
```
 
`${SegmentFile}` runs that for every hook name. So inside `Hosts.nsh`, `${SegmentPrePrimary}` expands to `!macro Hosts.nsh_PrePrimary`. Your hook is an ordinary NSIS macro named `<FileName>.nsh_<Hook>`; that's why every hook ends with `!macroend`.
 
Available hooks, in the order they run:
 
`.onInit`, `Init`, `Pre`, `PrePrimary` / `PreSecondary`, `PreExec`, `PreExecPrimary` / `PreExecSecondary`, `PostExecPrimary` / `PostExecSecondary`, `PostExec`, `PostPrimary` / `PostSecondary`, `Post`, `Unload`.
 
### Running a hook
 
A lifecycle function runs a segment's hook in one of two ways:
 
| Call | Behaviour when the hook doesn't exist | Use for |
|---|---|---|
| `${RunSegment} Name` | Compile-time `!warning` ("was called but does not exist") | PAL-inherited segments that are always compiled in |
| `${RunIfEnabled} FLAG Name` | Skipped silently; also skipped when `FLAG` isn't defined | PAC-MAN segments behind a feature flag |
 
`${RunIfEnabled}` is defined in `PortableAppsCompiler.nsi`:
 
```nsis
!macro _RunIfEnabled _FLAG _SEG
	!ifdef ${_FLAG}
		!ifmacrodef ${_SEG}.nsh_${__FUNCTION__}
			${RunSegment} ${_SEG}
		!endif
	!endif
!macroend
```
 
`${__FUNCTION__}` is the lifecycle function doing the calling, so the same `${RunIfEnabled} SEGMENTS_HOSTS Hosts` line runs `Hosts.nsh_PrePrimary` from `PrePrimary` and `Hosts.nsh_PostPrimary` from `PostPrimary`.
 
### The PAC-MAN apply and cleanup lists
 
PAC-MAN segments aren't listed one by one in each lifecycle function. They are listed once, in order, in two macros in `PortableAppsCompiler.nsi`:
 
```nsis
!macro _PacSegmentsApply          ; README apply order
	${RunIfEnabled} SEGMENTS_RUNTIME       Runtime
	${RunIfEnabled} SEGMENTS_REGDLL        RegDLL
	${RunIfEnabled} SEGMENTS_DIRECTX       DirectX
	${RunIfEnabled} SEGMENTS_FONTS         Fonts
	${RunIfEnabled} SEGMENTS_SYMLINKS      Symlinks
	${RunIfEnabled} SEGMENTS_ASSOCIATIONS  Associations
	${RunIfEnabled} SEGMENTS_FIREWALL      Firewall
	${RunIfEnabled} SEGMENTS_HOSTS         Hosts
	${RunIfEnabled} SEGMENTS_DRIVERS       Drivers
	${RunIfEnabled} SEGMENTS_SERVICES      Services
	${RunIfEnabled} SEGMENTS_TASKS         Tasks
!macroend
; _PacSegmentsCleanup is the exact reverse
```
 
| Lifecycle function | Inserts | So it runs your |
|---|---|---|
| `Pre` (primary only) | `${PacSegmentsApply}` | `Pre` hook |
| `PrePrimary` | `${PacSegmentsApply}` | `PrePrimary` hook |
| `PostPrimary` | `${PacSegmentsCleanup}` | `PostPrimary` hook |
| `Post` (primary only) | `${PacSegmentsCleanup}` | `Post` hook |
| `Unload` (primary only) | `${PacSegmentsCleanup}` | `Unload` hook |
 
Every journaled segment so far applies in `PrePrimary` and rolls back in `PostPrimary`. Do the same unless you have a reason not to (§4).
 
For a hook outside those five functions (for example an `Init` check, like Runtime), add a `${RunIfEnabled}` line to that lifecycle function yourself.
 
### Custom.nsh can switch your hooks off
 
`Custom.nsh` (in a package's `App\AppInfo\Launcher\`) is included **after** all segments, and can call:
 
```nsis
${DisableHook} Example PrePrimary     ; one hook
${DisableSegment} Example             ; every hook
```
 
When that happens, `${RunSegment}` prints an `!echo` and skips the hook. A segment whose apply hook is disabled but whose rollback hook still runs is fine, as long as rollback only works through the journal. That's one more reason never to clean up by re-reading the configuration.
 
---
 
## 4. The launch lifecycle
 
The main `Section` in `PortableAppsCompiler.nsi`, simplified:
 
```
.onInit                     $Admin and $Bit are set here
Init                        PAL variables, instance detection, Runtime/Java/DotNet checks
  "Starting"/"Stopping" mutex checks
Journal::Recover            primary instance only: roll back a previous crashed session
if no PAL crash marker (RUNTIME ini) or this is a second instance:
    Journal::Begin          primary only
    Pre, then PrePrimary | PreSecondary
    PreExec, then PreExecPrimary | PreExecSecondary
    Execute                 run the app (and wait, unless WaitForProgram=false)
    PostExecPrimary | PostExecSecondary, then PostExec      (skipped when WaitForProgram=false)
else:
    "did not close properly" notice, nothing is applied
PostPrimary | PostSecondary, then Post                      (skipped when WaitForProgram=false)
Unload                      safety net: Journal_RollbackAll + Journal::End
```
 
Facts to design around:
 
- **Apply in `PrePrimary`, undo in `PostPrimary`.** Only the primary instance owns system changes. A second launch while the app is running (`PreSecondary`, `PostSecondary`) must be a no-op for your segment.
- **`${PrimaryInstance}` is only reliable after InstanceManagement's `Init` hook.** `$SecondaryLaunch` starts out empty and is set late in `Init`. Every `Init` hook that runs before InstanceManagement (Language, Environment, Custom, Core, PathChecks, DriveLetter, DirectoryMoving, Variables, Runtime, Java, Ghostscript, DotNet) sees every launch as primary. If an `Init` check must not repeat on a second launch, run it after InstanceManagement, or in `Pre`.
- **`Init` is the place to refuse to start.** Nothing has been changed yet, so `MessageBox` plus `Quit` is clean there (Runtime, Java and DotNet do this). From `Pre` onwards, `Quit` skips the cleanup hooks; anything already applied is only undone by the next launch's recovery.
- **After a crash, the next launch only cleans up.** If PAL's runtime marker file exists, the launcher recovers, shows PAL's crash notice, skips `Pre` through `PostExec`, and exits. The launch after that runs the app normally.
- **`WaitForProgram=false` keeps your changes alive.** The launcher exits while the app runs, so `PostExec`, `Post` and `PostPrimary` don't run, and `Unload` marks the journal session `detached` instead of rolling back. The next launch's recovery rolls it back silently. You don't need to do anything for this, as long as cleanup only goes through the journal.
- **Unload is the safety net.** Even if your `PostPrimary` hook doesn't run (or a package disabled it), `Unload` calls `Journal_RollbackAll`, which rolls back every segment in recovery order.
---
 
## 5. The rules
 
These are the design principles turned into code rules. Every PAC-MAN segment follows them; review new segments against them.
 
1. **Journal before you mutate.** Call `${Journal::Record}` *before* the change it guards. If the launcher dies between the two, the undo runs on something that never happened, which is why every undo must be idempotent. Recording after the change can lose the undo forever.
2. **Clean up with `${Journal::Rollback} <Segment>` and nothing else.** Don't re-read the configuration on exit to work out what to remove. The configuration may have changed, a hook may be disabled, and crash recovery has no configuration context at all. The normal path and the recovery path must be the same code.
3. **Never infer state; record it.** Store exactly what's needed to undo: the previous registry value *and its type*, the backup file's path, the task's exported XML. Don't guess later.
4. **Never delete what you didn't create.**
   - Name what you create so you can recognize it: hosts lines tagged `# [pac-man:<AppID>]`, firewall rules named `<Name> [pac-man:<AppID>]`, backups named `<Target>.BackupBy<AppID>`.
   - Check what exists *before launch* and leave pre-existing things alone (Tasks' `[TaskCleanup]`, Drivers' already-staged packages, Associations' skip mode).
   - Remove a link only when it's provably yours (Symlinks' reparse-point and same-file checks); remove a parent key or folder only while it's empty (`REGEMPTY`, `DIR`).
5. **Fail closed.** If you need admin rights and don't have them, change nothing and show **one** warning per segment (not one per item). Never escalate silently.
6. **User scope first.** Prefer `HKCU` and per-user locations. Use machine scope only when the feature needs it, and only with admin rights.
7. **Don't parse localized output.** `netsh`, `sc`, `pnputil` and `schtasks` print messages in the system language. Use exit codes, and better still, check the resulting state (Drivers looks in the driver store for the package instead of trusting `pnputil`'s exit code).
8. **Don't trust exit codes when you can check state.** When the same exit code means two things (`netsh` returns 1 for "no such rule" and for "access denied"), check the state or mark the undo admin-only.
9. **Validate, report, skip.** An invalid section gets `${InvalidValueError}` and is skipped. Never `Quit` from `Pre` or later because of a bad key.
10. **Let the user opt out** of anything that changes their system, with a key in their `<AppID>.ini` (see Symlinks and Associations).
11. **Undo must not need the portable drive.** Recovery can run from another drive letter, or after the drive has gone. Everything an undo needs goes in the journal entry or the journal store (Drivers keeps a copy of the INF there).
---
 
## 6. The rollback journal
 
### Where it lives
 
| Location | Contents |
|---|---|
| `HKCU\Software\pac-man\Journal\<AppID>` | Session values: `State` (`active`, `incomplete`, `detached`), `PID`, `Launcher`, `Version` |
| `HKCU\Software\pac-man\Journal\<AppID>\<Segment>` | `Count`, then `n.Op`, `n.A`, `n.B`, `n.C`, `n.D` for each entry (1 = oldest) |
| `%LOCALAPPDATA%\pac-man\Journal\<AppID>\<Segment>\` | Backup files the entries point to |
 
- `<Segment>` is the name you pass to the macros. Use the segment's file name (`Hosts`, `Firewall`), because the recovery order list uses that name.
- `Count` is written last, so a half-written entry is never counted.
- When a segment's rollback completes, its registry key and its store folder `...\Journal\<AppID>\<Segment>\` are deleted. **Put your backups in that folder** (`${Journal::BackupFile}` and `${Journal::RegKey}` already do) and they are cleaned up for you.
### Rollback semantics
 
`${Journal::Rollback} Seg` walks the segment's entries **newest first**:
 
- An entry is removed only after its undo succeeded.
- The first failure stops that segment's rollback, which keeps undo ordering intact. The session is then marked `incomplete`, and the remaining entries are retried on the next launch.
`Journal_RollbackAll` (used by `Unload` and recovery) runs segments in `JOURNAL_RECOVERY_ORDER` (the apply order, reversed), then any segment not in the list, in registry order.
 
### The API
 
All in `Other/Source/Journal.nsh`.
 
| Macro | Purpose |
|---|---|
| `${Journal::Record} Seg Op A B C D` | Append an undo entry. Call it **before** the mutation. Empty arguments are `""`. The new index is left in `$_JIdx`. |
| `${Journal::Discard} Seg` | Drop the newest entry without undoing it. Only for when the mutation it guarded **definitely did not happen** (the create command failed and the state check confirms nothing changed). |
| `${Journal::Rollback} Seg` | Undo the segment's entries, newest first. |
| `${Journal::HasEntries} Seg $var` | Live entry count (0 when none). Use it to skip rollback work and side effects like broadcasts. |
| `${Journal::BackupFile} Seg Path $var` | Copy a file into the segment's store folder; `$var` is the copy's path, or `""` if the file doesn't exist. Records nothing by itself. |
| `${Journal::RegKey} Seg Root Subkey $var` | Journal a registry key you're about to create or replace (HKCU or HKLM). An existing key is exported with `reg.exe` and recorded as `REGKEY` with that backup, and `$var` is `existed`. A missing key gets `REGEMPTY` for each missing parent plus `REGKEY` for itself, and `$var` is `new`. If the export fails, nothing is recorded and `$var` is `""`. |
| `${Journal::RegKeyExists} Root Subkey $var` | 1 or 0. Root is HKCU, HKLM or HKCR (the merged view). |
| `${Journal::FindStagedInf} Inf $var` | The `oemNN.inf` in the driver store with the same content as `Inf`, or `""`. |
| `${Journal::PnPUtil} $var` | The `pnputil.exe` to run (64-bit under WOW64). |
| `${Journal::PEBitness} Path $var` | 32 or 64 from a PE header (0 if unknown). |
| `${Journal::RegSvr32} Bits $var` | The `regsvr32.exe` matching a 32- or 64-bit server. |
| `${Journal::ComUserCall} Path Proc $var` | Call `DllRegisterServer`/`DllUnregisterServer` in-process with HKCR and HKLM redirected to HKCU. |
| `${Journal::Begin}`, `${Journal::End}`, `${Journal::Recover}` | Session handling. The lifecycle calls these; segments don't. |
 
### Undo operations
 
Every op must be safe to run twice, and safe to run when the mutation never happened.
 
| Op | A, B, C, D | Undo | Use it for |
|---|---|---|---|
| `REGKEY` | root, subkey, `.reg` backup or `""`, view (`32`/`64`/`""`) | Delete the key, re-import the backup if one was taken | A key you create (no backup) or replace (with backup). Easiest via `${Journal::RegKey}`. |
| `REGEMPTY` | root, subkey | Delete the key only if it has no subkeys and no values | Parent keys you create on the way to a new key |
| `REGVALUE` | root, subkey, value name, previous value | Restore `STR:`/`EXP:`/`DWORD:` data, or delete the value if the previous value is `""` | One value in a key that already exists |
| `FILE` | path, backup or `""` | Delete the file, move the backup back | A file you create or replace |
| `DIR` | path, backup or `""`, `recursive` | Remove the folder (never through a junction), restore the backup | A folder you create |
| `LINK` | link path, backup or `""`, link source | Remove the link only if it's provably yours, then restore the backup | Junctions, symlinks, hard links |
| `CMD` | command line, accepted exit codes (default `0`), `admin` or `""` | Run the command; succeed only on an accepted exit code. With `admin`, keep the entry when not elevated. | Anything with a delete/remove command (`sc delete`, `netsh ... delete rule`) |
| `FONT` | font file, `AddFontResourceEx` flags | `RemoveFontResourceEx` + `WM_FONTCHANGE` | Fonts loaded for the session |
| `STRIPLINES` | text file, marker | Remove every line containing the marker | Tagged lines in a shared text file |
| `SVCSTOP` | service name, timeout | Stop and wait for `STOPPED` | Before deleting or reconfiguring a service |
| `COMDLL` | server, scope, bitness, CLSID | Unregister (in-process for user scope) unless the CLSID is already gone | COM servers |
| `TYPELIB` | type library, scope | Unregister if still registered | Type libraries |
| `TASK` | task name, XML backup or `""`, `admin` or `""` | Delete if present, re-create the exported original | Scheduled tasks |
| `DRIVER` | copy of the package's INF | Find the matching `oemNN.inf` and `pnputil /delete-driver /uninstall /force` | Driver packages |
 
Undo of anything under `HKLM`, and of `DRIVER`, needs admin rights. Without them the entry is kept (not dropped) and retried later. Mark your own `CMD` and `TASK` entries `admin` when the undo would fail unelevated in a way the exit code can't show.
 
---
 
## 7. Journaling patterns
 
### Create something new
 
Record the undo, mutate, and discard the entry if the mutation didn't happen. From `Firewall.nsh`:
 
```nsis
${Journal::Record} Firewall CMD `${FW_NETSH} delete rule name="$3"` "0,1" admin ""
nsExec::ExecToStack `${FW_NETSH} add rule name="$3" dir=$0 $FWArgs`
Pop $1
Pop $0
${If} $1 != 0
	${Journal::Discard} Firewall        ; nothing was added
${EndIf}
```
 
Only discard when you're sure nothing changed. If in doubt, keep the entry: an idempotent undo of something that doesn't exist does no harm.
 
### Replace something that exists
 
Back it up, record an entry that puts the backup back, then replace. Registry keys (`Associations.nsh`):
 
```nsis
${Journal::RegKey} Associations HKCU `Software\Classes\$AssocKey` $0
${If} $0 == existed
	DeleteRegKey HKCU `Software\Classes\$AssocKey`
	; write the new key
${EndIf}
```
 
Single values: read the previous value **with its real type** and record `REGVALUE` (see §15 for a type-exact reader). Files: `${Journal::BackupFile}`, then a `FILE` entry pointing at the backup.
 
### Several steps that must stay consistent
 
Either record one entry per step in order (rollback runs them newest first), or use one entry whose undo is safe at every point in between. Symlinks records a single `LINK` entry *before* renaming the original out of the way, and its undo handles every state: rename not done yet, rename done but no link, link created.
 
### Parents you create on the way
 
Record parents top-down *before* the child, using undo ops that only remove empty things (`REGEMPTY`, `DIR`). Newest-first rollback then removes the child first and the parents only if nothing else moved in meanwhile. `${Journal::RegKey}` does this for registry keys; `Symlinks_MakeParents` does it for folders.
 
### Things the app creates
 
When the app itself creates something you want gone afterwards, check before launch and journal only what doesn't exist yet (`[TaskCleanup]` in `Tasks.nsh`). Something that already existed belongs to someone else.
 
### Rollback hook
 
Almost always this:
 
```nsis
${SegmentPostPrimary}
	${Journal::HasEntries} Example $R0
	${If} $R0 > 0
		${Journal::Rollback} Example
		; side effects that should follow an undo (broadcasts, flushdns)
	${EndIf}
!macroend
```
 
Don't put per-item cleanup here. If crash recovery wouldn't do it, the normal path mustn't either.
 
---
 
## 8. Adding a new undo operation
 
Add an op when none of the existing ones can undo your change exactly. Steps:
 
1. **Document it** in the "Undo operations" block at the top of `Journal.nsh` (arguments and behaviour).
2. **Add a `${Case}`** to `Function Journal_UndoEntry`. The entry's fields are in `$_JOp`, `$_JA` to `$_JD`. Set `$_JOk false` on failure; leave it `true` on success. You may use `$0`, `$1` and `$2` (they're saved); any other register you touch must be saved and restored.
3. **Make it idempotent.** Running it twice, or on something that never happened, must succeed and change nothing. The `TASK` op is a good model: a missing backup file means "already restored", so it does nothing.
4. **Make it work with no context.** It may run during crash recovery: from another drive letter, before your segment's variables exist, after the portable drive is gone. Only use what's in the entry, the journal store, and system paths.
5. **Make it work with file-system redirection on or off** (§11). Recovery runs with redirection on; normal cleanup may run with it off.
6. **Check privileges.** If it needs admin, check `$Admin` first and fail (keep the entry) without it.
7. **No UI.** Undo runs during recovery and in `Unload`; it must never prompt.
8. **Add it to the README's undo-operations table.**
---
 
## 9. Reading configuration
 
### Where settings live
 
| File | Macro | Typical use |
|---|---|---|
| `App\AppInfo\Launcher\<AppID>.ini` (`${LAUNCHER}`) | `${ReadLauncherConfig} $v Section Key`, `${ReadLauncherConfigWithDefault} $v Section Key Default` | The segment's own sections (`[Example1]`) |
| `App\AppInfo\appinfo.ini` (`${INFOINI}`) | `${ReadAppInfoConfig} $v Section Key` | Package metadata, `[Dependencies]` |
| `<AppID>.ini` next to the launcher (`${CONFIG}`, section `[<AppID>]`) | `${ReadUserConfig} $v Key`, `${ReadUserConfigWithDefault} $v Key Default` | User opt-outs (`Symlinks=false`) |
| `Data\settings\<AppID>Settings.ini` (`${SETINI}`) | `${ReadSettings}`, `${WriteSettings}` | State that persists between launches |
| Runtime data (`${RUNTIME}`, `${RUNTIME2}`) | `${ReadRuntimeData}`, `${WriteRuntimeData}` | PAL's per-session state. **Don't** use it to remember what to undo; that's the journal's job. |
 
### Numbered sections
 
Every multi-item segment uses `[ThingN]` sections, read until the first missing one:
 
```nsis
StrCpy $R0 1
${Do}
	ClearErrors
	${ReadLauncherConfig} $0 Example$R0 Name
	${IfThen} ${Errors} ${|} ${ExitDo} ${|}
	; validate, then apply this item
	IntOp $R0 $R0 + 1
${Loop}
```
 
- `ReadINIStr` sets the error flag when the key is missing, so call `ClearErrors` first, and use `${Errors}` to tell "missing" from "empty".
- Read the loop key with the same name the docs call required. If one section type has two possible required keys (Firewall's `Name` or `BlockAll`), check both before stopping.
### Values
 
- **Expand variables** with `ExpandEnvStrings $v $v`. `%PAL:AppDir%`, `%PAL:DataDir%` and friends are real environment variables at this point (`Variables.nsh` sets them in `Init`). `${ParseLocations}` does the same thing, but it's defined *after* the segments are included, so it only works inside hooks, not inside your `Function`s.
- **Windows strips one pair of outer quotes** from INI values. `Cmd="C:\App\app.exe" "%1"` arrives as `C:\App\app.exe" "%1`. For command lines, see `Assoc_FixQuotes` in `Associations.nsh`; for single paths, strip a leading and trailing quote yourself (`FW_Read` in `Firewall.nsh`).
- **Booleans:** compare with `== true` / `== false` and treat anything else as the default. `[Activate]` keys are on unless the value is `false`.
- **Case:** `==` is case-insensitive already. Normalize with `${NewStrCase} $v $v L` before `${Select}` or before storing values.
- **Lists:** split comma lists with a small loop (see `Assoc_PopItem`). Don't depend on `WordFind`'s error behaviour for "no delimiter".
### Conventions for keys
 
Reuse these names and meanings so packages read the same everywhere:
 
| Key | Meaning |
|---|---|
| `IfExists` | `skip` (default): leave an existing thing alone. `replace`: back it up, replace it, restore it on exit. Accept `backup` as an alias for `replace`. |
| `Required` | `true`: show a warning when this item can't be applied |
| `Enabled` | `true`/`false` for things that can exist disabled |
| `Name` | The item's display name; tag it with `[pac-man:<AppID>]` where the target allows |
| `Architecture` | `x86`, `x64`, `any`: skip the section on Windows of the other bitness |
 
### Validation
 
Validate everything before mutating anything for that item. On a bad value:
 
```nsis
${InvalidValueError} [Example$R0]:Mode $0     ; shows "ERROR: Invalid value '...' for [Example1]:Mode."
; then skip this item, continue with the next
```
 
---
 
## 10. Wiring a new segment into the build
 
A feature flag has to be spelled **identically** at every step. Use `SEGMENTS_<NAME>` everywhere.
 
### 1. The segment file
 
`Other/Source/segments/Example.nsh`, guarded by `!ifdef SEGMENTS_EXAMPLE` (§2). It's picked up automatically by `!include Segments\*.nsh`.
 
### 2. LauncherCompiler.nsi: the `[Activate]` key
 
Next to the other `[Activate]` reads (search for `"Activate" "Hosts"`):
 
```nsis
ClearErrors
${ReadLauncherConfig} $0 "Activate" "Example"
${IfNot} ${Errors}
${AndIf} $0 != false
	${WriteGlobalDefines} "SEGMENTS_EXAMPLE" "" ""
${EndIf}
```
 
This writes `!define SEGMENTS_EXAMPLE` into the generated `GlobalDefines.nsh`, which `LauncherCompiler.nsi` passes to makensis with `/DPACMAN`.
 
### 3. GlobalCLDefines.nsh (optional): manual builds
 
Only used when someone runs makensis on `PortableAppsCompiler.nsi` by hand (no `PACMAN` define). If you want that path to work:
 
```nsis
!searchparse /ignorecase /noerrors /file "${LAUNCHERINI}" `Example=` SEGMENTS_EXAMPLE
; ...
!if "${SEGMENTS_EXAMPLE}" == true
	!define /REDEF SEGMENTS_EXAMPLE
!else
	!ifdef SEGMENTS_EXAMPLE
		!undef SEGMENTS_EXAMPLE
	!endif
!endif
```
 
`!searchparse` matches `Example=` anywhere in the file, not only in `[Activate]`, so pick a key name that no section uses.
 
### 4. FeatureFlags.nsh: aliases and dependencies
 
Only needed if older packages use another name, or the feature depends on another:
 
```nsis
${FF_Canonical} SEGMENTS_EXAMPLE   OLD_EXAMPLE_NAME   ; old name turns the feature on
${FF_Alias}     SEGMENTS_EXAMPLE   OLD_EXAMPLE_NAME   ; code that tests the old name still works
 
!ifdef SEGMENTS_EXAMPLE                               ; dependency
	!ifndef SEGMENTS_REGISTRY
		!define SEGMENTS_REGISTRY
	!endif
!endif
```
 
Add the canonical name to the list in the file's header comment.
 
### 5. PortableAppsCompiler.nsi: when it runs
 
Add the segment to **both** lists, at mirrored positions. Apply order is "providers before consumers": a segment whose changes other segments rely on goes earlier.
 
```nsis
!macro _PacSegmentsApply
	...
	${RunIfEnabled} SEGMENTS_FONTS         Fonts
	${RunIfEnabled} SEGMENTS_EXAMPLE       Example
	${RunIfEnabled} SEGMENTS_SYMLINKS      Symlinks
	...
!macroend
!macro _PacSegmentsCleanup
	...
	${RunIfEnabled} SEGMENTS_SYMLINKS      Symlinks
	${RunIfEnabled} SEGMENTS_EXAMPLE       Example
	${RunIfEnabled} SEGMENTS_FONTS         Fonts
	...
!macroend
```
 
For hooks in other lifecycle functions (an `Init` check, for example), add a `${RunIfEnabled} SEGMENTS_EXAMPLE Example` line to that function.
 
If the segment needs a third-party plugin, add the plugin-directory block near the other ones in the `INCLUDES/PLUGINS` section:
 
```nsis
!ifdef SEGMENTS_EXAMPLE
	!ifndef PLUGINSDIR
		!define PLUGINSDIR
		!AddPluginDir Plugins
	!endif
!endif
```
 
The launcher is a **32-bit** process: it can only load x86-unicode plugins. 64-bit plugin DLLs are useless here.
 
### 6. Journal.nsh: recovery order
 
Add the journal segment name to `JOURNAL_RECOVERY_ORDER` at the position that mirrors the cleanup list:
 
```nsis
!define JOURNAL_RECOVERY_ORDER `Tasks Services Drivers Hosts Firewall Associations Symlinks Example Fonts RegDLL Runtime`
```
 
Segments missing from the list are still recovered, but after all listed ones and in registry order. That's only correct if nothing depends on them.
 
### 7. README.md
 
- **`[Activate]` list:** add `Example=true`.
- **Feature section:** describe the keys, defaults, privileges and how it's undone; copy from the file header.
- **Implementation status table:** add a row saying what was tested and how.
- **Apply order:** if the order list changed, update it.
- **Undo operations table:** add any new op (§8).
### 8. Language strings (if you add `$(...)` messages)
 
Add the key to **every** file `Languages.nsh` loads, at least with the English text. A key missing from a language shows an empty dialog (this is happening today with `LauncherNoDotNet`). Plain-English `MessageBox` text, as the PAC-MAN segments use, avoids this entirely.
 
---
 
## 11. Privileges, WOW64 and the registry
 
### Admin rights
 
- `$Admin` is `true` when the launcher runs elevated (set in `.onInit`). `RunAsAdmin` (`[Launch]:RunAsAdmin=try|prompt|force`) controls elevation; your segment should only *check*.
- Check once, before the loop, and warn once:
```nsis
${If} $Admin != true
	${If} $ExampleWarned == ""
		StrCpy $ExampleWarned true
		MessageBox MB_OK|MB_ICONEXCLAMATION|MB_TOPMOST \
			"${PORTABLEAPPNAME} needs administrator rights to ...$\r$\nNothing was changed."
	${EndIf}
	${ExitDo}
${EndIf}
```
 
- Anything you can't remove without admin, don't create without admin. Mark such undo entries admin-only (HKLM ops and `DRIVER` check automatically; `CMD` and `TASK` take `admin`).
### WOW64: the launcher is 32-bit
 
- **File-system redirection.** On 64-bit Windows, `$SYSDIR` (`C:\Windows\System32`) is silently redirected to `SysWOW64` for a 32-bit process. Lifecycle functions only disable redirection when the package defines `SYSTEMWIDE_DISABLEREDIR`, and crash recovery runs after `Init` has switched it back on. **Your apply code and your undo code must work either way.**
  - Tools that exist in both folders (`reg.exe`, `sc.exe`, `netsh.exe`, `schtasks.exe`, `cmd.exe`, `regsvr32.exe`) are fine from `$SYSDIR`.
  - Tools that only exist in the 64-bit folder (`pnputil.exe`): use `$WINDIR\Sysnative\tool.exe` when it exists (redirection on), else `$WINDIR\System32\tool.exe` (redirection off). See `${Journal::PnPUtil}`.
  - 64-bit-only DLL checks (Runtime's VC++ detection) need the same Sysnative/System32 choice.
- **Program Files.** `$PROGRAMFILES32` and `$PROGRAMFILES64` are explicit; `$PROGRAMFILES` is the 32-bit one in a 32-bit process.
- **Registry views.** `HKLM\SOFTWARE` is also redirected (to `WOW6432Node`) unless you `SetRegView 64`. Always pair `SetRegView 32|64` with `SetRegView lastused`, and record the view in `REGKEY`'s fourth argument so the undo uses the same one. `HKCU\Software\Classes` and `HKCU\Environment` aren't split.
- **`HKCR` is a merged view** of `HKCU\Software\Classes` over `HKLM\Software\Classes`. Read `HKCR` to see what Windows sees; write to `HKCU\Software\Classes` (user scope) or `HKLM\Software\Classes` (machine scope), never to `HKCR`.
---
 
## 12. Messages and debugging
 
- **Messages.** Use `MB_TOPMOST` (the launcher has no window, so a dialog can otherwise end up behind other windows). Say what wasn't done and why. One warning per segment, not per item.
- **`${DebugMsg} "text"`** logs to the debug output when debugging is on; it compiles to nothing otherwise. Use it freely for skipped items and command output.
- **Turning debugging on for a package:** create `App\AppInfo\Launcher\Debug.nsh` with `!define DEBUG_ALL`, or `!define DEBUG_SEGMENT_PrePrimary` for one lifecycle function. `!define DEBUG_OUTPUT file` logs without message boxes. Remove the file before releasing.
- **`!define DEBUG_JOURNAL`** shows a message box for every `${Journal::Record}` with all its fields. It's the fastest way to check a new segment journals what you think it does.
- **Inspect the journal** while the app runs: `reg query HKCU\Software\pac-man\Journal /s`.
---
 
## 13. NSIS pitfalls that have bitten this codebase
 
| Pitfall | What happens | Do this |
|---|---|---|
| Variable names are matched by longest declared prefix | `$Bits` reads as `$Bit` followed by `s`; `$RtVer0` reads as `$RtVer` + `0`. Declaring a new variable later can change what existing code means. | Don't put identifier characters straight after a variable. Build such strings with an intermediate `StrCpy`. |
| Names are effectively case-insensitive | `$Admin` / `$admin`, `!define X` / `!define x` collide | Prefix everything with the segment name; never rely on case to separate names |
| LogicLib `${AndIf}` / `${OrIf}` have no precedence | `If A AndIf B OrIf C AndIf D` evaluates as `((A and B) or C) and D` | Split mixed conditions into nested `${If}`s, or normalize first (Associations' quote fix needed this) |
| `=`, `<`, `>` are integer comparisons | Non-numbers become 0, and `"4.5"` becomes 4 (the old DotNet check thought 4.5 ≤ 4.0) | Use `==` for strings and `${VersionCompare} a b $r` (0 equal, 1 a newer, 2 b newer) for versions |
| `ReadINIStr` / `ReadRegStr` signal "missing" only through the error flag | Stale errors from earlier code make a present key look missing | `ClearErrors` right before the read |
| `ReadRegStr` can't read `REG_DWORD` and can't tell `REG_SZ` from `REG_EXPAND_SZ` | Recording the previous value as text loses its type | Query the type (`RegGetValueW`, §15) or use `ReadRegDWORD` |
| Windows INI reading strips one pair of outer quotes | `"a.exe" "%1"` arrives as `a.exe" "%1` | §9 |
| Hooks are macros pasted into functions | `Function` inside a hook doesn't compile; labels in a hook can collide with other segments' labels | Put logic in prefixed `Function`s; use `${Do}`/`${If}` instead of labels in hooks |
| Registers are shared by every hook | `$0`–`$9` and `$R0`–`$R9` don't keep values between hooks, and functions you call may change them | Use `Var`s for anything that must survive; `Push`/`Pop` registers in your functions |
| `${Journal::Record}` overwrites `$_JSeg` and `$_JA`–`$_JD` | Passing values that live in those globals into another journal call corrupts them | Copy them to your own registers or `Var`s first |
| `nsExec::ExecToStack` pushes two values | Forgetting the second `Pop` misaligns the stack for everything after | Always `Pop` the exit code and the output |
| `!include` with a wildcard includes files in alphabetical order | Segment-to-segment dependencies at include time fail | Keep segments independent; shared code goes in headers included before `Segments.nsh` |
| `!searchparse` on a whole INI file | Matches the key text anywhere in the file | Use distinctive key names for build flags |
| UTF-16 source files | Grep and diff tools treat them as binary, so they're easy to miss in reviews | Save new sources as UTF-8 with CRLF (the repo's convention) |
 
---
 
## 14. Testing
 
### Compile matrix
 
Build the launcher with:
 
- no features;
- each feature alone;
- every feature together.
A segment that only compiles alongside another segment (because it uses a define or header something else pulls in) is a bug. Zero `6010` "function not referenced" warnings for your new functions is a good sign you didn't leave dead code.
 
Run each against a known starting state, and compare the state afterwards: export the registry key, hash the files, list the rules/tasks/drivers. "Looks right" isn't a test; a diff against the baseline is.
 
| Scenario | Expectation |
|---|---|
| Normal run | The app sees the change; afterwards the state equals the baseline; the journal key is gone |
| Crash (the launcher is killed while the app runs) | The journal stays `active` with exactly the entries you expect |
| Next launch after the crash | The recovery notice appears; the state equals the baseline; the journal is gone |
| Something already exists (skip and replace) | Skip: untouched. Replace: restored exactly, including type and attributes. |
| Someone else changes things during the session | Their changes survive your rollback (foreign keys, untagged rules, unrelated hosts lines) |
| An item fails to apply | No journal entry left for it; `Required=true` warns |
| Invalid configuration | `${InvalidValueError}` for that item, the others still apply |
| Not elevated | Nothing changed, one warning, no journal entries |
| User opt-out | Nothing changed, no journal entries |
| `WaitForProgram=false` | Changes stay while the app runs; journal `detached`; the next launch rolls back silently |
| Second launch while the app runs | Your segment does nothing |
 
### Simulating a crash
 
Have a test app kill its parent (the launcher) when you want a simulated `crash`. Any equivalent works, for example `taskkill /f /im <Launcher>.exe` from a script while the app runs.
 
### Windows checklist
 
On a disposable VM, with a snapshot:
 
- Each scenario above, on Windows 10 and 11, 64-bit.
- At least one run as a standard user (not elevated).
- At least one run with the package on a removable drive. Unplug it after a crash, then run recovery from another copy.
---
 
## 15. Worked example: UserEnvironment
 
A complete segment that sets persistent user environment variables (`HKCU\Environment`) for as long as the app runs. Some apps start helper processes through Explorer or a service, so those helpers never inherit the launcher's environment; a persistent variable reaches them.
 
It shows:
 
- validation and skip-on-error;
- `IfExists` handling;
- recording the previous value with its **real** registry type (rule 3);
- a broadcast after apply and after rollback;
- rollback through the journal only.
**Tested in Wine** with three variables:
 
1. New.
2. Already present as `REG_SZ`, with `IfExists=skip`.
3. Already present as `REG_EXPAND_SZ` (`%TEMP%\orig`), with `IfExists=replace`.
A crash left two journal entries: `""` for the new variable and `EXP:%TEMP%\orig` for the replaced one. Recovery and a normal run both left `HKCU\Environment` identical to the baseline, registry types included. The skipped variable was never touched.
 
### `Other/Source/segments/UserEnvironment.nsh`
 
```nsis
;=#
;
; PORTABLEAPPS COMPILER
; Developed by daemon.devin (daemon.devin@gmail.com)
;
; For support, visit the GitHub project:
; https://github.com/daemondevin/pac-man
;
; SEGMENT
;   UserEnvironment.nsh
;   Persistent user environment variables (HKCU\Environment) that exist only
;   while the app runs. For apps whose helper processes are started by
;   Explorer or a service and so never inherit the launcher's environment.
;
; USAGE
;   [Activate]
;   UserEnvironment=true
;
;   [UserEnvironment1]
;   Name=MYAPP_HOME
;   Value=%PAL:DataDir%\home
;   IfExists=skip
;
;   Name      Variable name. Required.
;   Value     Value. Supports %PAL:...% and environment variables, which are
;             expanded before writing.
;   IfExists  skip (default) leaves a variable the user already has alone;
;             replace overwrites it and puts the old value back on exit.
;
; HOW IT IS UNDONE
;   One REGVALUE entry per variable, recorded before the write, holding the
;   previous value with its real registry type (or "" when there was none).
;   WM_SETTINGCHANGE is broadcast after apply and after rollback.
;
 
!ifdef SEGMENTS_USERENV
 
!define USERENV_KEY `Environment`
!define /ifndef USERENV_WM_SETTINGCHANGE 0x001A
!define /ifndef USERENV_HWND_BROADCAST 0xFFFF
 
Var UserEnvName
Var UserEnvValue
Var UserEnvChanged
 
; Sets $UserEnvValue to the journal form of the current value of
; HKCU\Environment\$UserEnvName: "STR:..." or "EXP:..." from the value's
; actual type, or "" when the variable does not exist. Sets the error flag
; for a type the journal cannot restore.
Function UserEnv_ReadPrevious
	Push $0
	Push $1
	Push $2
	ClearErrors
	; RRF_RT_ANY | RRF_NOEXPAND: only ask for the type.
	System::Call `advapi32::RegGetValueW(p 0x80000001, w "${USERENV_KEY}", w "$UserEnvName", i 0x1000FFFF, *i .r1, p 0, p 0)i .r0`
	${If} $0 <> 0
		StrCpy $UserEnvValue ""
	${Else}
		ReadRegStr $2 HKCU `${USERENV_KEY}` $UserEnvName
		${If} $1 = 1
			StrCpy $UserEnvValue `STR:$2`
		${ElseIf} $1 = 2
			StrCpy $UserEnvValue `EXP:$2`
		${Else}
			SetErrors
		${EndIf}
	${EndIf}
	Pop $2
	Pop $1
	Pop $0
FunctionEnd
 
Function UserEnv_Broadcast
	SendMessage ${USERENV_HWND_BROADCAST} ${USERENV_WM_SETTINGCHANGE} 0 "STR:Environment" /TIMEOUT=2000
FunctionEnd
 
${SegmentFile}
 
${SegmentPrePrimary}
	StrCpy $UserEnvChanged false
	StrCpy $R0 1
	${Do}
		ClearErrors
		${ReadLauncherConfig} $UserEnvName UserEnvironment$R0 Name
		${IfThen} ${Errors} ${|} ${ExitDo} ${|}
		${If} $UserEnvName == ""
			${InvalidValueError} [UserEnvironment$R0]:Name "(empty)"
		${Else}
			${ReadLauncherConfigWithDefault} $R1 UserEnvironment$R0 IfExists skip
			Call UserEnv_ReadPrevious
			${If} ${Errors}
				${DebugMsg} "[UserEnvironment$R0] $UserEnvName has a type that can't be restored; skipped."
			${ElseIf} $UserEnvValue != ""
			${AndIf} $R1 != replace
				${DebugMsg} "[UserEnvironment$R0] $UserEnvName already exists; left alone."
			${Else}
				; Journal before mutation.
				${Journal::Record} UserEnvironment REGVALUE HKCU `${USERENV_KEY}` $UserEnvName $UserEnvValue
				${ReadLauncherConfig} $R2 UserEnvironment$R0 Value
				ExpandEnvStrings $R2 $R2
				WriteRegExpandStr HKCU `${USERENV_KEY}` $UserEnvName $R2
				StrCpy $UserEnvChanged true
			${EndIf}
		${EndIf}
		IntOp $R0 $R0 + 1
	${Loop}
	${If} $UserEnvChanged == true
		Call UserEnv_Broadcast
	${EndIf}
!macroend
 
${SegmentPostPrimary}
	${Journal::HasEntries} UserEnvironment $R0
	${If} $R0 > 0
		${Journal::Rollback} UserEnvironment
		Call UserEnv_Broadcast
	${EndIf}
!macroend
 
!endif ; SEGMENTS_USERENV
```
 
Notes on the choices:
 
- **Why `RegGetValueW`:** `ReadRegStr` returns the text of both `REG_SZ` and `REG_EXPAND_SZ` without saying which it was. Restoring a `REG_EXPAND_SZ` `PATH`-like variable as `REG_SZ` would silently break it. The type query costs one line and keeps rule 3.
- **Why skip unknown types:** the journal can restore `STR:`, `EXP:` and `DWORD:`. Rather than journal something it can't put back, the segment leaves that variable alone.
- **Why no admin check:** `HKCU` needs no elevation, and the rollback works unelevated too.
- **Where it runs:** user-scope configuration that the app reads, so it applies early (after Fonts) and is undone late.
### Wiring
 
`LauncherCompiler.nsi`:
 
```nsis
ClearErrors
${ReadLauncherConfig} $0 "Activate" "UserEnvironment"
${IfNot} ${Errors}
${AndIf} $0 != false
	${WriteGlobalDefines} "SEGMENTS_USERENV" "" ""
${EndIf}
```
 
`PortableAppsCompiler.nsi`:
 
```nsis
; in _PacSegmentsApply, after Fonts
	${RunIfEnabled} SEGMENTS_USERENV       UserEnvironment
; in _PacSegmentsCleanup, before Fonts
	${RunIfEnabled} SEGMENTS_USERENV       UserEnvironment
```
 
`Journal.nsh`:
 
```nsis
!define JOURNAL_RECOVERY_ORDER `Tasks Services Drivers Hosts Firewall Associations Symlinks UserEnvironment Fonts RegDLL Runtime`
```
 
Then the README (`[Activate]` list, a section built from the header, a status-table row) and, optionally, `GlobalCLDefines.nsh`.
 
---
 
## 16. Template
 
Copy, rename `Example`/`EXAMPLE`/`Ex` throughout, and delete what you don't need.
 
```nsis
;=#
;
; PORTABLEAPPS COMPILER
; Developed by daemon.devin (daemon.devin@gmail.com)
;
; For support, visit the GitHub project:
; https://github.com/daemondevin/pac-man
;
; SEGMENT
;   Example.nsh
;   What it changes and for how long.
;
; USAGE
;   [Activate]
;   Example=true
;
;   [Example1]
;   Name=...
;   IfExists=skip
;   Required=false
;
;   Name      ...
;   IfExists  skip (default) or replace.
;   Required  true to warn when the item cannot be applied.
;
;   The user can turn the segment off with Example=false in the
;   <AppID>.ini user configuration file.
;
; PRIVILEGES
;   Needs administrator rights; without them nothing is changed and one
;   warning is shown.
;
; HOW IT IS UNDONE
;   Which entries are recorded, in which order, and what each undo does.
;
 
!ifdef SEGMENTS_EXAMPLE
 
Var ExName
Var ExRequired
Var ExWarned
Var ExUserApproves
 
; Applies [Example$R0]. Validates first, journals, then mutates.
Function Ex_ApplyOne
	Push $0
	Push $1
 
	${ReadLauncherConfig} $ExName Example$R0 Name
	${If} $ExName == ""
		${InvalidValueError} [Example$R0]:Name "(empty)"
		Goto ex_done
	${EndIf}
	${ReadLauncherConfig} $ExRequired Example$R0 Required
	${ReadLauncherConfigWithDefault} $0 Example$R0 IfExists skip
	${NewStrCase} $0 $0 L
	${IfThen} $0 == backup ${|} StrCpy $0 replace ${|}
 
	; 1. Look at the current state.
	; 2. If it exists and $0 != replace: leave it alone, Goto ex_done.
	; 3. If replacing: back it up into the journal store.
	; 4. Journal before mutation:
	;    ${Journal::Record} Example <OP> <A> <B> <C> <D>
	; 5. Mutate.
	; 6. Check the resulting state. If nothing changed:
	;    ${Journal::Discard} Example
	;    ${If} $ExRequired == true
	;        MessageBox MB_OK|MB_ICONEXCLAMATION|MB_TOPMOST "Could not ..."
	;    ${EndIf}
 
	ex_done:
	Pop $1
	Pop $0
FunctionEnd
 
${SegmentFile}
 
${SegmentPrePrimary}
	${ReadUserConfigWithDefault} $ExUserApproves Example true
	${If} $ExUserApproves != false
		StrCpy $ExWarned ""
		StrCpy $R0 1
		${Do}
			ClearErrors
			${ReadLauncherConfig} $0 Example$R0 Name
			${IfThen} ${Errors} ${|} ${ExitDo} ${|}
			${If} $Admin != true
				${If} $ExWarned == ""
					StrCpy $ExWarned true
					MessageBox MB_OK|MB_ICONEXCLAMATION|MB_TOPMOST \
						"${PORTABLEAPPNAME} needs administrator rights to ...$\r$\nNothing was changed."
				${EndIf}
				${ExitDo}
			${EndIf}
			Call Ex_ApplyOne
			IntOp $R0 $R0 + 1
		${Loop}
	${EndIf}
!macroend
 
${SegmentPostPrimary}
	${Journal::HasEntries} Example $R0
	${If} $R0 > 0
		${Journal::Rollback} Example
	${EndIf}
!macroend
 
!endif ; SEGMENTS_EXAMPLE
```
 
`Goto` with a label inside a `Function` is fine: labels are local to a function. Inside a hook, avoid labels (§13).
 
---
 
## 17. Review checklist
 
**File**
 
- [ ] Header has SEGMENT, USAGE (every key with default and values), PRIVILEGES if any, and HOW IT IS UNDONE.
- [ ] Whole file inside `!ifdef SEGMENTS_<NAME>`.
- [ ] All `Var`s, `Function`s and `!define`s prefixed with the segment name.
- [ ] No `Function` or label inside a hook.
- [ ] UTF-8, CRLF, plain `;` comments.
**Behaviour**
 
- [ ] Applies in `PrePrimary`, rolls back in `PostPrimary` with `${Journal::Rollback}` only.
- [ ] Does nothing on a secondary launch.
- [ ] Every mutation preceded by `${Journal::Record}`.
- [ ] `${Journal::Discard}` only where the state check proves nothing changed.
- [ ] Previous state recorded exactly (type, attributes, backups in the journal store).
- [ ] Undo is idempotent and needs nothing but the entry and system paths.
- [ ] Never removes what it didn't create: names tagged, pre-existing items left alone, parents removed only when empty.
- [ ] Admin: checked once, fail closed, one warning; admin-only undo marked.
- [ ] No parsing of localized tool output; state checked rather than trusting ambiguous exit codes.
- [ ] Works with file-system redirection on and off; 64-bit-only tools via Sysnative/System32.
- [ ] Invalid items reported with `${InvalidValueError}` and skipped; never `Quit` after `Init`.
- [ ] User opt-out key in `<AppID>.ini` for anything that changes the system.
**Wiring**
 
- [ ] `[Activate]` key read in `LauncherCompiler.nsi`, writing exactly `SEGMENTS_<NAME>`.
- [ ] Added to `_PacSegmentsApply` and to `_PacSegmentsCleanup` at mirrored positions.
- [ ] Added to `JOURNAL_RECOVERY_ORDER` at the matching position.
- [ ] `FeatureFlags.nsh` aliases or dependencies, if any; `GlobalCLDefines.nsh` if manual builds should work.
- [ ] New undo op documented in `Journal.nsh` and in the README table.
- [ ] Language strings (if any) added to every loaded language file.
- [ ] README: `[Activate]` list, feature section, status-table row.
**Tests**
 
- [ ] Compiles alone, with nothing else, and with every flag on.
- [ ] Normal run, crash, and recovery each leave the system identical to the baseline (diffed, not eyeballed).
- [ ] Skip/replace, foreign changes during the session, failure path, invalid config, not elevated, user opt-out, `WaitForProgram=false`, second launch.
- [ ] Run on real Windows 10/11 (64-bit) before release, including unelevated.
 