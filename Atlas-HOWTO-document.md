# HOWTO For the Atlas Of Drowned Towns


## Where is this document kept:
*https://github.com/KolderTech/aodtdoc/wiki/Atlas-HOWTO-document/

## How to access system components:

###Visit the following links to access the existing System components.
* Web Site: https://atlas-drowned-towns.vercel.app/
* Map page: https://drownedtowns.herokuapp.com/map2/
* Web Portal: https://drownedtowns.herokuapp.com/map2/
* Wordpress Site: https://wordpress.com/pages/drownedtowns.dev
* Wordpress Public View: https://drownedtowns.dev/
* Source code for Portal: https://github.com/KolderTech/atlas-portal
* Source code for Web Site: https://github.com/KolderTech/atlasreact
* Source code for Map: https://github.com/KolderTech/atlas

## These URLs will become the following after full deployment:

* Web Site: https://www.drownedtowns.com
* Map page: https://map.drownedtowns.com
* Web Portal: https://portal.drownedtowns.com
* Wordpress Site: https://wordpress.com/pages/drownedtowns.dev
* Wordpress Public View: https://drownedtowns.dev/
* Source code for Portal: https://github.com/KolderTech/atlas-portal
* Source code for Web Site: https://github.com/KolderTech/atlasreact
* Source code for Map: https://github.com/KolderTech/atlas

## Online Services Used:

The project utilizes accounts on a few different systems.  The following online services are utilized.

* Vercel: web site
* Heroku: map site
* AWS: database, APIs, and Lambdas.
* Wordpress: Drowned Town Team pages made to show on the site.
* WPForms: simple contact form for the submission page.
* Github: the source code for all parts of the project.
* Mailchip: manages the drowned towns e-mail subscription list.

Login and credentials for these sites will be provided under secure cover.
It would be unsafe to include them in this document in plaintext.

## What is an Administrator?

An administrator is a person who is a member of the Drowned Towns team at Boise State.  They add and manage data and assets into the Atlas System.  They create new Narratives, edit Community Stories, and prepare Community artifact content for presentation on the Atlas Web site.  They use the Atlas Portal to manage data, the Wordpress web site to review forms and create new content and prepare narratives. They also edit the content of web pages to make adjustments in language and text when necessary.  Administrators are not considered web developers.  Some administrators also manage the Drowned Towns mailing list through mailchimp.

## What is a User?

A user is simply someone who uses the Atlas web site.  Users do not use the web portal.  They browse data on the web site, download data, and submit stories and potential artifacts through the Share Your Story page.  Users may also join the Drown Town mailing list through the home page link on the web site.  User's are not Administrators or Developers.

## What is a Developer?

A developer is someone who modifies the code of the Atlas system.  They are able to edit web code, the web portal, and create wordpress templates and other content.  They manage web site deployments, github check in and checkout.  They may also add entirely new features to the Atlas System.  It is not expected that members of the Drowned Towns team would have the core technical expertise to be Developers.  OIT and Research Computing staff at Boise State would have the necessary skill sets.  Although it is unlikely any single developer would have training in all components that comprise the Atlas system.  Developers are expected to have all the skills of Administrators and Users and should comfortably be able to use the Portal and Web site.

## What is an Asset?

