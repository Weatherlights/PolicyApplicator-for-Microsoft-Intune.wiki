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

# 2 Convert the Settings

## 2.1 Download the ConversionScripts
Next we download the [ConversionScripts.zip](https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/releases) from the release page. Make sure you download a release that is at least version 1.0.7.x.
Extract the files on your hard disk.

## 2.2 Start the conversion with powershell
Once you extracted the files open up a powershell and run the **Convert-JSonToOMACSVTemplate.ps1** as followed:

`.\Convert-JSonToOMACSVTemplate.ps1 -FilePath <PATH TO THE settings.json of Visual Studio Code> -PathOnTargetSystem "%APPDATA%\Code\User\settings.json" -AppName "Visual Studio Code" -AppPolicyName "settings.json NoUpdateNoTelemetry" -Context User -OutputFilePath "<PATH TO THE PROFILE TO UPLOAD>"`

like in the following screenshot:

![Convert-JSonToOMACSVTEmplate.ps1 sample run](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/6%20Convert.png)

## 2.3 Upload the generated file
Now you csv file that was generated in step 2.2 is ready to be uploaded to Microsoft Intune. For this we use the **Invoke-CSVToIntuneUpload.ps1** and run it as followed:

`.\Invoke-CSVToIntuneUpload.ps1 -FilePath "<PATH TO THE PROFILE TO UPLOAD>" -PolicyName "<NAME FOR YOUR NEW POLICY IN INTUNE>"`

You will be prompted to signin. Use an administrative account to sign in.

## 2.4 Assign the file from Intune

Next we signin with Microsoft Intune and search for the newly created configuration profile.
![New Policy](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/7.%20New%20Policy.png)

Click on the profile and click Assignment to assign the policy to the group of your choice:

![Click Assignment](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/8.%20Click%20Assignment.png)

![Assignment](https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Tutorial%20Visual%20Studio%20Code/9.%20Assignment.png)

# 3 Install Policy Applicator
Before the policy can be applied to the system the PolicyApplicator Agent needs to be installed on the machine.

## 3.1 Download the Policy Applicator
