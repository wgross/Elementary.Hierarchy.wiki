# Children()

Retrieves the child nodes of a given node.  
Calling the algorithm is not the same as calling IHasChildNodes.ChildNodes directly.
First is call IHasChildNodes.HasChildNodes to verify if child nodes exists to and if IHasChildNodes.ChildNodes still returns null it is converted to Enumerable.Empty to reduce the risk of raising NullReferenceExceptions.  

**Example with IHasChildNodes implemented:**

    using Elementary.Hierarchy;  

    var children = node.Children(); // is never null;

**Example with delegate implemented:**

    using Elementary.Hierarchy.Generic;  

    Func<string,IEnumerable<string>> getChildNodesOfNode = ...;
    var children = "node".Children(getChildNodesOfNode); // is never null