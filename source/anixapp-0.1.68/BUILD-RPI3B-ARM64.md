# AnixApp 0.1.68 — Raspberry Pi 3 B+ (ARM64)

This build keeps the original AnixApp source and UI. The workflow builds the Electron application on a **native GitHub ARM64 runner** and creates a Debian `arm64` package. It does not use Box64, Box86, or CPU emulation.

## Required GitHub Actions secrets

Before running the workflow, add these repository secrets under **Settings → Secrets and variables → Actions**:

- `FIREBASE_API_KEY` — Firebase client key used by the original app build.
- `ANIXART_PROXY_APP_KEY` — Anixart proxy application key used by the original app build.

Optional secrets:

- `VITE_GIPHY_API_KEY`
- `ANIXBACK_PROXY_TARGET`

The build intentionally fails early if the two required keys are absent. Do not commit `.env`, generated OAuth files, or key values to the repository.

## Build

1. Open **Actions → Raspberry Pi 3 B+ ARM64 build**.
2. Select **Run workflow**.
3. Wait for the `build-arm64-deb` job to finish.
4. Download the artifact `AnixApp-0.1.68-linux-arm64-deb` from the completed run.

The package declares the Debian 13/Trixie runtime library names (`libgtk-3-0t64`, `libatspi2.0-0t64`) and depends on system `ffmpeg` as a fallback. The workflow verifies that the package metadata says `arm64` and that the packaged Electron executable is an AArch64 ELF. If the bundled FFmpeg binary exists, it also verifies its architecture.

## Install on Raspberry Pi OS 64-bit

```bash
cd ~/Downloads
sudo apt install ./anixapp_0.1.68_arm64.deb
```

If the downloaded filename differs, replace it in the command. Launch **AnixApp** from the desktop application menu.

To remove it:

```bash
sudo apt remove anixapp
```

## Feature preservation

The ARM64 workflow does not modify the source modules responsible for:

- cloud watch-progress save/resume (`src/services/watch-progress.ts` and `src/views/Watch/_useWatchResume.svelte.ts`);
- shared viewing rooms and playback synchronization (`src/fluo/**` and `src/utils/lobby-player.ts`);
- Anime4K (`anime4k-webgpu` and the existing Anime4K UI/logic).

Anime4K remains in the source and is not made a startup requirement. On Raspberry Pi 3 B+, hardware support for WebGPU/upscaling may be unavailable; ordinary playback should not depend on it. Select 720p in the player when the source offers that quality. The original quality-selection logic is not forcibly rewritten by this build.

A successful Actions build proves the package is ARM64, not that every media source or GPU feature has been tested on the physical Pi. Final playback verification must be done on the Raspberry Pi itself.
