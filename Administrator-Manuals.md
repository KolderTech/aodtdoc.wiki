## Quick Start Guide

* [[Quick Start]] - if you just want to get started adding and managing items in the Collection go here.
* [[Video Tutorials]] - visit this page to walk through Video Tutorials on how to use the Administrator's Portal.

## Administrator Training

* [[Administrators Introduction to Atlas System|Administrators-Introduction-to-Atlas-System]] - Comprehensive introduction for new administrators covering what the Atlas is, how to use the management tools, and how the system is implemented
* [[Administrator Training|Administrator-Training]] - Essential training tasks and procedures for new administrators
* [[Atlas Administrator Training Curriculum|Atlas-Administrator-Training-Curriculum]] - Structured learning blocks and comprehensive training program
* [[Atlas Portal Administrator Task List|Atlas-Portal-Administrator-Task-List]] - Complete checklist of all portal operations administrators need to master

## Introduction

The **Atlas of Drowned Towns System** is a set of web sites, servers, services, and databases that together provide support for the [Atlas of Drowned Towns Project](https://www.drownedtowns.com/about)
led by Dr. Bob H. Reinhardt Associate Professor of History and Project Director at Boise State University.

The Atlas of Drowned Towns System provides access to the **Atlas of Drowned Towns Collection**.  The Atlas of Drowned Towns Collection is a collection of files, document and metadata that provides a curated collection of information about historical Drowned Towns throughout the United States.

## Atlas of Drowned Towns Collection

The Atlas of Drowned Towns collection consists of a administrator curated collection of files and meta data that together forms a unique historical archive of vital and historically rich material about drowned towns throughout the United States.

Detailed explanations of the Atlas of Drowned Towns Collection can be find in it's documentation pages.


## Atlas Users

Atlas System Users are classified into three different groups:

* **Users** are general users who simply want to use the web site and map to explore the Atlas collection.
* **Administrators** are trained team members who want to manage the data contained within the Atlas collection.
* **Developers** are software engineers who want to modify and update the code in the system itself.


Atlas Administrators are responsible for managing the Atlas Data Collection and Managing the various active Atlas System Components.
The Atlas System 

The Atlas of Drowned Towns System is divided into two major components.  A set of **Frontend** tools that Users and Administrators interact with and a collection of **Backend** tools and services that Administrators and Developers interact with. 

### Frontend Tools

The Atlas provides the following major tools for interacting with and managing the **Atlas of Drowned Towns Collection**

* An [Atlas  Web Site](https://www.drownedtowns.com) for the general public that gives
 users access to the Atlas of Drowned Towns Collection.
* An [Atlas Map](https://map.drownedtowns.com/map2) that allows users to explore and discover the **Atlas of Drowned Towns Collection** using an interactive map.
* An [Atlas Collection Portal](http://dev-atlas-portal.s3-website-us-west-2.amazonaws.com/pages/home) that allows **Atlas Administrators** to manage the data that makes up the **Atlas of Drowned Towns Collection**.


### Backend Components

The Atlas System backend runs on the following components:

* Wordpress.com - used for posting stories and various narratives to show on the Atlas Site and Atlas map.
* Vercel.com - hosts the Atlas Web Site.
* Heroku.com - hosts the Atlas Online Map.
* Mec402.boisestate.edu - web server that hosts the Atlas Collection files.
* AWS Lambdas - Amazon web services for accessing Atlas collection metadata.
* AWS MySQL - Amazon Web Services sql database that holds all Atlas Collection Metadata.
* AWS API Gateway - REST based API for retrieving metadata for display on map or web site.
* AWS S3 Portal Bucket - holds the Atlas Portal Angular system.
* Github - holds the source code for all Atlas components and this documentation.
  * Map source code.
  * Web site source code.
  * Portal source code.
  * This documentation.


## Atlas Data Collection Manuals

The following manuals focus on how to administer the Atlas Data Collection

* [[Atlas Portal Manual]] - An explanation of the organization of the Atlas Portal and how to use it.
* [[Atlas Collection Data Structure]] - how is the collection organized in the system.
* [[Atlas HowTo Add Data]] - how to create and manage data in the Atlas Collection.
* [[Atlas Portal Data Management Cookbook]] specific instructions for working with every document type.
* [[Data Collection Schema]] - the defined organizational schema for all data records in the Atlas Collection.
* [[Supported File Types]] - the list of supported File Types that can be viewed directly on the Atlas Web Site.

## Other Administrator Manuals

Additional Manuals for Administrators

* [[Where Is What]] - specify the location of all important components.
* [[Administrator Training]] - actions that a new Administrator should know how to do.
* Atlas Web Site Configuration 
* Atlas Map Configuration
* [[Atlas Administrator Cookbook]]
* [[Atlas HOWTO document]]
* Wordpress Manual
* Backend Hosting Manuals
  * Necessary Administrative Tasks
  * Accounts needed for system maintenance.
  * Vercel.com - hosts the Atlas Web Site.
  * Heroku.com - hosts the Atlas Online Map.
  * Mec402.boisestate.edu - web server that hosts the Atlas Collection files.
  * AWS Lambdas - Amazon web services for accessing Atlas collection metadata.
  * AWS MySQL - Amazon Web Services sql database that holds all Atlas Collection Metadata.
  * AWS API Gateway - REST based API for retrieving metadata for display on map or web site.
  * AWS S3 Portal Bucket - holds the Atlas Portal Angular system.
  * Github - holds the source code for all Atlas components and this documentation.
    * Map source code.
    * Web site source code.
    * Portal source code.
    * This documentation.


