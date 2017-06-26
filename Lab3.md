# LAB3

## TASk 1: Generate theoutput (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

Input:

Doc#1: The dog saw John in the park

Doc#2: The little bear saw the fine fat trout in the rocky brook.

Doc#3: The dog started chasing John.

Doc#4: The little bear caught a fish in the rocky brook.

Tasks:

a.Find out the top TF-IDF words for the above input.

b.Find out the top TF-IDF words for the lemmatized input

c.Find out the top TF-IDF words for the n-gram based input.

**TF-IDF for Input**

(park.,0.9162907318741551)

(fine,0.9162907318741551)

(started,0.9162907318741551)

(John.,0.9162907318741551)

(fat,0.9162907318741551)

(caught,0.9162907318741551)

(chasing,0.9162907318741551)

(fish,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(John,0.9162907318741551)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(saw,0.5108256237659907)

(brook.,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)

(the,0.22314355131420976)

(The,0.0)

**TF-IDF for lemmatized Input**

(fine,0.9162907318741551)

(park,0.9162907318741551)

(fat,0.9162907318741551)

(catch,0.9162907318741551)

(fish,0.9162907318741551)

(chase,0.9162907318741551)

(start,0.9162907318741551)

(a,0.9162907318741551)

(trout,0.9162907318741551)

(see,0.5108256237659907)

(rocky,0.5108256237659907)

(little,0.5108256237659907)

(brook,0.5108256237659907)

(John,0.5108256237659907)

(bear,0.5108256237659907)

(dog,0.5108256237659907)

(in,0.22314355131420976)
(the,0.0)
(.,0.0)


**N - Gram Input**

(f,1.0216512475319814)

(l,1.0216512475319814)

(d,1.0216512475319814)

(b,1.0216512475319814)

(p,0.9162907318741551)

(u,0.5108256237659907)

(J,0.5108256237659907)

(y,0.5108256237659907)

(w,0.5108256237659907)

(g,0.44628710262841953)

(k,0.44628710262841953)

(c,0.22314355131420976)

(s,0.0)

(e,0.0)

(h,0.0)

(a,0.0)

(t,0.0)

(n,0.0)

(T,0.0)

(o,0.0)

(i,0.0)

(r,0.0)

(,0.0)

(.,0.0)

## TASK 2 : Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words

a.Try without NLP

b.Try with Lemmatization

c.Try with NGrams## 

Compare the results from (a) , (b) and (c) 

**For proper comparision, here I am considering simple dataset**
Doc1: KDM is mainly about text data management.
Doc2: KDM is very intresting subject.
Doc3: KDM is very useful.

**Step 1**: 

**Step2**: Words that can me lemmatized in the above dataset are:

mainly -> main
intresting -> intrest


## TASK 3 : Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questionsand answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.
a.Use the Question Type(https://en.wikipedia.org/wiki/Interrogative_word).Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo AnswerDemo (https://answers.yahoo.com/). See additional details based Tutorial 3 PPTb.Q&A System