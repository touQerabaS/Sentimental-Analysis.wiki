## Sentiment analysis related to the Students of MNSUA-Multan.
### Dataset Information:
                    We are creating a google form, contain blow question. And the separate links with students. After all, Dataset consisted of 80 instances.

Google form contains the following questions.

1.	Does Your Tutor take your class regularly?
2.	Does the lecture audible to you and you could easily understand it?
3.	Does your tutor know that you have a basic concept about the topic delivered by him/her?
4.	Does your tutor deliver basics concepts about the topic?
5.	Does your tutor change topic direction while explaining a specific topic during the lecture? if yes explain it.
6.	Did your tutor discourage you to ask questions during the class? Explain when?
7.	Do you think that tutor's language or pronunciation is a hurdle in understanding lectures?
8.	What are the factors that influence your learning in the class? e.g. bad quality projector?
9.	How did your tutor support your learning by using technology?
10.	Is tutor engage students in the lecture?
11.	Any Suggestions regarding data collection?

# Requirements
There are some general library requirements for the project and some which are specific to individual methods. The general requirements are as follows.
1.	numpy
2.	wordcloud
3.	vaderSentiment
4.	nltk
5.  pandas
6.  matplotlib
7.  textblob

The library requirements specific to some methods are:
sklearn for SVC, Naive bayes (BernoulliNB)


# Usage
Preprocessing:
Run Students_reviews.py <raw-csv-path> on both train and test data. This will generate a preprocessed version of the dataset.

