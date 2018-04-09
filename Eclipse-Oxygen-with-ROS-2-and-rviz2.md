Eclipse Oxygen with ROS 2 and rviz2

We have installed eclipse Oxygen and Egit (http://www.eclipse.org/egit/download/)

We call the eclipse-workspace the same name as the ros2 package. This is not needed.
![eclipse-launcher](https://i.imgur.com/ePQaXE3.png)

We create a General Project
![eclipse-1](https://i.imgur.com/LuCJS1D.png)

Now we create a Project with the name of the ROS 2 package.
![eclipse-2](https://i.imgur.com/LSHzCbe.png)

In the "Project explorer" we see our Project.
![eclipse-3](https://i.imgur.com/kYutC7W.png)

Inside our Project we create a folder called "src"
![eclipse-4](https://i.imgur.com/6uFtcLT.png)

Now we import a git repository
![eclipse-5](https://i.imgur.com/pae8YOu.png)

We put in the repository URL
![eclipse-6](https://i.imgur.com/HuPcPx9.png)

IMPORTANT: As destination-folder for the git-repository we use the src-folder of our project we created before.
![eclipse-7](https://i.imgur.com/arFZfa4.png)

Import using the new project wizard
![eclipse-8](https://i.imgur.com/ety2Lxf.png)

We create a General->Project
![eclipse-9](https://i.imgur.com/rpAjqqW.png)

Use as project name the same name as the git-repository. This is not needed.
IMPORTANT: Use as "Location" the folder we cloned the git repository in.
![eclipse-10](https://i.imgur.com/nEoT0RB.png)

Now we see the git-project and our project in the Project-Explorer view. We see the same files two times, but only one project is linked with Egit.
![eclipse-11](https://i.imgur.com/sSQ8ooN.png)


![eclipse-12](https://i.imgur.com/hnbscVx.png)

![eclipse-13](https://i.imgur.com/8Z3hlFL.png)

![eclipse-14](https://i.imgur.com/xySYIQi.png)

![eclipse-15](https://i.imgur.com/izC5Hke.png)

![eclipse-16](https://i.imgur.com/UR8S3I8.png)

![eclipse-17](https://i.imgur.com/aMu1nNZ.png)

![eclipse-18](https://i.imgur.com/36zbuUx.png)

Hirachical view
![eclipse-19](https://i.imgur.com/vOhRUGB.png)

![eclipse-20](https://i.imgur.com/osWSbGw.png)

![eclipse-21](https://i.imgur.com/1Vtcoer.png)

![eclipse-22](https://i.imgur.com/vHE4WZV.png)

![eclipse-23](https://i.imgur.com/PRTFHY2.png)

![eclipse-24](https://i.imgur.com/syhHzbx.png)

![eclipse-25](https://i.imgur.com/gmMARGf.png)


![eclipse-26](https://i.imgur.com/vXhRwEb.png)

Before you can "Build Project" you need to source the setup.bash file and start eclipse from inside the new eclipse-project.
![eclipse-27](https://i.imgur.com/ZyPGJLa.png)

![eclipse-28](https://i.imgur.com/YUEH3lM.png)