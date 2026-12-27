# OpenMPTCProuter v0.65 for Cudy TR3000 256MB v1 + Fibocom FM350-GL

This fork of [Ysurac/openmptcprouter-feeds](https://github.com/Ysurac/openmptcprouter-feeds) adds a manually triggered GitHub Actions workflow: [`.github/workflows/main.yml`](.github/workflows/main.yml).

The workflow builds an **OpenMPTCProuter v0.65** image for:

- **Router:** Cudy TR3000 **256MB v1** (`cudy_tr3000-256mb-v1`)
- **Modem:** Fibocom **FM350-GL** in RNDIS mode (`0e8d:7127`, network interface `eth2`)
- **Kernel:** `6.18`
- **Source:** upstream OpenMPTCProuter tag `v0.65`
- **Feeds:** upstream `Ysurac/openmptcprouter-feeds` commit `6090047d1f2e25c82fb40a6de381d3f3717cf3f8` (the v0.65 state)

This is an unofficial community build. OMR v0.65 did not ship a prebuilt image for this target, although the target configuration and DTS are present in the sources. It is not supported by the OpenMPTCProuter project or by Cudy.

The build was validated on a Cudy TR3000 256MB v1 with a Fibocom FM350-GL and a MegaFon SIM (APN `internet`). Other operators/SIMs can work, but APN and carrier policies must be configured for your network.

## Build

1. Fork this repository (public; GitHub-hosted Actions minutes are free for public repositories).
2. Open **Actions**, enable workflows if asked, select **OMR Cudy TR3000 + FM350** and choose **Run workflow** on the `develop` branch.
3. Wait for the build to finish (about 4 hours on a GitHub-hosted runner in the recorded build).
4. Download the artifact **`cudy_tr3000-256mb-v1`** and unzip it.
5. Find the image in `bin/targets/mediatek/filogic/` whose name contains `cudy_tr3000-256mb-v1` and `squashfs-sysupgrade`, and verify it against `sha256sums` in the artifact.
6. Flash it by sysupgrade on a **Cudy TR3000 256MB v1**. Back up the current configuration and firmware first. Do not flash a file for a different target or revision.

The exact image filename can contain `v0.66-snapshot` even though the source is OMR v0.65: at the time of the build, the v0.65 and v0.66-snapshot tags pointed to the same OMR commit. The workflow pins the OMR source to tag `v0.65`.

## What the workflow does

- runs only on `workflow_dispatch` and builds only `cudy_tr3000-256mb-v1` with kernel `6.18`;
- clones `https://github.com/Ysurac/openmptcprouter` tag `v0.65` and pins the feeds to the v0.65 commit above;
- maps this target to `aarch64_cortex-a53` in `build.sh` (upstream had no mapping for the target);
- tries to add the `xxd` package (in the recorded build `defconfig` dropped it; the image works without it);
- uploads the build output as an Actions artifact and does **not** deploy anything to a server;
- has `permissions: contents: read`.

No VPS, VPN or router credentials are needed for a plain build. `OMR_HOST`, `OMR_PORT` and `OMR_APK_PRIVKEY` are optional GitHub Actions secret names inherited from the upstream workflow; if they are not configured, the build still runs (package signing with the upstream OMR key is skipped). Do not add personal keys or server credentials unless you know exactly why they are needed.

## FM350-GL / modem notes

- The image includes the USB/RNDIS and modem packages from the OMR target, including `kmod-usb-net-rndis`, `kmod-usb-serial-option`, `kmod-usb-net`, `comgt`, `usb-modeswitch`, `uqmi`, `umbim`, `luci-proto-qmi`, `luci-proto-mbim` and `modemmanager`. The FM350-GL enumerates as USB `0e8d:7127`; its RNDIS data interface is usually `eth2`, and its AT port is usually `/dev/ttyUSB1`.
- The `xxd` package attempt is best-effort. In the recorded build it was dropped by `defconfig`; the image does not contain `xxd`. Avoid `xxd` in FM350 helper scripts on this image, or use a busybox/printf-based fallback.
- Configure the APN for your SIM. The tested MegaFon setup used APN `internet` without authentication. Do not reuse another operator's APN blindly.
- **AT-command warning (tested FM350 firmware 81600.0000.00.29.24.02):** `AT+CGCONTRDP` and `AT+C5GREG?` blocked the AT ports / reset the modem. Use safe status commands such as `AT+CGPADDR=1`, `AT+CGACT?`, `AT+CEREG?` and `AT+CSQ` instead.
- If you use custom FM350 bring-up/monitor scripts, stop or disable ModemManager so it does not race with them.
- 4G carrier-side whitelists, DPI or tethering rules are outside the image. If a carrier restricts 4G (for example, allows only an allowlist), OMR's own tunnel to a VPS may not be reachable over that WAN; in that case use a VPN/profile that is allowed on that SIM or a different WAN. This is carrier policy, not a build or modem-driver fault.
- The resulting image is a generic OMR build. It does not contain personal router, VPS or VPN settings; all of those are configured after flashing.

## Notes and limitations

- The build uses `continue-on-error: true`; check the workflow log and make sure the artifact is present.
- This is not an upstream release. Review the workflow and the upstream changes before flashing, and keep a recovery path (initramfs or the vendor recovery procedure).
- The fork keeps the upstream GPL-3.0 license.
