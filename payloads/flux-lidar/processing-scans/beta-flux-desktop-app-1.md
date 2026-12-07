# Flux Desktop App

## Flux Desktop App

The Flux Desktop App enables SLAM-like alignment and cross-platform support for Fluxscan files, as well as several other improvements.

### Features/Differences from Flux App

* SLAM alignment engine for super sharp scans

{% hint style="info" %}
Recommended 32GB RAM or higher for larger scans
{% endhint %}

* RGB colorization of lidar scans

{% hint style="info" %}
Most scans will need at least 48-64GB of RAM to solve with RGB colorization
{% endhint %}

* Greater OBS file flexibility
  * Can process with only L1/L2 signals, or no OBS file
* More CRS flexibility
* Windows, Mac, Linux support
* Full lidar FOV on Flux H1 and O1 variants
  * Points captured from the full 360 degree FOV of the Hesai and Ouster lidars are used in the generated point cloud for better capture of vertical faces and objects.
* Flight path flexibility
  * Aircraft path is no longer limited to straight mission tracks. Aircraft can be manually piloted in all directions and still produce scans with the desktop app. This is useful for scanning complex objects, vertical faces, and getting in close around obstacles.

### Download App

<details>

<summary>V0.63 - Initial Release Oct 2026</summary>

**Mac**&#x20;

{% file src="../../../.gitbook/assets/flux_viewer-v0.63-macos-arm64.zip" %}

**Windows**

{% file src="../../../.gitbook/assets/flux_viewer-v0.63-windows-x64.zip" %}

**Linux**

{% file src="../../../.gitbook/assets/flux_viewer-v0.63-linux-x64.zip" %}

</details>

### Installing

{% tabs %}
{% tab title="Windows" %}
* Unzip the file
* Navigate to the viewer\_cpp-windows-x64/viewer\_cpp.exe file
* Double click to open it
  * You may need to agree to 'run anyway' to open the program
{% endtab %}

{% tab title="Mac" %}
* Upzip the file
* Open the folder, then drag the app in the Applications folder
* Double click the app in the Applications folder
  * You may need to click 'ok' to allow the app to open
{% endtab %}

{% tab title="Linux" %}
* Unzip the file
* First run on a fresh machine:\
  ./install-runtime-deps.sh # one-time: pulls OpenGL + X11/xcb runtime libs\
  ./viewer\_cpp --version # smoke test (no display needed)\
  ./viewer\_cpp # launch the GUI (needs an X11/Wayland display + OpenGL)
{% endtab %}
{% endtabs %}

### Processing a Fluxscan

{% embed url="https://www.youtube.com/watch?v=4l5IGqSNF2k" %}

{% stepper %}
{% step %}
### Import the file

* Open a scan -> Open -> select the file

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 10.44.04 AM (3).png" alt=""><figcaption></figcaption></figure>

* The flux app will check the scan to see if its a valid fluxscan file, then will show the flight tracks and base station position on the map. Stats about the flight are also shown

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 10.49.33 AM.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Set device geometry

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 10.51.34 AM.png" alt=""><figcaption></figcaption></figure>

* Inputs -> Aircraft and Mount -> Choose -> then select which aircraft and aircraft mount was used for the flight -> Save
* This step tells the software what offsets to use when calculating the Flux trajectory using the IMU and GNSS data

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 10.58.01 AM.png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Base Station

*   For the results, Flux needs to PPK the GNSS data for the most accurate positioning information.&#x20;

    * If Flux was flown with NTRIP corrections streaming to the drone, these corrections are automatically saved in the Fluxscan file and are selected for processing
      * Choose a Datum for the NTRIP service. The Flux Ready to Scan bundle uses PointOneNav which is configured with NAD83 (2011). If you are using a different NTRIP service, check with the manufacturer for the Datum type.&#x20;

    <figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.01.10 AM.png" alt=""><figcaption></figcaption></figure>

    * If instead you are using a .obs basestation file, select this option and import the file.&#x20;
      * You will need to specify the CRS and select if Rinex header contains the correct base station position and antenna offset, or specify a new location
      * Flux Desktop App supports Rinex 3.0+ format '.obs' or '.26o' files&#x20;

    <figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.12.22 AM.png" alt=""><figcaption></figcaption></figure>

    * It is also possible to process a scan without NTRIP or an Obs file, but this will reduce the overall accuracy and sharpness of the scan
{% endstep %}

{% step %}
### Process

* Once the above items are configured, the scan is ready to process. In most cases you should not need to adjust any settings in the process section. 'Normal' works well for the vast majority of scans.&#x20;
  * If the machine you are processing on has less than 32GB of RAM, enable 'low memory processing' in the settings panel

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.13.32 AM.png" alt=""><figcaption></figcaption></figure>

* Flux app will then work through 4 stages to process the data

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.17.15 AM.png" alt=""><figcaption></figcaption></figure>

* If your machine has enough RAM to processes colorization and the Fluxscan was captured with colorization firmware, then the app will colorize the scan automatically
  * If you do not have enough RAM for colorization, it will not be processed and an error will be shown in the app log
{% endstep %}

{% step %}
### View

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.28.30 AM.png" alt=""><figcaption></figcaption></figure>

* Once processed, the scan will automatically open in the View Tab in top down, orthographic projection view. If the flight is processed with color, RGB view mode will be selected. If not, then Height mode will be selected
  * Different view modes are available in the upper left hand corner
  * Left-click and drag to move around, scroll to zoom in and out

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.33.10 AM.png" alt=""><figcaption></figcaption></figure>

* Filters
  * Low intensity, Hide outliers, and Noise filter (O1 variant only) are applied by default
  * Other filters can be applied including Turns, First/Last pass, Low Speed, and Low GNSS Confindence&#x20;
* More information on navigating, viewer adjustments, and other tools is given in another section below
{% endstep %}

{% step %}
### Export

* Click on the share icon in the upper left corner
* By default, any points hidden by filters will not be exported.

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.39.49 AM.png" alt=""><figcaption></figcaption></figure>

* Under Coordinate System, select the Horizontal and Vertical options that best suites your use case.&#x20;

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 11.40.27 AM.png" alt=""><figcaption></figcaption></figure>

* Select LAZ or LAS format and click export
{% endstep %}
{% endstepper %}

***

### Additional Features:&#x20;

#### Measure/Inspect Tools&#x20;

{% embed url="https://youtu.be/fqNtofmiL3U" %}

#### Fly Through Editor

{% embed url="https://youtu.be/c3R-zl5zVUM" %}
