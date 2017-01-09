#Setting up Postman with Auckland Museum API

 1. Download and open [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop) 
 ![Body Text](https://github.com/amcollections/APIDocs/blob/master/Postman Basic.JPG)

 2. In the main screen change the dropdown from `GET` to `POST`
![Body Text](https://github.com/amcollections/APIDocs/blob/master/WithAM.JPG)

 3. Set the Request URL to `http://api.aucklandmuseum.com/search/collectionsonline/_search`
 4. Select the `Headers` tab - In the `Key` column add `Content-Type` - In the `value` add `application/json`
 5. Select the `Body` tab - set the Body as `raw` and select `JSON(application/json)` from the drop down.
 6. You can copy and paste the POST queries from the API documentation into the text box on the BODY tab.
 ![Body Text](https://github.com/amcollections/APIDocs/blob/master/Body.JPG)
