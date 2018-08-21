Linked list and arrays are two basic data structures when programming some algorithm problems. Though they both can be used to store data, they have their own characteristics.

Search some data easily from a lot of data can be one advantage of arrays. When we need to locate the data in specified location, for example, we need to get the data on the 4th of an array. We just need to operate once and the time complexity is O (1). However, we could get it conveniently is because the data takes the continuous space in memory. When we get the data we want, the fact of this operation is that the pointer is shifting in the prescribed direction. But when we need to add or delete some members in an array, the time complexity is O (n).

The feature of list makes it more efficient than array in some operations. For example, when inserting and deleting, the time complexity in linked list is O (1). In addition, the list is not stored in continuous space in the memory, so it is helpful to make full use of the fragmented space in the memory. Beyond that, the linked list is the basis of many algorithms, the most common used hash table is accomplished by the list. According to the above reasons, we can see that the list is very important in designing programs. And this paper has concluded the experiences in learning linked list.

Now, this paper will give you an instruction of linked list. We will use c language to accomplish the operations such as initializing a linked list, creating a linked list, adding and deleting nodes, reversing and traversing linked list and so on. And the source code is appended.

Some people may not understand the concept of linked list. Now we could image the linked list is lots of nodes that linked together, it is just like the chain in our daily life. There are many nodes in each linked list, also the number could be 0. Each node will have their own space to store data and a pointer which always called next, it is used to refer to the next node. Because the next node is also a linked list type, so the pointer should also be defined as the linked list type. The code below has defined the linked list struct.

        typedef struct LinkList	 
        {  
	        int Element;
	        LinkList * next;   
        }LinkList;  
 
## List Initialization

Before any operation of a list, we should initialize a linked list at first. This paper will show you a method to initialize a linked list on condition that there is no input.  

To initialize a linked list is to generate a header pointer that refers to a list. Then we could use the pointer to operate the linked list. In this condition, we should apply some space from the memory to hold one node using the function ‘malloc’. And return this header pointer of the new linked list to the main function. In this paper, we just give an example of generating a pointer refers to the first element. Here is the details.

        linklist *  List_init()
        {
        	linklist *HeadNode= (linklist *)malloc(sizeof(linklist));
        	if(HeadNode == NULL)
        	{
        		printf("Error in malloc memory.\n ");
        		return HeadNode;
        	}
        	HeadNode->Element = 0;
        	HeadNode->next = NULL;
        	return HeadNode;
        }

Certainly ,there are many ways to initialize a list, we don’t list them all in this paper. And here we also show you some more about other concepts: header pointer and header node. In a header pointer, there is only an address. But in a header node, there is data of this node apart from a pointer.

The Header pointer also called the name of a linked list. The header node is created for conveniently managing the list. It is the precursor of the first element node and the data section is always meaningless. In some conditions, the data section could be used to mark the length of the list. Generally speaking, the pointer of the list is header pointer. But recently, I have found a programmer web called ‘leetcode’, the questions on this website always use the first element node instead of header node as the first node.

