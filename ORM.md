# ORM 

CoreTex core based on ORM developed especially for the platform and named ActiveORM. 
AcriveORM based on modified active record design pattern. 
The main difference is each record object (Item) can't perform CRUD operation for themself and used for this porpuses service layer and acts as a container for data with lazy load abilities.

ActiveOrm based on several components:
1) MetaContext, ItemContex;
2) Cache;
3) CRUD opperation services;
4) Query transformator;