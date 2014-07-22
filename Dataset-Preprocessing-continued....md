### Part 4: Computing co-occurrence from comments(reviews)
Here are the steps I followed when I compute co-occurrence for reviews:
* Extract business_id, stars and review from review file using [Pig](https://github.com/misgna/myworks/blob/master/review_rating.pig).
* Tokenize and remove stop words from the reviews using [Python](https://github.com/misgna/myworks/blob/master/tags_from_review.py). In my python script, I used [NLTK](http://www.nltk.org) for tokenization and stop words removal. By taking business_id and the tokens I computed the co-occurrence. I set the minimum support to 10 and the result is [here](https://raw.githubusercontent.com/misgna/myworks/master/frequentpatterns_from_review). The result is not good.

### Part 5: Sentiment Analysis
I classified the reviews as positive and negative. In the dataset, there are ratings and reviews. I did this classification in two different ways. 

1. Using ratings: I classified the reviews as positive if the rating is bigger than or equal to 3, negative otherwise.
2. Using positive and negative look-up dictionary: I downloaded positive and negative opinion words from [Bing Liu](http://www.cs.uic.edu/~liub/FBS/opinion-lexicon-English.rar) and check if a review contains a word from the positive or negative dictionary. I compared the number of positive and negative words appearance in a review.

At last, I compared the two above results and the accuracy is 85%. The accuracy is computed as the following:
count number of positive opinions appeared in a review and store it in posCount and negative opinions in negCount. If the number of positive opinion words appearance is greater than  negative opinion words appearance so then it's rating is greater than or equal to 3 otherwise it's rating is less than or equal to 2. [Here is the [source code](https://github.com/misgna/myworks/blob/master/opinion_mining_using_dict.py)]

### Part 6: Keyword from reviews
To extract opinion words from reviews I did POS tagging and extract adverbs, nouns, noun phrases, adjectives and adjective phrases. I got list of intensifiers, potential feature candidate words and opinion words from reviews. Check out the raw [result](https://github.com/misgna/myworks/blob/master/pos_tagging_result) that has rating 5. The keywords contain features as well as opinion words. According to M. Hu and B. Liu, work on "Mining opinion features in customer reviews" stated nouns and noun phrases describes aspect or feature of a product and adjective or adjective phrases describes opinion words. As it is described on the paper, I extracted the nouns and noun phrases and extract the most frequently used features from restaurant and categorize the words according word similarity using wordnet. The next step is to look into the reviews that contain those features and nearby adjective or adjective phrases. This means the noun or noun phrase represents the product feature and the adjective or adjective phrase will hold the opinion of the reviewer.
