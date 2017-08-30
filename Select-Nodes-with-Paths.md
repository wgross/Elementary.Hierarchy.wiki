To select a node from all the nodes of an hierarchy it has to provide a selection criteria. This can be one or multiple attributes which depend obviously on the problem domain the node implements. In addition to this node attributes the position of the node may be part of these selection criteria. This means: The selection criteria provided by the node are not unique for all nodes but they are unique if they are found in the set of child nodes of a parent node which is also selected from the children of its parent nodes and so on.  

There are two was to creazes pathes

**Option 1: Provide a HierachPath<TKey> instance and implement the IHasIdentifiableChildNodes interface**  

** Option 2: Provode a path of selection delegates**  

 