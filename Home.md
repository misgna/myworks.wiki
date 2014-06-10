Welcome to the myworks wiki!
## Apache Pig
Apache Pig is one of efficient way to preprocess your data on distributed system or local machine.
The main advantage of Pig is, it provides a platform to write simple scripts that uses MapReduce programming paradigm. 
On my work, I am going to use Apache Hadoop as a platform to process my dataset and to run Apache Pig and Mahout over it.
-----
##Part 1: Collecting tags(Co-occurrence of tags)
By extracting business_id and categories from each business a new transaction is created. A transaction will have the following description:
`C7ocuI_OEIsSCCMbXO9E9g	"Department Stores","Fashion","Shopping"`
The first entry is business_id and the next list of entries are tags.
The Apache Pig script is available [here](https://github.com/misgna/myworks/blob/master/business_tags.pig).
