Welcome to the reindex-api wiki!  

Pouplate the elasticsearch categories and cities by running the next commands...
```
git clone https://github.com/linnovate/reindex-api.git

 npm install

docker exec -it reindex-api bash

sh tools/catMapping.sh  
sh tools/recordsMapping.sh    

$ docker exec -it reindex-rabbit bash  

rabbitmq-plugins enable rabbitmq_management  

restart api docker: $docker-compose restart app-api
```
go to localhost:3000/auth/register  

fill categories in localhost:3000/admin/categories(from categories in dataindex.csv file)  
```
```
## reindex new data: 

1. **update titles of the new csv**  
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
tags (separated by pipes)  
categories_str (separated by pipes))  

  1.2 **convert xlsx to csv** with https://stackoverflow.com/questions/10557360/convert-xlsx-to-csv-in-linux-
  command-line (ssconvert - ssconvert Book1.xlsx newfile.csv)    

2. **Register as admin ** --  /auth/register
3. **Add categories tree --  /admin/categories**
4. **Upload csv file**
