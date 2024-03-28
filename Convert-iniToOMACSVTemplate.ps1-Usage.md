This script can be used to capture an ini configuration to an Intune ADMX backed profile. The output can be uploaded using the <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-usage">Invoke-CSVToIntuneUpload.ps1</a> script.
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
<td>c:\Users\MyUser\Appdata\Roaming\vlc\vlcrc</td>
</tr>
<tr>
<td>PathOnTargetSystem</td>
<td>string</td>
<td>This is the path to the file on the target system. You may use envoirenment variables here in the way you use them in the cmd (So with a %-sign the beginning and at the end).</td>
<td>%APPDATA%\vlc\vlcrc</td>
</tr>
<tr>
<td>AppName</td>
<td>string</td>
<td>This is the name of your app. This is used in the backend to generate the OMA-URIs and names in Intune. With AppPolicyName together this value should be unique.</td>
<td>VLC media player</td>
</tr>
<tr>
<td>AppPolicyName</td>
<td>string</td>
<td>This is the name of your your policy (so for example the file you capture). This is used in the backend to generate the OMA-URIs and names in Intune. With AppName together this value should be unique.</td>
<td>vlcrc</td>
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
<td>c:\PolicyApplicator\vlcrc_production.csv</td>
</tr>
</table>

### Format of the input file
This script works on all kind of ini files that are written in the following format:

<pre>NoSectionKey=Value1

[Section1]
Section1Key1=Value2
Section1Key2=Value3

[Section2]
Section2Value1=Value4
</pre>

The files does not need to define sections. In this case everything is treated like the NoSectionKey.