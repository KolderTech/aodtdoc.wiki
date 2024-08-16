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
