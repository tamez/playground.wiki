##Foursquare Explore API

As it goes with building iOS apps, the details of these steps are crucial to follow. However, when writing the code, sometimes you have to improvise. 

#SETUP

1. Before starting your project in XCode, sign up for the API that you want to access. In this case, I wanted to dig into the Foursquare API. I started here: https://foursquare.com/developers/ where I connected my personal Foursquare account and obtained the required "Client id" and "Client secret" keys. 

2. Create a new XCode project and install CocoaPods. http://cocoapods.org/

I installed CocoaPods through Terminal on my MacBook.
Run "gem install cocoapods" if you're using rvm.
Run "sudo gem install cocoapods" if you're not using rvm.
Open Terminal and type rvm. If you see rvm: command not found, you're not using rvm. 

Create a Podfile. To do this, go to your Project Manager on the left, and control + click on your project name. (See Image) and create a new file named "Podfile". In that file, add 2 lines:

use_frameworks!
pod "AFNetworking"

Install your pod
Go back to Terminal, and go to your project directory on your machine. Run "pod install". You should see:
Installing AFNetworking
[!] Please close any current Xcode sessions and use `MyProject.xcworkspace` for this project from now on.
*If you happen to get stuck on "Analyzing dependencies", go here for a fix: http://goo.gl/hLOMx8

Here is what you are now accessing with CocoaPods: https://github.com/CocoaPods/Specs.git

Close your Xcode project. Go to the project folder, and open the workspace file (.xcworkspace).

## 

