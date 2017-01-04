# How to find a record if you know the ID.

We simply execute an HTTP GET request and specify the address of the record — the collections area, object or library sub-collection, and the ID of the record. Using those three pieces of information, we can return the original JSON document:

	humanhistory/object/{ID}  
	naturalsciences/object/{ID}  
	library/photography/{ID}  
	library/manuscriptsandarchives/{ID}  
	library/paintinganddrawings/{ID}  
	library/catalogq40/{ID}  
	library/ephemera/{ID} 

# Simple Search
Show everything - We will search for all records, with this request:

`search/{index}/_search`

Collectionsonline index to perform searches over all Collections data.  
Cenotaph index to perform searches over just Cenotaph data.

By default, a search will return the top 10 results.

http://api.aucklandmuseum.com/search/collectionsonline/_search  

http://api.aucklandmuseum.com/search/cenotaph/_search

# Search a keyword

Next, let’s try searching for employees who have “Smith” in their last name. To do this, we’ll use a lightweight search method that is easy to use. This method is often referred to as a query-string search, since we pass the search as a URL query-string parameter
We use the same _search endpoint in the path, and we add the query itself in the q= parameter. 

`http://api.aucklandmuseum.com/search/collectionsonline/_search?q=cat`

# Complex searches

Query-string search is handy for ad hoc searches, but it has limitations. We can use the Elasticsearch Domain-specific language (DSL) to build much more complicated, robust queries.

`http://api.aucklandmuseum.com/search/collectionsonline/_search `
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






If you have a list of known records.

http://api.aucklandmuseum.com/search/collectionsonline/_search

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


Matching Fields 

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