The picture shows the relationship between header pointer, header node and the first element node.    
![](https://github.com/zql296560587/LeetCode/blob/master/4.PNG)  

## Linked List Creation
To create a linked list is to store the existed data in linked list struct. This paper uses the simplest way to illustrate, we take the array as the input to create a linked list. This progress can also be described as storing the data onto continuous memory space from the discontinuous space, and linking each node by a pointer. 
In this example, we use the first element in array to assign the first element node in the list. Then create new nodes attached after the first element node to hold the other elements of the input array. Here is the example:

        void CreatList(linklist *HeadNode,int *InData,int DataNum)
        {
        	int i = 0;
        	linklist *CurrentNode = (linklist *) HeadNode;
        	for(i = 0;i<DataNum;i++)
        	{
        		CurrentNode->Element = InData[i];
        		if(i< DataNum-1)// in order that there are no redundant nodes
        		{
        			CurrentNode->next =(linklist *)malloc(sizeof(linklist));
        			CurrentNode = CurrentNode->next;
        		}
        	}
        	CurrentNode->next = NULL;
        }

In this function, we create a pointer variable ‘CurrentNode’ to represent the node that we used currently. At first of this function, we refer the ‘CurrentNode’ to the first element node ‘HeadNode’. Then assign the element in array to ‘CurrentNode’. After this step, we create a new node in order to hold the next element in array. And also make the ‘CurrentNode’ point to the new created node. For we have the first element node before enter this function, so we should not create the last node in this loop. In this example, we give a condition(i< DataNum-1) to determine whether we should create a new node in case there are redundant nodes.

The new comer of C language should notice that no matter how many parameters are there in the called function. The address of actual parameters in main function could not be modified by the called function despite that the called function is modifying the formal parameters’ content. In other words, the called function will never influence the parameters’ address in calling function as long as there are no pointer variables returned. In this example, the pointer of ‘CurrentNode’ is transmitted from the header node in the main function. Though the pointer of ‘CurrentNode’ is always moving forward, it will never change the pointer of the first element node in calling function. We will use the pointer a lot in this passage. So every learner is advised to lay a good foundation of pointer before learning linked list.  

### Insert Node to Linked List

After creating a linked list, we usually need to insert some nodes into an existed linked list. The methods of inserting nodes can be divided into two types. One is to insert node at the tail, the other is to insert nodes among the list.

To insert a node at the tail is to create a new node and attach it onto the tail of existed list. Compare to this, the procedure of inserting nodes among list is more complex. This kind of inserting nodes can also be divided into two types: before and after the specified node. The principle of the two kinds of inserting look the same and in this passage, we only introduce the method to insert nodes after specified node.

Imaging there are many nodes named A1,A2,A3,A4… in a linked list. When we are asked to insert a node after the specified position(such as A2), we usually need to create a new node ‘NodeToInsert’ and make this node’s next pointer to point to A3,then we link this new node after A2 and the insert operation is completed. Be careful that the sequence can’t be changed, or we will lose the address of A3 after assigning A2->next to ‘NodeToInsert’. Thus, before we point the A2->next to anywhere, we should mark A3 first.

The code of inserting node is showed below.

        bool InsertList(linklist *HeadNode,int LocateIndex,int InData)
        {
        	int i=1;// there is a headnode before this function
        	linklist *CurrentNode= (linklist *) HeadNode;
        	//make CurrentNode to point to the previous one of the node to insert（index -1）
        	while(CurrentNode && i<LocateIndex-1)
        	{
	        	CurrentNode = CurrentNode->next;
        		i++;
        	}
        	linklist *NodeToInsert =(linklist*)malloc(sizeof(linklist));
        	if(NodeToInsert == NULL)
        	{
        		printf("Error in malloc memory.\n ");
        		return ERROR;
	        }
        	NodeToInsert->Element = InData;
        	NodeToInsert->next = CurrentNode->next;
        	CurrentNode->next = NodeToInsert;
        	return OK;
        }


### Delete Nodes from linked list

The function to delete nodes is corresponding to inserting nodes to a list. To delete a node can be divided into deleting nodes on specified position and deleting nodes which are specified value. The principle of deleting is to locate the position at first, and then link the poster node to the previous node’s next pointer. In this way ,the current node is separated from the list.

        bool DeleteList(linklist * HeadNode,int index, int * DataToDel)
        {
        	int i = 1;
        	linklist *CurrentNode  = HeadNode;	
        	linklist *NodeToDelete;
        	//make CurrentNode to point to the previous one of the node to delete（index -1）
        	while(CurrentNode && i<index-1)
        	{
        		CurrentNode = CurrentNode->next;
        		i++;
        	}
        	NodeToDelete = CurrentNode->next;
        	*DataToDel = NodeToDelete->Element;
        	CurrentNode->next = NodeToDelete->next;
        	free(NodeToDelete);
        	return OK;
        }

Why do we rebuild a new pointer ‘NodeToDelete’ to mark the current node? It is because after we use the expression ‘CurrentNode ->next = CurrentNode ->next->next’ to separate the node to be deleted. We also should set the space of deleted node free. So we mark the address of the current node before deleting in order that we could set the space free after the operation. 

### Get Length& Traverse Linked List

To get the length of a list has the same operation with traversing a list. To traverse a linked list is to visit every node of this list. Get length is to traverse the list and return the number of nodes traversed.
Here is the code of getting the length of a list.

        int GetListLength(linklist *HeadNode)
        {
        
        	int ListLength = 0;
        	linklist *CurrentNode= (linklist *) HeadNode;
        	while(CurrentNode)// the CurrentNode could not be tail
        	{
        		ListLength++;
        		CurrentNode = CurrentNode->next;	//point to the next node
        	}
        	return ListLength;
        }

In this function, we can see that there are expressions like'’CurrentNode = CurrentNode ->next’. This means that we move the pointer of ‘CurrentNode’ to the next place(CurrentNode->next). When we call the ‘CurrentNode’ again, it has pointed to the address of the next node. This is called moving nodes backwards.
### Get Position of Given Element
There are also two conditions of getting elements. One of them is to return the value of a specified position; The other one is to return the location of the specified element.  
The two conditions both need to traverse the list at first. In the first condition, we define a new variable called index to mark the location of each node traversed. When we met the specified node, send back the index of this node. While in the second condition, we just need to accumulate the index. When get the very position, we send back the element of this very node.
Here is the example of the first condition.

        int LocateElement(linklist * HeadNode,int DataToLocate)
        {
        	int LocateIndex = 1;
        	linklist *CurrentNode= (linklist *) HeadNode;
        	while(CurrentNode)
        	{
        		if(CurrentNode->Element == DataToLocate)
        		{
        			return LocateIndex; //Get the position and return the value
        		}
        		CurrentNode = CurrentNode->next;
        		LocateIndex++;
        	}
        	return -1; //if there is no matched node, return -1
        
        }

If we don’t find the matched node in the list, we just return -1 to represent that we failed to get the position of the given element.

### Clear list

The operation to clear a list can also be called to destroy a list. This also should traverse the linked list at first, and free all the nodes that visited. The code is shown below.

        bool DestroyList(linklist * HeadNode)
        {
        	linklist *pNext;
        	linklist *CurrentNode= (linklist *) HeadNode;
        	while(CurrentNode)
        	{
        		pNext = CurrentNode->next;
        		free(CurrentNode);
        		CurrentNode = pNext;
        	}
        	HeadNode->next = NULL;
        	return OK;
        }

### Reverse the Linked List

There are many ways to reverse a list. In this passage, we introduce one way that to move the next node to the back of the head node.

Imaging there are 5 nodes naming head, a1, a2, a3, a4, a5, head is the head node of the list. The way we used to reverse the list is to view a1 as the current node and traverse to the end of the list. Meanwhile, we move the next node to the back of the head node.  
![](https://github.com/zql296560587/LeetCode/blob/master/5.PNG)  
During the process of the first move, we need to move a2(the next node of a1) to the back of head. We can see this process in the picture above, we choose a1 as the current node and view the next node as ‘pNext’, then a2 is the pNext = current->next. If we want to move ‘pNext’ to the next of head, we should attach the a3 to the next of a1, it is just like the step 1 in the picture. Then we should move the whole list after head to the back of a2. Then come to the step 3, we should move a2 to the back of head. After the process of the 3 steps, the first big step of reverse is finished. Now the list has become head, a2, a1, a3, a4, a5. It is shown in the picture below.  
![](https://github.com/zql296560587/LeetCode/blob/master/6.PNG)  
After the first big step of reverse, we should judge whether the current node is the tail of the list. If not, we could continue the reverse and when the current has moved to the tail of the list. The job of reverse is completed.  
![](https://github.com/zql296560587/LeetCode/blob/master/7.PNG)  
Here is the code of reverse.

        linklist * ListRotate(linklist * HeadNode)
        {
        	linklist* current,*pNext,*pPrev;
        	pPrev = (linklist*)malloc(sizeof(linklist));
        	if(pPrev == NULL)
        	{
        		printf("Error in malloc memory.\n");
        		return ERROR;
        	}
        	pPrev->next = HeadNode;
        	current = HeadNode;
        	while(current->next)
        	{
        		pNext = current->next;
        		current->next = pNext->next;
        		pNext->next = pPrev->next;
        		pPrev->next = pNext;
        	}
        	return pPrev->next;
        }

### Judge Ring or not

In the process to determine whether there is a ring in a linked list. The first method to solve this problem is to see where the list has a tail. In a circular linked list, there is no tail node and thus there is no node whose next pointer is NULL. In this way can we determine whether there is a ring in a list, but how to make it a fact?

If we have judged 4000th nodes and there are no tail node in these nodes. Can we confirm that this is a circular linked list? No. If the 4001st node is the tail, the judgment of the circular list is wrong. So it is hard for us to determine when to stop checking the nodes and then we should apply the concept of fast pointer& slow pointer to solve this problem.
 
In condition that there are two cars in the playground, the slow car can run n meters in one minute while the fast car can get 2n meters in one minute. All the time, the two cars kept a uniform speed. Imaging there is a straight track, both cars start running from the start line at the same time. Before the fast car get to the finishing line, the distance between the two cars increased all the time and get the max point when the fast car get to the finish line. They will never meet after the start point. But if there is a condition that the start point and the finish line has been linked together and the track has become a circular track. After the fast car get to the finishing line, it starts it’s second lap. From the point of view of the slow car, their distance is increasing; But when we see it from the fast car, the slow car is just ahead and the distance between them is decreasing. In the end, the fast car could overtake the slow car by one lap.

The function to judge whether there is a ring using fast pointer& slow pointer is shown below.

        bool IsListLoop(linklist *HeadNode)
        {
        	linklist *pFast,*pSlow;
        	pFast = pSlow = HeadNode;
        	while(pFast && pSlow)
        	{
        		pSlow = pSlow->next;
        		if(pFast->next)
	        	{
        			pFast = pFast->next->next;
        		}
	        	else
	        	{
	        		pFast = pFast->next;
	        	}
	        	if(pFast == pSlow)
	        	{
	        		return TRUE;
	        	}
        	}
        	return FALSE;
        }

This passage has introduced some of the basic operation of linked list,this is also the basis of algorithm.Wish everyone could learn and any problems could be pointed out to me.



