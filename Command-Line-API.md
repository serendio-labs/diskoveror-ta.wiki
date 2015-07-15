###  To display the Results based on Command Line input(Text)
* To display all the results, run the following commands from the command line:

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze all

#### Output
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

* To display only the Entity Result, run the following commands from the command line:

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Entity   

#### Output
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

* To display only the Sentiment Result, run the following commands from the command line:

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Sentiment

#### Output
Text Analytics output : 
{
  "text_information": {
    "sentiment": [
      "3"
    ]
  }
}

* To display only the Topic Result, run the following commands from the command line:

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Topic

#### Output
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

###  To display the Results based on input File
>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file

###  To display the Results based on Program input
>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar 