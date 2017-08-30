To select a node from all the nodes of an hierarchy it has to provide a selection criteria. This can be one or multiple attributes which depend obviously on the problem domain the node implements. In addition to this node attributes the position of the node may be part of these selection criteria. This means: The selection criteria provided by the node are not unique for all nodes but they are unique if they are found in the set of child nodes of a parent node which is also selected from the children of its parent nodes and so on.  

There are two options to to implement path access:

**Option 1: Provide a HierarchyPath instance and [[implement the IHasIdentifiableChildNodes interface|https://github.com/wgross/Elementary.Hierarchy/wiki/Elementary.Hierarchy-Interfaces#ihasidentifiablechildnodes]]**  

This is the modes obvious was to do this. Elementary provides a class HierarchyPath which contains a collection of path segments. Each path segment is a unique value which is resolved by calling the TryGetChildNode member of the IHasIdentifiableChildNodes interface.  

These algorithms requires as an input a collection of ids (path segments). To hepl working with pathes Elementary.Hierarchy provides a class HierarchyPath 

**Example:**  

    // create a string path
    var path = HierarchyPath.Create("a","b","c");

    // parse path from its string representation
    var path = HierarchyPath.Parse(path: "a/b", separator: "/");

    // provide a root path
    var path = HierarchyPath.Create<string>();

The disadvantage of this solutions is: it is invasive and works only if you control the implementation of the data structures that make up the hierarchy.

**Option 2: Provide a path of selection delegates**  

Instead of implementing an interface you may provide a path made up from delegates (Func<IEnumerable<TNode>>,(bool,TNode)>) which select a child node from a given parent node.  

This allows you to avoid the invasive interfaces of Elementary.Hierarchy completely. 
 