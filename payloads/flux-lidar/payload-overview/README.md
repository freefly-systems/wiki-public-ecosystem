# Payload Overview

If you purchased the Ready to Scan bundle, learn more about it here:&#x20;

{% content-ref url="flux-ready-to-scan-bundle.md" %}
[flux-ready-to-scan-bundle.md](flux-ready-to-scan-bundle.md)
{% endcontent-ref %}

## Main Features

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td><strong>Flux H1</strong></td><td>300 m Range</td><td>-</td><td>Triple Return</td><td>Dual Full-band Receivers L1/L2/L5/L6</td><td>360° x 40° FOV</td><td>715 grams</td><td><a href="../../../.gitbook/assets/freefly-flux-lidar-specs-h1.jpg">freefly-flux-lidar-specs-h1.jpg</a></td></tr><tr><td><strong>Flux O1</strong></td><td>200 m Range</td><td>NDAA Compliant </td><td>Dual Return</td><td>Dual Full-band Receivers L1/L2/L5/L6</td><td>360° x 42.4° FOV</td><td>663 grams</td><td><a href="../../../.gitbook/assets/freefly-flux-lidar-specs-o1.jpg">freefly-flux-lidar-specs-o1.jpg</a></td></tr><tr><td><p><strong>Flux L1</strong> </p><p><em>(No longer in production)</em></p></td><td>450 m Range</td><td>-</td><td>Triple Return</td><td>Dual Full-band Receivers L1/L2/L5/L6</td><td>70° x 77° FOV</td><td>715 grams</td><td><a href="../../../.gitbook/assets/freefly-flux-lidar-specs-l1.jpg">freefly-flux-lidar-specs-l1.jpg</a></td></tr></tbody></table>

## Interfaces and Connectors

<figure><img src="../../../.gitbook/assets/interfaces &#x26; connectors.png" alt=""><figcaption><p>Flux interfaces and connectors</p></figcaption></figure>

**Main Interface**

Flux uses the Smart Dovetail connector for easy plug-and-play connection to the Freefly Astro and Alta X Gen2 drones.&#x20;

**GNSS Modules**

Flux requires two external Dual Full-band GNSS receivers (L1/L2/L5/L6) with active antennas to operate and achieve optimal results. These GNSS modules and cables are included with the sensor and connect to 7 pin Lemo connectors on the side of Flux.

**USB-C**

Flux captures its data as a .fluxScan file that gets stored on an external USB-C Flash Drive (included).

{% hint style="info" %}
Any USB-C flash drive can be used as long as it's rated for U1 speed or faster and fits into the slot on the Flux. Drives require formatting as exfat
{% endhint %}

**Status LED**

The color code of this LED indicates the operational state of the LiDAR sensor and has the following meanings:

<table data-header-hidden><thead><tr><th align="right"></th><th width="249"></th><th></th></tr></thead><tbody><tr><td align="right"><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FdCjObRNycudiUoGxd8H4%2Fuploads%2FOtUUeXkhfx66sXm6bn28%2Fblue.png?alt=media&#x26;token=999289e1-3d69-4d89-b7d4-b2620c4b54f1" alt="" data-size="line"></td><td>Blinking Blue</td><td>Sensor loading</td></tr><tr><td align="right"><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FdCjObRNycudiUoGxd8H4%2Fuploads%2Fq66HlJfrtQVvIaJfDoqy%2Fyellow.png?alt=media&#x26;token=cb38ed89-fb0d-4fcb-acd3-d38a621c9383" alt="" data-size="line"></td><td>Blinking Yellow</td><td>GNSS starting and acquiring satellites</td></tr><tr><td align="right"><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FdCjObRNycudiUoGxd8H4%2Fuploads%2FkN4Z038eVTNDY5xbumMj%2Fmagenta.png?alt=media&#x26;token=6cd3b3a6-f573-4a10-83f9-544bdcb8b1ee" alt="" data-size="line"></td><td>Blinking Magenta</td><td>Flash drive missing, not ExFAT formatted, or busy offloading data</td></tr><tr><td align="right"><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FdCjObRNycudiUoGxd8H4%2Fuploads%2FULg4zqxa6aVKIiCAjtPx%2Fgreen.png?alt=media&#x26;token=b6d1b197-612b-477e-8123-106e092976f3" alt="" data-size="line"></td><td>Solid Green</td><td>Sensor ready to start LiDAR capture</td></tr><tr><td align="right"><img src="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FdCjObRNycudiUoGxd8H4%2Fuploads%2F0wgDLOiN8jKDdMWw2Btv%2Fred.png?alt=media&#x26;token=7b84228b-12b1-4a61-96b6-c4376d3d93f9" alt="" data-size="line"></td><td>Solid Red</td><td>Sensor recording</td></tr></tbody></table>

{% hint style="success" %}
Detailed status is shown in the Flux Mobile App on the Pilot Pro, or in the Freefly Flux app on a connected iPad
{% endhint %}

**REC Button**

The REC Button start/stops the capture of the LiDAR data. When the Status LED is green, push to start recording. When the Status LED is red, push to stop recording.

{% hint style="success" %}
Recording can also be started and stopped from the Flux Mobile App on the Pilot Pro, or from the Freefly Flux app on a connected iPad.
{% endhint %}

**Camera**

Point clouds from Flux can be colorized using the onboard RGB 20MP camera

{% hint style="info" %}
Colorization is only enabled on the Desktop processing app.&#x20;
{% endhint %}



**Data Processing**&#x20;

Data from Flux can be easily processed either **in the field on an iPad** using the Flux Mobile App, or on a Desktop using the Flux Desktop app with additional capabilities like SLAM and colorization. &#x20;

{% tabs %}
{% tab title="iPad App/Field Processing" %}
The Flux iPad app can process scans about 4x faster than realtime (20 minute flight takes \~5 minutes to process) and can be used to confirm data quality while still onsite to ensure you captured the desired result.

Scans can be configured, processed, previewed, and exported to LAS/LAZ on the iPad. Any M-series iPad running iPadOS 26 or later is compatible with the Flux Mobile app&#x20;
{% endtab %}

{% tab title="Desktop App/Post Processing" %}
The Flux Desktop app can process scans with SLAM for higher accuracy, colorize point clouds using the RGB camera, and provides additional filtering and analysis tools not found in the iPad app.&#x20;

The app is available for Mac, Windows, and Linux machines. We recommend at least 32GB or RAM for processing.&#x20;
{% endtab %}
{% endtabs %}

<br>
