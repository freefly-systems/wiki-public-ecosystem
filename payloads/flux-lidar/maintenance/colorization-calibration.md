# Colorization Calibration

<figure><img src="../../../.gitbook/assets/image (57).png" alt=""><figcaption></figcaption></figure>

With Flux firmware 2.0 release, we're pleased to announce RGB colorization is available. Depending on when your Flux was shipped, you may or may not need to calibrate the camera.&#x20;

{% tabs %}
{% tab title="New Flux units shipped Nov 2026 or later" %}
Flux units shipped starting Nov 2026 have firmware 2.0 already installed, and have a factory calibration for the camera, which is needed to enable colorization.&#x20;

No action is needed to enable colorization.&#x20;
{% endtab %}

{% tab title="Flux units shipped before Nov 2026" %}
As we have developed our colorization workflow we have discovered that camera focus and alignment is critical to get optimum results. We want every flux package in the field to perform to our high standards, this means colorization accurate enough to to differentiate colors 2 to 5 pixels apart.&#x20;

\
Some of the early Flux units we have shipped did not complete a camera / lens calibration to the current spec and we would like to fix that by recalibrating your unit at the factory.

\
This process is optional, but will likely result in higher quality colorization of final scans. Importantly it will not impact scan quality, only colorization. We need your unit back for about one to two weeks (weather depending) to align, test, and QC your unit.&#x20;

\
If you are interested in doing this, its free, and you can setup it up by emailing [support@freeflysystems.com](mailto:support@freeflysystems.com)
{% endtab %}
{% endtabs %}



If your unit does need to be calibrated, we highly recommend sending it to Freefly for calibration, but if you are unable to, the process for an in-field calibration is detailed below:

### In-Field calibration

You need to install the firmware, and then fly a flight with it and send us the fluxscan file, and we will send you a calibration file to put on your unit.

{% hint style="success" %}
Units shipped after Oct 2026 are calibrated from the factory and do not require this process
{% endhint %}

{% hint style="warning" %}
Some Flux units shipped before Nov 2026 may have issues with the camera hardware, and may required being sent back to Freefly anyway.&#x20;
{% endhint %}

{% stepper %}
{% step %}
### Update your Flux to Firmware 2.0

{% content-ref url="flux-software.md" %}
[flux-software.md](flux-software.md)
{% endcontent-ref %}
{% endstep %}

{% step %}
### Fly a calibration mission&#x20;

Please fly a flight that is&#x20;

* At least 7 minutes long
* Overflies some area where there are clearly visible references such as parking stripes.
* Within one flight, fly at 5 m/s in a lawnmower pattern over the site at 50m altitude (if permissible), then have the drone fly over the same area in the same flight at 70m altitude. Longer flights may improve results.

<figure><img src="../../../.gitbook/assets/image (54).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
### Send the .fluxscan to Freefly for calibration

Upload the .fluxscan to dropbox, google drive, or similar and submit a support ticket with [support@freeflysystems.com](https://freeflysystems.com/contact)&#x20;
{% endstep %}

{% step %}
### Load the calibration file on to your Flux

We will process your scan and calibrate the camera, then reply to you with the calibration file. This process usually has a \~2 week turn around time.&#x20;

1. Remove USB drive from Flux. Clear the USB drive and copy the included file to the USB drive.
2. Insert the USB drive into Flux. Boot up Flux installed on an aircraft. The firmware automatically copies the cal file. The file gets renamed to .INSTALLED (or .ERROR) afterward.
3. The new cal takes affect on the next recording.

{% hint style="success" %}
After the calibration file has been copied to the lidar, it can be removed from the USB drive
{% endhint %}
{% endstep %}

{% step %}
### Fly and process scans on the Desktop Flux App

The Desktop app will autodetect the calibration file and photos taken during the flight, and process the RGB view of your scan
{% endstep %}
{% endstepper %}

