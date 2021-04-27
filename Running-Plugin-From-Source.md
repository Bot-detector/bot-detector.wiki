#CAUTION
Before utilizing this plugin via this repository I would recommended launching your RuneLite client and uninstalling the Bot-Detector plugin from the Plugin Hub if you have it installed. Launching from source and having the version from the Plugin Hub installed will cause two instances of the Bot-Detector plugin to run on launch which may cause instability or oddities to occur.

# Download & Install the Java SDK
Visit this page from Oracle to find the Java Standard Development Kit installation instructions for your operating system:

[Java SDK Installation Instructions](https://docs.oracle.com/en/java/javase/11/install/overview-jdk-installation.html)

# Install the Intellij IDEA IDE
The Community Edition is more than sufficient for our purposes. It is free to download and use.
[Click Here to Download Intellij IDEA Community Edition](https://www.jetbrains.com/idea/)

# Clone The Plugin Repo
Go ahead and open Intellij IDEA. Select **Get From VCS** (version control system) in the top-right corner of the welcome screen.

![intellij idea welcome screen](https://i.imgur.com/o6ovVUo.png)

Make sure that your version control software is set to **Git**. Paste our GitHub repository's URL (https://github.com/Ferrariic/bot-detector) into the URL field, and if desired select a custom directory for the files to be placed into.
![Cloning Git Repo in Intellij IDEA](https://i.imgur.com/K1BQQH4.png)

# Launching RuneLite With the Plugin

On the left side of the Intellij window, select the **Project** tab if it is not already highlighted. Use the file tree explorer to navigate to (folder names are in bold) **src** -> **test** -> **java** -> **com.botdetector** where you will see a file named BotDetectorPluginTest.java. Right-click on this file and select **Run 'BotDetectorPluginTest.main()'**. Provided that you have RuneLite installed on your system you should see your client launch.

![Launching RuneLite from Intellij](https://i.imgur.com/w5eZCOZ.png)

After doing this once you may simply click the green arrow icon in the top-right corner of the window to launch the client, or alternatively you can use the keyboard shortcut **Shift+F10**.

