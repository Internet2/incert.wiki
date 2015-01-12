### Prerequisites 
* WiX 3.7 ([download link](http://wix.codeplex.com/releases/view/99514))
* SignTool.exe ([available as part of the Windows SDK](http://stackoverflow.com/questions/1451959/where-do-you-download-signcode-exe-and-other-tools))
* A code-signing certificate installed to your personal certificate store

### Steps
1. Download, install, and launch the [preview version of InCert for Windows](https://certdev0.incommontest.org/incommon/windows/downloads/InCertInstaller.exe) from the InCommon test server.
<br /><br />![Launch InCert image](images/LaunchEngine.png)

2. From InCert's "Login" dialog, click "Advanced."
<br /><br />![InCert Login Dialog](images/LoginDialog.png)

3. From InCert's advanced menu, select item 19 ("Restart InCert in Utility Mode") and click the "Run."
<br /><br />![InCert Advanced Menu Dialog](images/AdvancedMenu.png)

4. InCert will restart in Utility mode.
<br /><br />![InCert Utility Mode](images/UtilityMode.png)

5. Click "Build Engine Package." 

6. From the certificate details dialog, provide the thumbprint for your code-signing certificate and, optionally, the Url for a timestamp server. Your certificate should be installed into your personal certificate store.
<br /><br />![InCert Certificate Details Dialog](images/CertificateDetails.png)<br /><br />

7. From the utility folders dialog, provide the paths to SignTool.exe and to the WiX 3.7 Toolset installation folder. The engine should provide these values for you, but you may need to modify them as necessary.
<br /><br />![InCert Utility Folders Dialog](images/UtilityFolders.png)

8.  From the input folders dialog, provide the path to your secure files folder.
<br /><br />![InCert Certificate Details Dialog](images/InputFolders.png)<br /><br />
This folder contains the files that will be compressed into the signed "settings.cab" archive that will be bundled and installed with the engine. Only files included in the root of your secure files folder will be compressed into the final archive.
<br /><br />![Example InCert Archive Folder](images/ArchiveFolder.png) 

9. From the input folders dialog, check "Download engine and installer files" to download the latest version of the engine files and various installer directives from our server.  Otherwise, uncheck "Download engine and installer files" to use local versions of these files.

10. From the output name and folder dialog, provide the name for your installer and the folder that folder that will contain the assembled installer package.
<br /><br />![InCert Output Name and Folder Dialog](images/OutputNameAndFolderDialog.png)

11. From the installer details dialog, provide the installer version.  Here, it is important that you use a version that is greater than any previous version numbers that you may have already deployed to users' computers.  Otherwise, the installer's upgrade functionality will not function correctly.
<br /><br />![InCert Installer Details Dialog](images/InstallerDetails.png)

12. From the installer details dialog, provide the display name and institution name for the installation bundle.  These values determine both the bundle's branding and the engine's installation folder.

13. From the installer customization dialog, provide an icon path. This determines the icon associated with the installation bundle.
<br /><br />![InCert Installer Details Dialog](images/InstallerCustomizations.png)

14. From the installer customization dialog, provide a help url.  This determines the web-page that will be opened if users click "Help" from the installer's dialog.  Also provide a foreground and background color and check the appropriate boxes to have the installation bundle create Desktop and Start Menu to InCert.

15. From the build dialog, click "build."
<br /><br />![InCert Installer Build Dialog](images/BuildDialog.png)

16. The engine will now assemble your installation bundle.  This may take a few minutes.
<br /><br />![InCert Installer Building Dialog](images/Building.png)

17. If everything worked, your installation bundle (and it's accompanying info.xml file) will be placed into your output folder. You can access this folder from the build complete dialog.
<br /><br />![InCert Installer Details Dialog](images/BuildComplete.png)<br /><br />![Output Folder](images/OutputFolder.png)


18. Place your installation bundle and its info.xml file on your server.