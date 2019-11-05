# Installing EME 5.0

## EME Installation Prerequisites:

* ArcGIS Desktop 10.3 (or higher)
* EME is a customization of ArcCatalog, which is a part of the ArcGIS Desktop Suite.  

## Install Files
Download the installation file appropriate for your environment here:
 https://github.com/USEPA/EPA-Metadata-Editor-5/releases.

If you previously had a copy of EME 5.0 installed, please use the control panel to uninstall it first. We are still working on including a utility that will upgrade/overwrite previous versions. It is not necessary to uninstall versions of the EME prior to 5.0.

*Install Security Notices:* Your security and firewall software may filter or flag this extension during install process. While EPA knows certifies this package comes from a trusted source, it was deemed judicious to conduct additional testing. This install package was scanned for risks using Symantec™ Endpoint Protection software on January 13, 2017. No risks were identified.  

If you receive a message saying "Windows Defender SmartScreen prevented an unrecognized app from starting. Running this app might put your PC at risk", try right-clicking on the installer package and viewing the file properties. At the bottom of the properties dialog there is often a security message saying "This file came from another computer and might be blocked to help protect this computer." Next to this message is a checkbox that says "Unblock". If you check the box you should be able to run the installer.

## Installed Components
Once installed you will find the "EPA Metadata Specification NAP ISO 19115 2003" in ArcCatalog Options >> Metadata. Selecting this stylesheet will enable the EME functionality in the normal ArcCatalog metadata editing interface. While you're in this dialog, please also uncheck the box next to "Show metadata upgrade prompt". We recommend not using Esri's default Upgrade tool and have provided an improved alternative described below.
 
A shortcut to the "EME Database Manager" is installed to your Programs Folder under EME Toolkit. (Start Menu >> Programs >> EME Toolkit)
 
### The EPA Metadata Toolbox
After a successful installation, this toolbox should appear in the My Toolboxes folder in the ArcCatalog Catalog Tree:

