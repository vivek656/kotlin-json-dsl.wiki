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

## Constructs

`json` **to start creating a json**.</br>

```kotlin
val myJson = json {
    "myVlaue" to "value"
}
```

`to` **as replacement of** `:`
```kotlin
val myjson = json {
    "myValue" to "value"
}
```
**no `,` between field declaration**
As you can see in example there is no `,` separation two field declaration.</br>
line feed is used for this

**nested jsons** </br>
Jsons can be nested to any level you want
```kotlin
val myJson = json {
    "myField" to { //no need to add json { } symbolize json { } implicitly
        "myval" to "value"
        "objectVal" to {
            "intVal" to 1
        }
    }
}
```

**Value can be anything, integer , json, object etc anything** <br>
As you can see we can give value as kotlin object as well. as long as they 
are serializable via jackson or other json parsers.
```kotlin
val myJson = json {
    "stringField" to "stringValue"
    "intField" to 1
    "booleanField" to true
    "jsonField" to {
        "myField" to "field"
    }
    "nativeObjectField" to TestDataClass(
        fieldOne = "myfield"
    )
}
```

`arrayOf` **construct to create array**</br>
This is one of the way to create Array is using kotlin arrayOf syntax <br>
there are some rule working with arrayOf
* **Array of kotlin objects**
    ```kotlin
        val myjson = json {
            "arrayContruct" to arrayOf(
                1 , "2" , 3.0
            )
        }
  ``` 
* **Array of Json objects**
    ```kotlin
        val myjson = json {
            "arrayContruct" to arrayOf(
                {
                    "myField" to "1"
                    "mycash" to 3
                },
                {
                    "fieldOne" to 7
                }
            )
        }
  ```
* **We cannot mix implicit json objects and kotlin objects** </br>
    _below value is not legal and can give invalid result_
    ```kotlin
        //illegal value
        val myjson = json {
            "arrayConstruct" to arrayOf(
                "1" ,
                 2 ,
                { //json will not be added to array
                    "myField" to "9"
                }    
            ) 
        }
  ```    
* **if we need to mix kotlin objects and json object we can use explicit json construct like this**
   ```kotlin
        val myjson = json {
            "arrayConstruct" to arrayOf(
                "1" ,
                 2 ,
                json { //json will be added as array
                    "myField" to "9"
                }    
            ) 
        }
  ```
**`array`** **construct to create array** </br>
Another way to create array is to use the `array` builder.</br>
```kotlin
    val myArray = array { //standalone array
        plus {
            "fieldOne" to "one"
        }
        plus {
            "fieldOne" to "two"
        }
    }
    val myJson = json {
        "arrayField" to array { //inside json
            plus {
                "fieldOne" to "one"
            }
            plus {
                "fieldOne" to "two"
            }
        }
    }
```

**Every value will added to array in order the appear on code top to bottom**</br>
**no `,` needed between elements**
**Ways to add value to** `array`
* use plus to add json value </br>
  - we can use plus and the implicit json construct to add new json to array
  ```kotlin
    val myJson = json { 
        "arrayField" to array {
            plus {
                "fieldOne" to "one"
            }
            plus {
            "fieldOne" to "two"
            }
        }
    }
  ```
* use `+` to add any other kotlin value </br>
  * we can use `+` to add any other kotlin value
  * we cannot use `+` with implicit json i.e. `+ { }` is not legal.you code may compile but 
    result will not be as expected.
  * we can mix `plus { }` with `+` . 
  * `plus { }` is equivalent to `+ json { }`
  ```kotlin
    val myJson = json {
        "myArray" to array {
            + 1 
            + "one"
            + 1.1
            + json {
                "oneField" to "field"
            } 
            plus {
                "one" to 1
            } 
        }
    }
    ```

