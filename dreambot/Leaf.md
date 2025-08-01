# org.dreambot.api.script.frameworks.treebranch.Leaf

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/frameworks/treebranch/Leaf.html)

Base leaf of the framework, abstract class to be extended on for behavior functionality


## Methods

- ` Branch getParent()` — 
- ` TreeScript getTree()` — Gets the TreeScript parent of this Leaf
- `abstract boolean isValid()` — Boolean to check if this leaf should be run or not
 Implementation required
- `abstract int onLoop()` — Main execution method for the leaf
 Implementation required
- ` void setParent ​( Branch parent)()` — 
