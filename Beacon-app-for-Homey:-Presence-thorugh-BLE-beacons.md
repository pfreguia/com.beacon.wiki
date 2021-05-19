Presence is one of the keys defining features of Homey allowing it to determine if someone is at home or not. Without presence it is pretty much impossible to create an effective home automation.  
There are several approaches with presence in our home. The Beacon app uses the proximity approach. Proximity is when a personal device (which can be associated with a specific person or object) is detected in the neighborhood of Homey. 
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Is Beacon app suitable for you?
if you can meet the following requirements, the answer is yes!  
* Everyone must carry a personal device when leaves home (or the one that doesn't carry one should set itself home/away). The personal device is a wearable BLE (Bluetooth Low Energy) device called beacon that periodically transmits an unique signal. The cost of a beacon varies from € 10 to € 30, depending on the associated quality and capabilities. Beacons are small and can be attached to a keychain. Thinnest beacons can be easily inserted in a wallet like a badge.
* The signal of the beacon is received directly by Homey thanks to its BLE transceiver. If the house is more than 150 square meters (1600 sq. ft), the beacon signal may not be strong enough to reach Homey from every zone of the house (when Homey and the Beacon app do not receive the signal for a while, they consider the person absent).
* The presence detection is very accurate however it is subject to a time delay. Using default parameters, the transition absent->present may require up to 25 seconds. The transition present->absent requires two minutes.

Not sure yet? You can install on your smartphone the [Beacon Simulator app](https://play.google.com/store/apps/details?id=net.alea.beaconsimulator). This will allow you to test the Beacon app without purchasing the beacons in advance.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> The proximity device: beacon  
A beacon is a small device that repeatedly transmits the same Bluetooth Low Energy (BLE) signal at regular intervals. This signal consists of a short sequence of bytes. The format of the sequence is defined by a protocol. The two most common protocols that beacons use are iBeacon by Apple and Eddystone by Google. The Beacon App supports both. Moreover, the Beacon App can use any generic BLE peripheral identifying it by the combination of address and name.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Buying beacons  
As the technology becomes more popular, a growing number of companies are looking to produce beacons.  
You can buy beacons from popular manufacturers straight from the web.  
The following table reports some characteristics of beacons tested with the Beacon app.
| Manufacturer | Models| iBeacon | Eddystone UID | Eddystone EID (secure, not-trackable version of Eddystone protocol) | Battery type and level in Homey | Pros | Cons | Max range (Through concrete) |
 --- | --- | --- | --- | --- | --- | --- | --- | ---
| [BlueUp](https://www.blueupbeacons.com/index.php?page=products) | Mini, Maxi, Forte, Tag, Sensor, Card | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | Very complete, they run out of the box | Cheap appearance | |
| [Feasycom](https://www.feasycom.net/beacon/) | FSC-BP108 | :heavy_check_mark: | :heavy_check_mark: | | :heavy_check_mark: | Small, waterproof, Bluetooth 5.1 | Not very strong signal | |
| iTag | | | | | | | | 5m |
| Keeper | | | | | | | | 8m |
| Lapa | | | | | | | | ?m |
| [Minew](https://www.minew.com/bluetooth-beacons) | C6, E8 | :heavy_check_mark: | :heavy_check_mark: | | :heavy_check_mark: | Compact casing, good price | Not very strong signal | |
| Needis | Mini | | | | | | | 3m |
| Tile | Mate, Pro | | | | | | | 8m |
| [Teltonika](https://teltonika-networks.com/products/accessories/bluetooth-sensors/) or [ELA Innovation](https://elainnovation.com/products-catalog/?lang=en) | Blue Slim ID | :heavy_check_mark: | :heavy_check_mark: | | | Very thin (2.4 mm), waterproof | Expensive (the battery is not replaceable) | | 

:information_source: The beacons must be configured with the tools provides by the Beacon manufacturer. Very often these tools are Smartphone apps that configure the beacon via Bluetooth. Make sure that the app for your smartphone type (whether it's Android or iOS) exists.  
:information_source: Some beacons must be configured via NFC; in this case, make sure your smartphone has a NFC reader.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Beacon configuration
Beacons are not just proximity devices. They are versatile devices used on several application fields (location services, contact tracing, asset tracking, ...). As such, they have many configuration parameters to better fit the application context.  
You must properly configure your beacon parameters in order to achieve the expected performances with Beacon app.  
Next sections provide useful information about beacon parameters and helps you set correct parameter values.  
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> iBeacon or Eddystone? 
You can freely choose your preferred protocol. If you own an iPhone and aim to use the beacon with other apps of your smartphone, the most natural choice is iBeacon. If you own an Android smartphone, for the same reason the most obvious choice is Eddystone. Both protocols require an unique identifier. In some cases, the beacon is factory-configurated with an unique identifier. In other cases, the configuration app requires you provider an unique identifier. The unique identifier required by iBeacon and Eddystone is a hexadecimal string (a string composed by digits and letters from a to f, case insensitive) whose length is 32 chars. How to generate a string supposed to be unique in the world? You can visit the site http://www.uuidgenerator.net in order to obtain as much unique identifiers as you want.
The site generates unique identifiers in UUID format that is exactly the format expected by iBeacon. For example:  
`0a29e767-b86f-4894-9a5a-e2c7c9137f78`  
In order to transform an UUID in an unique identifiers for Eddystone, you must remove the hyphens and split the string in two substrings of 20 and 12 char. For example:  
`0a29e767b86f48949a5a e2c7c9137f78`  
The first substring Is the Eddystone namespace the second substring is the Eddystone instance.  
Note: iBeacon protocol requires a major and a minor number also. These numbers are useful only for location services, not for the Beacon app. You can enter 0 and 0 or you can enter two numbers you like from 0 to 65535.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Transmitted signals  
A beacon is often capable to transmit (advertise) more than one signal (frame) by interleaving the signals in slots. For example, a beacon can interleave an iBeacon frame, an Eddystone Frame, a proprietary sensor frame, ... The more frames are interleaved the greater the energy consumed. For this reason, it is recommended to configure and activate just a single frame (i.e. the iBeacon signal or Eddystone signal explained in the previous paragraph).
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> The “connectable” signal 
By default, the beacons that are configurable via Bluetooth, periodically transmit a “connectable” frame that allows the connection for configuring the device.  
Periodically transmitting this information also consumes energy. Furthermore, if you do not change the default public password, everybody can easily connect your beacon.  
For such reasons you can disable the “connectable” frame. Keep in mind that, when the device is not-connectable, you cannot configure it via Bluetooth. Every manufacturer provides a procedure for making its devices temporarily connectable. The procedure varies from device to device. For example: some beacons have a small button; other beacons require to be power-cycled and are connectable for the first seconds after the power-cycle; other beacons require to be shaken: the built-in accelerometer makes the device temporarily connectable.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Period of the transmitted signal 
We explained that a beacon is a device that repeatedly transmits the same signal but, which is the right period (i.e. the interval between two transmissions) for Beacon app?
If you use the Beacon app with the default configuration parameter values (strongly recommended), the recommended period is 1 second (frequency = 1 hz). Shortening the period (frequency > 1 hz) has no advantages and consumes more energy. Lengthening the period (frequency < 1 hz) can cause Homey to miss some advertisement and, consequently, decreases the presence detection reliability.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Strength of the transmitted signal 
All beacons allow you to configure the signal strength. Which is the right signal strength for the Beacon app? The right signal strength is a trade-off between presence detection reliability and power consumption.
If Homey is located in a small apartment a medium-strength signal will be enough to reliably detect the beacon. If Homey is located in a house with thick concrete walls, a very strong signal is required.
The following table might help you choose the correct value.
| Power value | Range (meters) |
| --- | --- |
| -30 dBm | 2 |
| -20 dBm | 4 |
| -16 dBm | 10 |
| -12 dBm | 20 |
| -8 dBm | 30 |
| -4 dBm | 40 |
| 0 dBm | 60 |
| 4 dBm | 70 |

If you are uncertain about the correct value, we recommend you a 0 dBm power value.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Security
A beacon is a simple device that constantly emits the same identifier as a Bluetooth signal. Furthermore, all communication with a beacon happens “in the clear” and isn’t encrypted. Anyone can listen to your beacon and captures your beacons’ identifier.  
Having captured the information, an attacker may clone your beacons. Cloning consists of copying your beacon configuration and putting it into another beacon to mislead your Homey.  
Hasn’t any manufacturer fixed this security issue?  
The solution is to use a pseudo-random identifier that changes periodically. Only authorized apps in possession of a special key can resolve the pseudo-random to a “real” one.  
The solution is conceptually simple but it is difficult to put it into practice.  
A quite complex centralized infrastructure is needed: the core is a public resolver service for registered beacons; it involves a registration process for sharing an encryption key between service and beacon. The registration process involves an authentication and authorization process (only authorized users can register their beacons; only authorized apps can resolve the real identity of a previously registered beacon). 
The beacon itself needs a special firmware; it must store in a secure way the shared encryption key; it must implement a time counter for rotating the advertised pseudo-random identifier; the time counter must be able to recover from a power loss condition.
Today, only a few manufacturers provide secure beacons: Tile (since 2019) and Apple AirTag (since 2021) with their “closed” tracking solutions (not presence solutions); Kontakt.io provides an “open” solution with a public SDK and a public discover services that works with their beacons. In 2016 Google proposed the Eddystone EID solution but recently the service has been downsized several times (too complex for manufacturer, developers and users?)  
To sum up, today the Beacon App is not able to provide a “secure” solution. If Beacon App users were interested, the only way forward would be the Kontakt.io beacons.
## <img src="https://github.com/koktaildotcom/com.beacon/blob/master/assets/icon.svg" alt="drawing" width="20"/> Final caveats
The beacons might be tracked and cloned. Do not use the presence in flows that weaken the home security. Some good automation examples:
* When the first person came home, turn the heating on: OK (not related to home security).
* When the last person left home, lock the door lock: OK (home security enhancement).
* At 11 PM, if all family members are at home, arm the outdoor alarm system: OK (another home security improvement).
