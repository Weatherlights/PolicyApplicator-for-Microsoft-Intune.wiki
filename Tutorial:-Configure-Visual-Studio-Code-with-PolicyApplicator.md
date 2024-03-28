# About this guide
Microsoft Visual Studio Code is a very usefull editor to author many different type of file formats and scripts. In this short guide we will show you how to use the PolicyApplicator to preconfigure Visual Studio Code in the following way:
* Disable automatic updates
* Disable telemetry
* Disable crash reports

# 1. Prepare Visual Studio Code

##  1.1 Configure Visual Studio Code
The first the we want to do is to capture a configuration from Visual Studio Code. To do this we need to install Visual Studio Code and configure the desired parameters.
![Configure VC Code](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/5c357f1ae9a6ca7c5abe357e29ee33361ebc13f5/Documentation/Img/Tutorial%20Visual%20Studio%20Code/2%20-%20Disable%20Settings.png)
So we start Visual Studio Code and go for the settings:
* Search for the **Update mode** and set it to none
* Search for **Enable Crash Reporter** and uncheck the box
* Search for **Enable Telemetry** and uncheck the box

## 1.2 Obtain the JSON-Settings file
Next search for the settings file of Visual Studio Code which is located usually under _%APPDATA%\Code\User\settings.json_.
![settings.json file location](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/3%20-%20settings.png)
Open the file and review the content and see if it fits what you configured in the the first step 1.1.

![settings.json content](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/4%20-%20Content.png)

If the file looks fine note the path to the file.

# 2. Convert the Settings

## 2.1 Download the ConversionScripts
Next we download the PolicyApplicator Conversion Kit from the Microsoft store or the [release page](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/releases). Make sure you download the latest release.
Extract the files on your hard disk or run the installer.
If you used the Installer you can find the scripts at the following location: `C:\Program Files (x86)\PolicyApplicator Conversion Kit`

## 2.2 Start the conversion with powershell
Once you extracted the files open up a powershell and run the [Convert-JSonToOMACSVTemplate.ps1](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Convert-JSonToOMACSVTemplate.ps1-usage) as follows:

`.\Convert-JSonToOMACSVTemplate.ps1 -FilePath <PATH TO THE settings.json of Visual Studio Code> -PathOnTargetSystem "%APPDATA%\Code\User\settings.json" -AppName "Visual Studio Code" -AppPolicyName "settings.json NoUpdateNoTelemetry" -Context User -OutputFilePath "<PATH TO THE PROFILE TO UPLOAD>"`

like in the following screenshot:

![Convert-JSonToOMACSVTEmplate.ps1 sample run](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/6%20Convert.png)

## 2.3 Upload the generated file
Now your generated profile file from step 2.2 is ready to be uploaded to Microsoft Intune. For this we use the extracted [Invoke-CSVToIntuneUpload.ps1](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-Usage) script and run it as follows:

`.\Invoke-CSVToIntuneUpload.ps1 -FilePath "<PATH TO THE PROFILE TO UPLOAD>" -PolicyName "<NAME FOR YOUR NEW POLICY IN INTUNE>"`

You will be prompted to signin. Use an administrative account to sign in. If your are prompted for an administrative consent you should grant the consent.

## 2.4 Assign the file from Intune

Next we signin with Microsoft Intune and search for the newly created configuration profile.
![New Policy](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/7.%20New%20Policy.png)

Click on the profile and click Assignment to assign the policy to the group of your choice:

![Click Assignment](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/8.%20Click%20Assignment.png)

![Assignment](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/9.%20Assignment.png)

# 3. Install the PolicyApplicator Agent
Before the policy can be applied to the system the PolicyApplicator Agent needs to be installed on the machine.

You can check the [Agent Installation Guide](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Agent-Installation-Guide) to see how this is done.

# 4. Check for the results
So this is it :). Now lets see on a target system how the PolicyApplicator takes effect.

## 4.1 Check if the PolicyApplicator Agent is installed
Use the **Windows+R** key combination to open up a run as dialog. Enter **appwiz.cpl** to go for the add- and remove apps control pannel. You should see the installed PolicyApplicator app there:
![appwiz.cpl](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/16%20-%20app%20installed.png)

## 4.2 Check if the settings are written to the registry
Before the PolicyApplicator Agent can write settings to the json file they need to be transfered from Intune to the registry from where the PolicyApplicator Agent can read them. You can check the **HKCU:\Software\Policies\weatherlights.com** key for your policy:

![Registry](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/17%20policy%20applied.png)

## 4.3 Check if the JSON file is written
If everything else worked fine so far you can move forward to check wether the settings.json file has been written to the **%APPDATA%\Code\User\settings.json**.

![settings.json restored](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/18%20file%20is%20there.png)

## 4.4 Verfiy settings within the Visual Studio Code app
The last step to do would be download Visual Studio Code and launch it. Go for the settings once again and check if the settings we modified are as we configured them in step 1.1:

![Settings are restored.](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/19%20working.png)

# Conclusion
Well that is it. You can use the PolicyApplicator to configure Visual Studio Code as you need on your clients and make sure the settings stay in compliance with your policy. The PolicyApplicator will not only preconfigure Visual Studio Code but also remediate configuration changes by the user. If a user modifies settings apart from what is configured in your policy the settings will be merged so a user can still customize everything you do not enforce.

# Further reading
Check out the [Configuration Reference](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Configuration-Reference) to see how you can optimize your created Intune profile.