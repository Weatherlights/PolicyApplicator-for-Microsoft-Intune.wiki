This script can be used to upload the output of a conversion script to Microsoft Intune. This process will create a ready to use Intune configuration profile.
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
<td>Specify the path to the file you want to upload.</td>
<td>c:\PolicyApplicator\vlcrc_production.csv</td>
</tr>
<tr>
<td>PolicyName</td>
<td>string</td>
<td>The name of the configuration profile you want to create in Microsoft Intune..</td>
<td>VLC media player configuration</td>
</tr>
<tr>
<td>AdminConsent</td>
<td>switch</td>
<td>You can supply this switch if you want to connect to Intune with an Admin Consent prompt (You should do this at least once if you did not approve the <a href="https://www.powershellgallery.com/packages/Microsoft.Graph.Intune">Microsoft.Graph.Intune</a> to your tenant yet).</td>
<td></td>
</tr>
</table>