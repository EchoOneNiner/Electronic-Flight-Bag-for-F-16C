**[Join Echo's Falcon Works Discord](https://discord.com/invite/Rv9mefpuxU)**

# Line Jet - Electronic Flight Bag for F-16C

A working tablet on the pilot's right knee in the DCS F-16C, with your kneeboard pages, airport charts, notes, ground crew, calculator and takeoff and landing data.

![Airport chart on the tablet](https://github.com/user-attachments/assets/f38dd788-0fb9-473a-83e3-c2cc84abc9c9)

## What you get

- **Kneeboard:** your own pages on the tablet
- **Charts:** your own airport charts, sorted by ICAO code
- **Notes:** saved between flights
- **Performance:** takeoff and landing data, with Sync from the sim
- **Ground Crew:** rearm and refuel, ground power, wheel chocks, repair, radio menu
- **Calculator, Manual and Settings**

## Screenshots

| | |
|---|---|
| ![Performance](https://github.com/user-attachments/assets/1c59d88e-d572-40b1-85f5-6b59b57784a8) | ![Ground Crew](https://github.com/user-attachments/assets/c7f2d79d-ef6e-48ce-a086-34629007d4fa) |
| ![Airport search](https://github.com/user-attachments/assets/a6e4f9b9-3671-4f32-9baa-0f1d954d97a9) | ![Charts](https://github.com/user-attachments/assets/06722882-4ea9-4ec5-8ea2-5fa258f51d94) |
| ![Tablet on the knee, screen off](https://github.com/user-attachments/assets/4e45ca0e-7de0-4ea3-a13c-d78c091c76a6) | ![Tablet at the glareshield](https://github.com/user-attachments/assets/dac8451e-354c-4793-8d1f-51ccc1c84bcc) |

## Download

Get the zip from the **Releases** section on the right. "Source code" does not contain the mod.

## Installation

1. Close DCS.
2. Copy the contents of `1 - Saved Games DCS` to `C:\Users\<name>\Saved Games\DCS`. This is the tablet in the cockpit. It changes no file of the game.
3. Optional: copy `Electronic Flight Bag for F-16C` from `2 - OvGME` to your OvGME mods folder and enable it. The OvGME root is your DCS World folder. It adds the tablet on the F-16C seen from outside, and keys for the tablet (category EFB in the control options).

> **PoBIT F-16V:** do step 2 only. The OvGME part would replace the PoBIT control files.

## How to use

| Action | Control |
|---|---|
| Screen on / off | double click the tablet, or click the button on its top edge |
| Put on the knee / stow (cold start) | click the right corner of the glareshield |
| Hide or show the whole kneeboard | click the top of the right knee |
| Screen on / off by key (OvGME part) | RCtrl + RShift + I |
| Next / previous page (OvGME part) | RCtrl + RShift + Right / Left |

In the morning, in the evening and at night the screen starts at 30% brightness. Everything else is in the Manual application on the tablet.

## Your own pages

Put PNG, JPG or DDS pictures in these folders, then load the mission again. No pages or charts are included.

| Folder | Shows in |
|---|---|
| `Saved Games\DCS\Kneeboard\EFB\<any folder>` | Kneeboard |
| `Saved Games\DCS\Kneeboard\EFB\Charts\<ICAO code>` | Charts |

Notes are saved in `Saved Games\DCS\EFB\Notes`.

## Good to know

- Disable the OvGME part before you update or repair DCS. After an update that changes the F-16C it may need a new version.
- Servers with an integrity check may refuse the OvGME part. Disable it there.
- For flight simulation only.

## Uninstall

1. Close DCS and disable the mod in OvGME.
2. Delete from `Saved Games\DCS`:
   - `Mods\tech\A F-16C Electronic Flight Bag`
   - `Scripts\Hooks\EFBNotes.lua`
   - `Scripts\Hooks\EFBPerformance.lua`

## Credits

- **Takeoff and landing data:** Viper TOLD Calculator by Rybo
- **DCS F-16C:** Eagle Dynamics. The aircraft model and control files in the OvGME part are changed files of the DCS F-16C.
- **Fonts:** Inter (SIL Open Font License), TeX Gyre Termes (GUST Font License)
- **Mod:** Line Jet

Unofficial mod, not affiliated with Eagle Dynamics.