![epametadatatoolbox](https://cloud.githubusercontent.com/assets/5192557/24773548/a8fdbcf6-1ae3-11e7-8423-1dbb4e6a9bb0.png)

It won’t appear automatically in the “ArcToolbox” pane, although you can add it to that pane if you prefer. Simply right-click in that pane and choose “Add Toolbox”. This toolbox has 5 tools:
* **EPA Cleanup ArcGIS Record** - For use when a metadata record has already been upgraded from FGDC CSDGM to ArcGIS format (deliberately or inadvertently) using the default Esri Upgrade Metadata tool. This tool will help better align such a record with the EPA Metadata Technical Specification.
* **EPA Upgrade FGDC to ArcGIS** - This tool should be used to upgrade all legacy FGDC CSDGM records to ArcGIS format.  This tool will help align records with the EPA Metadata Technical Specification, ensure that embedded UUIDs are recognized and legacy elements are removed.
* **Export ArcGIS Metadata to ISO** - This tool streamlines exporting ArcGIS metadata to compliant ISO 19115. It is equivalent to using the Export Metadata tool with ArcGIS2ISO19139 as the translator.
* **Merge a selected metadata record with a saved template** - This tool merges a selected metadata record with elements from a saved template record. Elements from the template record will overwrite their equivalents in the selected record, but by design it will exclude those elements which must be unique in every metadata record, such as title, abstract, unique identifier, etc, replacing only those elements that are common across many records. Still, caution is urged when using this tool.
* **Save record as metadata template** - This tool saves a metadata record as a reusable template by excluding those elements which must be unique in every metadata record, such as title, abstract, unique identifier, etc, leaving those elements that are common across many records.

## Synchronization and EME 3.x
All of the editing capabilities of EME 5.0 will work if EME 3.x is still installed, but Esri's metadata synchronization functionality (which allows many metadata parameters such as spatial reference, extent, and attributes to be automatically derived from dataset properties) will not work. We are working on a cleanup tool for this, but if you wish to perform a manual cleanup, uninstall EME 3.x and then edit the registry to remove the following two keys:

`[HKEY_CURRENT_USER\Software\ESRI\Desktop10.4\Metadata\Synchronizers]`

`"{671D8157-A8DC-49AB-B9F6-AAC239825110}"=dword:00000001`

`"{DA3DAD56-FABE-49F5-86AA-EFB146575A8E}"=dword:00000001`

If synchronization is not a key part of your metadata workflow, you may leave EME 3.x installed.

# Getting Started with EME 5.0 
## Upgrading Legacy Documents
The first step in working with EME 5.0 is to upgrade any existing metadata documents you wish to edit. Please use the "EPA Upgrade FGDC to ArcGIS" tool that should be found in the EPA Metadata Toolbox under "My Toolboxes".  Again, this tool is necessary because the standard Esri upgrade process fails to incorporate embedded UUIDs (even though they use Esri tags) and leaves many legacy FGDC elements in the document that aren't visible in the editor and thus aren't being maintained. It will produce a standalone metadata document that we recommend you review thoroughly before you replace your old metadata document. This tool may be run in batch mode, upgrading a whole bunch of documents at once - provided you specify an output filename for each.
 
## Editing Metadata
In ArcCatalog, select the Description pane, and click the "Edit" button at the top. If the EME 5.0 is properly installed and the Stylesheet set to EPA Metadata Specification, you will see an EPA logo displayed prominently at the top of the editing window. There will be a long list of sections or pages listed in a table of contents on the left, and each page contains potentially many metadata elements that can be edited. At any time you may save and exit the editor using the "Save" button, or exit without saving using the "Exit" button. Every time you save the document, the metadata Last Update Date will automatically be set to the current time.
 
### Optional Elements
ArcGIS Metadata includes all of the rich complexity of ISO 19115, so there are very many elements you can potentially include in your document, however, the vast majority of them are optional. Please feel free to explore these elements and provide as much information as you feel is appropriate for your end users. ArcCatalog includes some basic information about every element, but you may wish to use an online resource such as NOAA's ISO 19115 wiki for more guidance. 
 
### Mandatory Elements
The ArcCatalog Editor provides real-time validation, and the EME 5.0 has refined that validation to comply with EPA's Metadata Technical Specification. Pages with invalid elements are marked with a red X in the table of contents on the left side of the editing pane. When a problem section is selected, individual validation errors are listed at the top of the editing pane and textboxes are shaded in pink or peach (dropdowns and date elements do not support this coloring). These messages are designed to link directly to the individual problem elements when clicked, but due to a known Esri bug, most of the time clicking on the links does nothing. Esri understands how frustrating this is for EPA and is working on a fix. On some pages the problem element will be immediately visible and highlighted, however on some pages the problem element may be hidden in an expandable section. We continue to look for ways to bring these elements to your attention and make addressing any issues quick and smooth. All Mandatory elements are shaded in a light yellow, but be aware that because of nesting elements, it is possible that some mandatory elements may not be visible at first glance. Please see the [validation tips page](https://github.com/USEPA/EPA-Metadata-Editor-5/wiki/EME-5.0-Validation-Tips) for EPA's guidance on addressing validation errors.
 
## Contacts Manager
The ArcCatalog Contacts Manager page can be confusing at first. What it will show are any contacts that are included in the current metadata document, along with any contacts you've saved to your local Contacts file (My Documents\ArcGIS\Descriptions\contacts.xml) by checking the box next to the contact in this pane. EME 5.0 also provides you with a long list of pre-populated EPA Contacts, which will always appear below the contacts that you've saved. We recommend checking the "save" box next to the EPA contacts you use frequently, this will copy them to your local contacts file and cause them to conveniently appear first in the contacts dropdown throughout the editor. Your local contacts file can then also be shared with colleagues who might be interested in having the same defaults listed prominently in their contacts dropdown.
### _Editing contacts and updating the local contacts file:_
The fact that you can't make edits to contact details in the Contacts Manager pane might be the most confusing aspect of contacts management. If you do wish to make edits to a contact, you must first add them to a metadata document - in any of the various locations (Citation Contacts, Metadata Contacts or Resource Points of Contact).  From the "Load a contact" dropdown, select the contact and click the "Load" button.  You will now have the ability to edit that contact. If you do so, however, the new entry will appear at the bottom of the list in Contacts Manager, and if it had previously been saved to your local contacts file, it will likely appear to be a duplicate of that previous entry. To replace the old contact with the updated contact, uncheck the "save" checkbox next to the version at the top of the Contacts Manager, and check the "save" checkbox next to the new version at the very bottom. This will update your saved copy, however, it will not update that contact anywhere in existing metadata documents - you will need to go back through any documents with the old version of this contact (including the current document) and remove the old contact and add the new one, making sure to assign an appropriate role code at each point. We are working on batch tools to facilitate these updates, expect them in a version 5.1. In the meantime, the save/merge template toolset may help in updating contacts in multiple locations in multiple metadata documents.
   
## ArcGIS Metadata and the EDG and Data.gov
The EDG should be able to handle ArcGIS Metadata documents just like FGDC CSDGM documents - they may be harvested from the same folders and will have a similar, if not identical, appearance in the EDG. The EDG will perform a transformation on the documents into ISO 19115 so that Data.gov can harvest them - we expect this will improve the fidelity of many key elements and how they appear at Data.gov, as the transformation that occurs today from FGDC CSDGM to ISO on data.gov's servers seems to be problematic.
 
## ArcGIS Metadata and the EPA GeoPlatform
You should be able to successfully import an ArcGIS Metadata document into an EPA GeoPlatform content item, although we are still working on best practices and some validation inconsistencies.  Please let us know if you encounter problems or have questions.  Go to Item Details-->Metadata. Click the dropdown and select Edit. Now select 'OPEN' to upload your existing metadata. You will see a check box that says 'Populate metadata with item details' -- this means that the metadata document will be overwritten with the description and other elements from the GeoPlatform content item, which is probably not what you want. It's best to review the description/abstract in both the metadata document and content item and ensure they match before performing the import.


__