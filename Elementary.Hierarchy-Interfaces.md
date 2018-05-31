Traversal algorithms of Elementary.Hierarchy might be enabled by implementing the following interface contracts.

# IHasChildNodes

Implement this interface to tell a traversal algorithm how to descend to a nodes children (move away from the root node).  
**Example:**

    public class Node : IHasChildNodes<Node>
    {
      private readonly Node[] _childNodes;

      public IEnumerable<NOde> ChildNodes => _childNodes;
      public IHasChildNodes => _childNodes.Any();
    }

IHasChildNodes enables the traversal algorithms:
* [[Children()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#children]]
* [[Descendants()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#descendants]]
* [[DescendantsAndSelf()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#DescendantsAndSelf]]
* [[Leaves()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#leaves]]

# IHasParentNode

Implement this interface to tell a traversal algorithm how to ascend in a hierarchy (move towards the root node).  
**Example:**

    public class Node : IHasParentNode<Node> 
    {
      private readonly Node _parent;

      public Node Parent => _parent;
      public bool IHasParentNode => _parent != null;
    }

IhasParentNode enables the traversal algorithms:
* [[Parent()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#parent]]
* [[Ancestors()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#ancestors]]
* [[AncestorsAndSelf()|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Traversal-Algorithms#ancestorsandself]]

# IHasParentNode and IHasChildNodes

Implementing both interfaces enables traversal algorithms which move sidways through a hierarchy:

* PreviousSiblings()
* NextSiblings()

# IHasDescendantNodes

Implement this interface if descending using the IHasChildNodes interface is too slow in your specific hierarchy implementation. This might happen if the child nodes have to be retrieved into the memory from a slower storage like a database for example. If your node implementation provides this interface all descending traversal algorithm favor if it 
over IHasChildNodes.  

**Example**:

    public class Node : IHasDescendantNodes<Node>
    {
       public IEnumerable<TNode> GetDescendants(bool depthFirst, int maxDepth)
       {
          // Retrieve nodes data from storage to memory
          // and traverse them in memory...
          return RetrieveNodesFromStorage(this,depth:maxDepth).Descendants();
       }
    }

IHasDescendantNodes enables the same traversal algorithms as IHasChildNodes but none of the algorithms will traverse by calling IHasChildNodes.ChildNodes.
* Children()
* Descendants()
* DescendantsAndSelf()
* Leaves()

# IHasIdentifiableChildNodes

Implement this interface to enable traversing along a path composed node identifiers.

**Example**:

    public class Node : IHasDescendantNodes<Node>
    {
       private readonly Node[] _childNodes;
       public string Id { get; private set; }

       public (bool,Node) TryGetChildNode(string id)
       {
          var child = _childNodes.SingleOrDefault(n => n.Id == id);
          if(child!= null)
             return (true,child);
          return (false,null);
       }
    }

The interface enables algorithms like:  

* DescendantAt()
* DescendantAtOrDefault()
* TryGetDescendantAt()
* DescendAlongPath()