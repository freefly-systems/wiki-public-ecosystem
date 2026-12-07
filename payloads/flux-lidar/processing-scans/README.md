# Processing Scans

Flux scans are stored on the USB drive after landing. There are two ways to process a scan, depending on what is desired:&#x20;

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th></th><th data-hidden data-card-cover data-type="image">Cover image</th></tr></thead><tbody><tr><td>M-series iPad</td><td>In-field processing</td><td>LAZ/LAS export</td><td>Fast-alignment algorithm</td><td>-</td><td>-</td><td>-</td><td>-</td><td>-</td><td>Cropped to 90 deg FOV</td><td><a href="../../../.gitbook/assets/Screenshot 2026-10-09 at 11.31.47 AM.png">Screenshot 2026-10-09 at 11.31.47 AM.png</a></td></tr><tr><td>Mac, Windows, Linux </td><td>Desktop processing</td><td>LAZ/LAS export</td><td>Fast-alignment algorithm</td><td>SLAM alignment</td><td>Fly through editor</td><td>Filtering controls</td><td>Colorization</td><td>Measuring/Slice tool</td><td>Up to 360 degree FOV coverage</td><td><a href="../../../.gitbook/assets/Screenshot 2026-10-09 at 11.29.16 AM.png">Screenshot 2026-10-09 at 11.29.16 AM.png</a></td></tr></tbody></table>

{% content-ref url="beta-flux-desktop-app-1.md" %}
[beta-flux-desktop-app-1.md](beta-flux-desktop-app-1.md)
{% endcontent-ref %}

{% content-ref url="beta-flux-desktop-app.md" %}
[beta-flux-desktop-app.md](beta-flux-desktop-app.md)
{% endcontent-ref %}



Either app can output a LAS or LAZ file with the following fields:

* Reflectivity/Intensity
* GPS time
* Number of Returns (how many echos that pulse got)
* Return Number (which echo of the laser is this point)

