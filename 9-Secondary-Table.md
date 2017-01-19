###@SecondaryTable(name = "customer_details")

* Class will be mapped to table in database. 
* Number of columns can be large. 
* Not always you want all piece of information. Performance.
* Some columns are frequently accessed relative to others. 
* So, we may want some piece of information in fast table compared to others. 

Using secondary table concept we can split class into multiple tables    