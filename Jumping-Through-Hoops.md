# BarcodeScanner Wiki - Jumping Through Hoops #

Here is where I will explain how I built a "view finder" view and tapped into the camera's preview buffer in order to emulate the same sort of functionality as that which is exposed for Android and iOS.

## THE EASY PART - BUILDING A VIEW FINDER ##
This part is fairly straight forward: create a regular view with an Image and a Canvas. This view is called ScanView. I called the Image, "Preview" and the Canvas, "Overlay". eg:

`
       <Image
            x:Name="Preview"
            HorizontalAlignment="Left"
            VerticalAlignment="Top"
            Height="{Binding ActualHeight, ElementName=TheView}" 
            Width="{Binding ActualWidth, ElementName=TheView}" 
            />`

`       <Canvas
            x:Name="Overlay"
            HorizontalAlignment="Left"
            VerticalAlignment="Top"
            Height="{Binding ActualHeight, ElementName=TheView}" 
            Width="{Binding ActualWidth, ElementName=TheView}" 
            >
            <Canvas.Background>
                <ImageBrush 
                    ImageSource="ms-appx:///Assets/scan_box.png"
                    />
            </Canvas.Background>
        </Canvas> `

Both the Image and the Canvas' Width and Height properties are bound to the ActualWidth and ActualHeight properties of their containing view. The Canvas' background is set to a static image of a Red Rectangle with a Red Cross-Hair on it. Note that this view is created in the application and NOT in the plugin which is completely wrong; it should be fairly easy to move it into the actual plugin, however, this will require you to manage backstack issues there or possible build and display the "view-finder" components in code. 

The Image is used to display each preview frame received from the camera's preview buffer. The Canvas' function is to show a frame.

## THE INTERESTING PART - ACCESSING THE CAMERA'S PREVIEW BUFFER ##
Enter [Lumia Imaging SDK](https://msdn.microsoft.com/en-us/library/dn859593.aspx) that can be included into your project as a NuGet package.

During the Initialization of the Scanning Service we setup which codes we want to scan for and register our user name and activation keys in the same way as for Android and iOS. We also create a list for storing image data for processing and a Timer to kick off threads to process this buffer.

`
        Timer _Timer;
        List<byte[]> _ImageData;
`

The timer is set to fire a new thread every 10ms. A lock mechanism was created to ensure that only one thread can access the list at a time. The List acts as a queue and is processed first in first out. We set a thread limit and only allow the list to queue data up to the thread limit before removing the oldest item from the list.

The Scanning Service has a BeginPreviewAsync method that we call as soon as the View Finder view (ScanView) has been loaded. We execute the ReadyCommand on the ViewModel from the ScanView's Loaded method. The camera is initialized from the BeginPreviewAsync method in the following steps...

* Find the device's camera you want to use, eg: the camera on the Back panel
* Create a new CameraPreviewImageSource and initialize it to this device. Create an event handler for the OnPreviewFrameAvailable event.
* Get the VideoDeviceController from the newly created CameraPreviewImageSource and (depending on whether the camera supports it) set the camera to continuous auto-focus, Auto Flash and Auto Exposure. Additional controls can be added to the view finder to control these features.
* Create a WriteableBitmap to receive rendered images from the preview buffer and a WriteableBitmapRenderer to render the images. A GrayscaleFilter effect is also added in this render pipeline as the scanner required grayscale images.

As soon as the camera is initialized it will start to send preview images to the OnPreviewFrameAvailable event. These images are:
* Immediately rendered to the WriteableBitmap for display
* If the image is in focus we queue the pixel data to the _ImageData list for processing.

Once the setup is complete we trigger the ViewModel's ScanCommand that invokes the DetectAsync method on the ScanningService. DetectAsync gets the oldest data from the list and...

* Extracts the pixel data, ensuring we have only 1 byte per pixel and not 4.
* Passed the data to the ManateeWorks scanner
* If a code is found in the image it stops all other processing and invokes the callback on the ViewModel to return the data.

Once scanning is complete the StopScanning method is invoked which cleans up all resources used by the scanner.

## NEXT STEPS / IMPROVEMENTS ##
There are a few improvements that need to be made in order for this solution to be MVVM correct. 
* The view finder view should be encapsulated in the Scanning Service so that there is no dependency between the View and the Service and also so that all versions of the service expose the same functionality - work the same way.
* There is a distinct possibility that this solution has some memory leaks that need to be thoroughly tested before implementing it in a line-of-business application.

I trust you have found this helpful.


