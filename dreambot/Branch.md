# org.dreambot.api.script.frameworks.treebranch.Branch

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/frameworks/treebranch/Branch.html)

Branch of the framework, holds on to leaf children


## Methods

- ` Branch addLeaves ​( Leaf ... leaves)()` — Add leaves to this branch
- ` void clear()` — Clears the leaves of this branch
- `java.util.List< Leaf > getChildren()` — 
- ` int onLoop()` — Runs the first valid leaf that is found
 Sets the currently executing branch and leaf information with TreeScript.setCurrentBranchName(String) and TreeScript.setCurrentLeafName(String)
