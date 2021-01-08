# CRUD

For data manipulation porpuces exist two services (**ItemService** and **SearchService**)


***

## ItemService
Responsible for executing creation, saveing and removeing operations.

**Creation:** 
There are two ways to create new item instance 
1. Create throught constructor
```java
 ExampleItem item = new ExampleItem();
```
2. Create throught ItemService 
```java
 @Resource
 private ItemService itemService;

 ExampleItem item = itemService.create(ExampleItem.class);
```

First case suitable for creating item if you need specific type, 
second suitable for dynamically creating items if type is not available till runtime.

**Save & Update:** 

Update and saveing is combined in one operation **save** and **saveAll(for collection)**.

Doesn't matter if it's newly created item or modified pre saved, method **save** will check and perform correspondent operation implicit.

Example:
```java 

 @Resource
 private ItemService itemService;

 ExampleItem item = itemService.create(ExampleItem.class);
 itemService.save(item);

```

**Removeing**

Similar as saving approach, for deleting operation available two methods **delete** and **deleteAll**.

Example:
```java 

 @Resource
 private ItemService itemService;

 ExampleItem item = itemService.create(ExampleItem.class);
 itemService.save(item);
 itemService.delete(item);

```

### !!!Note!!! 
For relation attributes that marked as (associated = true) will be applied cascadian removing.


***

## SearchService
