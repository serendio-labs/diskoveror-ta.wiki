#### NAME
         analyze, text, file

#### SYNOPSIS
         -analyze [options]
         -text [options]
         -file [options] 

#### DESCRIPTION
           The analyze option consists of components namely Entity, Sentiment, Topic, all. The analyze can be used with any of the components to give the desired output. The text refers to the text input given through command line. The text with analyze and its components can be used to give the expected output. The file refers to the file input given through command line. The file with analyze and its components can be used to give the desired result.  

####  OPTIONS
          **Program Input**  
             -analyze Entity
                         Interprets only the Entity component for the given program input.
              
             -analyze Sentiment
                         Interprets only the Sentiment component for the given program input.

             -analyze Topic
                         Interprets only the Topic component for the given program input.

             -analyze all
                         Interprets all of the components for the given program input.

          **Text Input**
             -text "" -analyze Entity
                         Interprets only the Entity component for the given text input.

             -text "" -analyze Sentiment
                         Interprets only the Sentiment component for the given text input.

             -text "" -analyze Topic
                         Interprets only the Topic component for the given text input.

             -text "" -analyze all
                         Interprets all of the components for the given text input.

           **File Input**
             -file file.txt -analyze Entity
                         Interprets only the Entity component for the given file input.

             -text file.txt -analyze Sentiment
                         Interprets only the Sentiment component for the given file input.

             -text file.txt -analyze Topic
                         Interprets only the Topic component for the given file input.

             -text file.txt -analyze all
                         Interprets all of the components for the given file input.

####  SAMPLE OUTPUT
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

       














