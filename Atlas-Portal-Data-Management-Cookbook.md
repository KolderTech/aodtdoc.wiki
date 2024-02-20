Portal Data Management Cookbook

This document explains how to create, upload, archive, organize and edit data using the Atlas of  Drowned Towns Portal.

Shortcuts to major sections:

* Recognized [file](#atlas-system-file-types) types.
* Detailed explanation for each individual [Document type](#atlas-document-types).
* [File Explorer](#file-explorer) operation section.
* [Town and Dam variable](#town-and-dam-variable) data spreadsheet documentation.

## Access The Portal At:

http://atlas-portal.s3-website-us-west-2.amazonaws.com

## How does the portal organize data?

The Atlas Portal manages three different types of data:

* Files - are uploaded files that operators can put into the system for use by Assets.  An uploaded file creates a new asset within the database system.  It also provides a unique URL that can be used to reference the file object from within any asset or on the Internet.  For example operators upload photos, 3d objects, and maps as files into the system.
* Assets - are individual records that have tags and values and can link to files and URLs.  Assets are the records that the Atlas Web Site uses to find data within the Atlas system.  Assets are organized into document types.
* Folders - are an organizational tool for grouping files together within the system to help operators keep track of the data.

## How to access the Portal:

Operators access the portal via the following URL address:
http://atlas-portal.s3-website-us-west-2.amazonaws.com/pages/sheet

Operators log in using their existing Boise State credentials.

## Atlas Portal Pages:

### The Atlas Portal has four pages for managing data:

* Sheet - a spread sheet like interface that allows operators to quickly search on asset tags and find a list of assets that can be edited directly.
* AssetPage - a page for creating individual  assets, modifying the individual properties of assets, and attaching files and URLs to the asset record.  
* Uploader - a page for uploading files into the Portal system.  Uploading a file automatically creates an initial file asset in the system associated with that file.
* Explorer - a file browser for organizing uploaded files, previewing the files, and editing tags for files directly.


### The Portal organizes Assets into specific document types.  The following document types are currently supported by the system:

* Missing - an asset with no designated document type.
* File - an asset simply associated with an uploaded file in the Atlas system.
* dams - an asset record for a tracked dam in the system.
* Towns - an asset record for a tracked town in the system.
* Photo - an asset associated with a file in the system.
* News - an asset record for tracking newspaper articles to make available on the Atlas web site.
* Threedart - an asset record for tracking a 3D object for display on the Atlas web site.
* Oral - an asset for tracking details of a historical oral statement.
* Official - an asset record for tracking details related to official records.
* Personal - an asset record for tracking details about a personal object provided by someone.
* Locale - an internal asset object that specifies the details for a Locale that any other asset can be associated with.
* Birdseye - birdseye images available for viewing on the web site.
* Aerial - areal photographs that are georeferenced and visible as overlays on the Atlas Web Site.
* Maps - historical georeferenced maps that are visible on the Atlas Web Site.
* Narrative - an asset associated with a written historical narrative provided by a Historian affiliated with the Atlas of Drowned Towns project.
* Community - an asset associated with a story provided by the community.
* Deleted - an asset marked for removal from the system.  

### The following document types are not directly visible on the Atlas Web Site:

missing, file, locale, and deleted.


## How to upload files into the Portal.

Go to the Uploader page and select your local file to upload into the portal system.
Upload the file.

## How to find assets on the Portal.

You can find assets in the Portal using three different pages:

* On the AssetPage you can use the Select Asset dropdown at the top of the page.
* On the Explorer page you can browse a file, select it and find the name of the asset in the ‘Edit Tags’ list on the right side of the page.
* On the Sheet page you can type in a value into a tag box across the top and see a collection of choices displayed below.  Click on the row to jump to the AssetPage for the individual asset you would like to edit.

## How to create an initial asset:

* On the Portal go to the AssetPage.
* Click the Add button on the page.
* This will create a new asset record with the Document Type of missing.

You can then change the document type to one of the defined types an set values and associated files and links with the record.

### How to change the document type of an asset:

You can change the document type of an asset record at any time through the Portal by simply using the DocType dropdown on the AssetPage and selecting whatever document type you want.



## Examples of how to create an asset for each individual Document Type:


### How to Create a Missing document type asset.

Adding a New Asset from the AssetPage will create a new Asset with document type missing.  This is a blank record that does not show up on the Web Site.
It is expected operators will change this document type to the one they need after  creation.

### How to Create a Deleted  document type asset

Deleted document types can not be created.  They are used to mark an asset for removal at a later time.

### How to Create a File  document type asset. 

Uploading a file into the Atlas System will create an asset record with document type file.

### How to Create a Locale  document type asset.

A Locale document type is used to specify a region on the map that dams, towns, and artifacts are associated with.  It is used by the Web Site for creating the drop downs of Region, Basin Project and place.  After creating a new asset on the asset page you change it’s document type to locale and then enter the appropriate tag names.

### How to Create a dams  document type asset.

Use the Add button to create a new asset.
Change the document type to dams with the DocType dropdown.
Fill in the required values for a dams asset
Save the asset

### How to Create a Towns  document type asset.
Use the Add button to create a new asset.
Change the document type to towns with the DocType dropdown.
Fill in the required values for a towns asset
Attach the appropriate URL for an affiliated towns object as needed.
Save the asset


### How to Create a Photo  document type asset. 
Use the Add button to create a new asset.
Change the document type to photo with the DocType dropdown.
Fill in the required values for a photo asset
Attach the appropriate URL for an affiliated photo object as needed.
Save the asset



### How to Create a News  document type asset. 
Use the Add button to create a new asset.
Change the document type to news with the DocType dropdown.
Fill in the required values for a news asset
Attach the appropriate URL for an affiliated news object as needed.
Save the asset



### How to Create a Threedart  document type asset. 
Use the Add button to create a new asset.
Change the document type to threedart with the DocType dropdown.
Fill in the required values for a threedart asset
Attach the appropriate URL for an affiliated threedart object as needed.
Save the asset



### How to Create a Oral  document type asset. 
Use the Add button to create a new asset.
Change the document type to oral with the DocType dropdown.
Fill in the required values for a oral asset
Attach the appropriate URL for an affiliated oral object as needed.
Save the asset



### How to Create a Official  document type asset.
Use the Add button to create a new asset.
Change the document type to official with the DocType dropdown.
Fill in the required values for a official asset
Attach the appropriate URL for an affiliated official object as needed.
Save the asset



### How to Create a Personal  document type asset.
Use the Add button to create a new asset.
Change the document type to personal with the DocType dropdown.
Fill in the required values for a personal asset
Attach the appropriate URL for an affiliated personal object as needed.
Save the asset



### How to Create a Birdseye  document type asset.
Use the Add button to create a new asset.
Change the document type to birdseye with the DocType dropdown.
Fill in the required values for a birdseye asset
Attach the appropriate URL for an affiliated birdseye object as needed.
Save the asset


### How to Create a Aerial  document type asset.
Use the Add button to create a new asset.
Change the document type to aerial with the DocType dropdown.
Fill in the required values for a aerial asset
Attach the appropriate URL for an affiliated aerial object as needed.
Save the asset

### How to Create a Maps  document type asset. 
Use the Add button to create a new asset.
Change the document type to maps with the DocType dropdown.
Fill in the required values for a maps asset
Attach the appropriate URL for an affiliated maps object as needed.
Attach the appropriate WLD file URL to set the positioning details as an attached URL.
Save the asset

### How to Create a Narrative  document type asset. 
Use the Add button to create a new asset.
Change the document type to narrative with the DocType dropdown.
Fill in the required values for a narrative asset
Attach the appropriate URL for an affiliated narrative object as needed.
Save the asset

### How to Create a Community  document type asset. 
Use the Add button to create a new asset.
Change the document type to community with the DocType dropdown.
Fill in the required values for a community asset
Attach the appropriate URL for an affiliated community object as needed.
Save the asset


### How to Upload Document Type objects

Below are the instructions for uploading various document type objects into the Portal system.

### How to Upload a dams  document type asset.

Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Towns  document type asset.
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.


### How to Upload a Photo  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a News  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Threedart  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Oral  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Official  document type asset.
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Personal  document type asset.
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Birdseye  document type asset.
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.



### How to Upload an Aerial  document type asset.
Use the uploader page to upload the file you want to affiliate with the aerial.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to aerial
Fill in the required tag data into the asset.
You must also attach the appropriate wld file using the Attach URL button.
The Web uses projection EPSG:3857 for map overlays.
Save the asset.

### How to Upload a Maps  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to maps
Fill in the required tag data into the asset.
You must also attach the appropriate wld file using the Attach URL button.
The Web uses projection EPSG:3857 for map overlays.
Save the asset.

### How to Upload a Narrative  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

### How to Upload a Community  document type asset. 
Use the uploader page to upload the file you want to affiliate with the Dam.
After uploading go to the Asset page for the newly uploaded asset object.
The document type will be set to file and the uploaded object will already be attached to the Asset.
Change the document type to dams
Fill in the required tag data into the asset.
Save the asset.

## Town And Dam Variable

## File Explorer

### How to copy, move, and delete files using the Explorer Page:

%Explorer sections and detailed instructions for each document type coming 2-20-2024.%
%Wiki transfer expected evening of 2-20-2024.%

## Atlas System File Types

A user can upload any type of file into the system but only the following file types have integrated support within the Atlas System at this time:

### Supported Image Types

The following image file types have integrated support into the Atlas system.
Case is ignored for document type recognition.  Unrecognized file types will have the Atlas Logo displayed in their place.

|File Type| Extension | Viewer|
|---|---|---|
|JPEG Image | jpg,jpeg | Browser built in|
|PNG Image | png | Browser built in|
|GIF Image | gif | Browser built in|
|Tiff Image | tif,tiff | Google Embed Previewer|

### Supported Preview Document Types

The following document types have built in preview support in the system.
Both within the Portal and on the Map and Web site pages.
Case is ignored for document type recognition.

|File Type| Extension | Viewer|
|---|---|---|
|Adobe PDF | pdf | Google Embed viewer|
|Text file | txt | Google Embed viewer|
|Spreadsheet | csv,xls,xlsx | Google Embed viewer|
|Article | rtf,doc,docx,odf | Google Embed viewer|



## Atlas Document Types

The Atlas classifies asset records into **Document Types**.  The following **Document Types** are currently supported:

|Document type|keyword|Required tags|
|---|---|---|
|Missing|missing| no tags|
|File|file| URI| 
|Dam|dams| atlasname, longitude, latitude, region, project, place| 
|Towns|towns| atlasname, longitude, latitude, region, project, place|
|Photo|photo| atlasname, longitude, latitude, region, project, place, uri|
|News|news| atlasname, longitude, latitude, region, project, place, uri| 
|Threedart| atlasname, longitude, latitude, region, project, place, uri|
|Oral|oral| atlasname, longitude, latitude, region, project, place, uri| 
|Official|official| atlasname, longitude, latitude, region, project, place, uri|
|Personal|personal| atlasname, longitude, latitude, region, project, place, uri|
|Locale|locale| atlasname, longitude, latitude, region, project, place, uri|
|Birdseye|birdseye| atlasname, longitude, latitude, region, project, place, uri|
|Aerial|aerial| atlasname, longitude, latitude, region, project, place, uri|
|Maps|maps| atlasname, longitude, latitude, region, project, place, uri|
|Narrative|narrative| atlasname, longitude, latitude, region, project, place, uri|
|Community|community| atlasname, longitude, latitude, region, project, place, uri|
|Deleted|deleted| no tags|



