The PolicyApplicator Agent is used on the target system to apply the ADMX backed configuration profile to the specified file. You need the Agent to modify ini-, xml- and list files. If you only configure registry settings you do not need the agent.

This guide will give you a short overview how to deploy the agent.

# Install using Intune

## Get the Agent

You can download the latest release from <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/releases">here</a>.

Choose the MSI file if you prefer to deploy the agent using LoB or the EXE if you prefer to deploy it using the Win32 App mechanismen.

## Microsoft Store App (recommended)

The easiest way to deploy the PolicyApplicator Agent is to use the Microsoft Store app (New) type in Intune. This way you will always get the latest release and automatic updates through the Microsoft Store and reduce service tasks.

To deploy the App using the Microsoft Store follow these simple steps:

1. Create a new app and select the app type to Microsoft Store app (New).
<img src="https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Step1%20-%20Create%20Store%20App.png" alt="Store Step 1"/>

2. Click on Search the Microsoft Store app (new) and search for the PolicyApplicator App from the search field. Select the PolicyApplicator entry and click the Select button.
<img src="https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Step2%20-%20Search%20the%20App.png" alt="Store app Step2"/>

3. Customize entries as they fit your needs and click Next to continue.
<img src="https://raw.githubusercontent.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/main/Documentation/Img/Step3%20-%20Edit%20Details.png" alt="Step3"/>

4. You can chose to assign Scope Tags or assign the app directly to a group.

5. Finish the Wizard by clicking Create.

## MSI: Create a LoB App

So if you go for the MSI file everything you need to do is pretty straight forward:

1. Create a new app and select the app type to Line-of-business app.
<img src="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/blob/aa4a836e6c88106168a53141bea0fb42a630bd34/Documentation/Img/step1%20createapp.png" alt="Step1"/>

2. Click Browse to search for the MSI file
<img src="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/blob/aa4a836e6c88106168a53141bea0fb42a630bd34/Documentation/Img/step2%20Browse.png" alt="Step2"/>
... and select it.
<img src="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/blob/aa4a836e6c88106168a53141bea0fb42a630bd34/Documentation/Img/step3%20PickFile.png" alt="Step21"/>


3. Enter the missing values in the form.
<img src="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/blob/aa4a836e6c88106168a53141bea0fb42a630bd34/Documentation/Img/step4%20FillinEverything.png" alt="Step1"/>

4. Click next and assign the app as you prefer.

5. Click next and finish to deploy the app.

That is it :). Now the agent get's installed.

# Install using winget

You can also install the PolicyApplicator Agent by using winget.

`winget install "PolicyApplicator"`
