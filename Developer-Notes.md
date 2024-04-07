Notes for items in the system in development

## add space for a brief (100-200 word) history/narrative in Directory:

* Need a tag added to the Town document type: tagname=description
* Need to add the tag to the document type properties in the Atlas Portal.
*  * Modify the doctype-chooser.ts to add the additional tag.
*  * Modify standard.component.ts to add description tag, need to detect is text-entry, not tag.
*  * *  currently type detection is done in standard.component.ts: this is better done with tag typing, need to fix.
*  
* Need to add the tag display to the Directory code in Atlas React - add to doctype.
* Need to add the tag display to the tombstone item in Atlas - add to doctype.
