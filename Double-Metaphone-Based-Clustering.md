Double Metaphone is a phonetic hashing algorithm. The concept of phonetic hashing is that it generates a phonetic pronunciation for a word, which allows multiple words to be grouped together (e.g. Noah and Noa), even if they are spelled differently or have typos.

This algorithm can be used as a clustering method for specific clusters, like MinHash. However, unlike MinHash, which can excel at locations and email addresses, Double Metaphone excels specifically with names, and does an even better job with different spellings of the same name. The rest of this page goes over the pros and cons of Double Metaphone, explaining what type of data it is suited for, and how it compares to the performance of MinHash. This page also gives a pictorial explanation of how Double Metaphone works.

# Pros

- Fast: time complexity is O(k) for data hash computation, where k is the number of characters in an input word.

- Memory usage: O(2n) (O(n) if only a single pronunciation is considered)

- Double Metaphone excels greatly multi-word first or last names (e.g. John vs John Joseph Jr.), which MinHash might not cluster together.

- Double Metaphone works well on names with multiple possible spellings (e.g. Stephen vs Steven), which MinHash might struggle with at times.

# Cons

- Double Metaphone may fail on nicknames (e.g. John vs Johnathan), which MinHash might catch better

- Double Metaphone does not work as well on locations or email addresses, as these often do not have a set pronunciation, and can be easily minced.

- Double Metaphone generates a second pronunciation about 33% of the time (tested using a dataset of 300 million entries), which can slow down cluster aggregation during the HCS stage.

# Other notes 

Double Metaphone is one of the newest phonetic clustering algorithms. However, its author created a newer version called Metaphone 3 that clusters results with 99% accuracy (which works better for locations and nicknames), as opposed to the low 90% accuracy of Double Metaphone's clusters. The reason we cannot use Metaphone 3 is because it is only commercially available, and requires a $500 commercial purchase to be used, which makes it infeasible for our use case.

# Implementation 

To test out Double Metaphone, I discovered and cloned Stephen Lacy's modification of the algorithm which demonstrates improved efficiency and accuracy over the original algorithm developed by Lawrence Philips. The public repository for Stephen Lacy's implementation of Double Metaphone in C++ can be found [[here|https://github.com/slacy/double-metaphone]].

# Diagram

![Double Metaphone Flow (1) drawio](https://github.com/user-attachments/assets/15ce9ebe-c114-4b82-8e5e-6717d825f324)

# Resources 
ChatGPT, in addition to [[this|https://www.informit.com/articles/article.aspx?p=1848528]] article was helpful in further understanding the algorithm.

Chart made using draw.io