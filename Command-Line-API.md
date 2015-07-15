The command Line API helps to extract specific or all of the results from the text analytics output.
The command Line API can be fed with options such as analyze, text and file. The analyze option consists of components namely Entity, Sentiment, Topic, all. The analyze can be used with each of the components to give the text analytics output. The text refers to the text input given through command line. The file refers to the file input given through command line. 

####  OPTIONS

**-analyze**

Compatible values

* Entity
* Sentiment
* Topic
* all

Example Usage

* -analyze Entity
* -analyze all

**-text**

Example Usage

* -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Entity
* -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze all

**-file**

Example Usage

* -file file.txt -analyze Entity
* -file file.txt -analyze all

#### SAMPLE OUTPUT
**Run the following commands from the command line**

> /diskoveror-ta$ java -Xmx2048m -jar diskoverorta-0.1.jar -analyze all

#### Output 1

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
    "sentiment": [
      "2"
    ]
  }
}

> /diskoveror-ta/target$ java -Xmx2048m -jar diskoverorta-0.1.jar -text "Sachin Tendulakar was the winner in the Worldcup event at South Africa during the year 2014 :)" -analyze Entity

#### Output 2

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
  



