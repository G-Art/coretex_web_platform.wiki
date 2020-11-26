Relations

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
                source(firstExample) {
                    description = "FirstExample"
                    associated = true
                }
                target(secondExample) {
                    description = "SecondExample"
                    associated = true
                }
            } 

            OneToManyBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(firstExampleOne) {
                    description = "FirstExample"
                    associated = true
                }
                target(secondExampleMany) {
                    description = "SecondExample"
                    associated = true
                    containerType = Set
                }
            }

            ManyToOneBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(firstExampleMany) {
                    description = "FirstExample"
                    containerType = Set
                }
                target(secondExampleOne) {
                    description = "SecondExample"
                    associated = true
                
                }
            }
            ManyToOneBidirectionalRelation(source: FirstExample, target: SecondExample){
                source(mtmFirstExampleMany) {
                    description = "FirstExample"
                    containerType = Set
                }
                target(mtmSecondExampleMany) {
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