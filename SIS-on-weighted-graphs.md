This repository contains code to process weighted graphs from [Netzschleuder](https://networks.skewed.de/?tags=Weighted) to export them in a  format supported by the [ERODE](https://www.erode.eu/) tool. We create an ODE system (in reaction network format):
- We consider a simple SIS dynamics over a weighted graph
  - Each node _i_ corresponds to an individual
    - It is mapped into 2 variables _Si_ and _Ii_, denoting the probability of being susceptible/infected for that individual
  - An individual _i_ can infect only individuals _j_ for which there is an edge in the graph.

Please open the following jupyter lab notebook on Google colab and run it.
- Please click on this badge: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andrea-vandin/WeightedGraphsNetzschleuder/blob/main/WeightedGraph_to_SISERODE.ipynb)