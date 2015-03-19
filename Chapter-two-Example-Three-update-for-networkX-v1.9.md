####CrispyBacon
import networkx as nx \n
g = nx.read_edgelist('0.edges') \n
-No longer works in networkX 1.9 worked in 1.7 \n
-sg = nx.connected_component_subgraphs(g)[0] \n
sg=nx.connected_component_subgraphs(g) \n
b=next(sg) #works \n
nx.radius(b),nx.diameter(b) \n
center = [node for node in b.nodes() if nx.eccentricity(b, node) == nx.radius(b)] \n
print(center) \n