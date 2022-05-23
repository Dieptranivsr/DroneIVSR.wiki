How data is organized, represented in programs. The difference of [DataStructures](http://wiki.c2.com/?DataStructures) used in programs may be significant in run-time performance, memory usage. These patterns are useful in their own right, but in modern systems they are usually implemented by vendor-supplied libraries and runtimes. [CeePlusPlus](http://wiki.c2.com/?CeePlusPlus) programmers should usually use the container classes of the [StandardTemplateLibrary](http://wiki.c2.com/?StandardTemplateLibrary), for example. A reasonable theoretical understanding is still required to understand the applications and trade-offs of each data structure, even though you're unlikely to implement one yourself in production code.

Includes (in order from simple to complex)
> * Trivial
>   * Cell (stores exactly one element)
>   * EmptyCell (stores exactly zero elements)
> * Sequential (Indexed according to some sequential type, such as an int or enum; insertion/deletion in the middle causes subsequent elements to have a new index)
>   * Array, Vector (elements, or pointers to them, stored contiguously)
>   * Tuple (simple, small array that cannot be resized)
>   * [LinkedList](http://wiki.c2.com/?LinkedList) ([SingleLinkedList](http://wiki.c2.com/?SingleLinkedList), [DoubleLinkedList](http://wiki.c2.com/?DoubleLinkedList))
>     * UnrolledLinkedList
>     * [ConsCell](http://wiki.c2.com/?ConsCell) (since the element at any position in the list -- the "car" -- can also be a [ConsCell](http://wiki.c2.com/?ConsCell), these can also form [BinaryTree](http://wiki.c2.com/?BinaryTree)s)
>     * Stack (aka LIFO: [LastInFirstOut](http://wiki.c2.com/?LastInFirstOut))
>     * Queue (aka FIFO: [FirstInFirstOut](http://wiki.c2.com/?FirstInFirstOut))
>       * [DoubleEndedQueue](http://wiki.c2.com/?DoubleEndedQueue)( Often written as deque and pronounced "deck")
>       * [PriorityQueue](http://wiki.c2.com/?PriorityQueue)
> * Reflexive (contain elements, but elements don't have any indices associated with them)
>   * Set (cannot contain multiple elements that are equal/identical)
>   * [MultiSet](http://wiki.c2.com/?MultiSet) or Bag (can contain multiple such elements)
> * Associative (maintain key/value pairs; designed for efficient search/retrieval based on keys)
>   * Map
>     * [DictionaryDataStructure](http://wiki.c2.com/?DictionaryDataStructure) (has only one value per key)
>       * Record, Struct (optimized associative structure with fixed set of keys and often with type constraints). These aren't often considered data structures by people, as in many languages they have different syntax to access (foo.bar vs foo["bar"] in C++), but they are.
>       * [AssociationList](http://wiki.c2.com/?AssociationList) (how to turn a linked list into a dictionary)
>     * MultiMap (can have multiple value per key)
>       * [HashTable](http://wiki.c2.com/?HashTable) (common and efficient implementation of associative data structures if you do not care about ordered-traversal; otherwise a [BalancedTree](http://wiki.c2.com/?BalancedTree) is typically used UnderTheHood instead; usually has only one value per key)
>   * [JudyArray](http://wiki.c2.com/?JudyArray)
> * Graph (a set of vertices and a set of pairs of vertices called edges)
>   * [UndirectedGraph](http://wiki.c2.com/?UndirectedGraph)
>     * Tree (graph in which two vertices are connected by exactly one path)
>       * UnrootedTree
>       * RootedTree (tree with a special vertex called the root)
>         * [BinaryTree](http://wiki.c2.com/?BinaryTree)
k-ary tree
>         * [BalancedTree](http://wiki.c2.com/?BalancedTree) (guarantee that the length of the longest path from root to any leaf is bounded by some function of the length of the shortest such path).
>           * [RedBlackTree](http://wiki.c2.com/?RedBlackTree)
>           * [BeeTree](http://wiki.c2.com/?BeeTree) and BeeStarTree (unless you are writing a filesystem driver or RDBMS, you probably won't ever need to use these)
>           * [HeapDataStructure](http://wiki.c2.com/?HeapDataStructure) (a way of representing a [BalancedTree](http://wiki.c2.com/?BalancedTree) as an array; this does not refer to the dynamic memory pool called [TheHeap](http://wiki.c2.com/?TheHeap))
>           * [LeftistTree](http://wiki.c2.com/?LeftistTree) (another way of representing a [BalancedTree](http://wiki.c2.com/?BalancedTree) as an array)
>         * [TernarySearchTree](http://wiki.c2.com/?TernarySearchTree)
>         * [StringTrie](http://wiki.c2.com/?StringTrie) (SuffixTrie)
>   * [DirectedGraph](http://wiki.c2.com/?DirectedGraph) (graph in which the edges are ordered pairs)
>     * [DirectedAcyclicGraph](http://wiki.c2.com/?DirectedAcyclicGraph) (directed graph with no cycles)
>   * WeightedGraph (graph in which each edge has a "weight")
>   * (unfortunately, this very page is organized as a RootedTree, so we cannot do these items justice since they can only have one parent each)
>     * [WeightedDirectedGraph](http://wiki.c2.com/?WeightedDirectedGraph)
>     * [WeightedDirectedAcyclicGraph](http://wiki.c2.com/?WeightedDirectedAcyclicGraph)
> * [SkipList](http://wiki.c2.com/?SkipList)
> * Relational tables? ([RelationalDatabase](http://wiki.c2.com/?RelationalDatabase), [MinimalTable](http://wiki.c2.com/?MinimalTable))
> * Multi-dimensional
>   * Matrices (both 2-dimensional mathematical variety, and higher-rank matrices)
>   * SparseMatrices
and many more.
[DataStructures](http://wiki.c2.com/?DataStructures) are often combined and used with algorithms. For more information and definitions: http://www.nist.gov/dads/

---

[DataStructures](http://wiki.c2.com/?DataStructures) can utilize the following mechanisms:
> * Array
> * [BeeTree](http://wiki.c2.com/?BeeTree)
> * [CategoryDataStructure](http://wiki.c2.com/?CategoryDataStructure)
> * [DataFormatVersioning](http://wiki.c2.com/?DataFormatVersioning)
> * [DataStructures](http://wiki.c2.com/?DataStructures)
> * DelimitedTextualLists
> * [DictionaryDataStructure](http://wiki.c2.com/?DictionaryDataStructure)
> * [DirectedAcyclicGraph](http://wiki.c2.com/?DirectedAcyclicGraph)
> * [DirectedGraph](http://wiki.c2.com/?DirectedGraph)
> * [DoubleEndedQueue](http://wiki.c2.com/?DoubleEndedQueue)
> * [DoubleLinkedList](http://wiki.c2.com/?DoubleLinkedList)
> * [GraphAlgorithmsWithTables](http://wiki.c2.com/?GraphAlgorithmsWithTables)
> * [HashTable](http://wiki.c2.com/?HashTable)
> * [LatticeStructure](http://wiki.c2.com/?LatticeStructure)
> * [LinkedList](http://wiki.c2.com/?LinkedList)
> * [MultiSet](http://wiki.c2.com/?MultiSet)
> * [OrderedBag](http://wiki.c2.com/?OrderedBag)
> * [PriorityQueue](http://wiki.c2.com/?PriorityQueue)
> * [RedBlackTree](http://wiki.c2.com/?RedBlackTree)
> * [SingleLinkedList](http://wiki.c2.com/?SingleLinkedList)
> * [SkipList](http://wiki.c2.com/?SkipList)
> * [StringTrie](http://wiki.c2.com/?StringTrie)
> * [TernarySearchTree](http://wiki.c2.com/?TernarySearchTree)
> * [UndirectedGraph](http://wiki.c2.com/?UndirectedGraph)
> * [WeightedDirectedAcyclicGraph](http://wiki.c2.com/?WeightedDirectedAcyclicGraph)
> * [WeightedDirectedGraph](http://wiki.c2.com/?WeightedDirectedGraph)
> * [WeightedUndirectedGraph](http://wiki.c2.com/?WeightedUndirectedGraph)