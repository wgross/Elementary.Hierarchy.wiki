Node traversal is about visiting all nodes of a hierarchical structure. Selecting a single node from the tree based on properties of the node which make it uniquely identifieable. 

As a generalized approach Elementary Hierarchy provides picking of nodes with a path made of selection delegates mapping a nodes child nodes (IEnumerable<TNode>) to a tuple (bool,TNode). The boolean tuple member specifies if the path item could be resolved on the given node. This kind of path is supported by several of the path accessor algorithms:

* DescendantNodeAt
* DescendantNodeAtOrDefault
* DescendAlongPath







 