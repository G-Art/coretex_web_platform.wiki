# Data Structure DSL - .struct #

**.struct** files contain a script that allows describing Java items and database table structure and relations.

***Item*** - Is generated java file that has a correspondent reflection in database.

Example:
```
elements {

    relations {
        ExampleRelation(source: ExampleLeftType, target: ExampleRightType) {
            source(targets) {
                description = "Description(not mandatory)"
                containerType = Set
            }
            target(sources) {
                description = "Description(not mandatory)"
                containerType = Set
            }
        }

    }

    items {
        Example {
            description = "Example item declaration"
            attributes {
                exampleField1(String) {
                    description = "Example field declaration"
                }
            }
        }

    }

    enums {
        Example {
            Example1
            Example2
            Example3
        }
    }
}
```

Struct file contains three sections: relations, items, enums. This script allows you to describe java items and the relation between of items.

Consider each segment more detail 

* [Item](Item)
* [Relation](Relation)
* [Enum](Enum)