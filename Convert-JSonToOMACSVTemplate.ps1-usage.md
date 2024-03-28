This script can be used to capture a json configuration to an Intune ADMX backed profile. The output can be uploaded using the <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-usage">Invoke-CSVToIntuneUpload.ps1</a> script.

### Parameter
<table>
<tr>
<th>Name</th>
<th>Datatype</th>
<th>Description</th>
<th>Sample</th>
</tr>
<tr>
<td>FilePath</td>
<td>string</td>
<td>Specify the path to the file you want to capture.</td>
<td>c:\users\myuser\appdata\roaming\code\user\settings.json</td>
</tr>
<tr>
<td>PathOnTargetSystem</td>
<td>string</td>
<td>This is the path to the file on the target system. You may use envoirenment variables here in the way you use them in the cmd (So with a %-sign the beginning and at the end).</td>
<td>%APPDATA%\Code\User\settings.json</td>
</tr>
<tr>
<td>AppName</td>
<td>string</td>
<td>This is the name of your app. This is used in the backend to generate the OMA-URIs and names in Intune. With AppPolicyName together this value should be unique.</td>
<td>Visual Studio Code</td>
</tr>
<tr>
<td>AppPolicyName</td>
<td>string</td>
<td>This is the name of your your policy (so for example the file you capture). This is used in the backend to generate the OMA-URIs and names in Intune. With AppName together this value should be unique.</td>
<td>Custom settings.json</td>
</tr>
<tr>
<td>Context</td>
<td>User or Machine</td>
<td>This specified in which context the configuration gets applied. Use user to make the configuration user dependent and system for system wide configuration.</td>
<td>User</td>
</tr>
<tr>
<td>Operation</td>
<td>Create, Update, Replace (Default), Delete</td>
<td>This is the default operation of your created configuration. You should use replace here for policy like configuratins (That get enforced) or create for recommended configurations.</td>
<td>Replace</td>
</tr>
<tr>
<td>OutputFilePath</td>
<td>String</td>
<td>This is where the Intune configuration profile gets saved as a csv file. You can upload this file to Intune using the <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-usage">Invoke-CSVToIntuneUpload.ps1</a> script.</td>
<td>c:\PolicyApplicator\visualstudiocodeprofile.csv</td>
</tr>
</table>