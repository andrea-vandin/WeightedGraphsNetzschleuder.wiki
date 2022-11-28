This repository contains code to process weighted graphs from [Netzschleuder](https://networks.skewed.de/?tags=Weighted) to export them in a  format supported by the [ERODE](https://www.erode.eu/) tool
- The graphs are exported as linear ODEs: $\dot{x}(t) = Ax(t)$, with 
  - $A$ the adjacency matrix, and 
  - $x$ one variable per node in the graph

Please open the following jupyter lab notebook on Google colab and run it.
- Please click on this badge: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andrea-vandin/WeightedGraphsNetzschleuder/blob/main/WeightedGraph_to_LinearODEERODE.ipynb)