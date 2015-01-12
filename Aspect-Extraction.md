Reviews contain features and their corresponding opinions. The features are the factors that user like or expect to get from the item. When a user gives reviews by mentioning certain features, it means that he/she is concerned about that feature. 

As it is presented on the Yelp Dataset Aanalysis, 69% of the reviews are about restaurants. This work focuses on extracting food/dish names from the reviews.

I extract aspects/features from the reviews as it is used on [Hu[2004]](http://dl.acm.org/citation.cfm?id=1014073). 

1. POS Tagging: Extract words which are noun and noun phrases
2. Create transaction file
3. Generate frequent itemsets with minimum support 1%

As a result, I found few aspects because of the minimum support. There are 780,502 transactions and less frequent aspects so it will be less than the threshold. 

As it is shown in the [result](https://github.com/misgna/myworks/blob/master/frequentfeatures), I found only 10 aspects.

`time, restaurant, order, thing, service, men, food, place, staff, price`

But there are more features to be added to the above list. The first approach it to lower the minimum support.



[Next](https://github.com/misgna/myworks/wiki/Aspect(Dish-names)-Extraction) 