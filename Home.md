App - Where Am I?

What this app will do is have a single screen which will display your user’s latitude, longitude, speed, heading, and the address closest to them. It doesn’t involve maps. It all involves geolocation.

You’ll need 2 libraries under Build Phases from Xcode:
- MapKit.framework
- CoreLocation.framework
Then you must import it in the ViewController.swift

You’ll also need these supporting files under info.plist:
- NSLocationWhenInUseUsageDescription
- NSLocationAlwaysUsageDescription