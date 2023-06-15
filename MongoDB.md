### Key terms
* Document : Basic unit of data. Displayed in JSON but stored in BSON (Binary JSON)
* Collection : A grouping of document
* Database : A container of collection

### Characteristic
* Schemaless
* BSON support all JSON type and Date, Number, ObjectID, etc

### Data Modelling : 
* Data that is accessed together should be stored together.
* Way to model relationship
  * Embedding 
    * Usually use with 1:M and M:M
  * Referencing
* Relationship
  * 1:1
  * 1:M
  * M:M

### Run in Docker 
```
docker run -d -p 27017:27017 --name mac-mongo mongo:latest
```

### Scripts

```
# list all db.
show dbs  

# list all collection in db
show collections 

# The command creates a new database if it doesn’t exist
use [DB_NAME] 

# Create collection
db.createCollection("[COLLECTION_NAME]") 

# Find one 
db.listingsAndReviews.findOne() 
db.listingsAndReviews.findOne({property_type: "Apartment"})

# Find
db.listingsAndReviews.find() 
db.listingsAndReviews.find({property_type: "Apartment"})

# Count 
db.listingsAndReviews.count()
db.listingsAndReviews.count({property_type: "Apartment"})

# Finds the distinct values for a specified field
db.listingsAndReviews.distinct("property_type")
```

### Cheatsheet
* https://www.mongodb.com/developer/products/mongodb/cheat-sheet/