# LAB5

## TASK 1:Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.

**a.Dataset:Your own dataset**

I am using the dataset of domain **NEWS**.

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/dataset.JPG)

**b.Conduct  and compare K-Means vs LDA**

1. Both K-means and Latent Dirichlet Allocation (LDA) are unsupervised learning algorithms.
2. We need to decide the parameter K, the number of clusters and the number of topics.
3. If both are applied to assign K topics to a set of N documents, 
4. **The most evident difference is that K-means is going to partition the N documents in K disjoint clusters.LDA assigns a document to a mixture of topics**
5. **LDA gives the better result in topic detection than k-mean clustering**

K-means Output:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/tree/master/Lab5/Documentation/K-meanOutput.JPG)

LDA Output:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/tree/master/Lab5/Documentation/LDAOutput.JPG)

### K-means
c.Conduct and compare

Executing code
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/code.JPG)

### Including NLP OUTPUT vector

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/withnlp.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/withnlp1.JPG)

Different Feature Vectors

1)FV1: Data => NLP => TF==> Feature Vector 

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tf1.JPG)

2)FV2: Data => NLP => TFIDF => Feature Vector

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tfidf1.JPG)

3)FV3: Data => TFIDF  => Feature Vectord.

Excluding NLP:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/withoutnlp.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/withoutnlp1.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tfidfwithoutnlp.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/tfidfwithoutnlp1.JPG)

Conduct and compare the followingClassification Algorithms using different feature vectors (FV1, FV2, FV3)

1)Random Forest 

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tfidfwithoutnlp.JPG)

2)Naïve Bayes

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tfidfwithoutnlp.JPG)


3)Decision Tree

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tfidfWithoutNLP.JPG)


Report your insights on each of the task.
## TASK 2:Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).