## One big example 
  Copied from this test:  [real json to json dsl ](https://github.com/vivek656/kotlin-json-dsl/blob/84962b591ae773b96b5e203171eeff5127058ce8/src/test/kotlin/latwal/kotlin/jsondsl/kotlinjsondsl/json/builder/BuilderTests.kt#L137)
```kotlin
    json {
            "kind" to "youtube#searchListResponse"
            "etag" to "q4ibjmYp1KA3RqMF4jFLl6PBwOg"
            "nextPageToken" to "CAUQAA"
            "regionCode" to "NL"
            "pageInfo" to {
                "totalResults" to 1_000_000
                "resultsPerPage" to 5
            }
            "nativeObjectField" to TestDataClass(
                fieldOne = "myfield"
            )
            "arrayContruct" to arrayOf(
                "k",
                json {
                    "json field" to "mismatch"
                }
            )
            "array2" to arrayOf(
                1,"2",3
            )
            "items" to array {
                plus {
                    "kind" to "youtube#searchResult"
                    "etag" to "QCsHBifbaernVCbLv8Cu6rAeaDQ"
                    "id" to {
                        "kind" to "youtube#video"
                        "videoId" to "TvWDY4Mm5GM"
                    }
                    "snippet" to {
                        "publishedAt" to "2023-07-24T14:15:01Z"
                        "channelId" to "UCwozCpFp9g9x0wAzuFh0hwQ"
                        "title" to "3 Football Clubs Kylian Mbappe Should Avoid Signing ✍️❌⚽️ #football #mbappe #shorts"
                        "description" to ""
                        "thumbnails" to {
                            "default" to {
                                "url" to "https://i.ytimg.com/vi/TvWDY4Mm5GM/default.jpg"
                                "width" to 120
                                "height" to 90
                            }
                            "medium" to {
                                "url" to "https://i.ytimg.com/vi/TvWDY4Mm5GM/mqdefault.jpg"
                                "width" to 320
                                "height" to 180
                            }
                            "high" to {
                                "url" to "https://i.ytimg.com/vi/TvWDY4Mm5GM/hqdefault.jpg"
                                "width" to 480
                                "height" to 360
                            }
                        }
                        "channelTitle" to "FC Motivate"
                        "liveBroadcastContent" to "none"
                        "publishTime" to "2023-07-24T14:15:01Z"
                    }
                }
                plus {
                    "kind" to "youtube#searchResult"
                    "etag" to "0NG5QHdtIQM_V-DBJDEf-jK_Y9k"
                    "id" to {
                        "kind" to "youtube#video"
                        "videoId" to "aZM_42CcNZ4"
                    }
                    "snippet" to {
                        "publishedAt" to "2023-07-24T16:09:27Z"
                        "channelId" to "UCM5gMM_HqfKHYIEJ3lstMUA"
                        "title" to "Which Football Club Could Cristiano Ronaldo Afford To Buy? 💰"
                        "description" to "Sign up to Sorare and get a FREE card: https://sorare.pxf.io/NellisShorts Give Soraredata a go for FREE: ..."
                        "thumbnails" to {
                            "default" to {
                                "url" to "https://i.ytimg.com/vi/aZM_42CcNZ4/default.jpg"
                                "width" to 120
                                "height" to 90
                            }
                            "medium" to {
                                "url" to "https://i.ytimg.com/vi/aZM_42CcNZ4/mqdefault.jpg"
                                "width" to 320
                                "height" to 180
                            }
                            "high" to {
                                "url" to "https://i.ytimg.com/vi/aZM_42CcNZ4/hqdefault.jpg"
                                "width" to 480
                                "height" to 360
                            }
                        }
                        "channelTitle" to "John Nellis"
                        "liveBroadcastContent" to "none"
                        "publishTime" to "2023-07-24T16:09:27Z"
                    }
                }
            }
        } 
```

## How to get value from Json

Every `json` or `array` builder will result in `JsonDataJsonNodeWrapper` object.</br>

`JsonDataJsonNodeWrapper` class provides various ways to get the json data in format you like.
```kotlin
    val jsonData = json { //object to be used in below examples
        "stringField" to "stringValue"
        "intField" to 1
        "booleanField" to true
        "jsonField" to {
            "myField" to "field"
        }
        "nativeObjectField" to TestDataClass(
            fieldOne = "myfield"
        )
        "arrayConstruct" to arrayOf(
            {
                "myField" to "1"
                "mycash" to 3
            },
            {
                "fieldOne" to 7
            }
        )
        "arrayMe" to arrayOf(1,"2",3)
    } 
```
* Use `JsonDataJsonNodeWrapper#getNode` to get data as Jackson's object node.
  * `getNode` acts as bridge between JsonData and JacksonObjectNode.
  * One of our library long term goal is to parser agnostic.
  * currently our implementation uses Jackson library as core java parser.
  ```kotlin
    val objectNode = jsonData.getNode()
    ```
* Use `JsonDataJsonNodeWrapper#get` to get a field in Json data.
  ```kotlin
    val stringField : JsonData = jsonData.get("stringField")!!
    val stringFieldNode : JsonNode = stringField.getNode()
    ```
* Use `JsonDataJsonNodeWrapper#ArrayNode` is JsonData is array</br>
    * if data is array we can use `getArrayNode` to get Jackson's `ArrayNode`
    * like node() arrayNode is also used as bridge between jackson and DataJson
  ```kotlin
    val arrayField = jsonData.get("arrayConstruct")!!
    val arrayAsNode : JsonNode = arrayJson.getNode()
    val arrayAsArrayNode: ArrayNode = arrayJson.getArrayNode()
  ```
* Use `JsonDataJsonNodeWrapper#toString` to get data as Stringy-fied json</br>
    * String will not be a pretty string.
  ```kotlin
        val asString = jsonData.toString()
    ```  

Watch this space as we add more features.

