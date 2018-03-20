1. Gather required materials. See https://github.com/JustBru00/GlobeControllerServer/wiki/Parts-Used for a list of parts I used.
2. Install raspbian on your SD card for the raspberry pi if you haven't already. Make sure to enable SSH as it will make your life much easier. I used the headless version of raspbian although that is not required. 
3. Use the script from https://github.com/unixabg/RPI-Wireless-Hotspot to create a wifi hotspot with the Pi. This allows easy connection for GlobeControllerClients and easy SSH access. 
4. Transfer a runnable jar of this software from the releases page to the Pi.
5. Check if Java is installed on your Pi with `java -version`. If it is not installed use the command `sudo apt-get install oracle-java8-jdk` to install it.
6. Run the GlobeContollerServer software with `java -jar globecontrollerserver.jar -selftest`
7. The software will run a self test of the relays by toggling them on and off in a pattern.
8. Connect to the wifi network the Pi created with the client device.
9. Use a GlobeControllerClient to connect to 192.168.42.1 on port 2018. The server will accept the connection.
10. Profit!
