# LAB5

## TASK 1:Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.

**a.Dataset:Your own dataset**

I am using the dataset of domain **NEWS**.

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/dataset.JPG)

**Yahoo DataSet**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/yahooDataTest.JPG)

**b.Conduct  and compare K-Means vs LDA**

1. Both K-means and Latent Dirichlet Allocation (LDA) are unsupervised learning algorithms.
2. We need to decide the parameter K, the number of clusters and the number of topics.
3. If both are applied to assign K topics to a set of N documents, 
4. **The most evident difference is that K-means is going to partition the N documents in K disjoint clusters.LDA assigns a document to a mixture of topics**
5. **LDA gives the better result in topic detection than k-mean clustering**

K-means Output:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/KMEANS/result.JPG)

LDA Output:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/LDAOutput.JPG)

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

### 1)Random Forest 

   => Random Forest offers consistent and marked improvements in accuracy.

   => Particularly true for multiple class classification tasks

   => Requires far more processing time

   => At least an order of magnitude

   => Computational burden increases with # of features.

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/RandomForest/tfidfwithoutnlp.JPG)

### 2)Naïve Bayes

    => Computes the probability of a data instance to be in a specific class.
    => Assumes that each feature is independent from the others.
    => Performance depends on the prdictive nature of the feature and non predictive features will affect the accuracy.
    => Works well why low amount of training data.
    => Does not work with categorical features.
 
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/NaiveBAyes/tfidfwithoutnlp.JPG)


### 3)Decision Tree

   => Non-Probabilstic partition the data into subsets that bet describe the variable.

   => The deeper the tree, the better the model for the data.

   => Watch out for overfitting: need to prune the tree.

   => Can handle categorical or continuous feature.

   => No need for input to be scaled or standardize.

   => Requires a lot of data covering all possible.

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/Code.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/result.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tfidf.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/DecisionTree/tfidfWithoutNLP.JPG)


### Comparision of differnet classifications:

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/classificationCompariosn.JPG)

Report your insights on each of the task.
## TASK 2:Enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1).

**After collecting the question dataset from yahoo website "https://cogcomp.cs.illinois.edu/page/resource_view/89" .
I am saving the answer in another text file. Using the kmeans clustering, I am fetching the answer.**

**Simple question answer System**

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/qa1.JPG)

![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/qa2.JPG)


**Created a simple HTML page for enhanced yahoo question and answer system**

For a simple question from yahoo datset.
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/q1.JPG)
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/a1.JPG)
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab5/Documentation/YahooAnswer.JPG)

**Advantege of using yahoo questions dataset**

1. It gives higher precission.
2. Easy availability of huge data.
3. Improved processing time.

**Cons of using Yahoo dataset**
1. The dataset consists of questions, but the exact answer cannot be fetched.
2. It is known fact that there is not particular answer for a question and there may be many answer for a single question. So the proccess is unable to fetch exact answer.
3. Different answer are getting fetched for a particular cluster at different times.