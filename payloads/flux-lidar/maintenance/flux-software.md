# Flux Firmware

## Latest Versions

| Item                        | Latest Version | How to Update                                                                                                                              |
| --------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Flux Firmware               | 2.0.30         | [Download](flux-software.md#flux-firmware-release-notes) the file and [update from the USB drive](flux-software.md#updating-flux-firmware) |
| Flux Mobile App (Pilot Pro) | 0.5.3          | Check the ["updates"](../../../controller/pilot-pro/maintenance/software-and-firmware-updates/#app-updates) section in the Freefly Updater |
| Freefly Flux (iPad)         | App Store      | [App Store](https://apps.apple.com/us/app/freefly-flux/id6774787817?platform=ipad)                                                         |
| Flux Desktop App            | 0.63           | [Flux Desktop App](../processing-scans/beta-flux-desktop-app-1.md)                                                                         |

{% hint style="info" %}
The Flux Mobile App requires Flux Firmware v1.4.1 or later.
{% endhint %}

## Flux Firmware Release Notes

### Current Version

<details>

<summary><strong>Flux Firmware v2.0.30</strong></summary>

{% file src="../../../.gitbook/assets/flux-update-flux-te0821-rev-b-v2.0.30.0-uee2c8c31-fe39573eb-b146-g5fcaf443.swu" %}

* **New:** Enables the camera on Flux for colorization

{% hint style="warning" %}
Flux units shipped before November 2026 will need to be calibrated to enable colorization. We highly recommend sending in the unit to us for a free calibration, but if you cannot send in the unit, you can follow the steps on the [Colorization calibration page](colorization-calibration.md)
{% endhint %}

* **New:** Flux auto-starts and stops recording on takeoff and landing
* **New:** Standby mode for Ouster units to reduce the temperature when not flying
* **Improvement:** Mavlink data from the aircraft is logged in fluxscan files for debugging
* **Improvement:** Aircraft type is logged and autodetected in scans
* **Improvement:** Increased solve robustness
* **Fix:** Resolved an issue where sometimes the lidar or IMU can stop recording

</details>

### Previous Versions

<details>

<summary><strong>Flux Firmware v1.4.1</strong></summary>

* **New:** Support for the Flux Mobile App on Pilot Pro.
* **Fix:** Scan files are now dated from GPS time, so they no longer show up as created in 2024.
* **Improvement:** SBAS is removed from the GNSS configuration, so a mid-flight SBAS shift no longer affects processing.

{% file src="../../../.gitbook/assets/flux-update-flux-te0821-rev-b-v1.4.1.0-uee2c8c31-b120-g457cad15.swu" %}

</details>

<details>

<summary><strong>Flux Firmware v1.3.1</strong></summary>

* Improves IMU timing
* Improves production processes
* Adds build metadata

{% file src="../../../.gitbook/assets/flux-update-flux-te0821-rev-b-v1.3.1-uee2c8c31-b117-g8f809855.swu" %}

</details>

<details>

<summary><strong>Flux Firmware v1.2.14</strong></summary>

* Fixes an issue where sometimes H1 units produce 0 pt scans
* Add support for new IMU variant

{% file src="../../../.gitbook/assets/flux-update-flux-te0821-rev-b-v1.2.14-uee2c8c31-b104-g6a4bd0c9.swu" %}

</details>

<details>

<summary><strong>Flux Firmware v1.1.0</strong></summary>

* Minor update to support hardware revision

</details>

<details>

<summary><strong>Flux Firmware v1.0.0</strong></summary>

* Initial release for Freefly Flux L1, O1, and H1

</details>

## Flux Mobile App Release Notes

<details>

<summary><strong>Flux Mobile App v0.5.3</strong> (September 2026)</summary>

* Initial release, listed as **Freefly Flux** in the Freefly Updater. Monitor Flux and start and stop recording from the Pilot Pro, with no iPad or ethernet cable.
* Requires Flux Firmware v1.4.1 or later.

</details>

## Checking the Flux Firmware Version

* In the **Flux Mobile App** on the Pilot Pro, the firmware version is listed under **SYSTEM** next to **FW**.
* In the **Freefly Flow** app on an iPad connected to the Pilot Pro.
* On the Flux web page (see [Troubleshooting](flux-software.md#troubleshooting-the-flux-web-page) below).

## Updating Flux Firmware

Flux updates its firmware from the USB drive.

1. Download the firmware file (`.swu`) from the release notes above.
2. Copy the file to the root of the Flux USB drive. This is the same exFAT drive you record scans to.
3. Insert the drive into Flux and power on the aircraft, or power-cycle it if it is already on.
4. Flux installs the update and reboots. This takes a few seconds and needs no monitoring.
5. Confirm the new version in the Flux Mobile App under **SYSTEM**.

{% hint style="info" %}
Flux only installs a firmware file that is newer than the version it is running. To install the same or an older version, use the forced update below.
{% endhint %}

### Forced Update and System Recovery

Hold the REC button on Flux while powering on the aircraft. Flux boots its factory software instead of the installed update. If a firmware file is on the USB drive, Flux installs it regardless of version and reboots.

Use this to:

* Roll back to an older firmware version.
* Reinstall the current version.
* Recover from a failed or invalid update. With no firmware file on the drive, Flux keeps running the factory software so you can copy a file to the drive and update again.

## Troubleshooting: The Flux Web Page

If the USB drive update does not take, or the Flux Mobile App does not connect, the Flux web page shows the firmware version and can install a firmware file over the link.

{% embed url="https://youtu.be/7wSAYtP65fs" %}

* Power on the aircraft with Flux attached and wait for the Pilot Pro to link.
* On the Pilot Pro tablet, open a browser and go to [192.168.144.233](http://192.168.144.233:8080/).

<figure><img src="../../../.gitbook/assets/Screenshot_20251016_085945_Chrome.jpg" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
The webpage may need to be forced refreshed to see the current firmware version. This can be done by holding control + shift + R on windows or command + shift + R on mac
{% endhint %}

The Flux software version is listed at the top of the page:

<div align="right"><figure><img src="../../../.gitbook/assets/Screenshot_20251016_085945_Chrome (1).jpg" alt=""><figcaption></figcaption></figure></div>

To update from the web page:

* Provide the Flux software file
* The update will validate the file and install it
* Flux will reboot once the install is complete
* Refresh the web browser for the version to update

<figure><img src="../../../.gitbook/assets/Screenshot_20251016_085945_Chrome (2).jpg" alt=""><figcaption></figcaption></figure>
