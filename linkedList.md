### create linkedList and traversing

```javascript
class Node{
    constructor(data){
        this.nodeData = data;
        this.nextNode = null;
    }
}

//add node
let head = new Node(10);
head.nextNode = new Node(20);
head.nextNode.nextNode = new Node(30);

//print node recursive approach
function printListRec(node){
    if(node===null)
        return;
    console.log(node.nodeData);
    printListRec(node.nextNode);
}

printListRec(head);
```
