# AX5000 drive not in EtherCAT OP: detect, refuse power-on, bounded recovery

Date: 2026-12-14. Status: **stage 1 implemented as planned here (D1-D5 as recommended), not compiled or run. Tests R5 and R7 are not
written (R5 follows from the branch order, R7 needs the 45 s delay). Stage 2 not started, gated on the
hand test (section 8).**
Repos and bases (read with `git show origin/develop:<path>`; the local checkouts differ and were not touched):
BROTLib `origin/develop` = `5dee3d2` (0.30.0 + #196), HalfBROT `818d74d` (0.17.3), MONETcommon `4fc20cd` (0.28.2 + #301),
MONETN `4e41215` (pins BROTLib 0.30.0, HalfBROT 0.17.3, MONETcommon 0.28.2), MONETS `00ec13e` (pins 0.30.0 / 0.17.1 / 0.28.2).
Line numbers are from these commits.
Main files: `MONETcommon/MONETcommon/FB_MonetTelescopeControl.TcPOU` (FBMTC), `HalfBROT/HalfBROT/POUs/FB_AxisControl.TcPOU`,
`HalfBROT/HalfBROT/DUTs/ST_AxisIn.TcDUT`, `MONETN/MONETN/MONETN.tsproj`, `MONETN/MONETNRuntime/POUs/MAIN.TcPOU`.
Related: HalfBROT `specs/plans/2026-10-12-drive-diagnostic-check.md` (#2, S-0-0390 check), MONETcommon#156 (`__ISVALIDREF`),
#300 (safety re-run after a PLC stop), #24 step 7 (safe states).

Legend: **[read]** seen in the code at the commits above, **[inferred]** follows from the code but not observed,
**[unverified]** from Beckhoff documentation or memory, to be checked in XAE/Infosys, **[unknown]** not answerable from the repos.

## 1. Incident and goal

MONET/N, 2026-12-14 10:02:26, after a TwinCAT activation: `Azimuth (AX5125)` failed PREOP -> SAFEOP, AL status 0x0012 (PREOP +
error flag), AL status code 0x0045, SoE emergency `c152`, and stayed in PREOP. Nothing reported it. `power=1` at 10:04 opened the
covers and then failed with NC errors 0x4466 / 0x4655 (invalid IO data, encoder working counter). A second TwinCAT restart
recovered it. Other activations that day were fine. (From the user; the logger entries are not in any repo, see step 0.)

Goal: the PLC (1) sees that an AX5000 drive is not in EtherCAT OP and says so clearly (ADS + MQTT log), (2) refuses `power=1` with
a readable reason while it is so, and (3, stage 2, only if the hand test says it works) brings a drive that never reached OP since
the PLC start up again: INIT then OP, at most 2 attempts, only with all axes disabled, nothing moving and no E-stop.

Non-goals: no write of TwinSAFE ErrAck/Restart/STO-reset signals; no NC axis reset or re-homing by the new code; no recovery of a
drive that drops out after it was in OP (report and refuse only); no change in manual mode (the pendant); IAG50cm unchanged.

## 2. Current behaviour (read)

- [read] No PLC code in BROTLib, HalfBROT, MONETcommon, MONETN or MONETS reads an EtherCAT slave state: `git grep` for
  `Tc2_EtherCAT|FB_EcSetSlaveState|FB_EcGetSlaveState|InfoData^State|AdsAddr` finds only `.tcdmdrv` drive-manager settings and the
  `WcState`/`DcOutputShift` NC links in `Mappings.xml`. None of the three `.plcproj` references `Tc2_EtherCAT` (BROTLib.plcproj
  references Tc2_Math/MC2/MC2_Drive/NC/Standard/System/Utilities, Tc3_IotBase/IotCommunicator; HalfBROT the Visu libs, Tc2_MC2,
  MC2_Drive, Standard, System, Utilities, Tc3_Module). The HalfBROT README claim of a `Tc2_EtherCAT` dependency was already found
  false in HalfBROT `specs/plans/2026-09-20-code-review.md`.
- [read] The only drive health signal in the PLC is S-0-0390 (`ST_AxisIn.nDiagnostic`, linked to `AT^Diagnostic number`,
  tsproj 12777/12782/12787), checked by HalfBROT `_CheckDiagnostic` (#2). A drive in PREOP sends no AT, so that input is stale or
  0 [inferred]; #2 says explicitly "a lost drive is not detected here; the NC covers that (4650/4655, 4466)". The NC only raises
  those when the axis is enabled, which is why the incident surfaced at `power=1`.
- [read] MONETN.tsproj, Device 5 (EtherCAT) (6430): `Azimuth (AX5125-0000-0214)` box 1 (6445, EtherCAT element 7787),
  `Elevation (AX5125-0000-0214)` box 3 (8148 / 9488), `Derotator (AX5206-0000-0214)` box 5 (9846 / 11476, `SoeChannels="2"`, one
  slave). All three: `InfoDataAddr="true"` (AdsAddr present in InfoData), `InfoDataSoeDS401`, `InfoDataDcTimes`,
  `AutoRestoreAfterWcOk="true"`, `TimeoutStateChange3="10000"`, `TimeoutStateChange4="500"`, `TimeoutStateChange2="15000"`
  (AX5125) / `"20000"` (AX5206). Which transition each numbered timeout belongs to is [unverified] (likely 2 = PREOP->SAFEOP).
  Each drive has a nested AX5805 box (`Term 2/4/6 (AX5805)`, 7908 / 9606 / 11608), a separate EtherCAT slave with its own
  InfoData, whose FSoE connection goes to the EL6910 on **Device 1** (links 12527-12545).
- [read] The InfoData State/AdsAddr of the drive boxes are not linked. The existing drive links are the `GVL_IO.st<Axis>In`
  members (tsproj 12759-12789, e.g. `<Link VarA="PlcTask Inputs^GVL_IO.stAzimuthIn^nDiagnostic" VarB="AT^Diagnostic number"/>`
  under `<OwnerB Name="TIID^Device 5 (EtherCAT)^Azimuth (AX5125-0000-0214)">`). MONETS has the same pattern.
- [read] **"Auto Restore States" is on** (`AutoRestoreAfterWcOk`) and did not bring the azimuth back on 12-14. So the master
  does not by itself retry a failed PREOP->SAFEOP with the error flag set [inferred]. This is a strong hint that a plain state
  request may also need the error acknowledge; the hand test answers it.
- [read] `power=1`: BROTLib `FB_Comm_MQTT_Influx` 143-150 calls `Telescope.Init()` (after the Local-key refusal at 132-141); the
  Visu power switch calls `TelescopeControl.Init()` too (MONETN MAIN 197-200). Every power-on goes through FBMTC `Init()`
  (3055-3096): the #87 stop/park refusal (3062-3071), then `fbStartup.AcceptInit()` (3073), else the #80 refusals (3081-3094). A
  refusal sets `bInitRefused`, `nInitRefusedLevel`, `sInitRefusedReason : STRING(80)` (declared 133-137); `_LogEvents` logs it
  once as `power-on ignored: %s` through `InitRefusedEvent` with `Comm := fbComm` (2261-2266), i.e. ADS log and MQTT log topic
  (`FB_EventLog`, BROTLib). Tested in `MonetParkDuringPowerOn_Tests.Init_During_Park_Is_Refused` (268-271).
- [read] An accepted power-on (`_PowerOn`, 1577ff) opens the covers first (stage `open_covers`, ~1640) and enables the axes in
  `home_axes`. So today the dead drive costs a cover cycle and a failed power-on with NC errors.
- [read] Init() can run in manual mode (Visu switch, MAIN 197); FBMTC's axis references are only assigned by the automatic call
  (MAIN 237-254), hence the #156 `__ISVALIDREF` guard in `SuspendAutomatic`. Any new read of `fbAzimuth` etc. in `Init()` needs the
  same guard.
- [read] `FB_MonetSafetyHandling` (MONETcommon): one start-up sequence after the PLC start (and after a PLC stop, #300): waits for
  the EL1904/EL2904 connections (max 30 s), then ErrAck -> Restart -> STO reset of all three drives -> check (161-232). It is the
  only writer of `outErrAck/outRestart/outReset*STO`; a later run needs the cabinet/pendant reset button (`resetRequest`, MAIN
  413). `estop := sStateEStop1 <> 'RUN'` (138), `error := inError` (123). It does not look at the AX5805 connections.
- [read] After an activation the axes come up uncalibrated with `bError`; operators send `reset=1`, and `power=1` homes all axes
  (~6 min) (project memory, confirmed in the 12-13/14 sessions). A drive recovered before the first power-on therefore loses no
  position that is not re-established anyway.
- [read] IAG50cm uses BROTLib (0.27.0) but not HalfBROT or MONETcommon.

## 3. Design overview

| Layer | Stage 1 (no device state changes) | Stage 2 (recovery) |
|---|---|---|
| BROTLib | `FB_EcSlaveStateMonitor`, `F_EcStateText` (pure logic, no Tc2_EtherCAT) | `FB_EcSlaveRecovery`, `I_EcStateRequest` + `FB_EcStateRequest` (wraps Tc2_EtherCAT `FB_EcSetSlaveState`); new reference `Tc2_EtherCAT` |
| HalfBROT | `ST_AxisIn.nEcState`, `.stEcAddr`; `FB_AxisControl` input `bMonitorDriveState`, monitor instance, event, read-only properties | none |
| MONETcommon | FBMTC `Init()` refusal; `FB_MonetDiagnostics` telemetry | FBMTC `_DriveRecovery()`, permit, events, input `bDriveRecoveryEnable` |
| MONETN | tsproj links (6), `bMonitorDriveState := TRUE` on the three axis calls, pins | `bDriveRecoveryEnable := TRUE`, pins |
| MONETS | same as MONETN, later | same, later |

**Deviation from the agreed outline (D1):** the outline wires the monitor in `MAIN` and passes it to FBMTC. This plan puts the
drive's EtherCAT state into the axis block's process image instead: `ST_AxisIn` already carries the inputs of exactly this slave
(`nDiagnostic`, `nTorque`, `nDigitalInputs`), the application links them in `GVL_IO` (HalfBROT#30 convention), and FBMTC already
holds references to the three axis blocks. Result: no new FB instances or inputs in `MAIN` and FBMTC, the axis logs its own drive
(also in manual mode, where FBMTC does not run), and IAG50cm can reuse the BROTLib block. Cost: HalfBROT joins the release chain
of stage 1 (BROTLib -> HalfBROT -> MONETcommon -> MONETN). Stage 2 needs no HalfBROT change. The MAIN-wired variant of the outline
stays possible if D1 is answered the other way (then: three monitor instances in MAIN, FBMTC inputs `stAzimuthDrive` etc.).

## 4. Stage 1

### 4.1 BROTLib: `FB_EcSlaveStateMonitor` (new, `BROTLib/POUs/EtherCAT/`)

InfoData `State` word [unverified, Beckhoff "EtherCAT slave InfoData"]: low nibble 1 INIT, 2 PREOP, 3 BOOT, 4 SAFEOP, 8 OP;
`16#0010` error flag (AL status error), `16#0020` invalid vendor/product/revision, `16#0040` initialization error, `16#0080`
disabled, `16#0100` not present, `16#0200` link error, `16#0400` missing link, `16#0800` unexpected link, `16#1000..8000` port
A-D. The incident value 0x0012 = PREOP + error flag fits.

```
FUNCTION_BLOCK FB_EcSlaveStateMonitor
VAR_INPUT
	bEnable			: BOOL;				// FALSE = not monitored (InfoData not linked): bInOp TRUE, nothing reported
	nState			: UINT;				// InfoData^State of the slave
	tReportDelay	: TIME := T#45S;	// not in OP for this long = bNotInOpReported (log, telemetry); normal start-up must stay below (D3)
	tOpSettle		: TIME := T#2S;		// OP must hold this long to count as bReachedOp
END_VAR
VAR_OUTPUT
	bInOp				: BOOL;		// NOT bEnable OR ((nState AND 16#000F) = 8 AND (nState AND 16#00F0) = 0)
	bNotInOp			: BOOL;		// bEnable AND NOT bInOp, level, no delay (refusal of a power-on)
	bNotInOpReported	: BOOL;		// bNotInOp for tReportDelay
	bReachedOp			: BOOL;		// in OP for tOpSettle at least once since the PLC start; never cleared (plain VAR: a TwinCAT
									// start/activation clears it, a plain PLC stop/start keeps it, like every other variable, #300)
	sStateText			: STRING(48);	// F_EcStateText(nState), e.g. '0x0012 PREOP, error'
END_VAR
```

- `nState = 0` with `bEnable` TRUE is "not in OP" and is reported after the delay with the text `0x0000 no state (InfoData linked?)`
  (fail closed for a telescope that enabled the monitor; D2).
- `F_EcStateText(nState : UINT) : STRING(48)`: `'0x' + hex4 + ' ' + state name` plus `', error'`, `', not present'`, `', link
  error'` for the set flags; unknown low nibble -> `'state ?'`.

### 4.2 HalfBROT

`ST_AxisIn` (new members at the end, so the existing links keep their names [inferred: XAE relinks by member name]):

```
	nEcState	: UINT;		// InfoData^State of the drive slave (EtherCAT state, 16#0008 = OP); linked in the application, 0 = not linked
	stEcAddr	: AMSADDR;	// InfoData^AdsAddr of the drive slave: NetId of the EtherCAT master and the slave address (port); stage 2
```

`AMSADDR` (Tc2_System: `netId : AMSNETID; port : WORD`) is the PLC type Beckhoff uses for a linked AdsAddr [unverified, check in
XAE: the link dialog must accept it; `T_AmsAddr`/`ST_AmsAddr` are the alternatives to try].

`FB_AxisControl`:
- `VAR_INPUT bMonitorDriveState : BOOL := FALSE;` (default off: MONETS and any telescope without the links are not blocked).
- `VAR fbDriveState : BROTLib.FB_EcSlaveStateMonitor; driveStateEvent : FB_EventLog; sDriveStateText : STRING(80);`
- `_ReadIn()` copies `nEcState`/`stEcAddr` as it copies `nDiagnostic` today.
- New `METHOD PROTECTED _CheckDriveState` (`sAxis : STRING` input), called in the three axis bodies right after `_ReadIn()`
  (before `_CheckDiagnostic`): runs the monitor and
  `driveStateEvent(Trigger := fbDriveState.bNotInOpReported, Level := ADSLOG_MSGTYPE_ERROR, FormatString := CONCAT(sAxis, ' drive not in EtherCAT OP: %s'), OnMessage := fbDriveState.sStateText, OffMessage := 'back in OP', OffLevel := ADSLOG_MSGTYPE_HINT, Comm := fbComm)`.
- Read-only properties (not in BROTLib `I_Axis`, so IAG50cm and the interface stay as they are; FBMTC uses the concrete
  references): `DriveMonitored`, `DriveInOp`, `DriveNotInOp`, `DriveNotInOpReported`, `DriveReachedOp`, `DriveState : UINT`,
  `DriveStateText`, `DriveAddr : AMSADDR`.
- The axis does **not** refuse its own `Enable` in stage 1 (D4): the pendant in manual mode would then get a clear "not in OP"
  instead of NC 0x4466, but it changes the axis behaviour for every caller; a separate issue if wanted.

### 4.3 MONETcommon

FBMTC `Init()` (3055ff), new branch between the #87 stop/park refusal and `AcceptInit()`:

```
ELSIF _DriveNotInOp() THEN		// new: a drive not in EtherCAT OP cannot be enabled (NC 0x4466/0x4655), refuse before the covers open
    IF NOT bInitRefused THEN
        bInitRefused := TRUE;
        nInitRefusedLevel := ADSLOG_MSGTYPE_WARN;
        sInitRefusedReason := sDriveNotInOpReason;	// built by _DriveNotInOp
    END_IF
```

- New `METHOD PRIVATE _DriveNotInOp : BOOL`: inside `IF __ISVALIDREF(fbAzimuth) AND __ISVALIDREF(fbElevation) AND
  __ISVALIDREF(fbDerotator)` (#156; outside it returns FALSE and `AcceptInit` refuses with 'automatic mode off' as today), checks
  `DriveNotInOp` (the level, **no delay**, D3) in the order azimuth, elevation, derotator and builds
  `sDriveNotInOpReason : STRING(80)` = `'azimuth drive not in EtherCAT OP (state 0x0012)'`; with more than one drive
  `'azimuth drive not in EtherCAT OP (state 0x0012), +1 more'`. Stage 2 appends `', recovery running'` or `', restart TwinCAT'`
  (longest case 76 characters; check the 80 limit in the test).
- Order: stop/park first (it is the safe direction, #87), then the drive check, then `AcceptInit` (so `power=1` while online with
  a lost drive also names the drive).
- Resulting log line (ADS + MQTT, WARN): `power-on ignored: azimuth drive not in EtherCAT OP (state 0x0012)`. No new event block.
- `FB_MonetDiagnostics` (60-75): add `diagnostics/base/AzimuthDriveState`, `ElevationDriveState`, `DerotatorDriveState`
  (`PublishINT` of `DriveState`, on change + the 30 s heartbeat, like `<Axis>ErrorID`), so pyobs/BROTweb can see it (D5).
- Not changed: READY_STATE, `bError`, the error reactions. A drive leaving OP during a power-on or a track is already an NC axis
  error and goes through the existing error reaction.
- Placeholders in `MONETcommon.plcproj`: BROTLib and HalfBROT to the new releases (it uses their new symbols).

### 4.4 I/O configuration (MONETN, then MONETS)

In XAE (not by hand in the XML), per drive box under Device 5: link `InfoData^State` -> `GVL_IO.st<Axis>In.nEcState` and
`InfoData^AdsAddr` -> `GVL_IO.st<Axis>In.stEcAddr`. Expected diff in `MONETN.tsproj` under the three `<OwnerB Name="TIID^Device 5
(EtherCAT)^<drive>">` blocks (12776/12781/12786), plus the new symbols in the PLC process image:

```
<Link VarA="PlcTask Inputs^GVL_IO.stAzimuthIn^nEcState" VarB="InfoData^State"/>
<Link VarA="PlcTask Inputs^GVL_IO.stAzimuthIn^stEcAddr" VarB="InfoData^AdsAddr"/>
(same for stElevationIn / Elevation and stDerotatorIn / Derotator; the AX5206 has one InfoData for both channels)
```

`MAIN` (303-320): `bMonitorDriveState := TRUE` in the `ElevationControl(...)`, `AzimuthControl(...)`, `DerotatorControl(...)`
calls. Not linked: the AX5805 boxes (their loss shows as a safety error already; Q4). MONETS: same links, its derotator is
`AX5206-0000-0215`; no MONETS-specific code.

## 5. Stage 2 (only after the hand test says GO)

### 5.1 BROTLib

- `Tc2_EtherCAT, * (Beckhoff Automation GmbH)` placeholder in `BROTLib.plcproj` (every BROTLib consumer, IAG50cm included, then
  needs the library installed; it is part of the XAE setup [unverified on the CI runner]).
- `I_EcStateRequest` (method `Request(sNetId : T_AmsNetId; nSlaveAddr : UINT; nReqState : WORD; bExecute : BOOL; tTimeout : TIME)`,
  properties `Busy`, `Error`, `ErrId`) and `FB_EcStateRequest` implementing it with `FB_EcSetSlaveState`
  (`sNetId := F_CreateAmsNetId(stAddr.netId)`, `nSlaveAddr := stAddr.port` [unverified names]). The interface is the test seam.
- `FB_EcSlaveRecovery` (one per drive), inputs `bEligible`, `bPermit`, `nState`, `stAddr`, `iRequest : I_EcStateRequest`,
  `nMaxAttempts : UINT := 2`, `tInitTimeout := T#10S`, `tOpTimeout := T#40S` (AX5206 PS 20 s + SO 10 s + margin),
  `tSettle := T#2S`, `tRetryDelay := T#10S`; outputs `eStep`, `nAttempts`, `bRunning`, `bRecovered`, `bGaveUp`, `nLastErrId`,
  `sResult : STRING(80)`, one-scan `bStarted`/`bAttemptFailed`.

| Step | Condition | Action | Next |
|---|---|---|---|
| `idle` | `bEligible AND nAttempts < nMaxAttempts` and retry delay elapsed | - | `wait_permit` |
| `wait_permit` | `bPermit` | `bStarted`, `nAttempts := nAttempts + 1` | `req_init` |
| `wait_permit` | `NOT bEligible` (drive reached OP by itself) | - | `idle` |
| `req_init` | - | request `EC_DEVICE_STATE_INIT`, OR `16#0010` if the error flag is set (acknowledge, per the Infosys page; [unverified]), timeout `tInitTimeout` | `wait_init` |
| `wait_init` | request done, no error, `nState` low nibble = 1 | - | `req_op` (only if `bPermit` still TRUE) |
| `wait_init` | request error or timeout, or `bPermit` dropped | `bAttemptFailed` | `failed` |
| `req_op` | - | request `EC_DEVICE_STATE_OP`, timeout `tOpTimeout` (the master steps PREOP/SAFEOP [unverified], startup list re-sent on the transitions [unverified]) | `wait_op` |
| `wait_op` | `nState` = OP for `tSettle` | `bRecovered` | `done` |
| `wait_op` | request error, timeout, or OP not held | `bAttemptFailed` | `failed` |
| `failed` | `nAttempts < nMaxAttempts` | start retry delay | `idle` |
| `failed` | `nAttempts >= nMaxAttempts` | `bGaveUp` | `gave_up` |
| `done` / `gave_up` | - | terminal until the next PLC start (no reset input: "per PLC start") | - |

A running ADS request is never cancelled (the request FB is called until not busy); a dropped permit only prevents the next step
and costs the attempt. Only one drive at a time (FBMTC starts the next only when no instance is `bRunning`).

### 5.2 MONETcommon

- New input `bDriveRecoveryEnable : BOOL := FALSE` (D6; MONETN sets TRUE after the go).
- `aDriveRecovery : ARRAY[1..3] OF BROTLib.FB_EcSlaveRecovery`, `aEcRequest : ARRAY[1..3] OF BROTLib.FB_EcStateRequest`, new
  `METHOD PRIVATE _DriveRecovery` called every automatic scan after `_ReadErrors`, and from `SuspendAutomatic` inside the #156
  guard with `bPermit := FALSE` (so a running request finishes in manual mode, nothing new starts).
- Eligible (per drive): `bDriveRecoveryEnable AND fbX.DriveMonitored AND fbX.DriveNotInOpReported AND NOT fbX.DriveReachedOp`.
- Permit (all of): automatic body running; `NOT bEstopTriggered`; the three axes `NOT Enable` and NC not ready and not
  `bInMotion/bBusy/bHoming` (`aAxis[]`, `_ReadAxes` 2425ff); `NOT fbBrake.BrakeOpen`; no command active (`bPowerActive`,
  `bParkActive`, `bGoHomeActive`, `bGotoActive`, `bSlewActive`, `bTrackActive`, `bStopActive`, `bMoveAbortPending` all FALSE).
  **Not** gated on `bSafetyError`: the dead drive's AX5805 may itself put the group into error, and STO active only makes the
  drive safer. **Open:** if that group error also takes the E-stop block out of RUN, `bEstopTriggered` is TRUE and blocks the
  recovery; then the gate needs the raw E-stop channels (`SafetyHandling.bSafetyInCh1-4`) instead (Q1, from the hand test).
- `Init()` refusal text: `', recovery running'` while an instance is not terminal, `', restart TwinCAT'` once one gave up or the
  drive is not eligible (reached OP before).
- No NC reset, no re-homing, no safety signal: after the recovery the operator does what is done after every activation.

### 5.3 Log messages (stage 2, FB_EventLog in FBMTC, ADS + MQTT)

| Situation | Level | Text |
|---|---|---|
| attempt starts | WARN | `Azimuth drive: EtherCAT recovery attempt 1 of 2 (INIT, then OP), state 0x0012 PREOP, error` |
| eligible but not permitted (once per wait) | HINT | `Azimuth drive: EtherCAT recovery waits (axes enabled)` (first blocking reason: `E-stop`, `axes enabled`, `axis moving`, `brake open`, `command active`) |
| success | HINT | `Azimuth drive in EtherCAT OP after recovery attempt 1: send reset=1, then power=1` (+ `; safety in error: press the reset button first` if `bSafetyError`) |
| attempt failed | WARN | `Azimuth drive: EtherCAT recovery attempt 1 failed (OP not reached in 40 s, state 0x0012, ADS 0x0000)` |
| gave up | ERROR | `Azimuth drive not in EtherCAT OP after 2 recovery attempts: restart TwinCAT` |
| left OP after it was in OP | ERROR | `Azimuth drive left EtherCAT OP (state 0x0004 SAFEOP): no automatic recovery, restart TwinCAT and home` |

Stage 1 messages: `Azimuth drive not in EtherCAT OP: 0x0012 PREOP, error` (ERROR, HalfBROT, after `tReportDelay`),
`Azimuth drive not in EtherCAT OP: back in OP` (HINT), `power-on ignored: azimuth drive not in EtherCAT OP (state 0x0012)` (WARN).

## 6. Tests (TcUnit; CI runs them, not this PC's runtime)

**BROTLibTests** (47 suites declared in `MAIN`, limit 64, 40 tests/suite [read]):
- `FB_EcSlaveStateMonitor_Tests`: disabled -> in OP, nothing reported, any state; 0x0008 -> in OP, `bReachedOp` after the settle;
  0x0012 -> `bNotInOp` at once, `bNotInOpReported` only after `tReportDelay` (short delay, e.g. T#200MS, real time);
  0x0018 (OP + error) not in OP; state 0 enabled -> reported with 'InfoData linked?'; `bReachedOp` stays after a later loss;
  `F_EcStateText` table (0x0001, 0x0002, 0x0004, 0x0008, 0x0012, 0x0100, 0x0000).
- Stage 2 `FB_EcSlaveRecovery_Tests` with `FB_EcStateRequestStub` (implements `I_EcStateRequest`, scripted answers, records
  requested states): success path INIT(+0x10) then OP; no permit -> no request; permit drops in `wait_init` -> no OP request,
  attempt counted; two failures -> `bGaveUp`, never a third request; not eligible -> no request; ADS error -> `nLastErrId`.

**HalfBROT**: `HalfBROTTests` has no axis rig [read: no axis suite]; the axis part is tested through the MONETcommon mocks, which
extend the HalfBROT axis blocks (`FB_AzimuthMock EXTENDS HalfBROT.FB_AzimuthControl` [read]).

**MONETcommonTests** (31 suites, limit 41 [read]): rig `FB_MonetRig` gets `stAzIn/stElIn/stDerIn : HalfBROT.ST_AxisIn` passed to
the three mock calls, `SetDriveState(nAz, nEl, nDer)` and `SetDriveMonitor(bOn)`. New suite `MonetDriveNotInOp_Tests`:

| Id | Scenario | Expect |
|---|---|---|
| R1 | monitor off (defaults), state 0 | `power=1` accepted as today (MONETS/IAG regression) |
| R2 | monitor on, azimuth 0x0012, `Init()` | refused; `sInitRefusedReason` exact; log line `power-on ignored: azimuth drive not in EtherCAT OP (state 0x0012)` (`FB_LogRecordingComm`); covers `nOpenCalls` 0; `bPowerActive` FALSE |
| R3 | azimuth and derotator not in OP | reason names azimuth, `+1 more`, <= 80 characters |
| R4 | back to 0x0008 | next `Init()` accepted |
| R5 | park running and drive not in OP | the park reason wins (#87 order) |
| R6 | `Init()` from a cold start in manual (no references) | no fault, 'automatic mode off' (#156) |
| R7 | drive not in OP for the delay | one ERROR line from the axis block |
| S1-S5 (stage 2) | via `FB_MonetTelescopeProbe` replacing the request FBs with stubs | permitted: INIT then OP, success line; axes enabled / E-stop / brake open / command active: no request, waits line; reached OP earlier then lost: no request, 'left EtherCAT OP' line; two failures: give-up line and `', restart TwinCAT'` in the refusal |

Re-run (whole projects in CI): `MonetParkDuringPowerOn_Tests`, `MonetSafeState_Tests`, `MonetSuspendUnderMotion_Tests`,
`FB_MonetRig_Tests`.

## 7. Release and pin order

Per project memory (MONET/N PC): build and install locally first, try on the telescope, then PR / CI / release, then reinstall
the released `.library`. Every local build, activation and hardware step needs Tim's go; local builds start TcXaeShell (check for
Tim's open XAE first).

Stage 1:
0. Tim exports the TwinCAT logger / XAE error list of 2026-12-14 10:00-10:10 (AL status, the `c152` emergency text, safety
   messages) into `iag/docs/data/` (evidence; also answers whether the safety group was in error).
1. BROTLib: `FB_EcSlaveStateMonitor`, `F_EcStateText`, tests -> next minor (0.31.0 if 0.30.x is still current).
2. HalfBROT: `ST_AxisIn`, `FB_AxisControl`, BROTLib placeholder -> 0.18.0.
3. MONETcommon: `Init()`, `FB_MonetDiagnostics`, rig + suite, placeholders BROTLib/HalfBROT -> 0.29.0 (on top of #301).
4. MONETN: links (4.4), `MAIN` inputs, pins of all three in `MONETNRuntime.plcproj` in one PR; local first, hardware H0-H2, then
   the PR after the releases, CI, merge. Release MONETN as usual.
5. MONETS: same links and pins in one PR, merged, activated only when MONET/S is next updated (its pins already lag).

Stage 2 (after GO): BROTLib (Tc2_EtherCAT, recovery FB) -> MONETcommon (`_DriveRecovery`, `bDriveRecoveryEnable`) -> MONETN
(`bDriveRecoveryEnable := TRUE`, pins). HalfBROT is not released again; the application resolves the newer BROTLib.

Docs with the PRs: MONETcommon README (power-on refusals), HalfBROT README (`ST_AxisIn`), MONETN README (links),
`specs/plans/index.md` entry for this plan (not added by this session).

## 8. Hand test (decides stage 2)

Read-only part, any time (XAE online, no writes): **H0** for each drive box and its AX5805 box, the InfoData `State` and `AdsAddr`
in the I/O tree. Expected State 0x0008, AdsAddr = master NetId + slave address (port 1001.. [unverified]). Also note from the XAE
logger how long each drive takes from activation to OP (sizes `tReportDelay`, D3).

**H1 (healthy drive, recommended before any stage 2 code):** telescope parked, roof closed, key Local, hydraulics off (brake
closed), axes disabled, nobody at the pendant, Tim at the cabinet. On the azimuth drive's Online tab in XAE: request INIT, wait,
then OP. Record (with times):

| What | Where |
|---|---|
| drive state sequence, time to OP, AL status code | Online tab / InfoData State |
| AX5805 (Term 2) state | its Online tab |
| safety group, E-stop block, `inError` | `MAIN.SafetyHandling.sStateGroup1`, `.sStateEStop1`, `.error`, `.estop` |
| NC axis state and error | NC axis Online tab, `MAIN.AzimuthControl.bError`, `.nErrorID` |
| drive diagnosis | Drive Manager diagnosis history, `stAzimuthIn.nDiagnostic` |
| PLC log lines | ADS logger, MQTT `MONETN/Log` |
| what was needed afterwards | reset button? `reset=1`? did `power=1` home and complete? |

**H2 (at the next real occurrence, the decisive test):** first record the same table without touching anything (state, AL
status code, emergency, safety group, NC error). Then INIT, then OP on the Online tab, record again; if OP: reset button if the
safety is in error, `reset=1`, `power=1`, record whether the power-on completes with homing.

**GO for stage 2** if in H2 the drive reaches OP from INIT->OP within 60 s, no other slave or the safety group ends in a state that
the reset button cannot clear, and the following `power=1` completes. Also record whether INIT alone (without the 0x10 ack) was
enough, and whether the safety group/E-stop block were out of RUN while the drive was down (Q1).
**NO-GO (stage 2 dropped, stage 1 stays)** if the drive returns to PREOP with the error flag, needs a TwinCAT restart anyway, or
the request disturbs another drive or the TwinSAFE group beyond the reset button. If H1 shows side effects (safety group, AX5805,
other drives), stop and re-plan before H2.
Until H2 happens, stage 1 tells the operator what is wrong and the procedure remains "restart TwinCAT".

## 9. Risks

- Struct change of `ST_AxisIn` changes the process image: both sites must be rebuilt and activated with the links checked in XAE;
  a missing link with `bMonitorDriveState` TRUE refuses every power-on after the delay (intended fail-closed, reason names it).
- `tReportDelay` too short: a false ERROR line at a slow start (no motion effect); the refusal itself has no delay, so a
  `power=1` within the first ~30 s after an activation is refused with 'not in EtherCAT OP (state 0x0004 SAFEOP)', which is true.
- Stage 2: a state request on a slave whose AX5805/FSoE connection then drops can put the TwinSAFE group into error (STO on all
  drives); harmless with all axes disabled, but the operator then needs the reset button. Bounded to 2 attempts per PLC start.
- An unknown root cause (power supply, cable, firmware, startup-list write) may make recovery mask a hardware fault: every attempt
  is logged at WARN/ERROR, and the count per start is visible.
- `Tc2_EtherCAT` becomes a dependency of every BROTLib consumer (stage 2 only).

## 10. Not verified

Nothing compiled or run. From Beckhoff docs or memory, to check: InfoData `State` bit layout and type (UINT), PLC type of
`AdsAddr` (`AMSADDR`), `FB_EcSetSlaveState` parameter names, its stepping through PREOP/SAFEOP to OP and the resending of the
SoE startup list (`Azimuth Startup List.csv`, PS entries) on the transitions, the 0x10 acknowledge, `F_CreateAmsNetId`, the
meaning of `TimeoutStateChange2/3/4`, why Auto Restore did not act, the meaning of AL status code 0x0045 and emergency `c152`,
and whether `Tc2_EtherCAT` is installed on the CI runner.

## 11. Decisions and open questions

- **D1** Drive state in HalfBROT `ST_AxisIn`/`FB_AxisControl` (recommended, owning layer, one more release) or MAIN-wired as in
  the outline.
- **D2** Explicit `bMonitorDriveState` (default FALSE) instead of reading State 0 as "not linked" (recommended).
- **D3** Refusal without delay, `tReportDelay` 45 s for the log (recommended; the outline had ~30 s for both). Adjust after H0.
- **D4** Axis block refuses its own Enable when not in OP: not now (recommended).
- **D5** `diagnostics/base/<Axis>DriveState` telemetry: yes (recommended).
- **D6** Stage 2 automatic at start-up (as planned) or only when a `power=1` is refused (operator intent first).
- **Q1** Was the safety group / E-stop block out of RUN at 10:02? If the dead drive takes the E-stop block out of RUN, the
  "no E-stop" gate must use the raw E-stop channels.
- **Q2** May the hand test H1 be done on a healthy drive (it can cause a safety error that needs the reset button)?
- **Q3** Is anything known about the cause (firmware, 24 V, cable, a startup-list write)? Recovery should not hide a hardware fault.
- **Q4** Link and monitor the AX5805 boxes too?
