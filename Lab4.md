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

**Using conceptNet5 for semantic**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/conceptNet5Output.JPG)

**Extracting Synonyms  for "eathquake"**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1c-output1.JPG)

**Extracting Synonyms for "power"**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1c-output2.JPG)

**latent Dirichlet allocation (LDA) Generation**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1dLDA_1.JPG)

**LDA topics generated are saved in text file**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/NLPOutput.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/1dLDA.JPG)

**Compared Summary Points**
1. LDA is used for topic discovery.

**Data: Japan Earthquake was a tremendous damage.**

**LDA : Earthqauke tremendous damage was.**

2. With NLP the main content of the data is extracted.

**LDA after NLP: Earthquake tremendous damage Japan.**

3. Stop Word helps in removing the words lie "a, the, is...etc".

**LDA after Stop Word: Earthquake tremendous damage.**

4. With TF-IDF, we can extract the terme frequncy of the word with weight.

**LDA after TF-IDF:**

**Earthquake - 0.68**

**tremendous - 0.68**

**damage - 0.34**

## TASK 2: Create a simple question answering system as an extension of the dataset and tasks done in (1).Continuation from Tutorial 3. 

a.Use OpenIE for triplet extraction 

b.Use ConceptNet to enhance the semantic meaning ofentities

c.Use WordNet and LDA to enhance the answers and reformulate or group questions

Question Answering system should be able to enrich the questions and answers based OpenIE, WordNet and LDA approaches. Use the diagram to guide you.

d.Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 4PPT

e.Q&A System

### Open Information Extraction is used for extracting the RDD tripletes i.e., subject, object predicate.

**Example Q&A**: 

Barack Obama was born in Hawaii would create a triple (Barack Obama; was born in; Hawaii), 
corresponding to the open domain relation was-born-in(Barack-Obama, Hawaii).
So here for the question "Where is obama born?" would help us in fetching the answer as Hawaii.

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/OPENIE.JPG)

### ConceptNet is a multilingual knowledge base, representing words and phrases that people use and the common-sense relationships between them.

**Example Q&A**:

There has been a massive explosion at the Fukushima-Daiichi nuclear power plant
explosion -> massive at-> Fukushima-Daiichi

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/conceptnetQA.JPG)

### WordNet groups English words into sets of synonyms called synsets, provides short definitions and usage examples, and records a number of relations among these synonym sets or their members.

**Example Q&A**:

WorNet output for "electric"
Answer is: electrical exciting galvanic galvanising galvanizing tense

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/wordNet1.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/wordNetOutput.JPG)

### LDA -  latent Dirichlet allocation (LDA) is a generative statistical model that allows sets of observations to be explained by unobserved groups that explain why some parts of the data are similar.

**Example Q&A**:

TOPIC 0

set	0.11086896566661616

magnitude	0.098123686045589

powerful	0.09634858953564641

read	0.08614526815775948

onto	0.06577181733438002

sensor	0.059769844260310526

little	0.04318098145284399

suggest	0.041819554685987394

shut down	0.040584326965588835

Tokyo	0.04024938035951534

country	0.039177808638276225

resident	0.02666834078776393

revise	0.026296621112389038

meltdown	0.024323427701604308

damaging	0.02195733434635403

amount	0.021644213649998623

trigger	0.02113170492854539

live	0.020513145973900544

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab4/Documentation/Topics.JPG)


