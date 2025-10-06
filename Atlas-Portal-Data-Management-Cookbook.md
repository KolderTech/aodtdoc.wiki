Portal Data Management Cookbook

This document explains how to create, upload, archive, organize and edit data using the Atlas of  Drowned Towns Portal.

Shortcuts to major sections:

* Recognized [file](#atlas-system-file-types) types.
* Detailed explanation for each individual [Document type](#atlas-document-types).
* [File Explorer](#file-explorer) operation section.
* [Town and Dam variable](#town-and-dam-variable) data spreadsheet documentation.

## Access The Portal At:

http://dev-atlas-portal.s3-website-us-west-2.amazonaws.com

## How does the portal organize data?

The Atlas Portal manages three different types of data:

* Files - are uploaded files that administrators can put into the system for use by Assets.  An uploaded file creates a new asset within the database system.  It also provides a unique URL that can be used to reference the file object from within any asset or on the Internet.  For example administrators upload photos, 3d objects, and maps as files into the system.
* Assets - are individual records that have tags and values and can link to files and URLs.  Assets are the records that the Atlas Web Site uses to find data within the Atlas system.  Assets are organized into document types.
* Folders - are an organizational tool for grouping files together within the system to help administrators keep track of the data.

## How to access the Portal:

Administrators access the portal via the following URL address:
http://dev-atlas-portal.s3-website-us-west-2.amazonaws.com/pages/sheet

Administrators log in using their existing Boise State credentials.

## Atlas Portal Pages:

### The Atlas Portal has four pages for managing data:

* Sheet - a spread sheet like interface that allows administrators to quickly search on asset tags and find a list of assets that can be edited directly.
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



# Examples of how to create an asset for each individual Document Type:

## How to create assets with an **internal** Document Type:

### How to Create a Missing document type asset.

Adding a New Asset from the AssetPage will create a new Asset with document type missing.  This is a blank record that does not show up on the Web Site.
It is expected administrators will change this document type to the one they need after  creation.

### How to Create a Deleted  document type asset

Deleted document types can not be created.  They are used to mark an asset for removal at a later time.

### How to Create a File  document type asset. 

Uploading a file into the Atlas System will create an asset record with document type file.

### How to Create a Locale  document type asset.

A Locale document type is used to specify an geographic area on the map that dams, towns, and artifacts are associated with.  It is used by the Web Site for creating the drop downs of Region, Basin Project and place.  After creating a new asset on the asset page you change it’s document type to locale and then enter the appropriate tag names.

#### Setting Locale **region**,**basin**,**project**, **place** tags

Simply enter in a name into any of the region, basin, project, place or tag fields to use an existing or create a new Locale within the system.

## How to create assets of Dam or Displaced Community document types:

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

## How to create an asset of an Artifact asset type:

Photo, birdseye,official,Newspaper,personal,oral,3dartifact

### How to Create an Artifact  document type asset. 
* Use the Add button to create a new asset.
* Change the document type to the artifact type with the DocType dropdown.
* Fill in the required values for a photo asset
* Attach the appropriate URL for an affiliated photo object as needed.
* Save the asset

## How to create an asset of Aerial or Map Document type:

### How to Create a Aerial  or Map document type asset.
*Use the Add button to create a new asset.
*Change the document type to aerial or map with the DocType dropdown.
*Fill in the required values for a aerial asset
*Attach the appropriate URL for an affiliated aerial or map object as needed.
*Save the asset

## How to create an asset for Narrative or Community asset type:

### How to Create a Narrative  document type asset. 
* Use the Add button to create a new asset.
* Change the document type to narrative with the DocType dropdown.
* Fill in the required values for a narrative asset
* Attach the appropriate URL for an affiliated narrative object as needed.
* Save the asset

### How to Create a Community  document type asset. 
* Use the Add button to create a new asset.
* Change the document type to community with the DocType dropdown.
* Fill in the required values for a community asset
* Attach the appropriate URL for an affiliated community object as needed.
* Save the asset


# How to Upload Document Type objects

Below are the instructions for uploading various document type objects into the Portal system.

## How to upload assets with an **internal** Document Type:

You can not upload **missing** documents and **deleted** document types.

### How to upload a File  document type asset. 

Uploading a file into the Atlas System will create an asset record with document type file.
Simply go to the **Uploader** page in the portal and upload your file.

### How to Upload a Locale  document type asset.

A Locale document type is used to specify a region on the map that dams, towns, and artifacts are associated with.  It is used by the Web Site for creating the drop downs of Region, Basin Project and place.  After creating a new asset on the asset page you change it’s document type to locale and then enter the appropriate tag names.

## How to Upload assets of Dam or Displaced Community document types:

### How to upload a dams  document type asset.

### How to upload a Towns  document type asset.

## How to upload an asset of an Artifact asset type:

Photo, birdseye,official,Newspaper,personal,oral,3dartifact

### How to upload a Artifact  document type asset. 

* Go to the **Uploader** page and upload any object you want to classify as a Artifact object.
* Then go to the AssetPage for that **file** object and switch it's document type to the Artifact type you prefer.
* enter the required Artifact details.

## How to upload an asset of Aerial or Map Document type:

You upload **Aerial** and **Map** documents using the same methods.

### How to upload an Aerial  or Map document type asset.

* Go to the **Uploader** page and upload the image  you want to classify as a Map object.
* then Upload the required WLD file that goes with the map or aerial object.
* Then go to the AssetPage for that **file** object and switch it's document type to the Artifact type you prefer.
* Enter the required Map details.
* Use the Attach URL section to attach the WLD object to the same asset.
* save the asset.

## How to upload an asset for Narrative or Community asset type:

### How to upload a Narrative  document type asset. 

If your narrative already is at a URL you can simply add that URL to a Narrative asset.
To upload a narrative object:
* got the Uploader page and upload your narrative file.
* go to the newly created *file* asset and change it's document type to **narrative**.
* save the asset.

### How to upload a Community  document type asset. 
If your story already is at a URL you can simply add that URL to a community asset.
To upload a community object:
* got the Uploader page and upload your community file.
* go to the newly created *file* asset and change it's document type to **community**.
* save the asset.


## Town And Dam Variable

## File Explorer

### How to copy, move, and delete files using the Explorer Page:

%Explorer sections and detailed instructions for each document type coming 2-20-2024.%
%Wiki transfer expected evening of 2-20-2024.%

## Atlas System File Types

A user can upload any type of file into the system but only the following file types have integrated support within the Atlas System at this time:

### Supported Audio and Video Types
|File Type| Extension | Viewer|
|---|---|---|
|Video| mp4, mpg | Browser |
|Audio| ogg,wav, mp3| Browser|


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

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Missing|missing|No | no tags| No tombstone|
|File|file|No | URI| No tombstone |
|Dam|dams|Yes |  atlasname, longitude, latitude, region, project, place| name, agency, year, construction, cost, size, power, storage, purpose |
|Towns|towns|Yes|  atlasname, longitude, latitude, region, project, place| name, year, established, inundated, population, dam, river |
|Photo|photo|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |
|News|news|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, newspaper, year, sources, approximate |
|Threedart|threedart | Yes | atlasname, longitude, latitude, region, project, place, uri| name, year, sources, approximate |
|Oral|oral|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, date, narrator, interviewer, year, sources, approximate|
|Official|official|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, creator, year, sources, approximate |
|Personal|personal|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, creator, year, sources, approximate |
|Locale|locale|No| atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Birdseye|birdseye|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |
|Aerial|aerial|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Maps|maps|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Narrative|narrative|Yes* |  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Community|community|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Deleted|deleted|No| no tags| No tombstone | 


## Working With Large Media Files

There should really be no problem with large Audio and Video files for playback.
The Browser players are designed to stream this files and buffer for playback.
You can download these files via the playback menus.
For extremely large files add an image as the first attached URL and the actual file as the second attached URL.

For very large 3D Object files in the 100s of MBs and above can cause a problem for display.
This is a browser limitation.
The only approach to address this is to use a smaller file as the first attached URL.  An image would work.
And then add the full file as the second attached URL.

The functionality to download the second attached URL is not yet added to the system.
**This is a work in progress.**

## A collection of meaningful notes

What is the difference between AtlasName, Name, and title:

Name is no longer present.  Only atlasname and title are in use.
atlasname is meant to be a brief one or two word name for the specific asset.
It is a name given by the Atlas team.
title is meant to be the full official title of the asset.  It is typically given by the source.
Atlasname and title can be the same.

### Example: 
In computer science there is a book with the official title:
Compilers: Principles, Techniques, and Tools

However everyone in Computer Science calls it the Dragon Book.
So it's atlasname would be 'The Dragon Book'
It is globally famous in computing.

Atlas data items can be created in one of two ways:
* A file can be uploaded and then it's asset recorded can be edited directly with that file already attached to the record.  Most data objects are typically added in this manner.
* A fresh asset record is added via the **assetpage** and then metadata is entered and files are attached to the data record as needed.  **Dams** and **towns** are typically added in this fashion.

The following sections provide details for adding an asset of the defined document type.

### Dams

Dams are predominately meta data records with asset files attached.
The best way to create them is to to Add a new asset on the AssetPage and then change the assets document type to 'dams' with the dropdwon.

After doing that you should fill in values in the Tag entries for the following required information for Dams.

After you save the item it will then be available on the web site the next time you visit the web page.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Dam|dams|Yes |  atlasname, longitude, latitude, region, project, place| name, agency, year, construction, cost, size, power, storage, purpose |

### Towns

Towns are predominately meta data records with asset files attached.
The best way to create them is to to Add a new asset on the AssetPage and then change the assets document type to 'towns' with the drop down.

After doing that you should fill in values in the Tag entries for the following required information for Towns.

After you save the item it will then be available on the web site the next time you visit the web page.

Towns also have an additional time series page that can be accessed and yearly entries can be entered into the spreadsheet for that town.

If you attach a spreadsheet to that Town asset you can generate it's time series spreadsheet using the generate button in the portal panel.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Towns|towns|Yes|  atlasname, longitude, latitude, region, project, place| name, year, established, inundated, population, dam, river |

### Photo

A Photo is a image file that you should upload into the atlas system using the file explorer page.
After you have uploaded the photo you can click on the link to take you to the AssetPage editor for that photo.
Change it's document type to photo and fill in the required information below:

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Photo|photo|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |

You delete photos by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### News

A News document is a file that you should upload into the atlas system using the file explorer page.
After you have uploaded the news document you can click on the link to take you to the AssetPage editor for that News asset.
Change it's document type to news and fill in the required information below:


|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|News|news|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, newspaper, year, sources, approximate |

You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Threedart

A Threedart document is a file that you should upload into the atlas system using the file explorer page.
After you have uploaded the threed document you can click on the link to take you to the AssetPage editor for that threedart asset.
Change it's document type to threedart and fill in the required information below:

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Threedart|threedart | Yes | atlasname, longitude, latitude, region, project, place, uri| name, year, sources, approximate |

You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Oral

A Oral asset is a sound file that you should upload into the atlas system using the file explorer page.
After you have uploaded the oral document you can click on the link to take you to the AssetPage editor for that oral asset.
Change it's document type to oral and fill in the required information below:

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Oral|oral|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, date, narrator, interviewer, year, sources, approximate|

You delete photos by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Official
A Official document is a file that you should upload into the atlas system using the file explorer page.
After you have uploaded the official document you can click on the link to take you to the AssetPage editor for that official asset.
Change it's document type to official and fill in the required information below:

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Official|official|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, creator, year, sources, approximate |

You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Personal

A Personal document is a file that you should upload into the atlas system using the file explorer page.
After you have uploaded the personal document you can click on the link to take you to the AssetPage editor for that personal asset.
Change it's document type to personal and fill in the required information below:


|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Personal|personal|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, creator, year, sources, approximate |

You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Birdseye

A Birdseye document is an image file that you should upload into the atlas system using the file explorer page.
After you have uploaded the Birdseye photo document you can click on the link to take you to the AssetPage editor for that birds eye asset.
Change it's document type to birdseye and fill in the required information below:


|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Birdseye|birdseye|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |

You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.

### Aerial

Arial assets are aerial images that are overlaid on the map.  They can either be Georectified PNG images or tilesets.

### Georectified PNG images 

Georectified PNG images can be used but are discouraged as they are large and can quickly slow down a web browsers.
Tilesets are a much better solution for historical maps.

To use Georectified PNG images you need to upload the Georectified PNG image and it's appropriate WLD file.
Your JPG Image and it's WLD file should be in Spherical Mercator Projection - EPSG3857, also called WSG84.
This is the projected coordinate system utilized by Leaflet and Google Maps.

Instructions will be coming on how to use QGIS to do some conversion from tiff files.


### tilesets
After uploading you can take the link to the assetpage and fill in the following required information.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Aerial|aerial|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |


You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.


### Maps

Maps assets are historical map images that are overlaid on the map.  They can either be  Georectified PNG images or tilesets.

### Georectified PNG images 

Georectified PNG images can be used but are discouraged as they are large and can quickly slow down a web browsers.
Tilesets are a much better solution for historical maps.

To use Georectified PNG images you need to upload the Georectified PNG image and it's appropriate WLD file.
Your PNG Image and it's WLD file should be in <a href="https://en.wikipedia.org/wiki/Web_Mercator_projection" target=_blank>Spherical Mercator Projection</a>- EPSG3857, also called WSG84.

This is the projected coordinate system utilized by Leaflet and Google Maps.

Instructions will be coming on how to use QGIS to do some conversion from tiff files.

Map assets are tiled map images that are overlaid on the map.  They are tileset objects and should be uploaded using the tileset upload tool.

After uploading you can take the link to the assetpage and fill in the following required information.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Maps|maps|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |


You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.


### Narrative

narrative assets are considered HTML objects that become available for display as overlays in the Map page via the right hand popout panel.

You can create them by adding them to the assetpage and adding a URI to a Wordpress page that contains the content to display.
You can see example wordpress files in the Atlas Wordpress account.

You can also upload and HTML file into the system via the upload page but this method is not recommended.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Narrative|narrative|Yes* |  atlasname, longitude, latitude, region, project, place, uri| No tombstone |


You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.


### Community

Community assets are considered HTML objects that become available for display on the show story page of the web site.

You can create them by adding them to the assetpage and adding a URI to a Wordpress page that contains the content to display.
You can see example wordpress files in the Atlas Wordpress account.

You can also upload and HTML file into the system via the upload page but this method is not recommended.

Administrators create community assets by creating wordpress pages from Community submitted stories.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Community|community|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |


You delete assets by marking them as deleted.  To truly remove files from the system you have to use the Delete Page.


## Atlas Location Control Records

The following document types can be used to organize groupings of data objects that are displayed on the Atlas Web Site:

|Document Type|System Name|Description|
|---|---|---|
|Locale|locale| A locale defines a region of interest on the web map. |

Locales should be created via the Add button on the AssetPage map.
As defined by the Atlas Schema they require the following MetaData details.

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Locale|locale|No| atlasname, longitude, latitude, region, project, place, uri| No tombstone |

A **shape** attached as the URI for the locales object sets the displayable boundaries of the object.

Every displayable asset in the Atlas System can be associated with one or more locales via a set of standard Locale Types.  All assets are associated with the default **\**.  which acts as a wildcard for any.

|Locale Type|Description|
|---|---|
| region | The geographical region an object is associated with. |
| basin | The geographical basin an object is associated with. |
| project | The project an object can be associated with. |
| place | The place an object can be associated with. |

When adding a new Locale in the system the Administrator defines the **region**, **basin**, **project**, **place** names for that new locale within the system.

The Shape file for the newly created locale is displayed on the map when a specific locale is display.

Locales by grouping are defined in the following way:

A region locale
|Locale Type|Description|
|---|---|
| region | new region name |
| basin | * |
| project | * |
| place | * |

A basin locale
|Locale Type|Description|
|---|---|
| region | containing region |
| basin | region name |
| project | * |
| place | * |


A project locale
|Locale Type|Description|
|---|---|
| region | containing region | * if none|
| basin | region name | * if none |
| project | project name |
| place | * |


A place locale
|Locale Type|Description|
|---|---|
| region | containing region | * if none|
| basin | region name | * if none |
| project | project name | * if none |
| place | place name |

All town asset records are also automatically considered place locales for display on the Atlas Web Site.

## Non Web Site Atlas Records

The following objects are internal records for managing atlas data but are not shown on the Atlas Web Site.

|Document Type|System Name|How To Add|
|---|---|---|
|File|file| any file uploaded into the system is defaulted to type **file** |
|Missing|missing| a marker used internally.|
|Deleted|deleted| this marks an asset as ready for deletion. | 

**Missing** and **deleted** documents are not to be added or uploaded into the system.
Do not do that.

**File** documents are created when an file is uploaded into the system using the File Explorer page in the portal.
This is the initial default value for a recorded uploaded via the Explorer page.  It may be changed into another document type if an Administrator wants that file to be visible via the Atlas Web Site.

# Appendix

## Defined Meta Data Schema for all Document Types

|Document Type|System Name|User Visible|Required Tags|Tombstone Tags|
|---|---|---|---|---|
|Missing|missing|No | no tags| No tombstone|
|File|file|No | URI| No tombstone |
|Dam|dams|Yes |  atlasname, longitude, latitude, region, project, place| name, agency, year, construction, cost, size, power, storage, purpose |
|Towns|towns|Yes|  atlasname, longitude, latitude, region, project, place| name, year, established, inundated, population, dam, river |
|Photo|photo|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |
|News|news|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, newspaper, year, sources, approximate |
|Threedart|threedart | Yes | atlasname, longitude, latitude, region, project, place, uri| name, year, sources, approximate |
|Oral|oral|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, date, narrator, interviewer, year, sources, approximate|
|Official|official|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, creator, year, sources, approximate |
|Personal|personal|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, title, creator, year, sources, approximate |
|Locale|locale|No| atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Birdseye|birdseye|Yes|  atlasname, longitude, latitude, region, project, place, uri| name, caption, year, photographer, sources, approximate |
|Aerial|aerial|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Maps|maps|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Narrative|narrative|Yes* |  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Community|community|Yes*|  atlasname, longitude, latitude, region, project, place, uri| No tombstone |
|Deleted|deleted|No| no tags| No tombstone | 




