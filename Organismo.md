## Install Source

$ git clone --recursive https://github.com/JonGabilondoAngulo/Organismo-Web.git

## Run Online Web Version

Access https://JonGabilondoAngulo.github.io.

Use Chrome. Install and enable the CORS extension.

## Connecting Modes

* ### Using WIFI
   Enter the IP of the iDevice in the URL field.

* ### Using USB
   Leave the Device URL field empty. Set the localhost port with '`iproxy`' command :
   * ##### WDA Driver
      $ iproxy 8100 8100
   * ##### Organismo Driver
      $ iproxy 5567 5567

## Using WDA Driver

Download the project from Github. https://github.com/facebook/WebDriverAgent  

Follow instructions to build the project.

Run the project in Xcode to install the WDA in the iDevice.

Once installed and running on the iDevice it will respond to REST calls in port 8100. 

## Using Organismo Driver

Download the project from Github. https://github.com/JonGabilondoAngulo/Organismo-iOS

Select an example App from the project and run it.

Once the App is installed and running on the iDevice, a WebSocket server will respond to requests in port 5567.

## Connect to iDevice

Once the previous steps have been executed click Connect in Organismo.