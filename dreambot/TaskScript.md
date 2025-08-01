# org.dreambot.api.script.impl.TaskScript

**Type:** `class`  
**Source:** [View Javadoc](https://dreambot.org/javadocs/org/dreambot/api/script/impl/TaskScript.html)

New replacement for NodeScript.
 More appropriately named thanks to Harold. Created with IntelliJ IDEA.
 User: NotoriousPP
 Date: 11/25/2014
 Time: 5:05 PM


## Methods

- ` void addNodes ​( TaskNode ... nodes)()` — Add nodes to task list.
- ` TaskNode getLastTaskNode()` — Gets the last task node that has been found valid to be executed.
- `TaskNode [] getNodes()` — Get task list nodes as an array.
- ` int onLoop()` — See AbstractScript.onLoop() Checks all accepted nodes and executes the one with the highest priority value
 If no nodes are found, failCount is incremented by 1
 If failCount goes above the failLimit, the script will stop.
- ` void removeNodes ​( TaskNode ... nodes)()` — Remove select nodes from task list.
- ` void setFailLimit ​(int failLimit)()` — Sets the amount the node selector is allowed
 to fail before stopping the script.
