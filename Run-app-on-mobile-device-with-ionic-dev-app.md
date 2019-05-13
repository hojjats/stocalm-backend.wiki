# How to run stocalm through Ionic devapp

See https://ionicframework.com/docs/appflow/devapp for more info :)

## Step-by-step guide
1. Download Ionic Devapp on your mobile device -> https://ionicframework.com/docs/appflow/devapp#download-the-devapp
1. Open and log in with your Ionic account in the app
1. Make sure both the mobile device and the computer you run the app on is connected to the same network/wifi
1. On your computer, get your IPv4 address. In the terminal, run `ifconfig` (Mac) / `ipconfig` (Windows). Make not of the ip-address.
1. Get stocalm-backend running
1. Run frontend with `ionic serve -c` and make note of the port number. See the INFO message in terminal regarding external IP and port: port 8100 being default port.
1. In ionic devapp on your mobile device, tap the hamburger menu in the upper left corner, and choose Enter address manually
1. Insert your IPv4 address and port and tap Done
1. Done 🌟 !

To exit the app, shake your phone or swipe down with three fingers. 




_Guide written by Hojjat, edited by Fredrika :)_

