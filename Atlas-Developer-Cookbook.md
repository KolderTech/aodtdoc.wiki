## Time Series basics

What types of assets can have time series data:

* locale
* locale - region
* locale - basin
* locale - project - has no time varying data.
* towns

## How to work with time varying data.

To add time varying data to a locale or a town you do these steps:

* create an excel spreadsheet with the needed data for a locale or a town
* upload the spreadsheet into the Atlas - a good location is the timefiles directory.
* Go to the locale or town you want to create time varying data for on the **Asset Page**
* Use the **Attach** panel to attach the uploaded file to the **localedata** tag.
* Save the asset
* Click on the **Generate Time Series** button and wait for the data to be generated.
* The page will reload on success.
* click on Time Data to look at the generate time data.  You can edit time data here as well.
* Done


### properly formatted excel sheet

A time file excel sheet consists of a header row and a series of columns.  One column for each year.
This is an example sheet for a town

|year | population | men | women | children | owners | tenants | homevalue | rent | vocation | birthplace |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|1952 | 228 | 88 | 99 | 28 | 10 | 110 | 25000.00 | 100.0 | lumberjack, storekeeper, housewife, farmer, clerk | OR, WA, CA, ID, TX |

This is an example sheet for a locale - region, or basin - projects don't have time varying data.

|year | population | urban | rural|
| -- | -- | -- | -- |
|1952 | 228 | 125 | 87|

You must include the header row and it needs the appropriate names.
Names should be lower case.


### needed column headers by type

##### region

|year | population | urban | rural|
| -- | -- | -- | -- |
|1952 | 228 | 125 | 87|

##### basin

|year | population | urban | rural|
| -- | -- | -- | -- |
|1952 | 228 | 125 | 65 |


##### place

|year | population | men | women | children | owners | tenants | homevalue | rent | vocation | birthplace |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|1952 | 228 | 88 | 99 | 28 | 10 | 110 | 25000.00 | 100.0 | lumberjack, storekeeper, housewife, farmer, clerk | OR, WA, CA, ID, TX |

### Format for all types
| Name | Type | Description |
| --- | --- | --- |
| year | integer | the year of the data |
| population | integer | the population of the locale |
| men | integer | the population of men in the locale |
| women | integer | the population of women in the locale |
| children | integer | the number of children in the locale | 
| owners | integer | the number who own homes |
| tenants | integer | the number who rent |
| homevalue | float | the average property value in USD|
| rent | float | the average rental price in USD | 
| vocation | string | a comma separated list of the top five vocations |
| birthplace | string | a comma separated list of the top five birthplaces | 



## Notes

In react on all pages that pull from wordpress be certain to make everything dynamic and nothing static.

Add these variables to anything that uses fetch:

`export const dynamic = 'force-dynamic';
export const fetchCache = 'only-no-store';
`