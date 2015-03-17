#Foursquare Explore API

Let's dig into the Foursquare API. We are looking at the "Explore" endpoint because we want to access a list of recommended venues in a particular category near a user's location. You can use these methods to access many API's, but your code will need to modified case by case. 

This is Part I, where I'll show you how to access the Foursquare API. Once complete, you can move on to [Part II: Map Kit](https://github.com/tamez/playground/wiki/Location-II:-MapKit), where we will display the data with the user's location on a map. 

As it goes with building iOS apps, the details of these steps are crucial to follow. However, when writing the code, you will likely need to improvise at some point.

Big thanks to [Tim Lee](https://twitter.com/timothy1ee) for walking me through this process and [Joseph Anderson](https://twitter.com/Anderson760) for teaching designers how to write code and build apps for iOS. You can find them both at [CodePath](https://codepath.com/).

##SETUP

1. Before starting your project in XCode, sign up for the API that you want to access. In this case, I wanted to dig into the Foursquare API. I started here: https://foursquare.com/developers/ where I connected my personal Foursquare account and obtained the required "Client id" and "Client secret" keys. 

2. Create a new XCode project and install CocoaPods. http://cocoapods.org/

a. I installed CocoaPods through Terminal on my MacBook.  
* Run "gem install cocoapods" if you're using rvm.  
* Run "sudo gem install cocoapods" if you're not using rvm.  
Open Terminal and type rvm. If you see rvm: command not found, you're not using rvm. 

b. Create a Podfile. To do this, go to your Project Manager on the left, and control + click on your project name. Create a new file named "Podfile".

![Create Podfile](https://github.com/tamez/playground/blob/master/images/how-to-podfile.jpg)

c. In that file, add 2 lines:  
`use_frameworks!  `  
`pod "AFNetworking"`

d. Install your pod.  
Go back to Terminal, and go to your project directory on your machine. Run "pod install". You should see:  
`Installing AFNetworking `  
`[!] Please close any current Xcode sessions and use `MyProject.xcworkspace` for this project from now on. `  

*If you happen to get stuck on "Analyzing dependencies", go here for a fix: http://goo.gl/hLOMx8

Here is what you are now accessing with CocoaPods: https://github.com/CocoaPods/Specs.git

Close your Xcode project. Go to the project folder, and open the workspace file (.xcworkspace).

##VIEW CONTROLLER

Now, we are ready to talk to Foursquare's API. 

1. Create a new view controller (i.e. VenueViewController), class & ID it for good practice. Embed it in a navigation controller, and set the navigation controller as the initial view controller.

2. In Storyboard, add a UITableView and create an outlet called tableView.

3. Create a property for the API data at the top of the class. This varies from service to service. So, the way we will access Foursquare here differs from how you might access Instagram or Rotten Tomatoes, etc. 

`class PhotosViewController: UIViewController {`  
`var items: [NSDictionary]! = [] // This is your property`

+4. In viewDidLoad, we can fire a network request for data. Steal this code, and replace the client id and client secret keys with your own. https://gist.github.com/tamez/c7207ef27b6a0413fa3d

+5. println(url) should print the API response in your console. If so, congratulations. You have tapped into Foursquare's Explore API and completed this milestone. 

Next, we will put that data into our table view. 

##TABLE VIEW

1. Create a custom table cell in your view controller. To do this, drag a table cell into your table view, create a new file that is of class UITableViewCell, and name it (i.e. VenueViewTableCell). Type the file name into the table cell class and identifier to connect it. 

![Swift TableViewCell](https://github.com/tamez/playground/blob/master/images/how-to-view-cell.jpg?raw=true)

2. Add a UILabel to the table cell. This is where the venue name will be displayed. 

3. Follow the CodePath [UITableView](http://courses.codepath.com/courses/ios_for_designers/pages/using_uitableview).

4. Additionally, you must configure your custom cell with your data. Refer to how we unwrapped the data in the Foursquare dictionary, and see how we did it here: https://gist.github.com/tamez/6eddc22bb43dfdca6f16

Your simulator should look something like this:

![Foursquare API iOS simulator](https://github.com/tamez/playground/blob/master/images/how-to-simulator-venues.jpg?raw=true) 

###Next, we'll add [Map Kit and Core Location to our app.](https://github.com/tamez/playground/wiki/Location-II:-MapKit).