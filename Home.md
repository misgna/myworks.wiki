Welcome to the myworks wiki!
## Apache Pig
Apache Pig is one of efficient way to preprocess your data on distributed system or local machine.
The main advantage of Pig is, it provides a platform to write simple scripts that uses MapReduce programming paradigm. 
On my work, I am going to use Apache Hadoop as a platform to process my dataset and to run Apache Pig and Mahout over it.

###Part 1: Collecting tags
By extracting business_id and categories from each business a new transaction is created. A transaction will have the following description:

`C7ocuI_OEIsSCCMbXO9E9g	"Department Stores","Fashion","Shopping"`

The first entry is business_id and the next list of entries are tags.
The Apache Pig script is available [here](https://github.com/misgna/myworks/blob/master/business_tags.pig).
###Part 2: Co-occurrence of tags
As you have seen from the above we have list of transactions. To get co-occurred tags we need to apply frequent item mining algorithms. The common algorithms are apriori and frequent pattern growth algorithm. Since I am using Mahout and Hadoop, I will use frequent pattern growth algorithm which is implemented in Mahout. Here is the command to run the Mahout frequent pattern growth algorithm

`mahout fpg -i tags -o patterns -k 50 -method mapreduce -regex '[\, ]' -s 2`

* fpg stands for frequent pattern growth algorithm
* -i is input file
* -o is output direcotry
* -k is top k tags
* -method to be in use mapreduce or sequential
* -regex is regular expression to detect tags separators
* -s is minimum support