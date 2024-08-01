## Time Series basics

What types of assets can have time series data:

* global view - calculate from items visible?
* locale
* locale - region
* locale - basin
* locale - project - has no time varying data.
* place -generate from town assets.
* towns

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
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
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