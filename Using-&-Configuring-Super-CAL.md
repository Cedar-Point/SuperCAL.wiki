# Configuring Super CAL for first use:

1. Launch Super CAL and select **Exit**:

![](https://raw.githubusercontent.com/wiki/belowaverage-org/SuperCAL/images/1.PNG)

2. Open the XML file that was just generated in a text editor and change the settings to match your environment:

![](https://raw.githubusercontent.com/krisdb2009/documentation/master/supercal/XML.png)

3. Re-launch Super CAL and begin (Default PIN is 1234):

![](https://raw.githubusercontent.com/wiki/belowaverage-org/SuperCAL/images/4.PNG)

# Using Super CAL to Re-CAL a terminal:

### Use this option when:
* Re-naming a terminal.
* Setting up a terminal for the first time.

### Instructions:
1. Open Super CAL and select **Re CAL**.
2. After Super CAL has finished, Re-configure CAL normally.
3. After the first reboot, Super CAL will appear at the sign on screen. Enter your domain credentials to allow Super CAL to join this workstation to the domain:

![](https://raw.githubusercontent.com/wiki/belowaverage-org/SuperCAL/images/10.png)

### Conclusion:
If the correct credentials were used, Super CAL will install the auto logon registry keys, re-boot the terminal, and the CAL client will finish installing the CAL packages normally.

# Using Super CAL to Re-Download terminal packages:

### Use this option when:
* Re-configuring CAL to the same terminal name.
* Clear out errors that could be caused by bad packages.

### Instructions:
1. Open Super CAL and select **Re Download**.

### Conclusion:
Super CAL will now clear out the registry and files that pertain to Micros. This will force CAL to re-download all CAL packages without having to go through the CAL configuration screens or possibly break the domain trust relationship.
