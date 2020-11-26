# Relation segment

## Relations

There are two ways to create a relation between items:
1) One direction, is just create a field with a type of another item example: (**firstExampleOneDirection**(FirstExample))
2) Define the relation in the relations section. This approach has a few advantages. 
  * Allows creating bidirectional relation.
  * Allows crete 1 <=> many relation
  * Allows crete many <=> many relation

```    
     elements {

        relations {

            OneToOneBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(secondExample) {
                    description = "FirstExample"
                    associated = true
                }
                target(firstExample) {
                    description = "SecondExample"
                    associated = true
                }
            } 

            OneToManyBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(secondExampleOne) {
                    description = "FirstExample"
                    associated = true
                }
                target(firstExampleMany) {
                    description = "SecondExample"
                    associated = true
                    containerType = Set
                }
            }

            ManyToOneBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(secondExampleMany) {
                    description = "FirstExample"
                    containerType = Set
                }
                target(firstExampleOne) {
                    description = "SecondExample"
                    associated = true
                
                }
            }
            ManyToManyBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(mtmSecondExampleMany) {
                    description = "FirstExample"
                    containerType = Set
                }
                target(mtmFirstExampleMany) {
                    description = "SecondExample"
                    associated = true
                    containerType = Set
                }
            }
        }
        items {
            FirstExample { 
                attributes {
                    example(String)
                }
            }
            SecondExample { 
                attributes {
                    example(String)
                    firstExampleOneDirection(FirstExample)
                }
            }
        }
    }
```
## Details

Declaration for new relation contains the next parts: 
 * Relation name example: (**ManyToManyBidirectionalRelation**) 
 * Source and tasget type declaration example: (**source**: _FirstExample_, **target**: _SecondExample_). Attributes **source** and **target** is mandatory
 * Declaration **source**(_mtmSecondExampleMany_) in relation body meens that for source type (_FirstExample_) will be created field with name _mtmSecondExampleMany_ and type defined to target.
 * Optional attributes for source and target declaration is **"containerType"**, **"associated"**.

Parameter          |       values       |   description
-------------------|--------------------|--------------------------
***containerType***| *Set* or *List*    | (Optional) Used for many items relation and specify that collection type will use for this field   
***associated***   | *true* or *false*  | (Optional) All items related to this field will be removed once remove owner  


```
ManyToManyBidirectionalRelation(source: FirstExample, target: SecondExample){
     source(mtmSecondExampleMany) {
         description = "FirstExample"
         containerType = Set
     }
     target(mtmFirstExampleMany) {
         description = "SecondExample"
         associated = true
         containerType = List
     }
}
```

