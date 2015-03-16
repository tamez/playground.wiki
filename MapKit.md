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

1. Go to your view controller (i.e. VenueViewController)

2. Import CoreLocation and MapKit.
`import UIKit`  
`import CoreLocation`  
`import MapKit`

3. Add the Delegate  
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate, CLLocationManagerDelegate {

4. Create a locationManager variable under your window.
var window: UIWindow?
var locationManager: CLLocationManager! = CLLocationManager()

5. Request authorization, set the delegate to self, and start updating location. In viewDidLoad:
`locationManager.requestAlwaysAuthorization()`  
`locationManager.delegate = self`  
`locationManager.startUpdatingLocation()`

6. Implement Location Delegate

`func locationManager(manager: CLLocationManager!, didUpdateLocations locations: [AnyObject]!) {`
    `var location = locations[0] as CLLocation`

    `println(location) // To confirm functionality `
`}`

Check your output. You should see location's latitude and longitude coordinates for the location we entered earlier at Zynga HQ.