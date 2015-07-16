JAVA API is a set of routines, protocols and tools for building software applications. It defines functionalities that are independent of their respective implementations, which allow definitions and implementations to vary without compromising the Interface. We use the methods along with their parameters to set the configuration. 

#### METHOD SPECIFICATION:

tagUniqueTextAnalyticsComponentsINJSON

**PARAMETERS:**

* String sDoc
* TAConfig config

**INSTANTIATION:**

* TAConfig config = new TAConfig();
* DocSentObject doc = tagTextAnalyticsComponents(sDoc, config);
* DocumentObject docObject = aggregateDocumentComponentsFromSentences(doc);
* EntityAPISet apiSet = EntityUtils.getEntitySet(docObject);

**CONFIGURATION:**

* config.analysisConfig.put("Entity", "TRUE");
* config.analysisConfig.put("Sentiment", "TRUE");
* config.analysisConfig.put("Topic", "TRUE"); 


















