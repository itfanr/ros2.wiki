A summary of releases of ROS 2 software is listed below.
For more details about each release, see the corresponding release overview.

| Release Overview | Date |
| --- | --- |
| [[Bouncy Bolson\|Release-Bouncy-Bolson]] | 2 July 2018 |
| [[Ardent Apalone\|Release-Ardent-Apalone]] | 8 December 2017 |
| [[beta3\|beta3-Overview]] | 13 September 2017 |
| [[beta2\|beta2-Overview]] | 5 July 2017 |
| [[beta1\|beta1-Overview]] | 19 December 2016 |
| [[alpha1-8\|alpha-Overview]] | 31 August 2015 - 4 October 2016 |

## Release practices
New ROS 2 distributions are currently released every 6 months.
During the release process, Open Robotics packages what is in the [`ros2.repos` file](https://github.com/ros2/ros2/blob/master/ros2.repos) into installables for the supported platforms.
These installables take the form of "fat archives" on MacOS, Windows and Linux, and additionaly debian packages for Linux.

After the first release of a distribution, patch releases may be made that include bug fixes and platform updates (particularly on rolling dependencies like Windows and MacOS) for the distribution.
New features are not typically released into an existing distribution, but are saved for the next distribution.

The [[roadmap|Roadmap]] details the upcoming features that are targeted for the next distribution.

While we do aim to keep the API as stable as possible, 100% API compatibility is not guaranteed between distributions.

Internal notes on how a release is made: [[Release-Howto]]
