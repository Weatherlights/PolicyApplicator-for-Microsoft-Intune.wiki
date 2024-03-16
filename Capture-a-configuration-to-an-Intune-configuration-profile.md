## Supported file format
Currently you can convert the following configurations:
* ini files
* xml files
* list files
* JSON files
* registry structures
## Obtain the ConversionScripts
To get started converting a configuration you should obtain the ConversionScripts from the <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/releases">release page</a> or the <a href="ms-windows-store://pdp/?productid=XPFFSV0VCDKTM5">Microsoft Store</a>. Unzip the ConversionScripts.zip file into a folder of your choice (if you installed from the store just search for the link to the Conversion Kit). You should leave the created folder structure in place so dependencies get resolved.
### Content of the ConversionScripts Archive
Within the conversion scripts archive you find scripts that you can use to capture different file types:
* <strong><a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Convert-iniToOMACSVTemplate.ps1-Usage">Convert-iniToOMACSVTemplate.ps1</a></strong>: This script can be used to capture ini files.
* <strong><a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Convert-ListToOMACSVTemplate.ps1-Usage">Convert-ListToOMACSVTemplate.ps1</a></strong>: This script can be used to capture list files.
* <strong><a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Convert-XmlToOMACSVTemplate.ps1-Usage">Convert-XmlToOMACSVTemplate.ps1</a></strong>: This script can be used to capture xml files.
* <strong><a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Convert-JSonToOMACSVTemplate.ps1-usage">Convert-JSonToOMACSVTemplate.ps1</a></strong>: This script can be used to capture json files.
* <strong>Convert-simpleRegToOMACSVTemplate.ps1</strong>: This script can be used to capture a registry to structure.

Besides the conversion scripts there is also:
* <strong><a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-usage">Invoke-CSVToIntuneUpload.ps1</a></strong>: This script can be use to upload the output from one of the scripts above to Microsoft Intune.

## How to proceed
Once you downloaded and extracted the scripts you are all set.

You can now start a powershell window and run one of the Convert-*-scripts to create an ADMX backed Intune configuration profile as a csv file.

Once a csv file is created you can use the <a href="https://github.com/Weatherlights/PolicyApplicator-for-Microsoft-Intune/wiki/Invoke-CSVToIntuneUpload.ps1-usage">Invoke-CSVToIntuneUpload.ps1</a>-script to create an Intune custom profile from it.