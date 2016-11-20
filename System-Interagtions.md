HAPP is designed to allow possible integrate with multiple systems. If you wish to sync data to/from a system not listed here please open a support ticket with details. 

Any integration with HAPP must be set by the user, HAPP will never allow remote control from another system for safety reasons. 

## xDrip / xDrip+
<to be writtrn>



## Nightscout (via [NSClient](https://github.com/nightscout/NSClient-Android))
Nightscout integration is provided by [NSClient](https://github.com/nightscout/NSClient-Android), NSClient is another Android app installed on the same phone as HAPP and handles all the processes to read and write data to Nightscout. HAPP talks to NSClient not direct to Nightscout.

### _Data sent to Nightscout from HAPP_
* Temp Basal adjustments
* Carb and Bolus Treatments

### _Data received from Nightscout_
* CGM Readings 
* _Note: To accept CGM readings from Nightscout HAPP setting 'CGM Source' must be set to 'Nightscout (NSClient)'_
* _Note: Getting CGM readings from Nightscout requires an active Internet connection. To use HAPP fully offline you must get your CGM readings direct from xDrip / xDrip+_

### _Other info_
* As of Nov 2016, Dev branch of Nightscout must be used to support NSClient
* Please be sure that NSClient can connect to your Nightscout instance before troubleshooting with HAPP
* There are plans to sync more profile data with Nightscout, changes are being made to HAPP to support the more flexible profile options from Nightscout (now complete) and sync code needs to be written (not started). There is currently no ETA for this. 
* [Support for NSClient](https://gitter.im/nightscout/NSClient-Android)