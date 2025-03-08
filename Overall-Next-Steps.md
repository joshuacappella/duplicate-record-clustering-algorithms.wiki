# Overall Next Steps 

* Read our wiki and docs (lol hello 👋 )

* Hook up output data of algorithms to input data of cluster_relations 

* Format minHash to potentially run on its own and generate pairs, then compare the results of cluster_relations to minHash to see if the accuracy of multiple methods vs slow speed tradeoff is really worth it 

* Trie is slightly buggy. Could debug more

* Implement methods in Kardia (which uses SQL and C functions rather than our C++ and Python code...unless there’s a way to call/hookup external methods to Kardia (running the algorithms on the Kardia VM as an automated task that exports the grouped pairs to a file or SQL table be read in by Kardia’s exhaustive duplicate checking?) 

* OR just start over and research your own clustering methods. 😉 We didn’t delve into machine learning methods. Those could be interesting if they’re both as effective and fast as other implementations 

**That’s All SnowFolks!**