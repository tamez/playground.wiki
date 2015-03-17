#Map Kit + Core Location 

This is Part II of a tutorial on how to integrate APIs, location, and maps into your iOS apps. In [Part I, we tapped into the Foursquare API](https://github.com/tamez/playground/wiki/Location-I:-Foursquare-API) and displayed venue data in a table view. Now, we will use the native iOS Map Kit, Core Location, and Swift language to take it a step further. 

Big thanks to [Tim Lee](https://twitter.com/timothy1ee) for walking me through this process and [Joseph Anderson](https://twitter.com/Anderson760) for teaching designers how to write code and build apps for iOS. You can find them both at [CodePath](https://codepath.com/).


##Add the Location Framework

1. In Project Navigator, click on your project name. Click the "Build Phases" item, and open up "Link Binary with Libraries".

2. Find the MapKit framework, and add it.

3. Find the CoreLocation framework, and add it.

![Add Map Kit Framework iOS](https://github.com/tamez/playground/blob/master/images/location2/how-to-framework.jpg?raw=true)

##Identify the Location Permission

We will be adding one or both of the following keys to your Info.plist file.

1. Go to your Project Navigator, and open up the Supporting Files folder. Click "Info.plist".

2. In the "Information Property List", click the add icon to add these two keys and a message string:

`NSLocationWhenInUseUsageDescription`  
`NSLocationAlwaysUsageDescription`

![iOS Location Keys](https://github.com/tamez/playground/blob/master/images/location2/how-to-location-keys.jpg?raw=true)

##Create the Location Manager

+1. Go to your view controller (i.e. VenueViewController)

+2. Import CoreLocation and MapKit.  

`import UIKit`  
`import CoreLocation`  
`import MapKit`

+3. Add the Delegate  
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate, CLLocationManagerDelegate {

+4. Create a locationManager variable under your window.
var window: UIWindow?
var locationManager: CLLocationManager! = CLLocationManager()

+5. Request authorization, set the delegate to self, and start updating location. In viewDidLoad:  

`locationManager.requestAlwaysAuthorization()`  
`locationManager.delegate = self`  
`locationManager.startUpdatingLocation()`

+6. Implement Location Delegate

`func locationManager(manager: CLLocationManager!, didUpdateLocations locations: [AnyObject]!) {`
    `var location = locations[0] as CLLocation`

    `println(location) // To confirm functionality `
`}`

Check your output. You should see location's latitude and longitude coordinates for the location we entered earlier at Zynga HQ.

##Add the Map to Storyboard

You already added MapKit, so now you can easily add a map to your storyboard.

1. Go to your Object Library and drag in MapKit View to your view controller. You can put it above your table cell view, and increase the maps size within the Ruler tab. We'll want to call this, so create an outlet called "mapView".

Your simulator should now look something like this:

![iOS Map Simulator](https://github.com/tamez/playground/blob/master/images/location2/how-to-location-map-sim.jpg?raw=true)

2. Now, we want to zoom in to the user's location on the map. 

a. Enable user location in the viewDidLoad
`mapView.showsUserLocation = true`

b. In the locationManager function, set the size of the map coordinates and animate the zoom.
`var region = MKCoordinateRegionMakeWithDistance(location.coordinate, 2000, 2000)`  
` mapView.setRegion(region, animated: true)`

c. Run your simulator. The map should zoom into your set location and give you nearby venues in the table view.

## Unique Location

We are still pulling a set location from Zynga HQ. Let's match the location to our user's actual location.

+1. Remember in [Part I](https://github.com/tamez/playground/wiki/Location-I:-Foursquare-API#view-controller) when we fired the request for network data from Foursquare? Go back and wrap the entire block of code into a function.

`func fetchingVenues(latitude: Double, longitude: Double) {`  
`// HACK THE NETWORK REQUEST`

+2. Update the var latitudeLong:

`var latitudeLong = "37.770802,-122.403902" // Before: Zynga HQ in CA`  
to  
`var latitudeLong = "\(latitude),\(longitude)" // After`

+3. Go down to your locationManager function, and add this line:
`fetchingVenues(location.coordinate.latitude, longitude: location.coordinate.longitude)`

+4. Run your simulator. Go to menu / debug / location. You should play around with these options to see how it affects the data that we are pulling from Foursquare.

+5. Finally, you may notice that there is a lot of output because we are pinging the Foursquare API very frequently. Add this line to your locationManager func to stop updating the location and keep Foursquare on your good side.  
`locationManager.stopUpdatingLocation()`

###If everything is working, then you have completed this exercise. The Foursquare API + MapKit are some powerful tools to add to your belt. Enjoy using them, and feel free to share your project with me on Twitter [@dannytamez](https://twitter.com/dannytamez). 

![iOS MapKit Location Foursquare](https://github.com/tamez/playground/blob/master/images/location2/location-zoom-simulator.jpg?raw=true)
