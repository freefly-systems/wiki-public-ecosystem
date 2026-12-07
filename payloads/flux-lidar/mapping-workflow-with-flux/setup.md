# Setup

One-time setup for Flux: mount the GNSS antennas and the sensor, decide how you will get base station corrections, and install the Flux Mobile App on your Pilot Pro. After this, each mission only needs the steps in [Mission Planning and Data Capture](mission-planning-and-data-capture.md).

<figure><img src="../../../.gitbook/assets/Screenshot 2025-10-03 145144.png" alt=""><figcaption></figcaption></figure>

## Install the GNSS antennas

Use the M3 screws provided to mount the GNSS Module mounts on the left and right side of the aircraft.

{% tabs %}
{% tab title="Astro" %}
![](<../../../.gitbook/assets/Screenshot 2025-10-03 145253 (1).png>)

<figure><img src="../../../.gitbook/assets/Screenshot 2025-10-03 145227.png" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Alta X Gen2" %}
<figure><img src="../../../.gitbook/assets/DSC00221.JPG" alt=""><figcaption></figcaption></figure>



<figure><img src="../../../.gitbook/assets/DSC00222.JPG" alt=""><figcaption></figcaption></figure>

Alta X Gen2 mounts are not included with Flux, and can be purchased separately [here](https://store.freeflysystems.com/collections/alta-x-gen2/products/flux-gnss-mount-alta-x-gen2).&#x20;
{% endtab %}
{% endtabs %}

{% hint style="success" %}
\#protip - the GNSS mounts can stay on Astro while in transport in the case and when flying other payloads such as LR1
{% endhint %}

Install the GNSS antennas on to the mounts and slide the lock to secure them in place.

{% columns %}
{% column %}
<figure><img src="../../../.gitbook/assets/image (176).png" alt="GNSS antenna and the pop and lock"><figcaption><p>GNSS Antenna with Pop and Lock</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image (177).png" alt="GNSS antenna fully seated"><figcaption><p>GNSS Antenna fully seated</p></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image (178).png" alt="GNSS antenna fully locked"><figcaption><p>GNSS Antenna Locked</p></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% hint style="danger" %}
Check the GNSS module locks are secure before every flight - Loose GNSS modules can get tangled in the aircraft propellers and cause a crash!
{% endhint %}

## Attaching the Flux sensor <a href="#mount-the-sensor-on-the-astro" id="mount-the-sensor-on-the-astro"></a>

Insert the Flash Drive into the sensor and connect Flux to the Smart Dovetail connector. Secure the connection with the red lever.

{% hint style="success" %}
We recommend flying with 30A isolator durometers. These are the default isolator durometers that ship with Astro and Alta X Gen2
{% endhint %}

{% columns %}
{% column %}
<figure><img src="../../../.gitbook/assets/image (180).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}

{% column %}
<figure><img src="../../../.gitbook/assets/image (179).png" alt=""><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

Connect each antenna cable to its corresponding connector. Pull slightly from the cable to check that it is properly locked.

{% hint style="info" %}
Alta X Gen2 requires [extension cables](https://store.freeflysystems.com/collections/alta-x-gen2/products/flux-gnss-mount-alta-x-gen2) to connect the GNSS modules to Flux
{% endhint %}

<figure><img src="../../../.gitbook/assets/Screenshot 2025-10-03 153803.png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" icon="temperature-high" %}
Flux can get **very hot, in particular if powered on while not flying** - use caution when handling Flux or removing it from the payload connector. Flux automatically shuts down if it overheats, reboot the aircraft if this happens.&#x20;
{% endhint %}

## Setup your GNSS Base Station <a href="#setup-your-gnss-base-station" id="setup-your-gnss-base-station"></a>

To process the LiDAR data, a RINEX file is required to post-process the GNSS data from both antennas. This RINEX file contains the raw observation of the GNSS satellites during the scan from a fixed position on Earth. With this information, the computed GNSS position from the LiDAR can be improved dramatically.&#x20;

There are four ways to get this information:

#### Option 1: NTRIP RTK on Astro/Alta X Gen2

In areas with cell coverage, the aircraft can stream RTK corrections using the LTE module via NTRIP. When the aircraft is setup with NTRIP, Flux will automatically save this data and include it in the .fluxscan file for processing.

{% hint style="success" %}
This is the preferred option for most applications as it simplifies the Flux workflow and output accuracy greatly.
{% endhint %}

