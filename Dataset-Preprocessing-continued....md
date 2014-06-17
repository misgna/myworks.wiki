### Part 4: Computing co-occurrence from comments(reviews)
I downloaded list of stop words from [google code](https://code.google.com/p/stop-words/). There are three links listed on the [google code page](https://code.google.com/p/stop-words/). I downloaded the [latest version](http://tonyb.sk/_my/ir/stop-words-collection-2014-02-24.zip).

Basic steps I followed to remove stop words from the reviews:
* load business_id and reviews
* tokenize reviews
* remove stop words
* store list of words for each business

### Part 5: Sentiment Analysis
I classified the reviews as positive and negative. In the dataset, there are ratings and reviews. I did this classification in two different ways. 

1. Using ratings: I classified the reviews as positive if the rating is bigger than 3, negative if it is less than 3 and neutral if it is 3.
2. Using positive and negative look-up dictionary: I downloaded positive and negative [opinion words](http://www.cs.uic.edu/~liub/FBS/opinion-lexicon-English.rar) and check if a review contains a word from the positive or negative dictionary. 
