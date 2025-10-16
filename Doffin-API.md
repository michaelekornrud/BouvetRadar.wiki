# Doffin - Public API

NOTE: You need to create an account and setup a subscription at "https://dof-notices-prod-api.developer.azure-api.net/" to be able to use their API's. 

Doffin has several different API's that can be used for various purposes. But the one we will focus on the most is the Public API. 

I the public API, you will find two endpoints, "download" and "search". We will mostly be using the search endpoint. 

## Public API - Search 
This API takes several request parameters that can alter the response. 
* numHitsPerPage - total number of results (hits) displayed on a single page (Max value 100)
  * We have found that this can be set to 1000
* page - the current page of results
* sortBy - PUBLICATION_DATE_DESC is default, ENUM description further down.
* searchString - the search text for filtering the dataset
* type - 


## ENUM - sortBY
* DEADLINE
* RELEVANCE
* PUBLICATION_DATE_ASC
* PUBLICATION_DATE_DESC (Default) 
* ESTIMATED_VALUE_ASC
* ESTIMATED_VALUE_DES

