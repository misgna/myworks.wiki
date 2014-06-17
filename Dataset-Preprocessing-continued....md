### Part 4: Computing co-occurrence from comments(reviews)
I downloaded list of stop words from [google code](https://code.google.com/p/stop-words/). There are three links listed on the [google code page](https://code.google.com/p/stop-words/). I downloaded the [latest version](http://tonyb.sk/_my/ir/stop-words-collection-2014-02-24.zip).

Basic steps I followed to remove stop words from the reviews:
* load business_id and reviews
* tokenize reviews
* remove stop words
* store list of words for each business