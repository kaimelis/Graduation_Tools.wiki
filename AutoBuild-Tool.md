**Autobuild** tool was made for a purpose to reduce error in making a build and pushing to production. 
Things like versioning, preparing project settings, source control are all handled automatically. Depending on the version of the tool these things are done differently. However, the main purposes are the same just execution of it is different.

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/tbs-build.PNG)

# Terminal

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/commands.PNG)

These are the commands that are exposed for the user.

The platform can be changed to iOS or Android.

## Development
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/AutoBuild_terminal_dev.gif)

### How it works?

`tbs build unity dev` 

With this command the development build starts. 

This build is for development where source control,versioning is not handled.

It's main purpose is **TESTING**.

## Production
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/AutoBuild_terminal_prod.gif)

### How it works?

`tbs build unity prod`

Production build handles suggesting new version. Manages source control tags, push, pull, master and dev merge. 

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/Git-Handle%20code.png) 

It can run tests that are prepare with Unity Unit Test tool. The results are saved in XML. Gets checked if they are passable and decides if the build should be made.


# Unity
![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/AutoBuild_unity.gif)

### How it works?

First it checks what Platform you are on. If android it will ask for password. The keyalias and keystore passwords. 

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/passwordWindow.PNG)

Depending if development build is being made then it is restricted to update the version.

If production build is being made then Press on a button Upgrade version. It will automatically will insert next version, unless different version needs to be done that can be changed manually.

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/versionWindow.PNG)

Then press the button Build and it will show this Build Popup window.

![](https://github.com/kaimelis/Graduation_Tools/blob/master/Images/AutomatedTool/buildPopUp.PNG)

This allows to change where the build is going to be made and what name it will have.

**MAIN PURPOSE OF THIS TOOL IS TO REDUCE MUNDANE CLICKS AND SEARCHES**

