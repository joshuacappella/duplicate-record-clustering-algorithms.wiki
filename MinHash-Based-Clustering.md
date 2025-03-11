MinHashing is a locality sensitive hashing algorithm. The concept of locality sensitive hashing is that it generates similar hashes for similar inputs.

This algorithm can be used as a clustering method for specific properties (Like double metaphone). It could also be used as an alternative to clustering entries based on properties and then combining those clusters. The rest of this page focuses on the use case of replacing the property clustering and HCS variation algorithm.

# Pros 

- O(n) time to compute hashes for all entries. Close to O(1) time to look up buckets an item fits into. 

- Avoids property cluster algorithm ([[Associated map pariwise clustering|Associative Map Pairwise Clustering]]) by using a single algorithm to cluster data taking all properties into account. 

# Cons 

- Lower quality results than clustering algorithms operating on single property 

- From limited testing, it sometimes splits clusters that should be together into multiple clusters

# Other notes 

Will require tuning of parameters to get optimal results 

Permutations: Higher has better quality but is slower 

Threshold: How close entries need must be to be considered potential duplicates. Higher reduces false positives but may exclude actual duplicates. 

 

# Implementation 

I used the datasketch python library in my prototyping and testing. An example can be found in this repository [here](https://github.com/joshuacappella/duplicate-record-clustering-algorithms/blob/main/MinHash/minHash-example.py)

The approach for database clustering involved four main steps: 

1. Filter database properties and concatenate. We select which database fields are actually considered in the comparison. For example, the creating office or partner class fields have little bearing on determining if two entries are duplicates. Next, we concatenate the selected fields into one string that we can use in the shingling algorithm. 

2. Shingling. This step breaks down the string into two-character substrings. This is necessary because the hashing will basically be grouping together entries with more of these substrings in common. 

3. Hashing. Compute number of MinHashes as specified by the permutations value. Insert items into a hash table with a specified threshold to group entries together. 

4. Query hash table to get clusters 

# Diagram
 
![Diagram](https://github.com/user-attachments/assets/468ab6ae-a307-471b-9092-c52abf99a044)


# Resources 
ChatGPT was helpful in further understanding and python implementation help. 
This source was helpful in helping me understand it: https://www.pinecone.io/learn/series/faiss/locality-sensitive-hashing/

Chart made using draw.io 