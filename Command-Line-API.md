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



###  To display the Results based on input File
>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -file

###  To display the Results based on Program input
>    /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar 