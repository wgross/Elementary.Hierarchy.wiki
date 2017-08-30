# IHasChildNodes

Implement this interface to tell a traversal algorithm how to descend into a hierarchy (move away from the root node).  
**Example:**

    public class Node : IHasChildNodes<Node>
    {
      private readonly Node[] _childNodes;

      public IEnumerable<NOde> ChildNodes => _childNodes;
      public IHasChildNodes => _childNodes.Any();
    }

IHasChildNodes enables the traversal algorithms:
* Children()
* Descendants()
* DescendantsAndSelf()
* Leaves()

# IHasParentNode

Implement this interface to tell a traversal algorithm how to ascend in a hierarchy (move towards the root node).  
**Example:**

    public class Node : IHasParentNode<Node> 
    {
      private readonly Node _parent;

      public Node Parent => _parent;
      public bool IHasParentNode => _parent != null;
    }

This enables the traversal algorithms:
* Parent()
* Ancestors()
* AncestorsAndSelf()

# IHasParentNode and IHasChildNodes

Implementing both interfaces enables sideways traversal algorithms like:
* PreviousSiblings()
* NextSiblings()

# IHasDescendantNodes

Implement this interface if descending along the IHasChildNodes interface is too slow in your specific hierarchy implementation. This might happen if the child nodes have to be retrieved into the memory from a slower storage like a database for example. If your node implementation provides this interface all descending traversal algorithm favor calling it over IHasChildNodes.  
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

IHasDescendantNodes enables the same traversal algorithms as IHasChildNodes but none of the algorithms traverse by calling IHasChildNodes.ChildNodes.
* Children()
* Descendants()
* DescendantsAndSelf()
* Leaves()

# IHasIdentifiableChildNodes

Implement this interface to enable traversing along a path of node identifiers. 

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

These algorithms requires as an input a collection of ids (path segments). To help with managing the Elementary.Hierarchy provides a class HierarchyPath.  

**Example:**  

    // create a string path
    var path = HierarchyPath.Create("a","b","c");

    // parse path from its string representation
    var path = HierarchyPath.Parse(path: "a/b", separator: "/");

    // provide a root path
    var path = HierarchyPath.Create<string>();