# **LAB 4**

Sujitha Puthana

Class Id - 24

Dataset Domain - News

Dataset - Japan earthquake

## TASK 1: Write a simple spark program to read a dataset and do the following tasks

a.Extract Triplets using OpenIE

b.Extract Semantic Meaning using ConceptNet

c.Extract Synonyms using WordNetd.

Group the Data into LDA in below given pipeline and compare results

i.Data=>LDA

ii.Data=> NLP =>LDA

iii.Data=>NLP=>StopWord=>LDA

iv.Data=>NLP=>StopWord=>TFIDF=>LDA

**Extracting Tripletes using Open IE**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1a-code.JPG)

**Using the FileWriter to save the triplet output generated**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1a-output.JPG)

**Extracting Synonyms  for "eathquake"**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1c-output1.JPG)

**Extracting Synonyms for "power"**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1c-output2.JPG)

## TASK 2: Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3. 

a.Use OpenIE for triplet extraction 

b.Use ConceptNet to enhance the semantic meaning ofentities

c.Use WordNet and LDA to enhance the answers and reformulate or group questions

Question Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.

d.Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 4PPT

e.Q&A System

 