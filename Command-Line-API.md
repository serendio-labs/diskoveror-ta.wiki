###  Run the following commands from the command line
###  To display the Results based on Command Line input
* To display all the results

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze all

### Output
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

* To display only the Entity Result

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Entity   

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

* To display only the Sentiment Result

>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Sentiment

Text Analytics output : 
{
  "text_information": {
    "sentiment": [
      "3"
    ]
  }
}

* To display only the Topic Result
   
>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Topic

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