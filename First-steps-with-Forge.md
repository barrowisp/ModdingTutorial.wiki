This wiki article aims to provide a foolproof walk-through of a few key elements of Forge's tutorial: https://mcforge.readthedocs.io. Bookmark their page, as it addresses many issues this article will not. Moreover, there's more than one valid way to achieve the desired result; this wiki article will focus on the simplest, which is probably not the most efficient or elegant. If you follow precisely the steps outlined here, you should soon have a functional mod, which you can then tinker with to your heart's content. If you use Linux, Forge's tutorial will probably be more useful for you. If you use Windows, read on.

## A note about placeholders
This tutorial will use "You" to represent the User profile you are logged in with; if you copy-paste paths from this tutorial, be sure to replace "You" with your own Windows username. This tutorial will use "yournewmod" to represent sections you should replace with the mod name you choose for your project.

## 1. Create a folder for your project
Navigate to C:/Users/You/Documents and create a new folder. The name of this folder may be changed easily later.

## 2. Obtain a "source distribution"
Visit https://files.minecraftforge.net and make sure the version selected is 1.12.2. In the large "Download Recommended" box, click on the small MDK box. A dialog box will appear, asking where you want to save the file, and what to name it. Choose any convenient location, but leave the name unchanged.

## 3. Copy key files to your project folder
Open the "forge-1.12.2-...-mdk" folder (with or without unzipping it first) and copy-paste the following 5 files from this folder to the project folder you created in the first step:
* the `src` folder
* the `gradle` folder
* `gradlew`
* `gradlew.bat`
* `build.gradle`

## 4. Import the gradle project
Open/Run the IntelliJ IDEA program. In the landing screen, click on "Import Project." A dialog box will appear, asking which file to import. Navigate to your project folder and select "build.gradle," then click OK.

## 5. Designate the JDK
In the next window, click in the "Gradle JVM" field and navigate to the JDK files you installed earlier. If you got version 8 update 212, select the folder named "jdk1.8.0_212." Click OK and wait for the build to finish, displaying the results in the bottom field.

## 6. Set up workspace
IntelliJ has a Project panel on the left, which can be toggled open to show the directory of project files. Now there's also a gradle panel, with an elephant icon. Click to open the gradle panel, and click the triangle next to "Tasks" to expand the list. Then click the triangle next to "forgegradle" and double-click the setupDecompWorkspace entry. Wait a minute or two for the build to finish, then click the Refresh button in the gradle panel.

## 7. Configure Run settings
After refreshing, double-click the "genIntellijRuns" entry. Open the "Edit configurations" window of Run settings and look approximately halfway down, for "Use classpath of module." Click on its dropdown field, and select the option that ends with .main, then click Apply. If the settings you just finished editing were for the Minecraft Client, click on Minecraft Server and repeat the steps to set the classpath.

You can now _Run_ the client, which will start the Launcher with your mod included. When you get to the landing menu, you can check whether your mod is present.