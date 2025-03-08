A trie data structure is a tree variant. By using a fixed number of characters from the front of each property, groupings can be formed from similarities.

This algorithm can be used as a clustering method for property types which are less prone to typos or different spellings, such as email addresses, phone numbers, or street addresses.

# Pros 

- Fast: time complexity is O(k) for data entry, removal, and deletion, where k is the number of characters in an input word. We recommend using a fixed number of characters from the front of each entry, such as the first 4 characters in a phone number or last name. This will produce groupings at the bottom of the trie, which are the property groupings.

- Memory usage: O(n)


# Cons 

- Does not handle typos or different spellings of names. For example, Catie and Katie would not be grouped together since their first letter differs.


# Other notes 

Extensive testing incomplete, but promising for performance.

Threshold: How close entries need must be to be considered potential duplicates. Higher character count reduces false positives but reduces groupings of alternate spellings.

 

# Implementation 

C++ 11 was used to make a quick prototype using an unordered map, which worked perfectly well on sorted sets, but was inconsistent on the provided test data. 

# Diagram
 
![Trie](https://github.com/user-attachments/assets/9c828bcc-fdd9-4538-b8f9-f61f1b353426)


# Resources 
Gemini was helpful in further understanding and C++ 11 implementation help. 


This source was helpful in helping me understand it: https://www.kirupa.com/data_structures_algorithms/tries_prefix_tree.htm

Chart made using draw.io