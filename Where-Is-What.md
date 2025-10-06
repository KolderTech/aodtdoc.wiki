
This section explains where everything is located within the Atlas of Drowned Towns System:

### Atlas System Architecture

The following diagram gives a detailed presentation of how all the different servers in the Atlas System work together.

![AtlasDevDiagram](https://github.com/KolderTech/aodtdoc/assets/134355583/882f9502-a2b1-4bd7-8ee3-0e6f93536ff8)


### Atlas System Online Servers

The Atlas System consists of a collection of various servers that provide the full functionality of the Atlas System and allow for the viewing, sharing, and management of the Atlas of Drowned Towns data collection.  These servers are defined below.

<dl>
<dt> Heroku for map</dt>
<dd>The Map web site is hosted on the Heroku web app hosting service</dd>
<dt> Vercel for web site.</dt>
<dd>The Atlas User Web Site is hosted on the Vercel App hosting service</dd>
<dt> github for source code:</dt>
<dd>All atlas source code is hosted on the Github online hosting service</dd>
 * map repository.
 * web site repository
 * portal repository
 * documentation wiki
<dt> AWS</dt> for Relational database
<dd>The Atlas Collection meta data is hosted on Amazon Web services</dd>
<dt> MEC402 BSU</dt> for file storage
<dd>The Atlas Collection files are hosted on the BSU VM Mec402.boisestate.edu</dd>
<dt> AWS API Gateway</dt> for data access.
<dd>The Atlas API for data collection access is hosted on an AWS API gateway</dd>
<dt> AWS Python Lambdas</dt> for full dynamic data access.
<dd>The Atlas data collection access is implemented using AWS Lambdas</dd>
<dt> AWS S3</dt> for hosting the Atlas Web Portal
<dd>The Atlas Administrator's portal is made available via an AWS S3 bucket</dd>
<dt> Wordpress.com</dt>
<dd> Atlas forms, narratives and stories are managed through Wordpress.</dd>
</dl>

### Atlas System needed maintenance accounts

At least one Administrator and all developers will need accounts on the following services:

* AWS
* MEC402
* Vercel
* Heroku
* wordpress.com
* github


