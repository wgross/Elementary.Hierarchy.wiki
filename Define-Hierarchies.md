# Two Ways to Define Hierarchies

To enable the traversal algorithms of Elementary.Hierarchy you have to provide a definition how the hierarchy structure is defined or more specific: How can the algorithm find parent and child nodes of a given node. 

**Option 1: [[Implement the interfaces of Elementary.Hierarchy|Elementary.Hierarchy Interfaces]]**  

This is the most obvious was to do this: Elementary.Hierarchy provides several interfaces like IHasChildNodes for example.
Every interface yo implement by a class or struct enables some of the traversal algorithms. Traversion away from the root node requires an implementation of IHasChildNodes, traversing in direction to the root node requires the implementation of IHasParentNode and so on.  

The disadvantage of this solutions is: It is invasive and works only if you control the implementation of the data structures that make up the hierarchy. 

**Option 2: Provide delegates to the traversal algorithms which can be called back for required information about the nodes.**   

The information required by the traversal algorithms in quiet simple: get the parent node of a given node or get the child nodes of a given nodes is sufficient in most cases. For downward traversal the information can be provide by a delegate of type: Func<TNode,IEnumerable<TNode>> which maps a node instance to a collection of child nodes instances. For traversal to the root node a delegate Func<TNode,TNode> may provide all the information needed.  

This allows you to avoid the invasive interfaces of Elementary.Hierarchy completely. Actually these algorithm implementations are used internally by the traversal algorithms which accept the node interfaces.

 



