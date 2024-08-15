
The instructions for Atlas System Operators on how to manage the Atlas Collection, Frontend and Backend tools.

* [[Quick Start]] - if you just want to get started adding and managing items in the Collection go here.
* [[Where Is What]] - specify the location of all important components.
* [[Atlas HowTo Add Data]] - how to create and manage data in the Atlas Collection.
* [[Supported File Types]] - the list of File Types that can be viewed directly on the Atlas Web Site.
* [[Data Collection Schema]] - the defined organizational scheme for all data records in the Atlas 

### Additional Operator Manuals 
* [[Atlas Portal Data Management Cookbook]]
* [[Atlas Operator Cookbook]]
* [[Atlas HOWTO document]]


## The Atlas backend consists of the following major components:
* An AWS database that keeps all Atlas collection meta data.
* An online file storage system at Boise State that hosts all Atlas Collection data.
* An online Heroku site that hosts the explorable map.
* An online Vercel site that hosts the Web Site.
* An online Wordpress site that hosts forms and data for sharing on the Atlas Web Site.
* An AWS lambda collection for executing needed data sharing from the database to the Web and Map.
* An AWS API gateway for access to data over the Web.
* An AWS S3 bucket that hosts the Atlas Portal pages.
* A collection of github repositories for:
  * Map source code.
  * Web site source code.
  * Portal source code.
  * This documentation.

