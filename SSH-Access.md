If you are a member of the robotics team, you can SSH into the Jetson in two ways:

## Stanford Network ##

As long as you are on the Stanford network, you should be able to access the Jetson by SSHing into its static IP: 172.24.89.152. Note that for security purposes, we have disabled password authentication, so you can only authenticate using an RSA key. To get a copy of our private key, direct message @rachel0 on Slack. Note: this only works when the Jetson is plugged into Ethernet in Packard room 030.

## Local WiFi ##

To connect to the Jetson when it's roaming around, you can set up a hotspot on the Jetson. To do so, run `sudo enable-wifi-client.bash` to use the convenience script I created (TODO - provided in this repo?). Then you can connect over WiFi to the `rover-jetson` network and use the IP address `10.42.0.1` to SSH in.