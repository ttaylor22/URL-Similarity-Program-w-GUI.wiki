# URL-Similarity-Program-w-GUI 

The program reads 1000 data sources -- web pages or other (text) data accessible with a URL. It seeds this with one or more root URLs, and then recursively add more. For each source, the program maintains at least the frequencies of keys; normally space/symbol-delimited words, but possibly other features, as discussed in class. It does so separately (or with different weights) for normal text vs (meta tags).
The user can enter any other URL and the program reports which other known source is most closely related, using a similarity metric such as weighted cosine vector.

It uses a custom persistent hash table class implement for maintaining per-source key frequencies and encrypting data using Huffman's compression/decompression algorithm.  
As well is equipped with Swing for the GUI and uses library networking components for accessing web pages. Thus, using (non-JDK) library HTML parser (jSoup).

It even implements a B-tree-based cache for data sources (web pages) and pre-categorize keys into 5 to 10 clusters using k-mediods.

The program also records connectivity across sites. It allows a user to select any page and displays graphically the shortest (weighted by any similarity metric) path between that page and the nearest (reachable) cluster center.
Also, checks if any cached pages change since loading and update if necessary.
