<p align="center"><img src="assets/mpc-blue-logo.png" width="460" alt="MPC Blue"></p>

# MPC Blue

Use a Bluetooth keyboard to name tracks, projects and samples on the original Akai MPC One in standalone mode. Plug in a USB Bluetooth adapter, then scan, pair and reconnect from the touchscreen. After setup, you can do it all without a computer or SSH.

**[Download MPC Blue for firmware 3.11](https://github.com/TeamRainless/mpc-blue/releases/tag/v1.0.4)**

Under **Assets**, choose **MPC-Blue-3.11.zip**. GitHub’s automatic source archives contain only the documentation and artwork.

## Tested setup

| Component | Tested with version 1.0.4 |
| --- | --- |
| MPC | Original MPC One, Gen 1, ARMv7 |
| Firmware | 3.11 with kernel `6.18.65-az01-2026-11-23-rt9` |
| USB adapter | TP-Link UB400 |
| Keyboard | Logitech K850 |

The launcher checks the exact kernel version. Other models, firmware builds and adapters are unverified. MPC Blue is a silent utility. Bluetooth audio is unsupported and Bluetooth MIDI is untested.

## Install once

Unzip the download. Copy each complete folder to the drive shown below, keeping the files inside together.

| Drive | Folder path from the root of the drive |
| --- | --- |
| MPC internal User drive | `VST2 Plugins/MPC Blue - VST - MPC Blue/` |
| SD card | `Launchers/Enable Bluetooth/` |

1. Under **Preferences → Enhancements**, turn on **Enable Enhancements**, **External Plugin Support** and **Launchers**.
2. Save your project and reboot the MPC with the SD card inserted.

## Connect a keyboard

1. After each reboot, plug in the adapter, press **MENU** and go to the extra page after the regular modes. Tap **Enable Bluetooth** and wait a few seconds. There is no confirmation popup.
2. Load **MPC Blue** from **External Plugins** on a plugin track. For a saved keyboard, select it and tap **Connect**.
3. For a new keyboard, put it in pairing mode, tap **Scan**, select the keyboard and tap **Pair**. Type the displayed code on the physical keyboard, including any leading zeros, and press **Enter**. Tap **Connect** if needed.
4. Open a track name field and try typing. **Disconnect** keeps the pairing. **Unpair** removes it.

## Troubleshooting and removal

- **Missing launcher** — Check that `Launchers/Enable Bluetooth/launcher.json` is on the SD card. Reopen MENU. The launcher appeared only on the SD card in our test.
- **No adapter** — Read `Launchers/Enable Bluetooth/enable-bluetooth.log` on the SD card. See [installation details](INSTALL.txt) for kernel checks and logging.
- **Remove MPC Blue** — Delete the two folders listed above and reboot. Unpair first if you also want to forget the keyboard.

Save your work before loading drivers. The launcher briefly relaxes Linux LoadPin enforcement to load the checked modules, then restores it. A reboot clears the loaded modules. There are no automatic boot changes.

## Distribution

MPC Blue is a free, closed-source plugin from TeamRainless. This repository hosts documentation and artwork. The plugin source is private. The Linux drivers retain their own licenses. See the [inMusic SDK notice](SDK-NOTICE.txt) for the transparent touch target asset.

Independent community project. No affiliation with or endorsement by Akai Professional or inMusic.
