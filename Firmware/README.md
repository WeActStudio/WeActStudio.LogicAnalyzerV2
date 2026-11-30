# Firmware

The three APPs coexist in flash. Hold KEY for about two seconds and release to switch to the next slot; hold KEY while powering on to enter IAP and select the boot slot or write an image.

## Files

| File | Slot | Load address | Version | Description |
|---|---|---|---|---|
| `SLOT0_CH32H417_Logic_Analyzer_APP_v0.2.bin` | 0 | `0x08006000` | v0.2 | Logic analyser |
| `SLOT1_CH32H417_USB2UART_DAP_APP_v1.0.1.bin` | 1 | `0x08052000` | v1.0.1 | USB-serial + DAP |
| `SLOT2_CH32H417_Example_APP.bin` | 2 | `0x0809E000` | — | Teaching example, single CDC channel printing board information |
| `dll_fix_keil.zip` | — | — | — | CMSIS-DAP driver DLLs for Keil MDK 5.36; copy into the Keil installation's `ARM\BIN` |

Earlier images are kept in `legacy version/`: logic analyser v0.1, plus the USB-serial + DAP v1.0.0 build and its `fix_keil5.36` variant, for rollback only.

## USB-serial + DAP versions

The version is reported by `DAP_Info` (`0x09`) and by the 2034 report, both from the same source; the current version is 1.0.1. This package ships the 1.0.1 image, and 1.0.0 is kept in `legacy version/` for rollback.

1.0.1 changes over 1.0.0:

- `DAP_Info` (`0x02`) now reports `WeAct Studio CMSIS-DAP` as the probe name, so Keil MDK 5.36 lists the debugger without a separate `fix_keil5.36` image. The USB product descriptor remains `USB UART DAP`, so `pyocd list` shows the same name as before.
- `SWD_Transfer` yields 50 µs before retrying a WAIT reply. The 100 retries Keil configures therefore span about 5 ms instead of under 1 ms, which removes the intermittent `Erase Failed` during downloads.
- The `DAP_Info` string callbacks return lengths that include the terminating `\0`, as the specification requires; hosts that followed it used to lose the last character.
- The firmware version has a single source in `Common/version.h`, used by both `DAP_Info` (`0x09`) and the 2034 report.

## Logic analyser versions

The version is reported in the `sw` byte of the `0xAC` reply: `0x01` for v0.1 and `0x02` for v0.2. This package ships the v0.2 image; v0.1 is kept in `legacy version/` for rollback.

v0.2 changes over v0.1:

- Indicator brightness can be set from the host software, with five levels: Dim, Default, Bright, Brighter and Maximum.
- Short-press counts are reported in the reply to `0xA4` (get capture parameters), which the host uses to start and stop captures with the board key.
- Microsoft OS 1.0 compatible descriptors (WCID) were added. Windows uses the CH375 driver by default. To switch to WinUSB, uninstall the device in Device Manager with "Delete the driver software for this device" checked, then replug; firmware 0.2 binds WinUSB automatically. v0.1 has no compatible descriptors and still needs Zadig for WinUSB.

Indicator brightness and key start/stop require host software 0.2.0.0 or newer.

## Flashing

In the host software, choose **Help → FW Update** and select the image and target slot.

With several boards connected, the command-line tool must be given the target board's full serial number with `-d`. Without it the tool picks the first board it finds. Use `--dry-run` to check the write range first.

## Keil MDK 5.36

The CMSIS-DAP driver bundled with MDK 5.36 is old enough that it lists a probe only when the probe name contains `CMSIS-DAP`. Slot 1 firmware 1.0.0 reported `WeAct Studio USB UART DAP`, so µVision showed no debugger. From 1.0.1 the probe reports `WeAct Studio CMSIS-DAP`, and updating slot 1 is all that is needed; no file has to be replaced.

Boards still running 1.0.0 have two options, either one is sufficient:

| Option | Procedure |
|---|---|
| Update slot 1 | Flash `SLOT1_CH32H417_USB2UART_DAP_APP_v1.0.1.bin` from this directory. |
| Replace the DLLs | Back up the Keil installation's `ARM\BIN`, overwrite `CMSIS_DAP.dll`, `CMSIS_AGDI.dll` and `CMSIS_AGDI_V8M.dll` with the copies in `dll_fix_keil.zip`, then restart µVision. The DLLs are global to Keil, so every debugger uses the new driver afterwards; restore the backup if anything else misbehaves. |

Then select **CMSIS-DAP Debugger** on the Debug page of the project options and set Port to **SW**; neither JTAG nor SWO is supported.