An NTRIP provider will be required for NTRIP corrections over LTE. The [Auterion RTK ](https://docs.auterion.com/vehicle-operation/auterion-apps/ntrip-app-and-auterion-rtk)app is free for the Astro and supports 3rd party NTRIP providers. Auterion also provides an NTRIP subscription service for the simplest setup

{% hint style="success" %}
We recommend an NTRIP provider with L1/L2/L5/L6 band coverage for the best results.
{% endhint %}

{% hint style="info" %}
Note the Coordinate Reference System of your NTRIP provider, so it can be configured correctly when processing the data.
{% endhint %}

{% hint style="info" %}
An active SIM card with data is required for this option to work. Astro's cellular modem supports common frequencies in North America

{% embed url="https://docs.freeflysystems.com/astro/maintenance/network-and-connectivity#lte" %}
{% endhint %}

{% hint style="warning" %}
Enabling LTE is required for this to work, which is not part of the standard Blue-list configuration for Astro and Alta X Gen2
{% endhint %}

#### Option 2: NTRIP RTK on Pilot Pro

Similar to the above, it is possible to stream NTRIP corrections to the Pilot Pro controller via wifi or LTE on the Pilot Pro tablet. These corrections can then be forwarded to the aircraft and Flux over the radio link. Flux will automatically save this data and include it in the .fluxscan file for processing.

{% embed url="https://docs.freeflysystems.com/ecosystem/controller/pilot-pro/operating-handbook/ecosystem/rtk" %}

{% hint style="success" %}
This is usually the 2nd best option if enabling LTE on the aircraft is not desired.
{% endhint %}

{% hint style="success" %}
We recommend an NTRIP provider with L1/L2/L5/L6 band coverage for the best results.
{% endhint %}

{% hint style="info" %}
Maintain a strong radio link between the controller and aircraft is required to stream NTRIP corrections. If your mission is pushing the range limits of the radio, using another method is recommended.&#x20;
{% endhint %}

{% hint style="info" %}
Note the Coordinate Reference System of your NTRIP provider, so it can be configured correctly when processing the data
{% endhint %}

#### Option 3: Third Party Base Station

If you have your own base station capable of logging GNSS in a RINEX file, set it up and leave it logging during the whole scan. You will need a .Obs file to process with at the end of the scan.

We have tested the Tersus Oscar Trek works well with Flux, as well as others like Trimble R12i.&#x20;

{% hint style="success" %}
We recommend a base station with L1/L2/L5/L6 band coverage for the best results.
{% endhint %}

{% hint style="info" %}
V2.11 or 3.X RINEX file is required for processing
{% endhint %}

{% hint style="warning" %}
The Freefly RTK base station is not compatible with Flux, as it doesn't always have enough overlap with the GNSS bands that Flux uses
{% endhint %}

#### Option 4: Reference Network

If you do not have your own base station, check that there is a nearby permanent station from which you can download a RINEX file after your flight. There are available several GNSS networks from which these RINEX files can be downloaded, such as [from UFCORS](https://geodesy.noaa.gov/UFCORS/).

{% hint style="info" %}
The further away the reference base station is, the less accurate your scan results will be
{% endhint %}

{% hint style="info" %}
V2.11 or 3.X RINEX file is required for processing&#x20;
{% endhint %}

## Install the Flux Mobile App on Pilot Pro

<figure><img src="../../../.gitbook/assets/flux-mobile-app-on-pilot-pro.jpg" alt="Flux Mobile App on Pilot Pro"><figcaption><p>Flux Mobile App on Pilot Pro</p></figcaption></figure>

The Flux Mobile App runs on the Pilot Pro and shows Flux status next to AMC, with Record and Stop on the controller. No iPad or ethernet cable is needed.

{% hint style="warning" %}
The Flux Mobile App requires **Flux Firmware v1.4.1 or later**. See [Flux Software](../maintenance/flux-software.md) to check your version and update.
{% endhint %}

1. Add the Flux app channel to the Freefly Updater. The Updater does not list the Flux Mobile App until this is done once.
   1. Connect the Pilot Pro to the internet via the wifi settings.
   2. Open the camera app on the tablet, scan this QR code, and copy the link when it pops up.

<figure><img src="../../../.gitbook/assets/flux-updater-repo-qr.png" alt="QR code for the Flux app channel" width="188"><figcaption><p>Flux app channel for the Freefly Updater</p></figcaption></figure>

3. Open the **Freefly Updater** app.
4. Go to _Settings > Repositories_ and tap _+ ADD REPOSITORIES_.
5. Paste the link you copied (or type [http://freefly-updater.freeflysystems.com/v1\_flux/stable\_repo/](http://freefly-updater.freeflysystems.com/v1_flux/stable_repo/)), then exit the Repository menu.
6. If asked, allow the Freefly Updater under _Install Unknown Apps_ in the tablet's settings.
7. Go to _Latest > Freefly Flux > Install_. See [App Updates](../../../controller/pilot-pro/maintenance/software-and-firmware-updates/#app-updates) if the app does not appear; the Updater may need a refresh.
8. Power on the aircraft with Flux attached and wait for the Pilot Pro to link to it.
9. Open the Flux Mobile App. The header shows **CONNECTED** once data is arriving from Flux.

<figure><img src="../../../.gitbook/assets/flux-mobile-app-connected.jpg" alt="Flux Mobile App connected to Flux"><figcaption><p>Connected to Flux, ready to record</p></figcaption></figure>

The app shows:

* **System**: Flux model, serial number and firmware version, free space on the USB drive, points per second, and sensor temperature.
* **Positioning**: RTK status, satellite count and horizontal accuracy for the left and right GNSS antennas.
* **Recording**: Record and Stop, elapsed time, file size, and the name of the current or last `.fluxScan` file.
* **Map**: the aircraft's path drawn as it flies.

{% hint style="success" %}
Use Android split screen to keep AMC and the Flux Mobile App side by side, so you can fly the mission and watch Flux on one screen.
{% endhint %}

## Connecting an iPad to Pilot Pro (legacy)

<details>

<summary>iPad connection steps</summary>

The Flux app can also show live Flux status on an iPad connected to the Pilot Pro. With the Flux Mobile App installed this is no longer needed for monitoring or recording. The steps are kept here for anyone still using it.

{% hint style="info" %}
Please note that only iPads with M-series chips will be able to process Flux data.

iPhone and Macs with M-series chips have also been known to work, but the app is only optimied for iPad.
{% endhint %}

In order for iPad to communicate with the Pilot Pro, it needs to connect via the ethernet port located on the back of the Pilot Pro. The Flux sensor comes included with the necessary USB-C to Ethernet cable that looks like this:

<figure><img src="../../../.gitbook/assets/image (39).png" alt="" width="188"><figcaption></figcaption></figure>

1. **Connect USB-C to iPad**

<figure><img src="../../../.gitbook/assets/image (40).png" alt="" width="375"><figcaption></figcaption></figure>

2. **Connect Ethernet to the RJ45 port of Pilot Pro**

<figure><img src="../../../.gitbook/assets/image (41).png" alt="" width="375"><figcaption></figcaption></figure>

{% hint style="info" %}
The shape of your radio and color of your ethernet cable may vary
{% endhint %}

3. **Doodle Labs Radio Only: Enable RJ45 Access**

{% hint style="success" icon="signal-stream" %}
If you have the Blue/NDAA variant of Astro or Alta X, the RJ45 port is disabled by default. To enable it, open the Pilot Pro app and navigate to Radio Settings > Advanced.
{% endhint %}

<figure><img src="../../../.gitbook/assets/image (43).png" alt=""><figcaption></figcaption></figure>

For more detailed instructions, see [Doodle RJ45 Ethernet Port](../../../controller/pilot-pro/operating-handbook/radio-modules/doodle-labs-radio-module/doodle-rj45-ethernet-port.md).

4. **Configure Ethernet Settings on iPad**

<figure><img src="../../../.gitbook/assets/image (42).png" alt=""><figcaption></figcaption></figure>

* In Settings > Ethernet, select your ethernet adapter (probably named `USB 10/100/1000 LAN` )
  * **Configure IP** > Set to Manual
  * **IP address**: 192.168.144.120
  * **Subnet Mask**: 255.255.255.0
  * Hit **Save** to apply

This only needs to be set once. The iPad will remember these settings for the future.

5. **Check The Connection**

On the iPad, open a browser (e.g. Safari) and go to `192.168.144.233`

If this page loads the Flux web UI, then your iPad has been successfully configured to communicate with Flux.

</details>

## Plan a mission in AMC <a href="#plan-a-mission-on-your-preferred-ground-station-app" id="plan-a-mission-on-your-preferred-ground-station-app"></a>

{% content-ref url="mission-planning-and-data-capture.md" %}
[mission-planning-and-data-capture.md](mission-planning-and-data-capture.md)
{% endcontent-ref %}
