# **Gitpod**

Gitpod is an easy way to set up the development environment. It launches ready to use workspaces.

## **How to launch CircuitVerse on Gitpod?**
Fork the repository!
Launching CircuitVerse on Gitpod is very easy. It can be done in the following ways:
* Click on the Gitpod toggle button in the readme.

    **OR**
* Add gitpod.io/# in the beginning of the page link.
i.e gitpod.io/#https://github.com/CircuitVerse/CircuitVerse

After the clicking on the above link, Gitpod will confirm which Github Account you want to use.
Choose your Account and Gitpod will start loading your Workspace.


![](https://raw.githubusercontent.com/sakshi1499/PICS/master/starting.PNG)


It will then pull Docker images



![](https://raw.githubusercontent.com/sakshi1499/PICS/master/twoofthreeedited.png)



After completely loading, your workspace will be created.It will then install all the packages.



![](https://raw.githubusercontent.com/sakshi1499/PICS/master/install.PNG)



Alert not exposed ports and finally create your workspace.



![](https://raw.githubusercontent.com/sakshi1499/PICS/master/portnotexposed.PNG)


This is how your workspace looks

![](https://raw.githubusercontent.com/sakshi1499/PICS/master/workspace.PNG)

CircuitVerse has been set to auto preview mode and so you can view the local port on the same screen on the right side. You can now simultaneously make changes and view them. This however takes some time to load, wait for some time to view the same.


![](https://raw.githubusercontent.com/sakshi1499/PICS/master/final.PNG)


After making changes you can save them to your workspace and re-run the preview using the command:

**bundle exec rails s**


At last you can close your workspace by clicking on `File -> Close` Workspace and then stop the workspace by `File -> Stop Workspace`. This will redirect you to your Dashboard where you can restart it again.