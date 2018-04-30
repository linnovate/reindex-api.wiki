Welcome to the reindex-api wiki!  

Pouplate the elasticsearch categories and cities by running the next commands...
```

docker exec -it reindex-api bash

sh tools/catMapping.sh  
sh tools/recordsMapping.sh  
```
go to localhost:3000/auth/register  

fill categories in localhost:3000/admin/categories(from categories in dataindex.csv file)  
```
```
## reindex new data: 

update headerline of the new csv -   
(to be like the current columns names :   
business_name  
business_description  
address_street_name  
address_street_number  
address_street_entrance  
address_neighborhood   
address_additional_info  
address_city  
phone   
phone_2  
email   
website  
tags (by pipes)  
categories_str (by pipes))  
convert xlsx to csv with https://stackoverflow.com/questions/10557360/convert-xlsx-to-csv-in-linux-command-line (ssconvert - ssconvert Book1.xlsx newfile.csv)    

copy csv file from your computer to docker:
$ docker cp FILE_NAME.csv  reindex-app-mongodb:/FILE_NAME.csv
$ docker exec -it  reindex-mongodb bash
$ mongoimport --db reindex-dev  --collection newrecords --type csv --headerline --file FILE_NAME.csv 


remove blank headerlines  

import data to new collection -
$ mongoimport -d [new db name] -c newrecords --type csv --file [file path] --headerline  


run mongo script to save categories as array (split by | )  -  
$ node scripts/categories2array.js  (check if mongo connection url is correct)  

convert location to geo:  
$ [host]/api/v1/crons/convert2geo  
(do not forget to add the token (consumers/crons.js))  


reindex with reindex consumer (rabbitmq) the new collection to records index:  
$ [host]/api/v1/crons/reindex?index=[indexname]&type=[typename]&collection=[the new mongo collection]    
(do not forget to add the token (consumers/crons.js))
  

copy the new collection to the main mongo records collection by mongodump & mongorestore:    
$ mongodump -d [db name] -c [collection name] --out [file path]  
$ mongorestore -d [db name]  -c [collection name] [new bson file]  
delete the newrecords collection (from mongo)   - $ db.newrecords.drop()