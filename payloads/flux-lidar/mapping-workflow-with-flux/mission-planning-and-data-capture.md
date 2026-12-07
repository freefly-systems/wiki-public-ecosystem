# Mission Planning and Data Capture

## Plan a mission in AMC

{% hint style="success" %}
Flux sensor presets are available in AMC under the camera presets. Update to AMC version 1.36.22 or later
{% endhint %}

In AMC, go to the plan screen and tap Pattern --> Survey or Corridor Scan and draw out the area you would like to scan.

Next, select your Flux variant under the camera settings. This will apply the default settings for Flux and simplify the mission planning process.

<figure><img src="../../../.gitbook/assets/image (181).png" alt=""><figcaption></figcaption></figure>

We recommend the following mission settings for Flux:

|                  | Flux H1                                                                                         | Flux L1 \[EOL]                                                                                  | Flux O1                                                                                         |
| ---------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Flight Height    | Between 20 m to 150 m, depending on surrounding obstacles.                                      | Between 20 m to 150 m, depending on surrounding obstacles.                                      | Between 20 m to 100 m, depending on surrounding obstacles.                                      |
| Track Separation | Set automatically if Flux H1 is selected                                                        | Set automatically if Flux L1 is selected                                                        | Set automatically if Flux O1 is selected                                                        |
| Speed            | 2 to 15 m/s, depending on the point density required. The slower, the higher the point density. | 2 to 10 m/s, depending on the point density required. The slower, the higher the point density. | 2 to 15 m/s, depending on the point density required. The slower, the higher the point density. |

### Mapping Tips

* In general, long tracks using the preset mission profiles deliver the best results. A crosshatch mission isn't usually necessary unless your scan area has lots of vertical features such as tall skinny buildings or complex geometry.

### Power Line/Corridor Scan Tips

For the best performance on picking up power lines in the scan:

* Place the corridor path _directly_ over the power lines,. Flux can struggle to pick up powerlines from off-nadir angles
* Don't fly higher than is needed for safety, as power lines become harder to detect as the distance increases

{% hint style="success" %}
Protip: you can fly a quick scan at higher altitudes that is fast, and process it to have a good measurement of obstacles/transmission tower heights. Then plan the actual mission using this info to get closer and fly slower for the required level of detail
{% endhint %}

## Start LiDAR capture and execute the mission <a href="#start-lidar-capture-and-execute-the-mission" id="start-lidar-capture-and-execute-the-mission"></a>

When you are ready to execute your planned mission, power on the drone. The LiDAR sensor will start loading, and the LED will blink blue. Once it is ready for data capture, the LED will turn solid green. All LED colors are listed in [Payload Overview](../payload-overview/).

Open the **Flux Mobile App** on the Pilot Pro (see [Setup](setup.md#install-the-flux-mobile-app-on-pilot-pro)). It shows the Flux status:

* GNSS satellites and accuracy for the left and right antennas
* Points per second
* USB storage remaining
* Internal temperature

If you are using an iPad connected to the Pilot Pro, the Freefly Flux app shows the same information.

<figure><img src="../../../.gitbook/assets/flux-mobile-app-split-screen-amc.jpg" alt="Flux Mobile App and AMC in split screen on Pilot Pro"><figcaption><p>Flux Mobile App recording next to AMC in split screen, mid-mission</p></figcaption></figure>

{% hint style="success" %}
Flux relies heavily on GNSS for good performance

For the best results, wait for the left and right GNSS modules to both have 20+ satellites for >1 minute before starting to record and takeoff
{% endhint %}

When using the Flux App on Pilot Pro, Flux will automatically start recording on takeoff, and stop on landing. There is no need for calibration figures or particular paths.

{% hint style="info" %}
The L1 will likely display 0 pts (red) while the aircraft is on the ground. This is normal, the L1 minimum range is 1 meter and L1 will be able to collect points while flying.
{% endhint %}

After landing, Flux will automatically stop recording after about 5-10s. The LED will start blinking magenta, indicating the Flash Drive is busy. Once it is ready, the LED will go back to solid green.

## Process your LiDAR data in the field just after landing <a href="#process-your-lidar-data-in-the-field-just-after-landing" id="process-your-lidar-data-in-the-field-just-after-landing"></a>

Remove the Flash Drive from the LiDAR sensor and process the scan.

{% content-ref url="../processing-scans/" %}
[processing-scans](../processing-scans/)
{% endcontent-ref %}
