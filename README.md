# PTCSC.VESManagement

Building block manages Vuforia Experience Service (VES) content via Thingworx mashups. These mashups are installed under the SCP Accelerator Administration menu. 

This building block includes services and mashups that allows ThingWorx Administrators to manage content on the VES instance associated with that ThingWorx instance. Features of the mashups include:
- View Vuforia Studio projects pubished to the VES (including the author, published date, screen requirements, access setting, offline setting, etc.)
- Unpublish (delete) a project from the VES
- Change the access setting of a published project (i.e. public vs. requires authentication)
- View a published experience in a Studio-Preview-like browser tab
- View the hyperlink and Vuforia View QR code for the Studio project
- Upload a new Studio project to the VES (note: requires the appropriate Studio generated zip file)
- View the VES version number
- View usage of the VES for a selected time period (Vuforia View user views)

The services included on the management thing shape of this building block (used to facilitate the above mashup functionality) may also be used to create additional custom mashup functionality related to the VES.

## Dependencies

This building block has the following ThingWorx extension/building block dependencies which must be installed on a ThingWorx instance prior to installing this building block:
- PTC.Base (1.2.0 or higher)
- PTCTS.IAMAdmin (1.1.3 or higher)
- PTCTS.UserInterface (1.1.3 or higher)
- QRCode_Extensions (3.0 or higher)

This building block has been tested with ThingWorx 9.3.6 and should be compatible with that version or higher.

-	## SCP Accelerator (SCPA)
Note that this building block was developed for use with SCPA.  This building block can be used outside of SCPA, but please note the following characteristics of SCPA building blocks.
-	SCPA building blocks rely on the PTCTS.UserInterface building block and its master for a consistent look & feel and color scheme across the entire application.  If you are using this building block outside of SCPA, you may need to use a different master in your mashups to work with your application.
-	SCPA building blocks rely on the PTCTS.IAMAdmin building block, which provides a default set of permissions for this building block.
-	If you are using this building block outside of SCPA, some of the menuName values referenced in the manager MenuConfiguration table will likely not exist and will have to be changed.  Also note that SCPA provides additional menu functionality (such as menu icons) by overriding the MenuSectionKey in table MenuConfiguration.  If this value contains JSON, you may need to modify the value when used outside of SCPA. 
-	SCPA building blocks create their localization tokens inside of the entry point DeployComponent service so you do no need to import a localization file.  
-	Make sure to run DeployComponent from the entry point (or run InitializeSolution on the entire application) to perform required building block initialization.  
-	We highly recommend using the non-editable extension version of this building block, then extending it to meet your own needs.  If you install an editable version of this building block and modify it, you will not be able to install an upgrade of this building block in the future.  If this is a one-time use and you do not plan to upgrade, then select either the editable extension (source control entities) or the xml to install.

# Author
Peter Schmaltz | Digital Thread Advisory Services Fellow 

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
Licensed under the MIT License (see LICENSE). Copyright © 2026 InnovatePro Management USA LLC d/b/a Velotic.
<!-- VELOTIC-LEGAL-END -->