The central data component of the atlas of drowned towns system is an Asset.  It is used to manage the data and information that the user can access on the Atlas of Drowned Towns Web Site. 
Administrators manage the information accessible on the web site by managing digital Assets within the Atlas Web Portal.
For an Asset to be properly shown on the web site it needs to have a longitude and latitude value entered into the portal.  Not having such information will result in the asset being displayed at longitude:0,latittude:0.
For more explanation and instructions on Assets and the Portal system please read the Atlas of Drowned Towns Portal User Manual at: [Portal User Instruction](https://docs.google.com/document/d/1RssmgCOS2VoAjt8GKdNgH3AZhpVzy0mNus353BSNNjE/edit?usp=sharing)

## Basic Asset Management Controls - brief

How to add  a new asset to the system?
New assets are added using the Add button on the Assetpage in the Portal.
How to delete an asset from the system?
Assets are not deleted from the system.  They are marked as deleted by changing their document type to deleted on the Assetpage in the Portal.

## How do I add content to the system?
Content is added to the system in two ways:
Digital files can be uploaded into the system via the uploader and managed using the Explorer in the portal.  This creates an asset associated with the uploaded file.
Assets may be associated with files and URLs creating Asset items that are linked to and represent complex digital content for display on the Atlas web site.
What data is associated with an Asset is controlled by the doctype of the asset.  Some example doctype objects being: photo, oral, news, personal, file, and locale.

## How do I control what appears on the Web Site?
You control what appears on the web site by creating assets in the digital Portal, setting the appropriate doctype, and adding the required information into the Portal as tags on the assetpage on the Portal.

## How do I manage Community Stories, Community Artifacts and Narratives

Community stories, artifacts, and narratives are managed through the web portal.
A Community Artifact is made by simply marking the display checkbox for an asset in the portal.  Any asset may be marked as a community artifact.
A Community story is made by setting the doctype of an asset to community.  The associated URL will be shown on the Atlas web site as a community story in the Share Your Stories page.
A narrative is created by setting the doctype of an asset to narrative and setting the URI for the asset to point to the content you want to display on the web site.
The Atlas Wordpress site is used to create Narrative and community story content to be displayed on the web site.  The URL from a Wordpress page is added to an asset for that content to become visible on the web site.

## What is a ‘Locale’ in the system?

A locale is a place on the map that represents somewhere that other assets can be associated with.  Locale's are grouped into four different categories: regions, basins, projects, and places.  Locale assets can have kml and shape files associated with them and these geometry files will be selected on the web site when a locale is selected through the map navbar.  Administrator's associate Assets with locales to organize the display of data on the web site and aid User's in exploring historical town data.

## How do I manage Locale’s and Locale data?

You create a locale just like any other asset.  It is important to set the Region,Basin tags to appropriate values for the locale so that it appears in the appropriate map navbar drop down menu.  Towns are automatically added to the place menu.
You add the kml or shape file to a locale to get the geography to be displayed for the locale.  You can upload the kml file and shape file using the Upload page.
Locales without geography files are still present on the web site but no geography outline will be displayed when selected.



## How do I download content from the Portal or Web site?

Cut and paste the web link associated with the data item into a web browser toolbar.   You can download any piece of content within the system by using the URL for that item.

## Common Administrator Tasks

This section explains how administrators can perform regular website and portal tasks.

## What web pages use wordpress links?

* About
* Learn More
* Blog
* Terms and Conditions
* Privacy

## How to edit wordpress pages for the above web site pages?

* First log onto https://wordpress.com/pages/drownedtowns.dev
* Click on the Pages control in the side bar and then:
* About: -About page
*Privacy: Privacy Policy page
* Terms and Conditions: Terms Of Service page
* Blog: Blog page for the overview page, Posts for individual posts.
* Learn More: There is a page called ‘Untitled’ this is the Learn More page.

## How to add a Blog Posting?

* Log into the Wordpress site
* Go to the Post section.
* Click on Add New Post and create a new post.
* Be certain to mark it as ‘blog’ in the Categories section in the panel on the left.
* Save it and it should show up promptly in the Blog section of the web site.

## How to make typo and text fixes on the non-wordpress site?

* Changes to items on the non wordpress site require direct editing of the pages in the github repo.  Training will be held to show Administrator's how to do this.
* Basic changes to text and inserting static images is easily trainable for students to do but the web site is more complicated now and advanced changes require more training.
* The following actions are achievable by Drowned Town staff:
* Edit typos, alter and rearrange text, insert images, add captions.
* Change basic HTML objects.

## How to Push New Version of the Website to the Internet
Changes in github to web site pages are automatically pushed to the main drownedtowns web site as soon as changes are committed.  The system uses Github’s Continuous Integration feature to do this.

## Howto Administrator Portal Features

Portal: Add, delete, move, archive, revise, etc. assets

## Howto Administrator Map features

## The following are actions Administrators can take for the Map

## How to add,delete and revise geography outlines?

Administrators need only replace the shapefile referenced in the Locale asset to replace it.
New shapefiles or KML files may be uploaded into the system and Locale points to the new file by selecting the new file in the Add File button in the portal.  The old file can remain in the system and be reused if desired.

## How to add new Region, Basin, Project, or Place?

To add a new Region, Basin, or Project simply add a new Locale Asset and give the name you want.
Be certain to fill in the Region tag for a Region, for a Basin you should fill in the correct Region and Basin tags.  For a Project you should fill in Region and Basin where appropriate if there is none use * as a wildcard.
For Place - every new town is automatically added to the Place list.


## How to add new aerial photographs?
Upload an aerial png file and its WLD file in the correct coordinate system.  You may need to use a tool like GQIS to generate the correct coordinate system.  Tiff files will not work.  
Create a new asset and link the png and wld files to it in the portal.
Set its doctype to be aerial and set an appropriate year.
It should now appear on the map.

## How to add new historical maps to the system?

Upload a historical png file and its WLD file in the correct coordinate system.  You may need to use a tool like GQIS to generate the correct coordinate system.  Tiff files will not work.  
Create a new asset and link the png and wld files to it in the portal.
Set its doctype to be maps and set an appropriate year.
It should now appear on the map.


## Advanced Operational Items

The following items are not changeable by the Administrators at this time.  They would need to be done by Developers.  However, explanation is given for how the code can be modified in order for these to become administrator items.

## How to add a new asset type?

This requires changing code in the portal, AWS Lambdas, and the web site code.  This must be done by a developer at this time.
However this can be moved into a common settings file stored in the database that an Administrator could make modifications to.

## How to add a new file type?

File type handling is detected by code in the web site.
A new file type can only be added if the web browser is capable of dealing with the data or if that data can be transformed into a file the browser can handle.
The best solution is to introduce a lambda that dynamically takes one file format an converts it into another.  This will most likely always require a minimal amount of coding.
Adding all existing file types recognized by the browser is a matter of moving the test function into a single testing file.

## How to revise tags used in the tombstones?

Simply use the portal to add the tag to the asset.
The tombstone code can be modified to display all tags associated with an asset.
Then Administrators can add all the tags they want through the portal.

## How to add new doctypes and new required tags

This is doable by creating a simple doctype table and required tags list in the SQL database.
After that a modification to the asset code, 2 days of code, would make it so anyone can add a new doctype and set of required tags.

## How to change timeslider?
The values for the endpoints would need to be moved into a common settings file.
Then administrators could just change the settings file.


## How to add more map overlays?

The system can be refactored to minimize the work needed to make these types of adjustments.
If the endpoints for Map overlays. 

Another website that we’d want to import, similar to native-land.ca. For example: https://disappearingwest.org/rivers/map/index.html 

The settings for these can be defined in a configuration file that is accessible via administrators.

The following might require a tile server to integrate.
Time-sensitive georectified/located data, similar to the aerial photographs and historical maps. For instance, species range and distribution from USGS: https://www.usgs.gov/programs/gap-analysis-project/science/species-data-overview 

Training materials can be prepared to show in more detail how to add these features and the code can be refactored such that the changes only need to be done in a single location.



How to add new material into the Navigation and Information panes?
Adjusting the navigation and information pane is something a developer should really do.
However, it could be a Boise State OIT or research computing developer.