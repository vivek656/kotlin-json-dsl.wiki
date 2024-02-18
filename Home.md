Welcome to the kotlin-json-dsl wiki!
# What is kotlin-json-dsl
A kotlin dsl, which streamlines working with json data , where dev can use familier json construct to create and work with json data .
one eg , [see tests for more examples]
```
 json {
            "intField" to 7
            "stringField" to "seven"
            "arrayField" to arrayOf(
                    {
                        "simpleItem" to {
                            "itemField" to 5
                        }
                    }
            )
        }
```

## One challenging feat this dsl library,  want to Achieve

want to achive a typed json data , that combines , typed behaviour of kotlin , along with json structure .

```
  class ATypedDataClass(val fieldPresent : String)  

  json<ATypedDataClass> {
            "fieldPresent" to "value"
            "fieldNotPresent1"  to "value"  //this gives error
        }
```
