lock_table.h & lock_table.h
===

### ```pthread_mutex_t lock_table_latch```
- Lock_table's latch is the mutex to control the threads from reading lock_table

### `std::unordered_map<std::pair<int64_t,int64_t>,lock_table_element_t*,hash_pair> lock_table`
- Hash map for lock table 
- To implement a hash table, used unordered_map but unordered_map does not support table_id & record_id pair key
- To make a key with table_id & record_id pair I used hash_pair to customize unordered_map 
- Reference: https://www.geeksforgeeks.org/how-to-create-an-unordered_map-of-pairs-in-c/

### `struct lock_t`
- Struct for implement lock object
- To make a linked list and to tell the information of Hash Table Entry 'lock_t' has 4 elements for struct  

### `struct lock_table_element_t`
- Struct to implement Hash Table Entry to make a linked list of lock object it has head, tail element and to specify in the hash table or Entry it has record_id, table_id for its element

### `int init_lock_table()`
- Initialize `thread_mutex_t lock_table_latch` as `PTHREAD_MUTEX_INITIALIZER` for controlling threads from reading hash table

### `lock_t* lock_acquire(int64_t table_id, int64_t key)`
- Before read a hash table, lock the `thread_mutex_t lock_table_latch` and after all read unlock it  
- If there is no pair(table_id,key) key in the hash table make a Hash Table Entry and lock object then make link it to the Entry
- If there is a pair key in the hash table make lock object and link in the linked list of for the lock_table_element_t 
- Make lock_t and lock_table_element_t by malloc


### `int lock_release(lock_t* lock_obj)`
- Before read a hash table, lock the `thread_mutex_t lock_table_latch` and after all read unlock it  
- From the lock_obj's `Sentinel_pointer` get the Entry for the linked list's header
- Then get lock_obj out of the linked list from the Entry header
- I made lock_t and lock_table_element_t by malloc so I need to free it
- Check if lock_obj is the last link list element or not
- If it is the last free lock_obj and the entry header of it
- If it is not the last then wake up the linked list's next lock_t by `pthread_cond_signal(&next->Conditional_variable);` and free the lock_obj


