Drowned Towns Operator Cookbook - instructions for Atlas Operators to perform common tasks

How to be a Drowned Towns System Operator:

Setting Up as an Operator

Operators are the people who manage, update, and modify the Atlas of Drowned Towns Systems.  They can add new material, edit site basics, adjust operating parameters and deploy the adjusted site content to the Internet for Users to access.

In order to act as an Operator a person has to have access to a small number of online systems.  All Operators should have accounts on the following platforms:

* Wordpress.com - for access to the wordpress pages.  Pages maintained on Wordpress include, Contact Messages, Blog Posts, Atlas User Web Site content pages and Narrative Descriptions written by AODT team members.
* Vercel.com - to be able to manage the deployed Web Site.
* Heroku.com - to be able to manage the deployed map pages.
* Amazon Web Services - to be able to adjust the S3 database, Gateway API, Lambda, and S3 bucket.
* Github - to have access to the source code and make changes to many of the main web pages you need to have an account on the github repository.
* MEC402 - to have direct access to the files uploaded into the system you have an account on MEC402.boisestate.edu 

Review the System Architecture document to see an explanation for what features each of these sites provides.

## Configuring your computer to support updating the Atlas User Web Site:

To make changes to Atlas Web Pages that are not changeable via Wordpress you need to modify the source code of the Web Site directly.  In order to make those changes you need to have the following:

Have your account setup on github for making changes to the source code.
Fetch the source code onto your computer.
Configure your github account with a Personal Access token to let you push updates into the source code.

It is recommended that one or two Operators are designated for the web site and that they set up their computers for modifying the web site and maintain the computer for updating the site.
After you make changes to the source you will need to push the changes to the repository in order to have them appear on the web site.

Changes made to the web site will automatically be deployed to the Vercel platform and appear on the web site after a short period of time.


## Deploying A Changed Web Page to the Atlas User Web Site:

After you have edited the content of web pages in the React Native source code you can deploy those changes to the Internet using the following steps:

* Add the pages for pushing by using %git add filename1 filename2 filename3.
* Commit the changes to be pushed using %git commit -m ‘Log message’
* Push the changes to the repository using: %git push

## How to check the Vercel site to see if an error has occurred in the deployment:

* Log in to Vercel.com to check the status.
* Click on the atlasreact deployment site.
* You will see a error message if the deployment failed.

## Edit Atlas User Web Site Pages:

To edit the Atlas User Web Site on non-wordpress pages you need to directly edit the page files in the Atlas Source Code. 
Make other basic changes to the “fixed” (non-WordPress) sections of the website (for example, to fix a text typo, replace an image, add a caption, etc.)

* Home page
* About page
* Directory page
* Galleries
* Archive page
* Blog page
* Learn more page
* Share Your Story page


## WordPress edits:

The wordpress site contains the following data that can be edited:
* Blog posts - edit via the wordpress blog tool.
* Interpretations - use the Pages tool to create interpretations.  Link Interpretations onto the site using the Portal.
* About page content.
* Learn more Page content.
* Contact Form
* Terms and Conditions - %to be added%

## Portal: How to use the Portal to Manage Your Data

## Asset management:

Upload a document
Add a data item and link to an asset.
Link asset to a data item

##Document Management:

## Upload a document.
## Move a document
## Delete a document
 - documents and assets can not be deleted at this time.

Archive a document:

## Add New Asset types:
This is a developer task and not an operator task.

## Add a New file type:
This is a developer task and not an operator task.  This can be converted into a supported Operator task.


## Add a new tag to an asset:

This is done via the portal asset page.  You can add new tags via the basic interface.

Add new tag to a DocType for all assets of that type:

Use the DocType editor page in the Portal.
%this needs to be added into the portal and the map code%

Map: How to change features on the Map

Map: Change timeslider (beginning and end)

Map: Geography outlines: add, delete, revise. For example, the Project outlines currently in the system were approximations, but we should be getting “official” Project shapefiles from the US Army Corps of Engineers to replace the current Project shapefiles

Map: Region / Basin / Project / Place: add, delete, and revise, with corresponding changes to the Information panel

Write up instructions on maps and aerial overlay creation.

## Add New Map Overlays:

This is a developer task and not an operator task.

Map overlays: how to add new types of overlays. Two examples:
Another website that we’d want to import, similar to native-land.ca. For example: https://disappearingwest.org/rivers/map/index.html 

## Add an e-mail to received submitted Story articles

If you want to change the e-mails that receive Story Submissions you need to do that in Wordpress.
* You log into wordpress.com
* Click on wpforms in the side bar.
* Click the 'Edit' link under the 'Share Your Story (ID #533)' form.
* Click on Settings on the left sidebar.
* Click on Notifications
* Then add or remove the e-mail addresses you want in the 'Send To Email Address' text box.
* Submit a story through the web site to confirm it is working.

## Change the e-mail address destination for the Contact page

If you want to change the e-mail addresses that receive the Contact submissions you need to do that in Wordpress.

* You log into wordpress.com
* Click on All Pages in the sidebar.
* Click on Contact to edit the contact form.
* Click on the Send button
* In the toolbar that appears click on the right icon to Select the entire form.
* Click on the Block button in the upper right to access the form settings.
* You should see a text entry labeled 'EMAIL ADDRESS TO SEND TO'.
* You may edit and enter multiple comma separated e-mail addresses.
* Test and confirm the change worked by submitting a contact request through the web site.

## Snapshot of form for editing e-mail address

![image](https://github.com/KolderTech/aodtdoc/assets/10590011/45372c86-0c05-495c-8bf4-ea0dce4918e3)



## Notes regarding Testing submissions and pages from wordpress

If you are logged into Wordpress it is best to test out the site from a different browser that you are not logged in to.
Being logged into Wordpress changes the behavior of some of the pages you work with.
Do you editing of Wordpress.com settings in a browser such as Firefox and test the changes in Safari or Chrome.


## Managing Web Site items

* Navigation header configuration
* Footer links and configration
  * Facebook
  * Instagram
  * contact


## Misc Notes

### Maps and Aerial image notes 

this material belongs in the Asset Data management document 

As of July 30th 2024 tilesets are not working properly.  They do not handle bounds properly.
So don't use them.

Raster files work correctly.
Raster files will check bounds against the visible map and hide from the overlay list if not overlapping the amp.
Maps and Aerials also are shown or disabled based on what Locale you choose.
So maps in the Pacific Northwest dissapear if you choose a different region.

Maps and Aerials are affected by the currently selected locale.

### Changing the Zoom speed for the users.

The operators can adjust the zooming speed for the web site.
This is done by editing the zoomspeed tag in the global settings document.

In the Sheets page on the portal search for type 'settings'.
Click on the record named 'global'.

This takes you to the settings page used to control configuration details.

Set the zoomspeed tag to the value that you want.

60 is a good value.  1 is the fastest.  760 would be very slow.

Remember to hit save.

### Caption Editing

Any artifact can have a caption
If the caption is less than 320 characters it will be shown beneath an image.
If it is more than 320 characters it will be shown to the right of an image.
320 characters is approximately 53 to 64 words.
It is recommended that captions not be longer than 125 words in length.


