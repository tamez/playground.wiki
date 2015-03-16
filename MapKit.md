#MapKit + Foursquare Explore API

##Add the Location Framework

1. In Project Navigator, click on your project name. Click the "Build Phases" item, and open up "Link Binary with Libraries".

2. Find the MapKit framework, and add it.

3. Find the CoreLocation framework, and add it.

##Identify the Location Permission

We will be adding one or both of the following keys to your Info.plist file.

1. Go to your Project Navigator, and open up the Supporting Files folder. Click "Info.plist".

2. In the "Information Property List", click the add icon to add these two keys and a message string:

`NSLocationWhenInUseUsageDescription`  
`NSLocationAlwaysUsageDescription`

##Create the Location Manager

1. In the Project Navigator, go to AppDelegate.swift

2. Import CoreLocation and MapKit.
`import UIKit`
`import CoreLocation`
`import MapKit`

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
    var window: UIWindow?
    var locationManager: CLLocationManager! = CLLocationManager()

Step 4: Request permission

locationManager.requestAlwaysAuthorization()
Step 5: Start Updating Location

locationManager.startUpdatingLocation()
Step 6: Implement Location Delegate

func locationManager(manager: CLLocationManager!, didUpdateLocations locations: [AnyObject]!) {
    var location = locations[0] as CLLocation

    println(location)
}