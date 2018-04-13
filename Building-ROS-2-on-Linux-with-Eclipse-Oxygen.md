This tutorial is based on a clean ubuntu-16.04.2 install and eclipse oxygen with egit.

Create a eclipse workspace named ros2_ws. (This is not needed)
![eclipse-1](https://i.imgur.com/sdN8cab.png)

Inside this eclipse-workspace we create a C++ Project.
![eclipse-1](https://i.imgur.com/TDsxpVS.png)

We name the project ros2_ws
![eclipse-1](https://i.imgur.com/4db7JQI.png)

We see our project and some includes. These includes dont reside in our workspace, so dont remove, they are for the indexer.
![eclipse-1](https://i.imgur.com/RsllCLW.png)

We create a folder inside our project, named "src"
![eclipse-1](https://i.imgur.com/WUGDQvB.png)

We see the folder in our project. This folder also exist in our workspace.
![eclipse-1](https://i.imgur.com/AtT6pWi.png)

We now need a RTI license, which we get on their website. Refer to https://github.com/ros2/ros2/wiki/Linux-Development-Setup. The RTI license file will be directly send per email after sign-up.

In the email is a link to the RTI software to download. We run the .run file after chmod +x 
![eclipse-1](https://i.imgur.com/daIBmJA.png)

![eclipse-1](https://i.imgur.com/ji7Wfl6.png)

We choose our home directory to install
![eclipse-1](https://i.imgur.com/8pE0GAX.png)

![eclipse-1](https://i.imgur.com/tgIxhWz.png)


![eclipse-1](https://i.imgur.com/MwnqcLO.png)

In the Launcher which started, we select our RTI license file and copy it global
![eclipse-1](https://i.imgur.com/0cQRX04.png)

select in the down-left side the install-button
![eclipse-1](https://i.imgur.com/R3eXEc5.png)

install the security package from RTI software
![eclipse-1](https://i.imgur.com/MJSELif.png)

and the openssl package
![eclipse-1](https://i.imgur.com/4IH3Jig.png)

We now open in Eclipse the Project->Preferences and go to Environment
![eclipse-1](https://i.imgur.com/lzL0vra.png)