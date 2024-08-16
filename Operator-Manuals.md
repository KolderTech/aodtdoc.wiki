## Quick Start Guide

* [[Quick Start]] - if you just want to get started adding and managing items in the Collection go here.

## Introduction

The **Atlas of Drowned Towns System** is a set of web sites, servers, services, and databases that together provide support for the [Atlas of Drowned Towns Project](https://www.drownedtowns.com/about)
led by Dr. Bob H. Reinhardt Associate Professor of History and Project Director at Boise State University.

The Atlas of Drowned Towns System provides access to the **Atlas of Drowned Towns Collection**.  The Atlas of Drowned Towns Collection is a collection of files, document and metadata that provides a curated collection of information about historical Drowned Towns throughout the United States.

## Atlas of Drowned Towns Collection

The Atlas of Drowned Towns collection consists of a operator curated collection of files and meta data that together forms a unique historical archive of vital and historically rich material about drowned towns throughout the United States.

Detailed explanations of the Atlas of Drowned Towns Collection can be find in it's documentation pages.

## Atlas Major Tools

The Atlas provides the following major tools for interacting with and managing the **Atlas of Drowned Towns Collection**

* An [Atlas  Web Site](https://www.drownedtowns.com) for the general public that gives
 users access to the Atlas of Drowned Towns Collection.
* An [Atlas Map](https://map.drownedtowns.com/map2) that allows users to explore and discover the **Atlas of Drowned Towns Collection** using an interactive map.
* An [Atlas Collection Portal](http://atlas-portal.s3-website-us-west-2.amazonaws.com/pages/home) that allows **Atlas Operators** to manage the data that makes up the **Atlas of Drowned Towns Collection**.

## Atlas Users

Atlas System Users are classified into three different groups:

* **Users** are general users who simply want to use the web site and map to explore the Atlas collection.
* **Operators** are trained team members who want to manage the data contained within the Atlas collection.
* **Developers** are software engineers who want to modify and update the code in the system itself.


Atlas Operators are responsible for managing the Atlas Data Collection and Managing the various active Atlas System Components.
The Atlas System 

## Data Collection Manuals

* [[Atlas Portal Data Management Cookbook]]
* [[Atlas HowTo Add Data]] - how to create and manage data in the Atlas Collection.
* [[Supported File Types]] - the list of File Types that can be viewed directly on the Atlas Web Site.
* [[Data Collection Schema]] - the defined organizational scheme for all data records in the Atlas 

## Other Operator Manuals
The instructions for Atlas System Operators on how to manage the Atlas Collection, Frontend and Backend tools.

* [[Where Is What]] - specify the location of all important components.
* [[Atlas Operator Cookbook]]
* [[Atlas HOWTO document]]


## System Architecture 

The Atlas backend consists of the following major components:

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

