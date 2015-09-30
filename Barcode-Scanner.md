# BarcodeScanner Wiki #
Having struggled with creating a cross-platform plugin for barcode scanning using ManateeWorks barcode scanning component for Android, iOS and Windows Phone 8.1 RT (RT being the key here). I thought it might help someone else with a knee-up to make that code available and discuss it here. Please note that I may use the concept of "plugin" and "service" interchangeably in this Wiki. If you like you're welcome to use the code as needed.

## BACKGROUND ##
The purpose of the BarcodeScanner project is:
* Expose as sample project showing how to use the ManateeWorks barcode scanner component Windows Phone 8.1 RT app.
* A cross-platform application written in C# using Xamarin for Android, iOS and WP 8.1. BarcodeScanner is also a MvvmCross application making use of Slodge's excellent MVVM cross-platform framework. 
* The iOS project uses Storyboards for the UI design as opposed to XIB files.

Having recently created an application that incorporates barcode scanning and released the initial version for iOS we had wanted to release a Windows Phone version. We downloaded and installed the Windows Phone 8 demo application from ManateeWorks and all looked good. What we didn't realise at the time is that this demo app is a Silverlight app and we had decided to go with Windows Phone RT which, once it came to implementation, caused no small amount of pain: you cannot reference a Silverlight component in an RT project. 

Windows Phone Silverlight's camera task exposes a useful event called PreviewFrameAvailable that fires for each preview frame. You can then decide whether to parse the frame to the scanner based on whether it is in focus or not. Unfortunately Windows Phone RT does not expose the Camera task and the new interface does not have a similar construct to PreviewFrameAvailable. 

## THE CODE ##
### Structure ###
The project contains two main folders: __UI__ and __Plugins__. The projects are all named according to the naming convention required by MvvmCross.

##### UI #####
* __BarcodeScanner.Core__: this is where all the shared UI code resides, eg: ViewModels, Services, etc
* __BarcodeScanner.Droid__: platform specific UI code for Android: images, views, resources etc
* __BarcodeScanner.Touch__: platform specific UI code for iOS. Only the iPhone storyboards have been built. Including Views, images, and other resources
* __BarcodeScanner.WindowsPhoneStore__: platform specific UI code for Windows Phone 8.1 RT: views, resources, etc

#### Plugins ####
* __Scanning__: Shared code for the barcode scanner plugin
* __Scanning.Droid__: Android specific code for the barcode scanning component
* __Scanning.Touch__: iOS specific code for the barcode scanning component
* __Scanning.WindowsPhoneStore__: Windows Phone RT specific code for the barcode scanning component

### Android And iOS Notes ###
The ManateeWorks barcode scanning components for Android and iOS work very similarly: you initialise the component by setting which codes you intend scanning for along with your ManateeWorks user name and activation key. You can also register a scanning rectangle to limit the area of the image that is used for searching for the barcode. Next you create the Scanner object and parse in a reference to the current (parent) view; for Android this is an Activity, and for iOS a UINavigationController. So scan for barcodes, you invoke the Scan method on the Scanner object which returns a MWResult object to the IScanSuccessCallback object you passed in to the Scan method.

## Windows Phone RT ##
### BASICS ###
The Windows Phone component works in much the same way: register codes, user name and activation key. The instead of providing an integrated preview functionality like Android and iOS you have to do this yourself. Once you have the raw grayscale pixel data of an image you can pass this into the Scanner's MWBscanGrayscaleImage method. This method returns an int reflecting the status of the scan. From here you can extract the scan results and get a MWResults object.

### JUMPING THROUGH HOOPS ###
So quite obviously there is a missing part: the part that shows us a neat "view finder" view and collects preview images to pass to the scanning object. I will address this in [Jumping Through Hoops](https://github.com/drewdz/BarcodeScanner/wiki/Jumping-Through-Hoops).
