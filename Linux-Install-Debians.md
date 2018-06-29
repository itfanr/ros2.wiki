# Installing ROS2 via Debian Packages

Debian packages for ROS 2 Bouncy (the latest release) are available for Ubuntu Bionic; packages for ROS 2 Ardent are available for Ubuntu Xenial.

Resources:
 - [Jenkins Instance](http://build.ros2.org/)
 - [Repositories](http://repo.ros2.org)
 - Status Pages:
    - ROS 2 Bouncy (Ubuntu Bionic): [amd64](http://repo.ros2.org/status_page/ros_bouncy_default.html), [arm64](http://repo.ros2.org/status_page/ros_bouncy_ubv8.html)
    - ROS 2 Ardent (Ubuntu Xenial): [amd64](http://repo.ros2.org/status_page/ros_ardent_default.html), [arm64](http://repo.ros2.org/status_page/ros_ardent_uxv8.html)

## Setup Sources

To install the Debian packages you will need to add our Debian repository to your apt sources.
First you will need to authorize our gpg key with apt like this:

```
sudo apt update && sudo apt install curl
curl http://repo.ros2.org/repos.key | sudo apt-key add -
```

And then add the repository to your sources list:

```
sudo sh -c 'echo "deb [arch=amd64,arm64] http://repo.ros2.org/ubuntu/main `lsb_release -cs` main" > /etc/apt/sources.list.d/ros2-latest.list'
```

## Install ROS 2 packages

First set an environment variable for the ROS 2 release you want to install so it can be used in other commands.

```
export ROS_DISTRO=bouncy  # or ardent
```

The following commands install all ROS 2 packages with a few exceptions
* `ros-$ROS_DISTRO-ros1-bridge` and `ros-$ROS_DISTRO-turtlebot2-*`.
These packages will bring in ROS 1 dependencies.
* `ros-$ROS_DISTRO-*connext*` and `ros-$ROS_DISTRO-*opensplice*`.
These packages provide support for [[alternative RMW implementations|Working with multiple RMW implementations]] and are not required.
Installing the connext packages requires agreeing the RTI non-commercial license.
* `ros-$ROS_DISTRO-*-dbgsym`.
These packages provide the debugging symbols stripped from binaries.

See specific sections below for how to also install the ros1_bridge, TurtleBot packages, or alternative RMW packages.

```
sudo apt update
# (note: for zsh, prefix the next line with `noglob` due to use of `*`)
sudo apt install `apt list "ros-$ROS_DISTRO-*" 2> /dev/null | grep "/" | awk -F/ '{print $1}' | grep -v -e ros-$ROS_DISTRO-ros1-bridge -e ros-$ROS_DISTRO-turtlebot2- -e ros-$ROS_DISTRO.*-dbgsym -e ros-$ROS_DISTRO-.*opensplice -e ros-$ROS_DISTRO-.*connext | tr "\n" " "`
```


## Environment setup

Set up your environment by sourcing the following file (you may want to add this to your `.bashrc`).
```
source /opt/ros/$ROS_DISTRO/setup.bash
```

If you have installed the Python package `argcomplete` (version 0.8.5 or higher, see below for Xenial instructions) you can source the following file to get completion for command line tools like `ros2`:

```
source /opt/ros/$ROS_DISTRO/share/ros2cli/environment/ros2-argcomplete.bash
```

### (optional) Install argcomplete >= 0.8.5 on Ubuntu 16.04

If you need to install `argcomplete` on Ubuntu 16.04 (Xenial), you'll need to use pip, because the version available through `apt` will not work due to a bug in that version of `argcomplete`:

```
sudo apt install python3-pip
sudo pip3 install argcomplete
```

## Installing additional RMW implementations

By default the RMW implementation `FastRTPS` is used.
If using Ardent OpenSplice is also installed.

To install support for OpenSplice or RTI Connext on Bouncy:
```
sudo apt update
sudo apt install ros-$ROS_DISTRO-rmw-opensplice-cpp # for OpenSplice
sudo apt install ros-$ROS_DISTRO-rmw-connext-cpp # for RTI Connext (requires license agreement)
```

By setting the environment variable `RMW_IMPLEMENTATION=rmw_opensplice_cpp` you can switch to use OpenSplice instead.
For ROS 2 releases Bouncy and newer, `RMW_IMPLEMENTATION=rmw_connext_cpp` can also be selected to use RTI Connext.

If you want to install the Connext DDS-Security plugins please refer to [this page](https://github.com/ros2/ros2/wiki/Install-Connext-Security-Plugins)

## Additional packages using ROS 1 packages

The `ros1_bridge` as well as the TurtleBot demos are using ROS 1 packages.
To be able to install them please start by adding the ROS 1 sources as documented [here](http://wiki.ros.org/Installation/Ubuntu?distro=melodic).

If you're using Docker for isolation you can start with the image `ros:melodic` or `osrf/ros:melodic-desktop` (or Kinetic if using Ardent).
This will also avoid the need to setup the ROS sources as they will already be integrated.

Now you can install the remaining packages:

```
sudo apt update
sudo apt install ros-$ROS_DISTRO-ros1-bridge ros-$ROS_DISTRO-turtlebot2-*
```
