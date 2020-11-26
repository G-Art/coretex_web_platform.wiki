Relation


`elements {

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
`