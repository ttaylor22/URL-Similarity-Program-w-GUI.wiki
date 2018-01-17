# URL-Similarity-Program-w-GUI 

CSC365 Assignment 1

Requirements

This assignment asks you to create a data categorization program.

•	The program reads 10 (or more) data sources -- web pages or other (text) data accessible with a url. The urls can be hardwired in the program, and (re)read when the program starts. Or you can use a site providing Random URLs. For each source, the program maintains at least the frequencies of keys; normally space/symbol-delimited words, but possibly other features, as discussed in class. It does so separately (or with different weights) for normal text vs ( metatags).

•	The user can enter any other URL, and the program reports which other known source is most closely related, using a similarity metric such as weighted cosine vector.
The presentation details are up to you. The implementation restrictions are:

•	Use library Collections for all data structures except for a custom hash table class you implement for maintaining per-source key frequencies. Read through the Collections tutorial first.

•	Use Swing, JavaFX, or Android components for the GUI. For Swing, read through the relevant parts of the Swing tutorial first.

•	Use library networking components for accessing web pages. See the Java networking with URLs tutorial. You can also use a (non-JDK) library HTML parser (such as jSoup), and/or word stemming components. But just using simple manual word extraction is also OK.

Assignment 2

This extends Assignment 1 using persistent data structures and additional similarity metrics. It requires two programs.
Loader

•	Create a B-tree-based cache for data sources (web pages or their data). Test with K==8.

•	Create a persistent hash table for each data source maintaining word frequencies (and optionally other metrics)

•	Preload, collecting at least 1000 sites. Seed this with one or more root URLs, and then recursively add more.

•	Optionally, pre-categorize keys into 5 to 10 clusters using k-means, k-mediods, or a similar metric. (You can instead perform categorization in the application program.)

Application

Extend Assignment 1 to display a category (cluster) and most similar key from the above data structures. Check (or use time bound) if any cached pages change since loading and update if necessary.

Assignment 3

1.	Extend Assignment 2 to record connectivity across sites. As a connectivity check, report the number of spanning trees (for any arbitrary node as initial starting point). Store persistently (possibly just in a Serialized file). Use caching as appropriate to avoid unnecessary reconstruction.

2.	Write a program (either GUI or web-based) that uses graph from step 1, allows a user to select any page, and displays graphically the shortest (weighted by any similarity metric) path between that page and the nearest (reachable) cluster center.

3.	Extra credit (for up to 50 lateness points for previous assignments): Persist data using a custom compression/decompression algorithm.

[http://gee.cs.oswego.edu/dl/csc365/](http://gee.cs.oswego.edu/dl/csc365/)