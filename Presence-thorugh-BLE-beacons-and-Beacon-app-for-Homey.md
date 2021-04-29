Presence is one of the keys defining features of Homey allowing it to determine if someone is at home or not. Without presence it is pretty much impossible to create an effective home automation. agree!
There are several approaches with presence in our home. The Beacon app uses the proximity approach. Proximity is when a personal device (which can be associated with a specific person or object) is detected in the neighborhood of Homey. 
the app supports only ble beaons and not other wareables.

## Requirements of Beacon app
* Everyone must carry a personal device when leaves home. or the one that doesn't cary one should set itself home/away The personal device is a wearable BLE (Bluetooth Low Energy) device called beacon that periodically transmits an unique signal. The cost of a beacon varies from € 10 to € 30, depending on the associated quality and capabilities. Beacons are small and can be attached to a keychain. Thinnest beacons can be easily inserted in a wallet like a badge.
* The signal of the beacon is received directly by Homey thanks to its BLE transceiver. If the house is more than 150 square meters (1600 sq. ft), the beacon signal may not be strong enough to reach Homey from every zone of the house (when Homey and the Beacon app do not receive the signal for a while, they consider the person absent).
* The presence detection is very accurate however it is subject to a time delay. Using default parameters, the transition absent->present may require up to 25 seconds. The transition present->absent requires two minutes
	
