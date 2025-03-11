The goal of this project was to find duplicate entries in Kardia's database after the duplicate entries have already been made in less complexity than O(n<sup>2</sup>) time.

Kardia is a project by LightSys, which you can read about here: https://lightsys.org/?page=Kardia+and+Centrallix

The current duplicate finding method uses an algorithm that typically runs in O(n<sup>2</sup>) time, but condenses that algorithm to run on a small "window" which slides down the database. To understand how the old duplicate finding method works, view our wiki page [[here|Old Kardia Duplicate Finding Algorithm]].

[[Definitions]].

To find duplicates, we began by performing clustering on single properties such as first name, last name, or email. In other words, start by creating clusters of entries that have the same (or similar) first names, create clusters that have the same (or similar) last names, create clusters that have the same (or similar) email addresses. Three approaches were explored to perform this clustering this week:

1. Storage and retrieval of properties using a trie a fixed number of characters deep. Read more at: https://en.wikipedia.org/wiki/Trie, or for more insight into our method, view our wiki page [[here|Trie Based Clustering]].

1. Double Metaphone, which groups properties together based on their phonetic pronunciations. This works best for properties which have pronunciations, such as first and last names. Read more at: https://en.wikipedia.org/wiki/Metaphone#Double_Metaphone, or for more insight into our method, view our wiki page [[here|Double Metaphone Based Clustering]].

1. MinHash, which groups similar strings together based on how much they have in common. Read more at: https://en.wikipedia.org/wiki/MinHash, or for more insight into our method, view our wiki page [[here|MinHash Based Clustering]].

After all the database entries have had their properties grouped together, pairs of entries with two or more shared property clusters are identified for doing a more exhaustive comparison to identify duplicates. The algorithm that was chosen to perform this synthesis of properties between database entries is a variation of the Highly Connected Subgraphs (HCS) algorithm. The concept is: if two entries are in the same first name and last name cluster, they are likely to be duplicates. If two entries share the same first name cluster, but not other properties match, they're probably not duplicates. Read more at: https://en.wikipedia.org/wiki/HCS_clustering_algorithm, or for more insight into our method, view our wiki page [[here|Associative Map Pairwise Clustering]].

A visualization of the process is shown below:

![Highlighted_Clustering_Flow_Done](https://github.com/user-attachments/assets/c39b4433-a9ab-4d8b-a5fc-9212dce34259)


A promising alternative to clustering based on properties and using our HCS variation to combine the clusters is MinHashing. It may also be used on database entire entries to cluster them in one step. Learn more about this method [[here|MinHash Based Clustering]].

# Resources
Databases for names: 

-Kardia Database (Requires contacting LightSys to retrieve Virtual Machine Access)

-US Baby Names Taken by Social Security Applications (for testing first and last names) [[here|https://www.kaggle.com/datasets/kaggle/us-baby-names?select=NationalNames.csv]]

-List of nearly 5000 unique names (for testing similarly spelled names) [[here|https://github.com/dominictarr/random-name/blob/master/first-names.txt]]