Where do you edit files?

## Virtual Machine ##
We expect every member of the team to have a Linux virtual machine running ROS on their personal laptop. We support VirtualBox and VMWare. You can clone one of our GitHub repos into this environment, write your code, then push your changes. You can then (SSH into the Jetson)[SSHing into the Jetson] using the admin account (called `nvidia` on the Jetson), navigate to `/home/nvidia/catkin_ws/src/[your_repo]` and `git pull` to update the code. To get the password for this account, message @rachel0 on Slack.

## Physical Machine ##
If you need to, you can log into the Jetson directly using the monitor and keyboard in Packard 030, though be mindful of others using it.
