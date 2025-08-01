# org.dreambot.api.script.frameworks.treebranch.TreeScript

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/frameworks/treebranch/TreeScript.html)

Framework implementation of AbstractScript based on the Tree Branch Leaf framework created by LostVirt
 https://github.com/LostVirt/Dreambot-Tree-Branch-Framework

 Creates a Root node, which has a linked list of Branch , each of which has a linked list of Leaf


## Methods

- ` Root addBranches ​( Leaf ... leaves)()` — Add Branch s or Leaf nodes to the root
 Returns the root node to allow chained adds if desired.
- ` void clear()` — Clears the root's children
 See Branch.clear()
- ` java.lang.String getCurrentBranchName()` — 
- ` java.lang.String getCurrentLeafName()` — 
- ` Root getRoot()` — 
- ` int onLoop()` — Primary execution loop of the script
 See Branch.onLoop()
- ` void setCurrentBranchName ​(java.lang.String currentBranchName)()` — 
- ` void setCurrentLeafName ​(java.lang.String currentLeafName)()` — 
