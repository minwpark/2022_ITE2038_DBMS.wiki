1.Possible call paths of insert/delete operation
====
### insert operation path
![image](https://user-images.githubusercontent.com/88487885/213924012-e356dba6-5170-4569-a54b-259f4c5d6923.png)
### delete operation path
![image](https://user-images.githubusercontent.com/88487885/213924029-1aa95e34-cda7-4cd4-944c-ceb3b8968d6f.png)

2.Detail flow of structure modifications (split, merge)
===

### split
- check if the split is happening in leaf node or not  

[When, it is happening in leaf node(```insert_into_leaf_after_splitting()```)]
- create new leaf node
- make ```temp_keys``` and ```temp_pointers``` which shows key is inserted in the leaf node
- then we have to split so we do ```split = cut(order-1)``` to know what size we have to cut 
- ```cut()``` :  return $`\lfloor x\rfloor`$ or  $` \lfloor x\rfloor+1 `$ , used to implement the half size of the order(which tree has)
- Then old leaf node copys the 0~split-1 and new leaf node copys split~order-1
- Then free the ```temp``` and pointers that is not copyed to the old node should point NULL to free
- Assign new leaf parents
- Also we have to put key that splits leaf nodes to the parent(```insert_into_parent()```)    

[When split happen at node that is not leaf node(```insert_into_node_after_splitting()```)]  
- It is similar to the split that is happening in leaf node
- But, in node that is not leaf node we have to think about the keys that parents have
- So, when we split we do the same as leaf node split but the key that splits node should not putted in the node, should putted in the parent
- Also, we have to assign childs of the node to the splited new node 

### merge 
- When we delete we have to check the deleted node ```n``` and the node ```neighbor```'s ```num_key```
- If it is out of the ```capacity```: it is size of order when it is leaf node or not it is order-1

[When, sum of num_key of ```n```, ```neighbor``` node is smaller then ```capacity```(```coalesce_nodes()```)]
- Check neighbor node is left or right to the n node then if it is on the left then switch
- Append neighbor node to the back of the n node
- If it is leaf delete the key of the parent that points neighbor
- If it is not leaf then, append ```k_prime``` to the neighbor not to lost key that parent have which pointed neighbor
- Also, set up the parent of the child of the neighbor node to n node 

[When, sum of num_key of ```n```, ```neighbor``` node is bigger then ```capacity```(```redistribute_nodes()```)]
- This function does relocate the keys of the n and neighbor 
- Because n node has become smaller then the minimum(```split= cut(order-1)```), so we get keys from neighbor
- Check neighbor node is left or right to the n node
- Also, check if it is leaf node or not
- If it is leaf node we just delete the key that is in the n node and insert neighbor's front or back key to the back or front of the n node
- (neighbor's front is inserted when neighbor is right / neighbor's back is inserted when neighbor is left to the n node)
- If it is not leaf node we also have to delete the ```k_prime```(key of the parent that split nodes) from the parent and insert it to the n node 
- Then, set up the parents of the pointer of the node if it is not leaf node
- If it is leaf node then check the node n, neighbor is connected

3.Required changes for building an on-disk b+ tree  
===

- We have to make the B+ tree's ```node``` and ```pointer``` into a ```page``` structure that we have made in the disk 
  * We have to define the page type(like leaf page, new page, root page, parent page)
  * To show the ```num_key``` page should have length of the data(record) and the structure of record should be changed
- And, They all should be managed by disk space manager that we made


