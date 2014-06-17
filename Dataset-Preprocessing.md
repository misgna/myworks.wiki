###Techonolgy
In this work, I am going to use technologies commonly used for Big Data analysis. [Apache Hadoop](http://hadoop.apache.org/) a platform that provides HDFS and MapReduce, [Apache Pig](http://pig.apache.org/) a platform that provides a simple data processing program to use MapReduce implementation of Hadoop and [Apache Mahout](https://mahout.apache.org/), a machine learning tool that uses MapReduce implementation. Apache Pig and Mahout runs over Hadoop.

###Part 1: Collecting tags
By extracting business_id and categories from each business a new transaction is created. A transaction will have the following description:

`C7ocuI_OEIsSCCMbXO9E9g	"Department Stores","Fashion","Shopping"`

The first entry is business_id and the next list of entries are tags.
The Apache Pig script is available [here](https://github.com/misgna/myworks/blob/master/business_tags.pig).
###Part 2: Co-occurrence of tags
As you have seen from the above we have list of transactions. To get co-occurred tags we need to apply frequent item mining algorithms. The common algorithms are apriori and frequent pattern growth algorithm. Since I am using Mahout and Hadoop, I will use frequent pattern growth algorithm which is implemented in Mahout. Here is the command to run the Mahout frequent pattern growth algorithm

`mahout fpg -i tags -o patterns -k 50 -method mapreduce -regex '[\,]' -s 2`

* fpg stands for frequent pattern growth algorithm
* -i is input file
* -o is output direcotry
* -k is top k tags
* -method to be in use mapreduce or sequential
* -regex is regular expression to detect tags separators
* -s is minimum support

After running the above command 3 directories and 1 file will be created. fList file contains all tags and their frequency sorted in descending order that supports the minimum threshold. And frequentpatterns directory contains a file(starts with part-r|m-00000) which has frequent itemsets with their frequency.
I classified the itemsets into five categories.

To check out top 10 results:

`mahout seqdumper -i patterns/frequentpatterns/part-r-00000`

The output of the above Mahout command looks like:

`Key: afghan: Value: ([restaurants, afghan],5), ([restaurants, indian, pakistani, afghan],2)`

This result shows tags that appeared with a given key and their frequency. For example, the above result can be described as the following: afgan appeared with restaurants 5 times and it appeared with restaurants, indian, and pakistani at the same time twice. The whole result is available [here](https://github.com/misgna/myworks/blob/master/frequentpatterns). 

###Part 3: Association Rule
The above result gives frequent tag set and their frequency. I want to categorize the tags into five categories(restaurant, accommodation, sport centre, entertainment and transportation). As it is stated above, Mahout FPG stores the result as key and value. Key is the tag and value is tags that appear with key and their frequency of appearance together. So, what I did is I look for a key 'restaurant' and take all the values and compare their confidence. 

It is possible a tag to appear in multiple categories but it may not be distinguish a category well. Then I decided a tag should be in one category. When there is a tag appeared in multiple categories I checked it's confidence. Based on its confidence a tag will be categorized into the five categories or will be removed if it is neutral. The source code is available [here](https://github.com/misgna/myworks/blob/master/association_rule.py) as well as the result is also [here](https://github.com/misgna/myworks/blob/master/association_rule_result.txt).

In this work, co-occurrence tags are taken if they have at least 0.5 confidence. Here are the tags I selected from all the tags to define a business category:

`restaurants = ['restaurants', 'nightlife', 'sandwiches', 'brunch',  'american (traditional)', 'american (new)', 'pizza', 'fast food',' mexican, bars', 'chinese', 'sports bars', 'breakfast', 'mediterranean', 'japanese', 'delis', 'tex-mex', 'chicken wings', 'salad', 'buffets', 'barbeque', 'asian fusion', 'bagels', 'steakhouses', 'diners', 'sushi bars', 'hot dogs', 'burgers', 'lounges']`

`entertainment = ['entertainment', 'arts', 'music venues', 'performing arts', 'cinema', 'art galleries', 'festivals', 'arenas', 'stadiums', 'blues', 'arcades', 'wineries', 'casinos']`

`accomodation = ['travel', 'hotels', 'services', 'event planning', 'event spaces', 'venues', 'resorts', 'breakfast', 'bed', 'hot air balloons', 'horseback riding', 'campgrounds']`

`sport = ['gyms', 'fitness', 'instruction', 'trainers', 'boot camps', 'sports clubs']`

`transport = ['transportation','airport shuttles','taxis', 'limos','airlines','public transportation']`

Using the above tags I classified the tags into six categories. From 15,585 business only 7,256 business are classified into the five categories the rest are classified into others. The categories code is available [here](https://github.com/misgna/myworks/blob/master/category.py). To check the result of the code click [here](https://github.com/misgna/myworks/blob/master/category_result.txt).