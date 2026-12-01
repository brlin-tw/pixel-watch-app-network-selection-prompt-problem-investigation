# Google Pixel Watch application occasion network connection selection prompt problem investigation

Investigate why the Google Pixel Watch application occasionally present network selection prompt on an Android phone.

<https://gitlab.com/brlin/pixel-watch-app-network-selection-prompt-problem-investigation>  
[![The GitLab CI pipeline status badge of the project's `main` branch](https://gitlab.com/brlin/pixel-watch-app-network-selection-prompt-problem-investigation/badges/main/pipeline.svg?ignore_skipped=true "Click here to check out the comprehensive status of the GitLab CI pipelines")](https://gitlab.com/brlin/pixel-watch-app-network-selection-prompt-problem-investigation/-/pipelines) [![GitHub Actions workflow status badge](https://github.com/brlin-tw/pixel-watch-app-network-selection-prompt-problem-investigation/actions/workflows/check-potential-problems.yml/badge.svg "GitHub Actions workflow status")](https://github.com/brlin-tw/pixel-watch-app-network-selection-prompt-problem-investigation/actions/workflows/check-potential-problems.yml) [![pre-commit enabled badge](https://img.shields.io/badge/pre--commit-enabled-brightgreen?logo=pre-commit&logoColor=white "This project uses pre-commit to check potential problems")](https://pre-commit.com/) [![REUSE Specification compliance badge](https://api.reuse.software/badge/gitlab.com/brlin/pixel-watch-app-network-selection-prompt-problem-investigation "This project complies to the REUSE specification to decrease software licensing costs")](https://api.reuse.software/info/gitlab.com/brlin/pixel-watch-app-network-selection-prompt-problem-investigation)

## Symptoms

Occationally the following prompt popped out requesting to select a network connection on the Android phone from "Google Pixel Watch":

![Screenshot](Screenshot_20261019-120633-fs8.png)
![Screenshot](Screenshot_20261029-190859-fs8.png)
![Screenshot](Screenshot_20261201-124934-fs8.png)

## Investigation findings

### Environment

- **Phone**: Pixel 10 Pro XL (`mustang`), Android 17 (API 37, build `CP3A.261005.005`)
- **Watch**: Pixel Watch 4 (`kenari_lte`)
- **Google Pixel Watch app**: `com.google.android.apps.wear.companion` (`versionName=5.1.0.1005629187`, `versionCode=331757321`, `targetSdk=37`, Companion SDK `7.1.8-alpha02`)
- **KDE Connect on watch**: `org.kde.kdeconnect_tp` (`versionName=1.35.5`, `versionCode=13505`)

### Root cause

The popup is **Android 17's Local Network Device Picker** (from `/apex/com.android.tethering/priv-app/ServiceConnectivityResourcesGoogle@373041100/ServiceConnectivityResourcesGoogle.apk`), not a Wi-Fi SSID selection dialog:

- Title: `選擇要連線的裝置` ("Choose a device to connect")
- Body: `「%1$s」想要連線至區域網路上的裝置` ("%1$s wants to connect to a device on your local network")
- Negative button: `不要連線` ("Don't connect")

The prompt is triggered by the following chain:

1. **KDE Connect on the watch**: `org.kde.kdeconnect_tp` on the Pixel Watch 4 performs NSD/mDNS discovery for `_kdeconnect._udp.local`. The 32-character hex / UUID strings shown in the dialog (e.g., `1a2cb4a462434849b00ca9084d652eb5`) are KDE Connect device IDs advertised as `_kdeconnect._udp.local` service instance names by the phone itself (`192.168.1.185:1716`) and other KDE Connect devices on the same LAN.
2. **Wear OS mDNS Offload**: `com.google.wear.services` on the watch acts as an NSD `OffloadEngine` and offloads the `_kdeconnect._udp.local` discovery request to the paired phone over Wear RPC (`/mdnsoffload/rpc/mdns_offload_update`), handled by `SNMdnsOffloadHandler` in `com.google.android.apps.wear.companion`.
3. **Missing `ACCESS_LOCAL_NETWORK` permission on Android 17**: `com.google.android.apps.wear.companion` targets Android 17 (`targetSdk=37`) and calls `NsdManager.discoverServices(...)` for the offloaded `_kdeconnect._udp.local` request, but does **not** declare or hold `android.permission.ACCESS_LOCAL_NETWORK`.
4. **`NsdService` `PickerListener` fallback**: Because the caller lacks `ACCESS_LOCAL_NETWORK`, Android 17's `NsdService` routes the discovery request into a `PickerListener` (`Discovery/PickerListener: serviceType=_kdeconnect._udp.local`), which displays the system device-selection prompt whenever discovery is initiated/triggered.

### Verification & Mitigation

- Disabling KDE Connect on the watch (`pm disable-user --user 0 org.kde.kdeconnect_tp`) immediately unregistered the watch's `_kdeconnect._udp.local` NSD client, cancelled the active `PickerListener` in `com.google.android.apps.wear.companion` on the phone, and released its multicast lock.
- A proper upstream fix requires `com.google.android.apps.wear.companion` to either request `android.permission.ACCESS_LOCAL_NETWORK` for its `MdnsOffloadHandler` or avoid calling `NsdManager.discoverServices(...)` in the background when the permission is not granted.

## Licensing

Unless otherwise noted([comment headers](https://reuse.software/spec-3.3/#comment-headers)/[REUSE.toml](https://reuse.software/spec-3.3/#reusetoml)), this product is licensed under [the 4.0 International version of the Creative Commons Attributions-SharedAlike license](https://creativecommons.org/licenses/by-sa/4.0/), or any of its more recent versions of your preference.

This work complies to [the REUSE Specification](https://reuse.software/spec/), refer to the [REUSE - Make licensing easy for everyone](https://reuse.software/) website for info regarding the licensing of this product.
