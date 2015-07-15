#### NAME

analyze, text, file

#### SYNOPSIS

-analyze [options]

-text [options]

-file [options] 

#### DESCRIPTION
The command Line API 

The analyze option consists of components namely Entity, Sentiment, Topic, all. The analyze can be used with each of the components to give the text analytics output. The text refers to the text input given through command line. The text with analyze and its components can be used to give the desired output. The file refers to the file input given through command line. The file with analyze and its components can be used to give the desired result.  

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

* -text " " -analyze Entity
* -text " " -analyze all

**-file**

Example Usage

* -file file.txt -analyze Entity
* -file file.txt -analyze all

#### SAMPLE OUTPUT
Run the following commands from the command line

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
  



