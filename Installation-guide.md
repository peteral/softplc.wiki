# Step 1 - softplc setup

Using latest Java FX features available at the moment. Therefore minimum required Java version is **1.8.0_45**.

The installation procedure is a simple next -> next -> next. The software is installed under **C:\Users\[current-user]\AppData\Local\Softplc**

This folder contains logger.properties file for logger configuration (in sub-folder resources) and application log files.

The start menu contains a shortcut to the wrapper softplc.exe.

# Step 2 - configure additional network protocol providers

Additional network protocol implementations can be plugged in by adding the corresponding jar files to classpath.

In this example the additional protocol is implemented in file **connector.plc.ra.virtualplc-0.0.1-SNAPSHOT.jar**. I have placed the file in the installation folder but this is not really necessary. Important is the classpath entry.

![](https://github.com/peteral/softplc/blob/master/softplc/images/installation-folder.png)

The classpath entry needs to be added to the softplc.cfg file (wrapper configuration):

![](https://github.com/peteral/softplc/blob/master/softplc/images/softplc-cfg.png)

All detected task / response factories are displayed in the about dialog. This is where you can verify your configuration:

![](https://github.com/peteral/softplc/blob/master/softplc/images/about-dialog.png)