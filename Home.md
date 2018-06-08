Welcome to the Chat-Transcripts wiki!

# Short name: 
Convert unstructured chat transcripts to a structured dataframe.

# Short Description:
Use Watson NLU, python NLTK and IBM Watson Studio to extract the most important feature-value pairs that affect a final business decision/ recommendation. The information obtained is converted to a structured format, such as a dataframe, it can be used as training data for improving the decision making process of any cognitive engine implementing a business process.

# Introduction:
This pattern aims to convert the unstructured chat transcripts to a structured dataframe, by extracting the most important feature-value pairs that may affect a decision making process of any business process. This code pattern uses Waston Studio and Watson NLU to provide a structured table from a set of chat conversations fed into as input for any business purpose.

# Author:

* Neha Setia


# Code:

* https://github.com/IBM/extract-features-for-ml-model-from-unstructured-data


# Demo

# Video:

* 


Overview:

This code pattern uses as input Chat Transcripts between a human and a bot, and further system's queries and responses, in order to arrive at a final business recommendation. It aims to extract features from these transcripts in order to receive data suitable to use as training data for any ML model. The pattern finally outputs a Pandas dataframe, a well known dataframe used as input to various ML models.


# Flow:
The management of unstructured data is recognized as one of the major unsolved problems in the information technology (IT) industry, the main reason being that the tools and techniques that have proved so successful transforming structured data into business intelligence and actionable information simply don’t work when it comes to unstructured data.

* The unstructured data is brought into a 3-tuple of entity-relationship-entity
* A knowledge graph is built out of the obtained entities and relationship
* Question is obtained and matched to entity and relationship pair
* Answer is the result of the 3rd value in the 3-tuple obtained above


# Included components:

* [IBM Watson Studio](https://datascience.ibm.com/): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Cloud Object Storage](https://www.ibm.com/cloud/object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost-effective apps and services with high reliability and fast speed to market.

* [Watson Natural Language Understanding](https://www.ibm.com/watson/services/natural-language-understanding/): An IBM Cloud service that can analyze text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.


# Featured Technologies:

* [Data Science](https://medium.com/ibm-data-science-experience): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.

* [Natural Language Processing](https://researcher.watson.ibm.com/researcher/view_group.php?id=147): Application of computational techniques to the analysis and synthesis of natural language and speech.


