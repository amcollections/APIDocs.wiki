# The Empty Search
The most basic form of the search API is the empty search, which doesn’t specify any query but simply returns all records:

http://api.aucklandmuseum.com/search/collectionsonline/_search  

http://api.aucklandmuseum.com/search/cenotaph/_search

For each of these we specify which index we are searching over:

`search/{index}/_search`

```collectionsonline``` index to perform searches over all Collections data.  
```cenotaph``` index to perform searches over just Cenotaph data.

By default, a search will return the top 10 results.



# Search a keyword

Next, let’s try searching for employees who have “Smith” in their last name. To do this, we’ll use a lightweight search method that is easy to use. This method is often referred to as a query-string search, since we pass the search as a URL query-string parameter.  
We use the same _search endpoint in the path, and we add the query itself in the ```q=``` parameter. 

`http://api.aucklandmuseum.com/search/collectionsonline/_search?q=cat`

#what other fields can be searched in this simple way?

`http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_description:dog`
`http://api.aucklandmuseum.com/search/collectionsonline/_search?q=culturalOrigin:samoan`


|field|usage|example|
|---|---|---|
|`dc_contributor`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_contributor:Robin Morrison| 
|`dc_date`| Searches the Text date fields - for complex date searches see below |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_date:1985|
|`dc_description`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_description:dog| 
|`dc_identifier`| If you know the museums identification number for the object |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_identifier:2008.30.1|
|`dc_format`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_format:film|
|`dc_place`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_place:auckland|
|`dc_title`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=dc_title:ice axe|
|`department`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=department:Botany|
|`culturalOrigin`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=culturalOrigin:samoan|
|`documentType`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=documentType:serial| 
|`gender`| Used in Person dataset and Natural Science Specimens |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=gender:male|
|`geoSubject`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=geoSubject:Hawke's Bay|
|`kindOfSpecimen`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=kindOfSpecimen:bones|
|`localityDescription`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=localityDescription:browns bay|
|`notes`| Free text additional notes |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=notes:Auckland|
|`subjectCategory`| Used in the History Collection |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectCategory:war|
|`subjectStatus`| Library Of Congress Subject Headings used in Documentary Heritage Collections  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=subjectStatus:Sheep|
|`collection`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=collection:Melanesian Mission|
|`content`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=content:|
|`language`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=language:samoan|
|`keyword`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=keyword:Auckland|
|`responsibility`|  |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=responsibility:edmund hillary|
|`copyright`| |http://api.aucklandmuseum.com/search/collectionsonline/_search?q=copyright:CC BY|


# How to find a record if you know the ID.

We simply execute an HTTP GET request and specify the address of the record — the collections area, object or library sub-collection, and the ID of the record. Using those three pieces of information, we can return the original JSON document:

```	humanhistory/object/{ID}  
	naturalsciences/object/{ID}  
	library/photography/{ID}  
	library/manuscriptsandarchives/{ID}  
	library/paintinganddrawings/{ID}  
	library/catalogq40/{ID}  
	library/ephemera/{ID} 
```

#Full text search over a single field
Lets try searching just the free text field "dc_description" for references to the Victoria Cross. 

```
{
    "query" : {
        "match" : {
            "dc_description" : "Victoria Cross"
        }
    }
}
```

# Complex searches

Query-string search is handy for ad hoc searches, but it has limitations. We can use the Elasticsearch Domain-specific language (DSL) to build much more complicated, robust queries.

`http://api.aucklandmuseum.com/search/collectionsonline/_search `

```
	{  
	    "query" : {  
	        "bool": {  
	            "must": {  
	                "match" : {  
	                    "firstName" : "Edmund"   
	                }  
	            },  
	            "filter": {  
	                "range" : {  
	                    "_score" : { "gt" : 8 }   
	                }  
	            }  
	        }  
	    }  
	}  
```





If you have a list of known records.

http://api.aucklandmuseum.com/search/collectionsonline/_search

```
{
    "query" :{
        "ids": {
            "values": [
                "http://api.aucklandmuseum.com/id/humanhistory/object/65211",
                "http://api.aucklandmuseum.com/id/humanhistory/object/657199"
        ]
        }
    }
}
```

Matching Fields 

```
{
  "query": {
    "bool": {
      "should": [
        { "match": { "am_documentNotes":  "Vol1" }},
        { "match": { "am_embarkationBody.rdf_value": "6th*"   }}
      ]
    }
  }
}
```

```
{
    "query" : {
        "bool": {
            "must": {
                "match" : {
                    "firstName" : "Edmund" 
                }
            }
        }
    }
}
```

# Faceted Search
Elasticsearch has functionality called aggregations, which allow you to generate sophisticated analytics over the data.
Agrregations can be run over all the available fields. We are setting the `size`to zero. We don’t care about the search results themselves and returning zero hits speeds up the query.

```
{
  "size":0, 
  "aggs": {
    "Format": {
      "terms": { "field": "dc_format" }
    }
  }
}
```
Or the most common surname:

```
{
   "size":0,  
   "aggs": {
    "FamilyName": {
      "terms": { "field": "familyName" }
    }
  }
}
```

#Complex Facets
```
{
   "size" : 0,
   "aggs": {
      "sales": {
         "date_histogram": {
            "field": "lastModifiedOn",
            "interval": "day", 
            "format": "yyyy-MM-dd" 
         }
      }
   }
}
```


#Searching for date range

#Facets over a Date Field

```
{
  "size" : 0,
  "aggs": {
    "accession date": { 
      "nested": {
        "path": "period"
      },
      "aggs": {
        "by_month": {
          "date_histogram": { 
            "field":    "period.accession.end",
            "interval": "month",
            "format":   "yyyy-MM"
          }	
        }
      }
   }
}
}
```

#Geographical Bounding Box Search

The ```geo_distance``` filter draws a circle around the specified location and finds all documents that have a geo-point within that circle:

```
{
  "query": {
    "filtered": {
      "filter": {
        "geo_distance": {
          "distance": "100km", 
          "geopos": { 
            "lat":  36.5,
            "lon": 175
          }
        }
      }
    }
  }
}
```




#Wildcard Search

#Errors
200	search results found  
400	bad request  
404	not found  

#Pagination
  
By default, a search will only return the top 10 results, you can use ```size``` and ```from``` to change how many results you can view.   
Beware of paging too deep or requesting too many results at once. Results are sorted before being returned and large requests may results in a timeout error.


#Nested Queries





