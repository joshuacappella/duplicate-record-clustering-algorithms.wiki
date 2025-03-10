# Diagram
![Cluster_Relations_Flowy drawio (2)](https://github.com/user-attachments/assets/1725efc7-eee0-4cc8-836e-f8a579acc948)


Take the outputs of clusters of each algorithm, modified to produce the id's of each entry rather than the fields, and input them into cluster_relations.py to track which entries were grouped multiple times. 

## Potential Performance: 

Time Complexity:  O(m * (n(n-1)) / 2), where m is the number of clusters and n is the number of entries in a cluster 

Time Complexity of HCS for FYI’s sake: O (2n * f(n,m)) 

## Pros 

Potentially higher accuracy for grouping pairs together that actually should be together since multiple methods identified them as similar.


## Cons 

Slower time complexity than Kardia's existing sliding window approach which is O(n). This method's approach is approximately O(m * (n(n-1)) / 2). m is the number of clusters in the dictionary, n is the numbers of entries in a given cluster list.

Example only demonstrates a simple use case and does not currently output the data in a format that is easily consumable by Kardia

Records EVERY occurrence of an entry in a dictionary of clusters. This means that with a threshold of 2, entries might be grouped together too quickly since they can show up in multiple clusters within a single dictionary. Despite this possibility, our original intention for using this method should still hold, which is to declare two entries worthy of grouping if they show up in a cluster under multiple algorithms (if both minHash and Double Phenotype identify entry ID's 1 and 3 as clustered for instance)


## Other notes 

Definitely should be fine-tuned. Mess with the threshold. Change the inputs. Go ham Sam.


## Implementation Strategy

Strategy For Property Cluster Relations Algorithm: 

_Assuming each algorithm creates a property cluster list/HashMap of lists. Each list contains the indices of the entries associated with that property cluster _

```python
# Determine threshold for how many properties two entries need to have in common to be considered duplicates 
# Call each map and operate on each list 
# For each key of the map, operate on the list by creating maps to count association for each entry 
     # The keys for these association maps should be the IDs of each possible entry in the database 
     # For each index within the list, 
         # if list.length == 1, do nothing, 
         # if list.length > 1, declare the current index the target 
             # For each index after target 
                 # add one to the association counter for the association map  
                 # entry for the given index 
                 # if counter is now == threshold, save pair (target, index we’re on after target) to final list 
# Return list
```

An python example of this method can be found in this repository [[here|https://github.com/joshuacappella/duplicate-record-clustering-algorithms/blob/main/cluster_relations.py]]

## Resources 

ChatGPT suggested parts of this method within an overall approach that uses some graph theory. The algorithm we think it pulled from was called the [H]ighly-[C]onnected-[S]ubgraphs Clustering Algorithm


## Next steps 

* Could hook up output data of algorithms to input data of cluster_relations.py for a full test run of the process

* Implement in Kardia or figure out if there's a way to call the code we've written 