### Part 4: Computing co-occurrence from comments(reviews)
Here are the steps I followed when I compute co-occurrence for reviews:
* Extract business_id, stars and review from review file using [Pig](https://github.com/misgna/myworks/blob/master/review_rating.pig).
* Tokenize and remove stop words from the reviews using [Python](https://github.com/misgna/myworks/blob/master/tags_from_review.py). In my python script, I used [NLTK](http://www.nltk.org) for tokenization and stop words removal. By taking business_id and the tokens I computed the co-occurrence. I set the minimum support to 10 and the result is [here](https://raw.githubusercontent.com/misgna/myworks/master/frequentpatterns_from_review). The result is not good.

### Part 5: Sentiment Analysis
I classified the reviews as positive and negative. In the dataset, there are ratings and reviews. I did this classification in two different ways. 

1. Using ratings: I classified the reviews as positive if the rating is bigger than 3, negative if it is less than 3 and neutral if it is 3.
2. Using positive and negative look-up dictionary: I downloaded positive and negative [opinion words](http://www.cs.uic.edu/~liub/FBS/opinion-lexicon-English.rar) and check if a review contains a word from the positive or negative dictionary. 

### Part 6: Keyword from reviews
To extract keywords from reviews I did POS tagging and extract adverbs, verbs and adjectives. I got list of intensifiers and features from reviews rated as 5. Check out the raw [result](https://github.com/misgna/myworks/blob/master/pos_tagging_result).
