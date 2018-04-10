Where do you edit files?

## Developing in a Virtual Machine ##
We expect every member of the team to have a Linux virtual machine running ROS (on Ubuntu 16) on their personal laptop. We "support" VirtualBox and VMWare. 

## Set up ROS ##
Follow [these installation instructions](http://wiki.ros.org/kinetic/Installation/Ubuntu) to set up ROS Kinetic in your virtual machine.

## Learn ROS ##
Do (or read) beginner level tutorials 1 - 8 on [this ROS page](http://wiki.ros.org/ROS/Tutorials).

## Using the Jetson ##
You can clone one of our GitHub repos into this environment, write your code, then push your changes. You can then [SSH into the Jetson](SSH-Access) using the admin account (called `nvidia` on the Jetson), navigate to `/home/nvidia/catkin_ws/src/` and clone or update your repo. To get the password for this account, message @rachel0 on Slack.

If you need to, you can log into the Jetson directly using the monitor and keyboard in Packard 030, though be mindful of others using it.
