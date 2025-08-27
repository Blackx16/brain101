### Data Structure (DS)
data structure is a way to organise data in such a way that it can be used efficiently.
#### Why do we need DS?
- manage and organise data
- essential creating fast and powerful algorithms
- clean & readable code

### Abstract Datatype
ADT is an abstract representation of a data structure. It defines the operations that can be performed on the data, but doesn't specify how those operations are implemented.
An ADT is like a blueprint for data structure, tells you what you can do with the data, but doesn't specify how those operations are performed.

| *ADT* | *DS*                 |
| ----- | -------------------- |
| List  | Dynamic Array        |
| Queue | List based on Queue  |
| MAP   | Tree Map             |
|       | Hash Map/ Hash Table |
### Static Array
- Fixed length container
- containing n elements
- Contiguous chunks of memory
- Indexable
- range [0, n-1]
- All Addresses are adjacent in static 
#### What is Indexable?
- can be indexed and be referenced with a number.
#### When and where should I use it?
- Storing and accessing sequential data
- Temporarily storing objects
- Used as buffers in IO routines
-  Lookup tables and inverse lookup tables
-  To return multiple values from a function
- to create cache

### Dynamic Arrays
- can grow and shrink in size
- stored in adjacent memory
- efficient random access
- create by static array
#### How are they created?
1. Crete a static array with an initial capacity (non zero)
2. Add element to that array, and keep track of the number of elements.
3. If adding another element will exceed the capacity, than create new static array with twice the capacity and copy paste the original element into it.
	Example [null = empty position]
	**Step 1**: created array of size 1 [null null]
	**Step 2**: Added value 7 and -9 [7 -9] *array full*
	**Step 3**: Create another array 2x the size [null null null null]
	**Step 4**: Copy paste original values in this [7 -9 null null]


### Linked List
- A linked list a sequential list of nodes that hold data which point to other node also containing data.
	Data->Date->Date->Null
- Last node points to null
#### Where are these used?
- List, Queue & Stack implementations
- To easily model real world objects such as trains
- Creating circular lists
#### Terminology
- Always maintain a reference to head of linked lists for the head start.
	**Head**: The first node in a linked list
	**Tail**: The last node in a linked list
	**Pointer**: Reference to another node
	**Node**: An Object containing data and pointers
3->84->85->21->30
	**3** head
	**->** pointer
	**30** Tail
	**All are nodes**
	**Last node points to null**

#### Singly Linked List
- Only hold a reference to the next node.
- In Implementation always maintain a reference to the head to the linked list and a reference to the tail node for quick additions/ removals.
3->84->85->21->30
### Doubly Linked List
- Each node holds reference to the next and previous node.
- In the implementation always maintain a reference to the head and the tail of the doubly linked to do quick additions/removals from both ends of lists.
3<->84<->85<->21<->30

|            | *Pros*                       | *Cons*               |
| ---------- | ---------------------------- | -------------------- |
| **Singly** | Uses less memory             | cannot easily access |
|            | Simpler Imlementation        | Previous Elements    |
| **Doubly** | Can be transversed backwards | Takes 2x memory      |

### Stack
A one ended linear data structure which model a real world stack by having two primary operations, namely push and pop.
#### Used Where?
- Used by undo mechanisms
- Used by compiler syntax checking for matching brackets and braces


### Queue
A queue is a linear data structure which models real world queues by having two primary operations
	- Enqueue
	- Dequeue

### Priority Queue
- Each element has certain priority
- Determined by the order in which element are removed from Priority Queue
- Supports Comparable data


### Tree
A tree is an undirected graph which satisfies any of the following definitions:
- An acyclic(1 cycle) connected graph
- A connected graph with Nodes and N-1 Edges
- An graph in which any two vertices are connected by exactly one path.

#### Child node
A node extending from another node
#### Parent node
A node that has leading child node

### Binary Tree
Tree that has every node has at most two child nodes.

### Binary Search Tree 
A binary tree that satisfies the BST invariant:
1. Left subtree has small element
2. right subtree has larger element
	Left subtree < Right Subtree Element

##### When and Where are Binary tree used?
- Binary search trees
	- Implementation of some map and set ADT
	- Red Black Trees
	- AVL Tree
	- Splay tree
- Used in implantation of binary tree
- syntax tree (used by complier and calculator)
- Treap - a probalistic DS

#### Adding Element to BST
Must be comparable so that we can order than inside the tree.

When inserting an element, compare its value to the value stored in the current node, considering one of the follwing:
- Recurse down left subtree          < case
- Recurse down right subtree        > case
- Handle finding a duplicate value = case
- Create a new node (found a null leaf)
#### Removing elements from BST
1. Find the elements we wish to remove (know it's existence)
2. Replace the node remove its successor to maintain the BST
3. Hit a null node at which point the values not exist with BST
4. Comparator value equal to 0 (found it!)
5. Comparator value less than 0 (the value, if it exists, is in the left subtree)
6. Comparator value greater than 0 (the value, if it exists, in the right subtree)

	#### **Remove Phase**
	- node to remove is a leaf node
	- node to remove has a right subtree but no left subtree
	- node to remove has a left subtree but no right subtree
	- Node to remove has both left subtree and a right subtree

### Tree Traversals
1. **Preorder** prints **before** the recursive calls   | Root->Left->Right
2. **Inorder** prints **between** the recursive calls | Left->Root->Right
3. **Postorder** prints **after** the recursive calls.   | Left->Right->Root

#### Preorder
Print the value of the current node then transverse the left subtree followed by the right subtree.
#### Inorder
Transverse the left subtreem then print the value of the node and continue transversing the right subtree prints in increasing order in BST.
#### Postorder
Transverse the left subtree followed by the right subtree then print the value of the node.