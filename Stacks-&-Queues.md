**Stacks** - a data structure that consists of nodes (each node references the next node, but not the previous)
Terminology for the Stack:
**push** - nodes are "pushed" into the stack
**pop** - nodes are removed or "popped" off the stack
**top** - the top of the stack
**peek** - when you try to view the "top" node on the "stack".  If there is nothing there you get "NullReferenceException"
### Concepts Stacks Follow:
**FILO** - first in, last out - the first item in the stack with be the last out
**LIFO** - last in, first out - the last item on the stack will be the first out
**Pushing O(1)** - Pushing a node to the top of the stack is an 0(1) operation because it takes the same amount of time, no matter how many nodes you have in the stack.
     How it works to add the a new node to the top of a stack.  The NEXT property of the the new node must reference the current TOP node. You have to re-assign the newly added node as the TOP node.
## Pop 0(1) - 
     Popping a node if taking the TOP node off and the node that lives below then becomes the TOP node. The new TOP node value is returned to the user. To do this you  must first create a refernece call TEMP that points to the current TOP node. The you re-assign TOP to the NEXT node. Then you can remove the old TOP (or TEMP) node without affecting the stack. CLEAR OUT THE NEXT PROPERTY IN YOUR CURRENT TEMP REFERENCE! Lastly the TEMP value is returned to the user.
## Peek 0(1) - taking a look at the at the TOP of the stack.  You will always want to do this before you POP. This ensures you do not get the NullReferenceException error. WE DO NOT RE-ASSIGN THE NEXT WHEN WE PEEK.  We want the TOP to remain the TOP until we are ready to POP.

## QUEUES
**Enqueue** - nodes or items that are added to the queue.
**Dequeue** - node or items that are removed from the queue.
**Front** - the is the front/first node of the queue
**Rear** - this is the last/rear node of the queue
Queues also follow FIFO and FILO
**Enqueue** 0(1) - to add a node to the queue you want to change the NEXT property of the FRONT node to point to the new node you are adding. You only have REAR to reference the rear node, so you change REAR.NEXT to the new node you are adding. Then you can re-assign the REAR value to the new node you are adding.
**Dequeue** 0(1) - create a TEMP that points to the current FRONT node. Re-assign the FRONT node to NEXT node that the FRONT is pointing to. (usually the 2nd node) .  Once the FRONT value has been re-assigned you can change the NEXT value on the "old" FRONT node to "NULL".
Peek for Queues acts the same as it does for the stack.



