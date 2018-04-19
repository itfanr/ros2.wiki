## Introduction
This page describes how to prepare a repository for release on the public ROS 2 buildfarm. After you've created a package, this is the next step towards getting your package in to the publicly-available Debian packages (i.e., you will be able to install the package via `apt-get`). This page includes the ROS 2-specific instructions that replace Part 2 of the [[Bloom release tutorial on the ROS Wiki|http://wiki.ros.org/bloom/Tutorials/FirstTimeRelease]].

*Note: The release process for early ROS 2 releases primarily relied on the `git-bloom-release` subcommand rather than the full `bloom-release` workflow so there may be issues with it.*

### Differences from ROS 1 Bloom
If you've bloomed packages before in ROS 1, ROS 2's requirements will look familiar. However, ROS 2 does not yet have the tooling in place to automatically do tagging and versioning for you (i.e., there is no equivalent to `catkin_create_changelog`). 
### Required Tools

For ROS 2 Ardent:
* `bloom` >= 0.6.2
* `catkin_pkg` >= 0.4.0

## Procedure

### Step 1: Changelog (optional)
Create/update the CHANGELOG.rst, with new changes listed under Forthcoming. Note that the changelog is strictly speaking optional, but it's highly recommended. Note that errors in your changelog formatting can cause issues with your package release. Commit and push any changes to your changelog.

### Step 2: Version your package
Update the package version in `package.xml`. The version number must be higher than the previous release's. We recommend `0.0.1` or `1.0.0` for your first release. Commit and push this change.

Note that you cannot use a version number that was previously used (see below). Some packages release to both ROS 1 and ROS 2, but because of this requirement, must use different versioning series. ROS packages generally don't follow strict [[Semantic Versioning|https://semver.org/]], so don't sweat it too much. If you would like to follow what others have done, use the 0.x.x or 1.x.x series for ROS 1 releases, and the 1.x.x or 2.x.x series for ROS 2 releases. 

### Step 3: Tag your package
Make a tag that matches the version number you just entered in your `package.xml`, on the commit that bumps the version number. Now you know the reason that you can't re-use version numbers—Git only allows one tag with a given name in a repository.

### Step 4: Ensure that you have the latest version of bloom and catkin_pkg
See above version requirements. The following command should do the trick:
```
sudo apt-get install python-catkin-pkg python-bloom
```

### Step 5: Setup ROS 2 Environment Variables
ROS 2 uses a forked rosdistro index located at https://github.com/ros2/rosdistro.
You can configure bloom to use it by setting the `ROSDISTRO_INDEX_URL` environment variable.

```
export ROSDISTRO_INDEX_URL='https://raw.githubusercontent.com/ros2/rosdistro/ros2/index.yaml'
```
After exporting this, you will be able to use the ROS 2 distro names `ardent`, `bouncy`, etc. in your bloom-release terminal command.

## Next Steps

Your repository is now set up. You've manually done the ROS 2 equivalent of [[this page|http://wiki.ros.org/bloom/Tutorials/PrepareUpstream]].

Return to the [[Bloom release tutorial on the ROS Wiki|http://wiki.ros.org/bloom/Tutorials/FirstTimeRelease]] and continue with "Creating a Release Repository."