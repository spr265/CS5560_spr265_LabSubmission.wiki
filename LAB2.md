# LAB 2

## TASK 1: Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.

Input:
The dog saw John in the park The little bear saw the fine fat trout in the rocky brook.
Spark Tasks:
a. Map vs FlatMap b. Map Reduce c. Group by Starting Letter (Draw diagram how the spark methods used changes
the data similar wordcount diagram as shown below)

**Map**: [ ['The','dog','saw','John','in','the','park'],['The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook'] ]

**FlatMap**:  ['The','dog','saw','John','in','the','park','The','little','bear','saw','the','fine','fat','trout','in','the','rocky','brook']

**MapReduce**: 
(park,1)
(fine,1)
(rocky,1)
(trout,1)
(bear,1)
(dog,1)
(little,1)
(The,2)
(fat,1)
(in,2)
(John,1)
(saw,2)
(the,3)
(brook.,1)

**WordCount**:
![](https://github.com/sujithaPuthana/CS5560_SujithaPuthana_LabSubmission/blob/master/Lab2/documentation/screenshots/word_count.JPG)

## TASK 2: Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).
.a. Write a function F in Java using CoreNLP to extract Lemmatized Words b. Call the function F from a Spark Transformation function c. Use 1 (c) diagram to guide the rest of the task.

## TASK 3: Create a simple question answering system as an extension of the dataset and tasks done in (2).  Continuation from Tutorial 1B. Make sure to use at least two
Spark Transformations and two Spark Actions.

a. Use the Question Type
(https://en.wikipedia.org/wiki/Interrogative_word). Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo Answer Demo (https://answers.yahoo.com/)
b. The three steps are the below diagram is going to be basic idea of your Q&A System
c. Start with Step I for the System, it will be easier to process data based on the question. [note that the first three (a), (b), (c) questions are same as the Tutorial 1(B)]
d. Spark Implementation for Step III in the above diagram (How to process the Data)
i. For Step III, Part 1 Reading Dataset: Use spark methods to read the dataset. (Hint:
Check Tutorial 2B ppt)
ii. For Step III, Part 2 Processing Dataset: Use the spark’s transformation and actions
to call the coreNLP function.
Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.