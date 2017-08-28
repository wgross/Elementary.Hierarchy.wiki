Node traversal is about visiting all nodes of a hierarchical structure. Picking is selecting a single node from the tree. The process of picking provided by Elementary Hierarchy resolves around the concept of a path. 

As a generalize approach Elementary Hierarchy provides picking of nodes with a path made of selection delegates mapping a nodes child nodes (IEnumerable<TNode>) to a tuple (bool,TNode). The bool tuple member specifies if the path item could be resolved on the given node. This kind of path is supported by the picking algorithms:

* DescendantNodeAt
* DescendantNodeAtOrDefault
* DescendAlongPath







 