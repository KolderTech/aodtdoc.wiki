## Welcome To The Atlas Of Drowned Towns Documentation wiki!

The Atlas of Drowned Towns System is a set of web sites, servers, services, and databases that together provide support for the Atlas of Drowned Towns Project led by Dr. Bob H. Reinhardt Associate Professor of History and Project Director at Boise State University.

## The Atlas frontend consists of the following major components:
* An Atlas of Drowned Towns Web Site for the general public that gives users access to the Atlas of Drowned Towns Collection.
* An Atlas of Drowned Towns interactive map that allows users to explore and discover the Atlas of Drowned Towns Collection.
* An Atlas of Drowned Towns Data management portal that allows Atlas Operators to manage the data that makes up the Atlas of Drowned Towns Collection.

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


## Atlas System Users are classified into three different groups:

* **Users** are general users who simply want to use the web site and map to explore the Atlas collection.
* **Operators** are trained team members who want to manage the data contained within the Atlas collection.
* **Developers** are software engineers who want to modify and update the code in the system itself.

## Documentation is provided specifically for members of each of these groups.

### Operator Manuals

The instructions for Atlas System Operators on how to manage the Atlas Collection, Frontend and Backend tools.

* [[Where Is What]] - specify the location of all important components.
* [[Atlas HowTo Add Data]] - how to create and manage data in the Atlas Collection.
* [[Supported File Types]] - the list of File Types that can be viewed directly on the Atlas Web Site.
* [[Data Collection Schema]] - the defined organizational scheme for all data records in the Atlas 
* [[Atlas Web and Map Configuration]] - web site and map configuration instructions for the operator.
* [[Atlas Portal Manual]] how to manage the data collection through the Operator Portal
* [[Atlas Wordpress Manual]] - instructions on how to create content and manage data in the Wordpress site.

### Additional Operator Manuals 
* [[Atlas Portal Data Management Cookbook]]
* [[Atlas Operator Cookbook]]
* [[Atlas HOWTO document]]

### User Manuals

The instructions to general users on how to use the Atlas Web Site and Atlas Explorable Map.

* [[Atlas Web Site User Manual]]
* [[Atlas Map User Manual]]

### Developer Manuals

The instructions to software developers explaining the Atlas System Architecture, how to add and modify system software, and the API and REST endpoints for accessing data within the system.

* [[BSU Servers]] explained
* Atlas System Architecture explained
* Atlas Static Architecture explained
* How do I change and deploy code on the Web Site pages.
* How do I change and deploy code on the Map pages.
* How do I change and deploy code on the Portal pages.
* How do I manage the pages in the Wordpress system.
* How do I add a Wordpress page using fetch into the map and web.
* How do I manage the domain names
* Data model documentation.
* AWS API explained.
* Account and password documentation.

### Refine and improved these developer document organizations.

* Vercel system management
* Heroku system management.
* Dynamic forced fetch for all fetch calls.
* source code class hierarchy diagrams.
* [[Atlas Developer Cookbook]]

