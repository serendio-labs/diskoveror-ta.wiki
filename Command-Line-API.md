## **Compiling DisKoveror TA Engine**
To package it in a single executable jar for distribution (.jar file), the following command has to be run from the command line.
>      /diskoveror-ta$ mvn package dependency:copy-dependencies clean

## **Execution**
###  To display the Results based on Command Line input(Default)
* **To display all the results, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar

#####   Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "miami"
    ],
    "Person": [
      "lewis hamilton"
    ]
  },
  "text_information": {
    "topics": [
      "business",
      "entertainment",
      "news",
      "sports"
    ],
    "sentiment": [
      "2"
    ]
  }
}

###  To display the Results based on Command Line input(Text)
* **To display all the results, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze all

#####   Output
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

* **To display only the Entity Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Entity   

##### Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "south africa"
    ],
    "Person": [
      "sachin tendulakar"
    ]
  }
}

* **To display only the Sentiment Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Sentiment

##### Output
Text Analytics output : 
{
  "text_information": {
    "sentiment": [
      "3"
    ]
  }
}

* **To display only the Topic Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Topic

##### Output
Text Analytics output : 
{
  "text_information": {
    "topics": [
      "beauty",
      "entertainment",
      "general"
    ]
  }
}

###  To display the Results based on Command Line input(File)
* **To display all the results, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file hello.txt -analyze all

##### Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "asia",
      "india"
    ],
    "Person": [
      "dhoni"
    ]
  },
  "text_information": {
    "topics": [
      "business",
      "culture"
    ],
    "sentiment": [
      "2"
    ]
  }
}

* **To display only the Entity Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file hello.txt -analyze Entity

##### Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "asia",
      "india"
    ],
    "Person": [
      "dhoni"
    ]
  }
}

* **To display only the Sentiment Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file hello.txt -analyze Sentiment

##### Output
Text Analytics output : 
{
  "text_information": {
    "sentiment": [
      "2"
    ]
  }
}

* **To display only the Topic Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file hello.txt -analyze Topic

##### Output
Text Analytics output : 
{
  "text_information": {
    "topics": [
      "business",
      "culture"
    ]
  }
}

###  To display the Results based on Program input
* **To display all the results, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -analyze all

##### Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "miami"
    ],
    "Person": [
      "lewis hamilton"
    ]
  },
  "text_information": {
    "topics": [
      "business",
      "entertainment",
      "news",
      "sports"
    ],
    "sentiment": [
      "2"
    ]
  }
}

* **To display only the Entity Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -analyze Entity

##### Output
Text Analytics output : 
{
  "entity_general": {
    "Location": [
      "miami"
    ],
    "Person": [
      "lewis hamilton"
    ]
  }
}

* **To display only the Sentiment Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -analyze Sentiment

##### Output
Text Analytics output : 
{
  "text_information": {
    "sentiment": [
      "2"
    ]
  }
}

* **To display only the Topic Result, run the following commands from the command line:**

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -analyze Topic

##### Output
Text Analytics output : 
{
  "text_information": {
    "topics": [
      "business",
      "entertainment",
      "news",
      "sports"
    ]
  }
}
