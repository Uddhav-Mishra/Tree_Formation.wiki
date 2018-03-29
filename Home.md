# Tree_Formation

**OVERVIEW :**

Both the algorithms deal with the problem of drawing a tree by actually reducing it to allotting co-ordinates to the nodes of the tree by keeping in consideration the aesthetics for maintaining the tidiness of the tree and also the physical limits imposed by the environment used to draw the tree

**REQUIREMENT**
C++ , OPENGL

**INPUT FORMAT:**

First line contains no. of nodes N.
N lines follow representing value of node to be inserted.
*BST is built acc. to values of nodes, in order of input.*
Algorithm WS : Tidy Trees

**Description:**

This algorithm is used for *tidy positioning of trees*.
It provides a non recursive approach to draw tidy trees in linear space and time complexity.
The above algorithm does not create minimum width tree but provides an optimal tree following important aesthetics.

**Aesthetics:**

Algorithm WS satisfies the 3 aesthetics

Aesthetic 1:

Nodes of a tree at the same height should lie along a straight line, and the straight lines defining the levels should be parallel. This is ensured by giving the y coordinate as 2*height+1


Aesthetic 2: 

In a binary tree, each left son should be positioned left of its father and each right son right of its father.This is done by providing appropriate coordinates to both childs of current parent according to the x coordinates available at their height before assigning x coordinates ofparent.

Aesthetic3: 

A parent should be centered over its children.

This is implemented by using post order while assigning the x coordinate to the node. first both childs(if exist) are assigned x coordinates and then their parent is assigned.

This is done by using the following :if both child exists than x(parent)=x(right)+x(left)/2 ;

**Time Complexity:**

O(n), where n is number of nodes

**Space Complexity:**

O(n),where n is number of nodes


![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/algo1.png?raw=true "image1")

**Algorithm TR : Tidier Trees**

New Aesthetic

*Description:*

A subtree is drawn independently regardless of any other subtree in a tree, At any root, after left subtree and right subtree are drawn independently, each level of the shorter subtree is traversed and if nodes of two subtrees collide, their roots are pushed apart till they are well separated.

*Aesthetic 4:*

A tree and its mirror image should produce drawings that are reflections of one another; moreover, a sub-tree should be drawn the same way regardless of where it occurs in the tree

**Time Complexity:**

O(n), where n is number of nodes

**Space Complexity:**
O(n),where n is number of nodes

![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/algo2.png?raw=true "image2")

**Difference between algorithms due to Aesthetic 4**

![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/p2_original.png?raw=true "image3")
![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/p2_mirror.png?raw=true "image4")

**Algorithm TR ensures that the drawing of mirror image of tree is actually it's mirror image because a subtree drawn will remain same regardless of its position in the tree**

![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/p1_original.png?raw=true "image5")
![Alt text](https://github.com/Uddhav-Mishra/Tree_Formation/blob/master/Tree_Formation/images/p1_mirror.png?raw=true "image6")

**Algorithm WS tries to give next closest available x coordinate to current node and thus does not ensure symmetricity and this algorithm shows a tree and its reflection whose drawings are not mirror images.**



