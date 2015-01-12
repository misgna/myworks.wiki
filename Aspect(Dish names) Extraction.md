On this xxx, we presented how to extract features. We need to identify aspects which are dish names. In this work, we use knowledge base to identfy if an aspect is dish name or not. 

[Wikipedia](wikipedia.org) is an online, free encyclopedia. Its contents are generated collaborativly by the people who use it. It has information about different knowledge areas.

By checking the definition of the aspects on wikipedia, we identify the dish names. Assuming if a document contains food, drink or dish in its content it is a dish name or related to food. But this Assumption do not generate good result it leads to the inroduction of false positives. We removed aspects related with food but not a dish name manually. Using wikipedia narrows down the result in a factor of 100. It is easy to filter manually the output of the aspects from wikipedia.
