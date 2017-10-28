# Ancestors()

Enumerates all nodes from the given start node to the root node.

# AncestorsAndSelf()

A variant of Ancestors() which returns the start node as first node of the result set.

# Children()

Retrieves the child nodes of a given node.  
Calling the algorithm is not the same as calling IHasChildNodes.ChildNodes directly.
First is call IHasChildNodes.HasChildNodes to verify if child nodes exists to and if IHasChildNodes.ChildNodes still returns null it is converted to Enumerable.Empty to reduce the risk of raising NullReferenceExceptions.  

**Example with IHasChildNodes implemented:**

    using Elementary.Hierarchy;  

    var children = node.Children(); // is never null;

**Example with delegate implemented:**

    using Elementary.Hierarchy.Generic;  

    Func<string,IEnumerable<string>> getChildrenOfNode = ...;
    var children = "node".Children(getChildrenOfNode); // is never null

# Descendants()

Enumerates all descendant nodes under the start node.  

## Parameter maxDepth

The maximum depths of the traversal may be restricted. A depths of 1 means only the children of the start node, a depth of 2 retrieves the children and there children and so on. A depth of 0 returns always a empty set of nodes, a depth < 0 is undefined and raises an ArgumentException. The default value for maxDepth is int.MaxValue.

## Parameter depthFirst

The order of the returned node can be changed. By default the hierarchy is enumerated breadth first: at first the nodes of the children level are returned (left to right) afterwards the node of the grand children level and so on. Enabling depth first returns the left child of the star node first afterwards the left grandchild until the most left leaf is reached. Then the traversal continues with the next right sibling of the left leaf.  

**Example with IHasChildNodes implemented:**  

    using Elementary.Hierarchy;

    var descendants = node.Descendants(depthFirst:false, maxDepth:int.MaxValue); // call with the default parameters

**Example with delegate implemented:**

    using Elementary.Hierarchy.Generic;

    Func<string,IEnumerable<string>> getChildrenOfNode = ...
    var descendants  = node.Descendants(getChildrenOfNode, depthFirst:false, maxDepth:int.MaxValue);

# DescendantAndSelf()

A variant of Descendants() which returns the start node of the traversal as the first node. It supports the same parameters as Descendants(). A maxDepth of 0 returns the start node only.

# Leaves()

A variant of DecendantsAndSelf() which returns all descendant nodes which have no child nodes. Leaves supports the parameters 'maxDepth' and 'depthFirst' like DescendantsAndSelf. Specifying a maxDepth doesn't produce logical leaves. If the traversal stops at node of maxDepth level and this node says it has children it is obviously not considered to be a leaf.

# NextSiblings() and PreviousSiblings()

Enumerates the neighbors of the start node. The order in which the nodes are returned is determined by the Node implementation and not by the algorithm itself. 

# Parent()

Retrieves the parent node of a given node.

**Example with IHasParentNode implemented:**  

    using Elementary.Hierarchy;

    var parent = node.Parent(); // throws InvalidOperationException for root node

**Example with delegate implemented:**  

    using Elementary.Hierarchy.Generic;

    Func<string,string> getParentOfNode = ...
    var parent = "node".Parent(getParentOfNode);
