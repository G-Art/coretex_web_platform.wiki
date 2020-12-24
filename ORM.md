# ORM 

CoreTex core based on ORM developed especially for the platform and named ActiveORM. 
AcriveORM based on modified active record design pattern. 
The main difference is each record object (Item) can't perform CRUD operation for themself and used for this porpuses service layer and acts as a container for data with lazy load abilities.

ActiveOrm based on several components:
1) MetaContext, ItemContext;
2) Cache;
3) CRUD opperation services;
4) Query transformator;

ActiveORM load persistence metadata from dedicated tables in DB to memory in the system initialization stage.
Metha data used for query transformation, field restriction validation, building an automatic query for explicit CRUD actions, 
extracting and mapping result set data. 

Storing metadata to DB allowed to avoid using reflection for query transformation and result set data extraction it allowed reach good performance for CRUD operation.