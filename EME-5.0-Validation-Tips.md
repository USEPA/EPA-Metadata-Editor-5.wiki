# Reaching Validation
Here are some general tips we've found in working to get an upgraded FGDC CSDGM document to validate. You may not encounter all of these, and we are working on addressing some of them in an automated way, but you're likely to encounter some of them. We expect this guidance to evolve as the tool improves.  Links to all elements that are part of the EPA Metadata Technical Specification are embedded in the EME ArcCatalog interface.

**Please DO NOT try to validate using the Validate button.** It's not necessary and it won't pass anyway. Validation happens real time as you properly fill out your metadata.
 
## Item Description
* If you imported or upgraded your metadata record you may see a validation error if there are "Tags" included on this page. Using this one bin for all tags is problematic for validation, please use the Topics and Keywords page instead so that the tags/keywords may be assigned an appropriate thesaurus citation. You may not edit the tags in this field or insert new tags here, but you may select and cut and paste any straggler tags before deleting.
 
## Topics & Keywords
* You may see that "at least one date is required" if you have a custom keywords section. The red Xs next to certain sections indicate those are the areas where dates are needed. Expand the first section with a red X. Expand Thesaurus Citation. Expand Dates and enter a date in the “Published” section that is highlighted (Created and Revised dates are optional). Known Thesaurus citations (ISO, EPA, Place) should be autopopulated with the correct values.
* Program code has always been "mandatory" per data.gov, but it was not possible to include a program code in FGDC CSDGM records, and the EDG auto-assigned all FGDC metadata a program code of 020:072 - IT/ Data Management. With ISO it is possible for stewards to list the correct code, so please make an appropriate selection from the OMB list. To do so, click Add Keyword or Program Code. Click Choose Keyword or Program Code. Click on Program Code (note: those words next to thesaurus type: are actually buttons even if they don't look like buttons, we’re working on that). Scroll down and check the appropriate program code. (We’re also working on a way to choose program code by typing/autocomplete – look forward to the post-beta release).  
* Make sure your place keywords are accurate.
* Make sure your custom keywords are accurate.
 
## Metadata Details
* If you previously embedded a UUID in your metadata record, that UUID should be present here. If not, it would be a best practice to obtain the UUID from the EDG and embed it. (We are working on building a lookup tool to streamline this.) If this is a new record, you may simply populate this field with a new UUID by clicking "create". The EDG will honor this UUID.
* ArcCatalog will automatically update the DateStamp when you save the record, so by simply opening this pane, you may make a validation error disappear.
 
## Metadata Constraints
* Don't confuse this with Resource Constraints - unless there are restrictions on sharing the metadata, leave this section empty.
 
## Resource Details
* Double check "Status" field
* Note that legacy "Purpose" field has been moved to "Supplemental Information" element because of ambiguous use of the new "summary" field.
* If your thumbnail is stored as a web-accessible graphic, use "New Browse Graphic" to include the URL to that thumbnail.
 
## Extents
* You may see an error "time instants are not allowed." To remove this error, expand Extent. Click the red X next to Temporal Instant Extent, and instead add a Temporal Period extent, if appropriate.
 
## Publisher
* You may see the error "publisher role is required." To fix this, select your contact from the dropdown and click 'Load.' Simply clicking Load without selecting the contact from the dropdown will not work. Please see the “Contacts Manager” guidance above for questions about the contacts dropdown.
 
## Constraints
* Open Legal Constraints and set them appropriately - this should already be populated with the License URL for upgraded records, but if not, click "New Legal Constraints or System of Records Notice", then "Add EPA Data License". The standard EPA public domain license will be added. You may add other legal constraints in a separate section as applicable, but a URL to a full documentation of the legal constraint should always be provided in the "Other Constraints" subsection of each Legal Constraints section.
* Open Security Constraints and change the Classification (Access Level) from empty to the appropriate setting. If the data are not Unclassified (equivalent to public) then you will need to select one of the Controlled Unclassified Information (CUI) categories under from the User Note dropdown.
* System of Records notice elements are optional and apply to sensitive data and should be added separately from license information. 
 
## Spatial Reference
* ArcCatalog should be able to derive this directly from the data, however if no spatial reference is defined or the metadata is a standalone document, enter a code from the EPSG - http://spatialreference.org/ref/epsg/ and enter EPSG as the code space. 4326 is WGS84 and 4269 is NAD83.
Quality
* You will likely see errors stating 'either a conformance result or a quantitative result is required.' You could remove these errors by clicking the red Xs to delete each Report, but it would be preferable to expand each report, add a "New Conformance Result" section and provide a brief explanation of the test performed (assuming the data passed some sort of QA) and a title under the Specification section, which could be as simple as referring to your organization's QA policy. If a conformance result is provided, a title and date for a corresponding specification (the procedure that was followed) is also required. We are still working on providing a default citation for the [EPA's Quality Guidelines](https://www.epa.gov/quality) that can be utilized here.
 
## Distribution
* We strongly recommend that you include links to your data in the Distribution -> Digital Transfer Options -> Online Linkage section, and if you do so, an appropriate corresponding "Function" is mandatory. We also very strongly recommend selecting an [appropriate choice from the Protocol dropdown](https://github.com/OSGeo/Cat-Interop/blob/master/LinkPropertyLookupTable.csv). The other elements here are optional, but there is increased emphasis on making all data available at open and accessible URLs, and there is likely to be increased scrutiny of metadata records that do not include appropriate links. We recommend not nesting Digital Transfer Options under a Distributor unless there is a real need to indicate separate distributors from whom the data may be obtained.
 
## Fields
* If your metadata has an optional Entity and Attribute information section, it's possible that you'll see a number of error messages saying that "attribute type is required" and "attribute width is required". These may be addressed by using the ArcGIS synchronization functionality (which should be automatic if you have ArcCatalog Options set to "Automatically Update intrinsic properties when metadata is viewed") but only if the metadata document is still associated with a dataset and not a standalone XML file. If many of the Entity and Attribute section elements are already populated, we recommend allowing those validation errors to persist until synchronization can be performed, as they will not prevent a successful harvest to EDG or Data.gov.