If you are not sure that those requirements meet your expectations, you can install on your smartphone a beacon simulator app (https://play.google.com/store/apps/details?id=net.alea.beaconsimulator). This allows you to test the Beacon app without purchasing the beacons.

## The proximity device: beacon  
A beacon is a small device that repeatedly transmits the same Bluetooth Low Energy (BLE) signal at regular intervals. This signal consists of a short sequence of bytes. The format of the sequence is defined by a protocol. The two most common protocols that beacons use are iBeacon by Apple and Eddystone by Google. The Beacon App supports both. Moreover, the Beacon App can use any generic BLE peripheral identifying it by the combination of address and name.

Buying beacons  
You can add the `generic beacons` i documentated in the readme.
Beacon name	Max range (through concrete)
Tile Pro	8m
Tile Mate	8m
Nordic nRF51822	5m
Keeper	8m
iTag	5m
Nedis mini	3m
Lapa	?m

As the technology becomes more popular, a growing number of companies are looking to produce beacons.
You can buy beacons from popular manufacturers straight from the web.
The following table reports some characteristics of beacons tested with the Beacon app.
Manufacturer	Models	iBeacon	Eddystone UID	Eddystone EID (secure, not -trackable version of Eddystone protocol)	Battery type and level in Homey	Pros	Cons
BlueUp	Mini, Maxi, Forte, Tag, Sensor, Card	x	x	x	x	Very complete, they run out of the box	Cheap appearance
Minew	C6, E8	x	x	 	 	Compact casing, good price	Not very strong signal
Teltonika or ELA Innovation	Blue Slim ID	x	x	 	 	Very thin (2.4 mm), waterproof	Expensive (the battery is not replaceable)
Some hints: the beacons must be configured with the tools provides by the Beacon manufacturer. Very often these tools are Smartphone apps that configure the beacon via Bluetooth. Make sure that the app for your smartphone type (whether it's Android or iOS) exists.
Some beacons must be configured via NFC; in this case, make sure your smartphone has a NFC reader.
Configuration: iBeacon or Eddystone? 
I think that for an community app this is way to technical. I suggest you move it to technical documentation
You can freely choose your preferred protocol. If you own an iPhone and aim to use the beacon with other apps of your smartphone, the most natural choice is iBeacon. If you own an Android smartphone, for the same reason the most obvious choice is Eddystone. Both protocols require an unique identifier. In some cases, the beacon is factory-configurated with an unique identifier. In other cases, the configuration app requires you provider an unique identifier. The unique identifier required by iBeacon and Eddystone is a hexadecimal string (a string composed by digits and letters from a to f, case insensitive) whose length is 32 chars. How to generate a string supposed to be unique in the world? You can visit the site http://www.uuidgenerator.net in order to obtain as much unique identifiers as you want.
The site generates unique identifiers in UUID format that is exactly the format expected by iBeacon. For example:
0a29e767-b86f-4894-9a5a-e2c7c9137f78
In order to transform an UUID in an unique identifiers for Eddystone, you must remove the hyphens and split the string in two substrings of 20 and 12 char. For example:
0a29e767b86f48949a5a e2c7c9137f78
The first substring Is the Eddystone namespace the second substring is the Eddystone instance.
Note: iBeacon protocol requires a major and a minor number also. These numbers are useful only for location services, not for the Beacon app. You can enter 0 and 0 or you can enter two numbers you like from 0 to 65535.

Transmitted signals  
I think that for an community app this is way to technical. I suggest you move it to technical documentation
A beacon is often capable to transmit (advertise) more than one signal (frame) by interleaving the signals in slots. For example, a beacon can interleave an iBeacon frame, an Eddystone Frame, a proprietary sensor frame, … The more frames are interleaved the greater the energy consumed. For this reason, it is recommended to configure and activate just a single frame (i.e. the iBeacon signal or Eddystone signal explained in the previous paragraph).

The “connectable” signal 
I think that for an community app this is way to technical. I suggest you move it to technical documentation
By default, the beacons that are configurable via Bluetooth, periodically transmit a “connectable” frame that allows the connection for configuring the device.
Periodically transmitting this information also consumes energy. Furthermore, if you do not change the default public password, everybody can easily connect your beacon.
For such reasons you can disable the “connectable” frame. Keep in mind that, when the device is not-connectable, you cannot configure it via Bluetooth. Every manufacturer provides a procedure for making its devices temporarily connectable. The procedure varies from device to device. For example: some beacons have a small button; other beacons require to be power-cycled and are connectable for the first seconds after the power-cycle; other beacons require to be shaken: the built-in accelerometer makes the device temporarily connectable.

Period of the transmitted signal 
I think that for an community app this is way to technical. I suggest you move it to technical documentation
We explained that a beacon is a device that repeatedly transmits the same signal but, which is the right period (i.e. the interval between two transmissions) for Beacon app?
If you use the Beacon app with the default configuration parameter values (strongly recommended), the recommended period is 1 second (frequency = 1 hz). Shortening the period (frequency > 1 hz) has no advantages and consumes more energy. Lengthening the period (frequency < 1 hz) can cause Homey to miss some advertisement and, consequently, decreases the presence detection reliability.

Strength of the transmitted signal 
I think that for an community app this is way to technical. I suggest you move it to technical documentation
All beacons allow you to configure the signal strength. Which is the right signal strength for the Beacon app? The right signal strength is a trade-off between presence detection reliability and power consumption.
If Homey is located in a small apartment a medium-strength signal will be enough to reliably detect the beacon. If Homey is located in a house with thick concrete walls, a very strong signal is required.
The following table might help you choose the correct value.
Power value	Range (meters)
-30 dBm	2
-20 dBm	4
-16 dBm	10
-12 dBm	20
-8 dBm	30
-4 dBm	40
0 dBm	60
4 dBm	70
If you are uncertain about the correct value, we recommend you a 0dBm power value.

Good point!!
Final caveats
The beacons (except Eddystone EID) might be tracked and duplicated. Do not use the presence in flows that weaken the home security. Examples:
•	When the first person came home, turn the heating on: OK (not related to home security).
•	When the last person left home, lock the door lock: OK (home security enhancement).
•	At 11 PM, if all family members are at home, arm the outdoor alarm system: OK (home security improvement).



________________________________________
Van: Piero Freguia Tiscali <pfreguia@tiscali.it>
Verzonden: vrijdag 17 juli 2020 08:41
Aan: 'Leendert De Kok' <koktaildotcom@hotmail.com>
Onderwerp: Kurzes Benutzerhandbuch 
 
Hello Leendert,
I promised you a short user guide for the new beacons. This is the draft.
 
Best Regards
 
Piero Freguia
________________________________________
 
Presence is one of the keys defining features of Homey allowing it to determine if someone is at home or not. Without presence it is pretty much impossible to create an effective home automation.
There are several approaches with presence in our home. The Beacon app uses the proximity approach. Proximity is when a personal device (which can be associated with a specific person) is detected in the neighborhood of Homey.
Requirements of Beacon app
•	Everyone must carry a personal device when leaves home. The personal device is a wearable BLE (Bluetooth Low Energy) device called beacon that periodically transmits an unique signal. The cost of a beacon varies from € 10 to € 30, depending on the associated quality and capabilities. Beacons are small and can be attached to a keychain. Thinnest beacons can be easily inserted in a wallet like a badge. 
•	The signal of the beacon is received directly by Homey thanks to its BLE transceiver. If the house is more than 150 square meters (1600 sq. ft), the beacon signal may not be strong enough to reach Homey from every zone of the house (when Homey and the Beacon app do not receive the signal for a while, they consider the person absent).
•	The presence detection is very accurate however it is subject to a time delay. Using default parameters, the transition absent->present may require up to 25 seconds. The transition present->absent requires two minutes.
If you are not sure that those requirements meet your expectations, you can install on your smartphone a beacon simulator app (https://play.google.com/store/apps/details?id=net.alea.beaconsimulator). This allows you to test the Beacon app without purchasing the beacons.
The proximity device: beacon
A beacon is a small device that repeatedly transmits the same Bluetooth Low Energy (BLE) signal at regular intervals. This signal consists of a short sequence of bytes. The format of the sequence is defined by a protocol. The two most common protocols that beacons use are iBeacon by Apple and Eddystone by Google. The Beacon App supports both. Moreover, the Beacon App can use any generic BLE peripheral identifying it by the combination of address and name.
Buying beacons
As the technology becomes more popular, a growing number of companies are looking to produce beacons.
You can buy beacons from popular manufacturers straight from the web.
The following table reports some characteristics of beacons tested with the Beacon app.
Manufacturer	Models	iBeacon	Eddystone UID	Eddystone EID (secure, not -trackable version of Eddystone protocol)	Battery type and level in Homey	Pros	Cons
BlueUp	Mini, Maxi, Forte, Tag, Sensor, Card	x	x	x	x	Very complete, they run out of the box	Cheap appearance
Minew	C6, E8	x	x	 	 	Compact casing, good price	Not very strong signal
Teltonika or ELA Innovation	Blue Slim ID	x	x	 	 	Very thin (2.4 mm), waterproof 	Expensive (the battery is not replaceable)
Some hints: the beacons must be configured with the tools provides by the Beacon manufacturer. Very often these tools are Smartphone apps that configure the beacon via Bluetooth. Make sure that the app for your smartphone type (whether it's Android or iOS) exists.
Some beacons must be configured via NFC; in this case, make sure your smartphone has a NFC reader.
Configuration: iBeacon or Eddystone?
You can freely choose your preferred protocol. If you own an iPhone and aim to use the beacon with other apps of your smartphone, the most natural choice is iBeacon. If you own an Android smartphone, for the same reason the most obvious choice is Eddystone. Both protocols require an unique identifier. In some cases, the beacon is factory-configurated with an unique identifier. In other cases, the configuration app requires you provider an unique identifier. The unique identifier required by iBeacon and Eddystone is a hexadecimal string (a string composed by digits and letters from a to f, case insensitive) whose length is 32 chars. How to generate a string supposed to be unique in the world? You can visit the site http://www.uuidgenerator.net in order to obtain as much unique identifiers as you want.
The site generates unique identifiers in UUID format that is exactly the format expected by iBeacon. For example:
0a29e767-b86f-4894-9a5a-e2c7c9137f78
In order to transform an UUID in an unique identifiers for Eddystone, you must remove the hyphens and split the string in two substrings of 20 and 12 char. For example:
0a29e767b86f48949a5a e2c7c9137f78
The first substring Is the Eddystone namespace the second substring is the Eddystone instance.
Note: iBeacon protocol requires a major and a minor number also. These numbers are useful only for location services, not for the Beacon app. You can enter 0 and 0 or you can enter two numbers you like from 0 to 65535.
Transmitted signals
A beacon is often capable to transmit (advertise) more than one signal (frame) by interleaving the signals in slots. For example, a beacon can interleave an iBeacon frame, an Eddystone Frame, a proprietary sensor frame, … The more frames are interleaved the greater the energy consumed. For this reason, it is recommended to configure and activate just a single frame (i.e. the iBeacon signal or Eddystone signal explained in the previous paragraph).
The “connectable” signal
By default, the beacons that are configurable via Bluetooth, periodically transmit a “connectable” frame that allows the connection for configuring the device.
Periodically transmitting this information also consumes energy. Furthermore, if you do not change the default public password, everybody can easily connect your beacon.
For such reasons you can disable the “connectable” frame. Keep in mind that, when the device is not-connectable, you cannot configure it via Bluetooth. Every manufacturer provides a procedure for making its devices temporarily connectable. The procedure varies from device to device. For example: some beacons have a small button; other beacons require to be power-cycled and are connectable for the first seconds after the power-cycle; other beacons require to be shaken: the built-in accelerometer makes the device temporarily connectable.
Period of the transmitted signal
We explained that a beacon is a device that repeatedly transmits the same signal but, which is the right period (i.e. the interval between two transmissions) for Beacon app?
If you use the Beacon app with the default configuration parameter values (strongly recommended), the recommended period is 1 second (frequency = 1 hz). Shortening the period (frequency > 1 hz) has no advantages and consumes more energy. Lengthening the period (frequency < 1 hz) can cause Homey to miss some advertisement and, consequently, decreases the presence detection reliability.
Strength of the transmitted signal
All beacons allow you to configure the signal strength. Which is the right signal strength for the Beacon app? The right signal strength is a trade-off between presence detection reliability and power consumption.
If Homey is located in a small apartment a medium-strength signal will be enough to reliably detect the beacon. If Homey is located in a house with thick concrete walls, a very strong signal is required. 
The following table might help you choose the correct value.
Power value	Range (meters)
-30 dBm	2
-20 dBm	4
-16 dBm	10
-12 dBm	20
-8 dBm	30
-4 dBm	40
0 dBm	60
4 dBm	70
If you are uncertain about the correct value, we recommend you a 0dBm power value.
Final caveats
The beacons (except Eddystone EID) might be tracked and duplicated. Do not use the presence in flows that weaken the home security. Examples:
•	When the first person came home, turn the heating on: OK (not related to home security).
•	When the last person left home, lock the door lock: OK (home security enhancement).
•	At 11 PM, if all family members are at home, arm the outdoor alarm system: OK (home security improvement).
