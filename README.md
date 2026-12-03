Tested: ok (in Pi3b+)
--

API Application name: 'MyApi'

this application was created with below command.

```bash
$ dotnet new webapi -n MyApi
```

Syntax:    
```bash
$ dotnet new template-name - n project-folder-name

[-n or --name]

Note: 
for API application,
the template-name is 'webapi'
```

API directory structure(auto generated)    
    
```bash
appsettings.Development.json   
appsettings.json   
MyApi.csproj   
MyApi.http   
obj (dir)   
Program.cs    
properties (dir) /launchSettings.json   
     
Data (dir) - user created    
Controllers (dir) - user created    
Models (dir) - user created   
```

#### Clone this repo from GitHub.com

```bash
$ git clone repo-url.git
```

Run the application

```bash
$ sudo docker-compose up -d   
$ sudo docker ps
```

Run ADMINER

```bash
Open browser and enter

http://host-ip:8080
```

you will see the ADMINER login screen..

```bash
enter below details to login to MS SQL server..
    
Adminer login:   
-------------
System: MS SQL  
Server: ms-sql-server    
Username: sa     
Password: ronit@1992   

Note: these details should match with 
the info in the file ‘docker-compose.yml’
```

After login to ADMINER tool, we will create below items,  

```bash
Database: productdb  
Table:  Products   
   
Fields:   
-------
Id (int)  
Name (string, varchar 50)  
Price (decimal)  
```

Now click on ‘create database’  
Database name: productdb  
Click on ‘save’  
   
Now click on ‘create table’  

```bash
Table name: Products  

Enter below details.. 

Column.name: Id   
Type: int   
Length:    
    
Column.name: Name    
Type: varchar    
Length: 50    
    
Column.name: Price     
Type: decimal     
Length:     
```

Click on ‘save’ button beside the table name. 
Now click on ‘new item’ to create a new record    

```bash
Id: 1    
Name: coca cola    
Price: 20    
Click ‘save’   
A new record is created    
```

----
now run the API application using Nginx ReverseProxy Server.

```bash
Open browser and enter

http://host-ip/api/products   
```
     
(or)   
     
run the API application without using Nginx ReverseProxy Server.    
 
```bash
Open browser and enter    

http://host-ip:8090/api/products   
```

----

#### How to Test the API
     
You can now test the API with the endpoints listed below:    
(Note: For testing, U can use API testing tool ‘postman’)    
       
      
#### List of API endpoints:
    
```bash
(Get all products)    
GET http://host-ip/api/products
```

```bash
(Get a product by ID)    
GET http://host-ip/api/products/1
```

```bash
(Create a new product)     
POST http://host-ip/api/products    
 with JSON body    
  {    
       "name": "coca cola",    
       "price": "20"    
   }    
“id” is automatically generated.    
```

```bash
(Update an existing product)    
PUT http://host-ip/api/products/1    
 with JSON body     
    {     
       "id": 1,     
       "name": "pepsi cola",     
       "price": "25"    
    }     
```

```bash
(Delete a product)    
DELETE http://host-ip/api/products/1     
     
```

#### How to remove the application.   
```bssh
$ sudo docker-compose down    
```

#### How to delete the application directory 
```bash   
$ sudo rm -r directoryname    

```
    
----
