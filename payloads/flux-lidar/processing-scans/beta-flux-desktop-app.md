---
description: >-
  The Flux app enables in-the-field processing to confirm you got the data you
  need while on site.
---

# Flux iPad App

### Requirements&#x20;

* iPadOS 26 or later is required for the Flux app
* Any M-series iPad has the compute power needed to process fluxscans
* We recommend having at least 2x the scan size of free storage on your iPad

{% hint style="info" %}
Most scans process in about 4x realtime. The newer your iPad model and the more storage you have, the faster processing will be
{% endhint %}

### Installing

Download the Freefly Flux app for free on the Apple App Store

<a href="https://apps.apple.com/us/app/freefly-flux/id6774787817" class="button primary">Download</a>

<figure><img src="../../../.gitbook/assets/Screenshot 2026-10-26 at 12.57.41 PM.png" alt=""><figcaption></figcaption></figure>

### Processing a Fluxscan

#### Import the file

The app automatically copies the file to the iPad's local storage. This is to improve processing speeds

<figure><img src="../../../.gitbook/assets/01-import-scan.gif" alt=""><figcaption></figcaption></figure>

#### Device Geometry

* Select the aircraft and isolator type you flew the mission with. This is important for calculating offsets from the GNSS antennas

<figure><img src="../../../.gitbook/assets/02-device-geometry (1).gif" alt=""><figcaption></figcaption></figure>

#### Set the Obs file source and CRS.

* If Flux was flown with NTRIP was used, this will be selected by default as 'embedded'
  * You can also use an external base station or CORS file. Ensure you have selected the correct coordinates for the base station point and CRS

{% hint style="info" %}
You'll need to specify the coordinate system of the NTRIP or OBS file you used
{% endhint %}

{% tabs %}
{% tab title="NTRIP RTK" %}
<figure><img src="../../../.gitbook/assets/03-obs-source-datum (2).gif" alt=""><figcaption></figcaption></figure>
{% endtab %}

{% tab title="Base Station" %}
<figure><img src="../../../.gitbook/assets/04-external-base-file (1).gif" alt=""><figcaption></figcaption></figure>
{% endtab %}
{% endtabs %}

* The Flux Desktop app can also process without a base station file

{% hint style="warning" %}
The scan may have a decrease in global/relative accuracy and sharpness compared to using an OBS file
{% endhint %}

#### Process

* First the GNSS data will use the NTRIP or OBS file to PPK the data for an accurate lidar trajectory. Then the lidar points are projected on to the trajectory, the strips are aligned, and the point cloud is built so it can be viewed on an iPad
* The flight path will turn different colors depending on the state of the PPK process for each sample.

<figure><img src="../../../.gitbook/assets/05-process (1).gif" alt=""><figcaption></figcaption></figure>

#### View

* Once the process is complete, you can view the scan in the View tab
* Adjust the color ramp, change between Height, Reflectivity, and Height+Reflectivity mode

<figure><img src="../../../.gitbook/assets/06-view-color-modes (1).gif" alt=""><figcaption></figcaption></figure>

<figure><img src="../../../.gitbook/assets/07-view-height-range.gif" alt=""><figcaption></figcaption></figure>

*   Advanced mode

    * Toggle on/off a map background

    <figure><img src="../../../.gitbook/assets/08-view-map-background.gif" alt=""><figcaption></figcaption></figure>

    *   Show flight path

        <figure><img src="../../../.gitbook/assets/09-view-flight-path.gif" alt=""><figcaption></figcaption></figure>
    *   Adjust rendering detail

        <figure><img src="../../../.gitbook/assets/10-view-render-detail.gif" alt=""><figcaption></figcaption></figure>

#### Export

* Select your export coordinate system
* Choose LAS or LAZ format
* Export to your selected storage location
  *

      <figure><img src="../../../.gitbook/assets/12-export-save.gif" alt=""><figcaption></figcaption></figure>



{% hint style="success" %}
The LAZ/LAS file is now ready to share and can be opened in a number of other programs for further analysis such as CloudCompare, Trimble Business Center, or LP360
{% endhint %}
