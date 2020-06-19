### Welcome to the gflo documentation!

repo structure [[library reference]](https://github.com/mims-harvard/decagon)
- examples
- datasets
- gflo (main library)

Create new static environment so that can push all libraries into requirements.txt

gflo functional requirements:
* load data (set requirements on how the data should be prepared, so users can pass in as arguments -- should be generalized!)
* graph prediction: based on historical flows and geometric ML models, predict future flow graphs [[1]](https://github.com/rusty1s/pytorch_geometric) [[2]](https://github.com/bknyaz/graph_nn) [[3]](https://github.com/packyan/Learning-Pytorch-Geometric/blob/master/GCN_Demo/GCN_Demo.ipynb) [[4]](https://github.com/hei4/study-pytorch-geometric/blob/master/scripts/study_node_classification.ipynb) [[5]](https://colab.research.google.com/github/zaidalyafeai/Notebooks/blob/master/Deep_GCN_Spam.ipynb#scrollTo=FyyfCGZimtX2)
* circular graph visualization :: sub arguments: hold specific node label constant (pass in list of nodes) and color code it (lists), number of nodes to show in a graph, 
* Ford–Fulkerson algorithm (max possible flow that can flow from node A to B) [[1]](https://github.com/odubno/ford-fulkerson-max-flow) [[2]](https://networkx.github.io/documentation/networkx-1.9/reference/generated/networkx.algorithms.flow.ford_fulkerson.html)
* link prediction [[1]](https://github.com/UdiBhaskar/Social-Network-Graph-Link-Prediction/blob/master/Social%20network%20Graph%20Link%20Prediction%20-%20Facebook%20Challenge.ipynb)