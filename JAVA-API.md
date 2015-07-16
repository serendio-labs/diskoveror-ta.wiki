JAVA API is a set of routines, protocols and tools for building software applications. It defines functionalities that are independent of their respective implementations, which allow definitions and implementations to vary without compromising the Interface. We use the methods along with their parameters to set the configuration. 

#### METHOD SPECIFICATION:

public String tagUniqueTextAnalyticsComponentsINJSON(String sDoc,TAConfig config)

**SETTING PARAMETERS**

There are two parameters namely

* **sDoc:**

The sDoc is of type String

* **config:**

Example of using Java API to analyze given text :+1: 

>  String example = "Sachin Tendulkar was the winner of Worldcup event in South AFrica during the year 2014"

>  TextManager obj = new TextManager();

>  TAConfig config = new TAConfig()

>  config.analysisConfig.put("Entity", "TRUE")

>  config.analysisConfig.put("Sentiment", "TRUE")

>  config.analysisConfig.put("Topic", "TRUE")

>  System.out.println(obj.tagUniqueTextAnalyticsComponentsINJSON(example, config))

#### SAMPLE OUTPUT:
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "south africa"
    ],
    "Person": [
      "sachin tendulakar"
    ]
  },
  "text_information": {
    "topics": [
      "beauty",
      "entertainment",
      "general"
    ],
    "sentiment": [
      "3"
    ]
  }
}











