Community Detection Algorithm Analysis

OVERVIEW

This project focuses on the analysis and comparison of different community detection algorithms in social networks. Using graph theory and network analysis techniques, it explores how nodes in a network are grouped into communities based on their connectivity patterns.

The project implements and compares four community detection algorithms: Louvain, Girvan–Newman, Clauset–Newman–Moore (CNM), and Max–Min using the Dolphin Social Network Dataset.


ALGORITHMS IMPLEMENTED

1. Louvain Algorithm: Identifies communities by optimizing modularity.

2. Girvan–Newman Algorithm: Detects communities by progressively removing edges with high betweenness centrality.

3. Clauset–Newman–Moore (CNM): Uses a greedy modularity optimization approach to identify communities.

4. Max–Min Algorithm: Implements a max–min approach to community detection.


DATASET

The project uses the Dolphin Social Network Dataset, represented as a graph in GML format.

- Nodes represent individual dolphins.
- Edges represent social associations between dolphins.


TECHNOLOGIES USED

- Python
- NetworkX
- python-louvain
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook


PROJECT STRUCTURE

Community-Detection-Algorithm-Analysis/
|
|-- AlgorithmsImplementation.ipynb
|-- community_detection_results.json
|-- dolphins.gml
|-- requirements.txt
|-- README.md


EVALUATION AND RESULTS

The implemented algorithms are evaluated using modularity scores to compare the quality of the detected communities.

Modularity Comparison

Algorithm                  Modularity Score
Louvain                    0.518828
Newman-Girvan              0.378703
CNM                        0.495491
Max-Min                    0.391816


KEY OBSERVATION

The Louvain algorithm achieved the highest modularity score of 0.518828, followed by CNM (0.495491), Max-Min (0.391816), and Newman-Girvan (0.378703).

This comparison highlights the differences in community structures identified by the four algorithms on the Dolphin social network.


AUTHOR

Vinay Varma
