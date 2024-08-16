This document explains how operators can create new assets and upload new data into the Atlas of Drowned Towns system.

Assets my be added to the Atlas system in one of two ways:

* Uploading a new file via the file explorer will create an asset record in the Atlas system.  This record can then be customized to a specific document type and it's Meta Data modified to assign it to a **locale** and add location information and other essential data.
* Using the AssetPage in the portal a blank new asset record may be created using the Add button.  The meta data may then be entered into the record and files attached to the asset for display on the web site.



## Finding Data

To modify data in the Atlas Collection you of course have to be able to find it.  The Atlas Portal provides a few different methods of finding assets in the Atlas Collection.

* You can use the File Explorer to locate files in the Portal.  You can move the files in the File Explorer or follow their link to the AssetPage for editing the files metadata.
* You can use the Sheet Page to look at lists of records and use the search boxes at the top to search for your item.
* You can use the AssetPage Select Asset dropdown to search for an individual asset by name.
* The sheet page search bar will be added to the Assetpage.

Typically you would use the Sheet page to search for a record to edit it's meta data and you would use the File Explorer to find an asset you want to move.

## Adding Data
Adding Data to the Atlas Data Collection

You use the Atlas Portal to add data into the Atlas Data Collection.  Their are two ways to add data into the Atlas Data Collection:
* You can upload a new file into the system and create a new artifact from the uploaded file.  This is the normal way to add a photo, oral interview, birdseye image, newspaper clipping or any basic document you would like to add into the Atlas Collection.
* You can create a new **Asset* in the Atlas Collection directly within the Atlas Portal.  This is the normal way to add more complex data collections.  You do this to add a new Dam, Town, or Locale into the Atlas Collection.

### Add a File

In order to add a file into the collection to be used as an artifact and shown on the Web Site and Map you do the following:

* Go to the File Explore page on the portal.
* Navigate to the folder you want to upload the file into.
* Use the Choose file buttons to select the files you want to upload.
* Click Upload All to begin the upload process.
* After the upload is complete you will see the link for the uploaded Record.
* Click on that link to go to the Asset Page.
* Set the document type for the uploaded file
* Edit the tags to the values that you want for the file.
* Save the asset.

### Add an Asset

In order to create a fresh asset in the collection you do the following:

* Got to the Asset Page in the Portal.
* Click the Add Button and wait. This will create a new asset record.
* Set the record to the document type that you want.  Typical locale, dams, or towns.
* Adjust the tag values to the values you want.
* Attach any needed files to the Asset using the Attached Files Panel.
* Save the asset.

For a detailed explanation of adding each document type to the collection go to the [[Atlas Portal Data Management Cookbook]]

## Removing data

Removing data from the Atlas Data Collection

* At this time their is no mechanism for truly removing data from the Atlas Collection.  This is a safety precaution.
* You mark assets as **deleted** by simply changing their document type to **deleted**.
* Changing the document type of an asset does not alter any of it's saved metadata.
* You can also change an asset's document type to **file** if you don't want it to be available on the Atlas Site or Atlas Map.
* Assets marked as **file** can be attached to other assets in the Portal.
* Assets marked as **deleted** can not be attached to other assets in the portal.

If you want to remove an asset from the collection the appropriate thing to do is to simply mark it as **deleted** by changing it's document type through the portal.


## Modifying data

Modify Data in the Atlas Data Collection

In order to modify data in the Atlas Collection you use the Atlas Portal.  The portal allows you to upload files, rearrange them, and edit the associated tags for any asset within the system.

If you want to rearrange files you use the **File Explorer** page on the portal.
If you want to modify the metadata associated with an Atlas Collection asset you use the **AssetPage** in the portal.



## Adding Assets By Asset Type

The following table lists the preferred method (upload or create) for adding a data item into the atlas of drowned towns system.

|Document Type|System Name|How To Add|
|---|---|---|
|Missing|missing| do not add|
|File|file| upload via explorer |
|Dam|dams| create a new asset via AssetPage |
|Towns|towns| create a new asset via asset page |
|Photo|photo| upload an image via explorer |
|News|news| upload a file via explorer |
|Threedart|threedart | upload a file via explorer |
|Oral|oral| upload a file via explorer |
|Official|official| upload a file via explorer |
|Personal|personal| upload a file via explorer |
|Locale|locale| create a new asset via asset page |
|Birdseye|birdseye| upload a file via explorer |
|Aerial|aerial| To Be Defined |
|Maps|maps| to be defined |
|Narrative|narrative| create an asset and link to external page |
|Community|community| create an asset and link to external page |
|Deleted|deleted| used to mark assets and files for removal | 

## Creating Atlas Documents for the Web Site

The following document types are items that can be viewed directly on the Atlas Web Site:

|Document Type|System Name|Description|
|---|---|---|
|Dam|dams| Details and description about a Dam.
|Towns|towns| Details for a lost town.|
|Photo|photo| Details for a photo related to a town, dam, or other item. |
|News|news| A news article. |
|Threedart|threedart | A 3D artifact. |
|Oral|oral| A recording, such as an interview, related to a town or dam. |
|Official|official| An official document of record.|
|Personal|personal| Personal information related to a town or dam. |
|Birdseye|birdseye| A photograph in a birdseye style. |
|Aerial|aerial| A high resolution aerial photograph of satellite image. |
|Maps|maps| A high resolution map overlay onto the map.|
|Narrative|narrative| A detailed descriptive narrative created by a member of the AODT team. |
|Community|community| A story submitted by a member of the community at large prepared for display. |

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

Operators create community assets by creating wordpress pages from Community submitted stories.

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

When adding a new Locale in the system the Operator defines the **region**, **basin**, **project**, **place** names for that new locale within the system.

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
This is the initial default value for a recorded uploaded via the Explorer page.  It may be changed into another document type if an Operator wants that file to be visible via the Atlas Web Site.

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


