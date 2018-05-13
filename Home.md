Welcome to the reindex-api wiki!  

Pouplate the elasticsearch categories and cities by running the next commands...
```

docker exec -it reindex-api bash

sh tools/catMapping.sh  
sh tools/recordsMapping.sh    

docker exec -it reindex-rabbit bash  

rabbitmq-plugins enable rabbitmq_management  

restart api docker (`$docker-compose restart app-api`)
```
go to localhost:3000/auth/register  

fill categories in localhost:3000/admin/categories(from categories in dataindex.csv file)  
```
```
## reindex new data: 

update title of the new csv -   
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
`$ docker cp FILE_NAME.csv  reindex-mongodb:/FILE_NAME.csv`
(example: docker cp m_or_y.csv  reindex-mongodb:/m_or_y.csv)
`$ docker exec -it  reindex-mongodb bash  `


remove empty columns.  

import data to new collection -
`$ docker exec -it reindex-mongodb bash`
`$ mongoimport -d [new db name] -c newrecords --type csv --file [file path] --headerline  `
(example: $ mongoimport --db reindex-dev  --collection newrecords --type csv --headerline --file  m_or_y.csv )   


run mongo script to save categories as array (split by | )  -  
`$ node scripts/categories2array.js`  (check if mongo connection url is correct)  
To check insetert SUCCESSFULY db.newrecords.count() 
(NEW RECORDS SUCCESSFULY SAVED...)
convert location to geo:  
In postman:
$ [host]/api/v1/crons/convert2geo  
(do not forget to add the token (consumers/crons.js))  


reindex with reindex consumer (rabbitmq) the new collection to records index:  
$ [host]/api/v1/crons/reindex?index=[indexname]&type=[typename]&collection=[the new mongo collection]    
example: http://localhost:3005/api/v1/crons/reindex?index=reindex-records&type=record&collection=newrecords
(do not forget to add the token (consumers/crons.js))
 (example :2d174224b96cdf6b48faeb6e29ef5ec787168225122893f7de783c0def166ba8)
  

copy the new collection to the main mongo records collection by mongodump & mongorestore: 
in mongodb server (sudo docker exec -it reindex-mongodb bash )
$ mongodump -d [db name] -c [collection name] --out [file path] 
 (example: $ mongodump -d reindex-dev -c newrecords --out /tmp/yehudit  )
$ mongorestore -d [db name]  -c [collection name] [new bson file]
 (example: mongorestore -d reindex-dev  -c newrecords  /tmp/yehudit/reindex-dev/newrecords.bson )
type mongo to insert  mongo query
delete the newrecords collection (from mongo)   
 $ db.newrecords.drop()