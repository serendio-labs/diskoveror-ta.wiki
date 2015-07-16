JAVA API is a set of routines, protocols and tools for building software applications. It defines functionalities that are independent of their respective implementations, which allow definitions and implementations to vary without compromising the Interface. We use the methods along with their parameters to set the configuration. 

#### METHOD SPECIFICATION:

tagUniqueTextAnalyticsComponentsINJSON(String sDoc,TAConfig config)

**SETTING PARAMETERS**

**config.analysisConfig.put("Entity", "TRUE");**
{

TAConfig config = new TAConfig();

DocSentObject doc = tagTextAnalyticsComponents(sDoc, config);

DocumentObject docObject = aggregateDocumentComponentsFromSentences(doc);

EntityAPISet apiSet = EntityUtils.getEntitySet(docObject);

apiOut.entity_general = apiSet;

entity_set.add(entity_general);

}

**config.analysisConfig.put("Topic", "TRUE");**

{

 String topics_temp = TopicThriftClient.getTopics(sDoc);

 topic_set.add(topic);

}

**config.analysisConfig.put("Sentiment", "TRUE");**

{

 apiOut.text_information.sentiment = senti_set;

 senti_set.add(senti_temp);

}





















