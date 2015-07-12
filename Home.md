# **Sentiment Extraction**

Te sentiment extraction algorithm is developed at Serendio to extract the sentiment of a given input text. The output is given in the form of an Integer value between -5 to 5, where -5 represents very negative and +5 represents very positive.  

### **Text categories handled for Sentiment Extraction**

  *  Blogs/News
  *  Reviews
  *  Tweets
    
### **This module utilizes the below algorithms and tools**

  *  Twokenize - Parse relevant part of Text from Tweets
  *  RAKE - Keyword extraction from given Text
  *  Scikit-Learn - Compute TF-IDF vectors of Text, Train Support vector regression models and to prune features using Chi-square transformation