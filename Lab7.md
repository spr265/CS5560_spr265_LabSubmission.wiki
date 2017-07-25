# LAB7
Name : Sujitha Puthana

Class id : 24

***

## TASK 1 : Generate a knowledge graph (ontology learning) as explained in tutorial in the following manner.

**i.Create  a class hierarchy (classes) for a given domain (e.g., Food, Family) containing at least 5 classes**

I choose **SPORTS** domain and the generated classes are:

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/i/classes.JPG)

**ii.Create properties by specifying domains (subjects) and ranges (objects) (at least 5 properties)**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/ii/dataProperties.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/ii/objectProperties.JPG)

**iii.Prepare a paragraph (in the same domain with your ontology) containing at least 5 sentences (containing at least 10 instances)**

Kenny Dalglish's side featured five players born outside the UK: John Barnes (Jamaica), Bruce Grobbelaar (South Africa), Glenn Hysen (Sweden), Jan Molby (Denmark) and Steve Staunton (Republic of Ireland).But they were the exception. Teams were far more likely to boast just one or two players born outside the UK and, in many cases such as Manchester City's David Oldfield and Chelsea's Tony Dorigo, those players were British nationals who happened to have been born abroad.Two decades ago, the teams making up this year's Premier League could only boast 12 players born outside the Commonwealth between them.

**Instances** - UK, John Bares, Bruce Grobbelaar, Glen Hysen, jam Moldy, Steve Stauton, Denmark, Swedan, Ireland, Jamaica, British, Manchester.

**iv.Generate a knowledge graph including new Individuals and new Triplets by the execution of the knowledge graph generation program.**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/iv/individuals.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/iv/triplets.JPG)

**v.Design at least 5 questions and  execute the DL queries with your new knowledge graph**

1. Who are the players from Denmark?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/v/q1.JPG)

2. Who are the players from Russia?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/v/q2.JPG)

3. Who are the import from West Africa?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/v/q3.JPG)

4. Where was Andrey born?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/v/q4.JPG)

5. Who are the current squad from uk born?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/v/q5.JPG)

**vi.Visualize ontologies and report about your results/observations from the steps 1-5**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/inclass/vi/visua1.JPG)

**Observation**
-> Compared to SQL queries, the DL query are more simplified. 
-> The single program to extract the classes, individuls, triplets from our class defination is providing more accuracy.
-> DL queries are fetching the result in the form of instances, where there are multiple answers are fetched.
-> The accracy according to my dataset is just 50%.

## TASK 2: MY DATA ONTOLOGY

**i. DataSet**
Integrating the SQuAD dataset and Yahoo dataset.
-> Construction from Squad dataset - https://rajpurkar.github.io/SQuAD-explorer/explore/1.1/dev/Construction.html?model=Logistic%20Regression%20Baseline%20(Stanford%20University)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/dataset.JPG)

-> Business and Finance dataset from Yahoo.
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/dataset1.JPG)

**ii.Automatically create a set of individuals and  triplets from your dataset based on classes and properties in your ontology**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/individuals.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/triplets.JPG)

**iii.Formulate at least 10 valid and informative queries, implement them using DL queries, and execute them by mapping questions to DL queries. Report the results**

1. Which country has gross wage 6455$?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q1.JPG)

2. Which country has tax 30%?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q2.JPG)

3. What is the gross domestic product in construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q3.JPG)

4. Who manages the construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q4.JPG)

5. Who supervises the construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q5.JPG)

6. What is the effective execution criteria for a project?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q6.JPG)

7. What are the sectors of construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q7.JPG)

8. What are the subsectore of construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q8.JPG)

9. What are the mojority jobs in construction?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q9.JPG)

10. What is the meaning of underbid?
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/q10.JPG)

**iv.Conduct Machine Learning Tasks with the Yahoo Questions/Answers datasets at https://umkc.box.com/s/4cvpv05cxets8jb2t5qf5vqvwoyrgxe3(at least 3 categories)**

Datasize of Yahoo dataset I am considering.
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/ml/datasize.JPG)

Kmeans Clustering for the 3 categories I choose:

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/ml/outputKmean.JPG)

**v.Visualize ontologies and report your results and observations on  (i), (ii), (iii), (iv) questions**
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab7/documentation/screenshots/yahoodata/visualization.JPG)

**Observation**
-> Stanford dataset are providing better accuracy than Yahoo dataset.
-> In my SQUAD Dataset i.e., construction gave me 70% accuracy(predicting for my queries).
-> Yahoo dataset accuracy is 60%.
-> Machine learning on the yahoo dataset is very much time consuming and the dataset I took is all bussiness and finance domain and I have odserved that the Kmean for 17 documents is taken into a single cluster.
-> DL queries are simplied than spark SQL query.

