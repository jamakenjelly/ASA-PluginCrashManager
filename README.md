# ASA-PluginCrashManager
Based on the original **PluginCrashManager** from the official ARK Server API plugins (ArkServerApi/ASE-Plugins, originally by Michidu): https://github.com/ArkServerApi/ASE-Plugins/tree/master/PluginCrashManager (MIT license, see `LICENSE`). This is an AsaApi port of it.


Detects server crashes, saves the world, and automatically restarts the server.

For ARK: Survival Ascended (AsaApi). 

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `SaveWorld`: When a crash is detected (via the Global.ReportCrash hook), save the world before restarting so nothing since the last scheduled save is lost. The save waits until it has finished, so it is on disk before the process...
- `SaveAttempts`: How many times to try that save. ReportCrash can fire again while it is still running (when the save itself faults), so the attempts are capped rather than looping. A crash can leave the first save half-written; the...
- `ShouldRestart`: Automatically relaunches the server (same command line) 10 seconds after a crash is detected, then ends the crashed process. If false, the server just stays down after a crash - you'd need to restart it manually.

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/PluginCrashManager/` and run `plugins.load PluginCrashManager` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
