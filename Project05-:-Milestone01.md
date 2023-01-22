
### ```#define Xlock 0```
- define the lock_mode Xlock as 0

### ```#define Slock 1```
- define the lock_mode Slock as 1

lock_table5.h
===

### ```struct lock_table_element_t```
- Used the same api & code from the project04
- But buffer reads memory by the page_t 
- So, I changed the record_id to page_id for lock_table's head element
   - I also changed the key(pair) of the ```unordered_map lock_table```

### ```struct lock_t```
- Used the same api & code from the project04
- Two element ```lock_t* trx_next_lock_ptr``` & ```int owner_trx_id``` is added to the struct to make linked list for trx_t and to identify the  trx_id for the lock_t
  
### ``` int init_lock_table() ```
- Used the same api & code from the project04
- Setting the lock_table_latch

### ```lock_t* lock acquire(int64_t table_id,pagenum_t page_id, int64_t key,int trx_id,int lock_mode)```
- Used the same api & code from the project04
- Function that makes ```struct lock_t``` with the element of key,trx_id,lock_mode and add that lock_t to the ```lock_table(unordered map)``` with the  key(```std::pair(table_id,page_id)```)
- For concurrency control declare ```pthread_mutex_lock(&lock_table_latch)``` at the first of the function and ```pthread_mutex_unlock(&lock_table_latch)``` at the end of the function

### ```int lock_release(lock_t* lock_obj)```
- Used the same api & code from the project04
- Function that releases ```lock_obj``` from the lock_table lock_obj exists
- While releasing the ```lock_obj``` we need to wake up the ```pthread_cond_t``` of the locks that has been waiting because of the ```lock_obj```
   - locks that is conflicted with the ```lock_obj```
- For concurrency control declare ```pthread_mutex_lock(&lock_table_latch)``` at the first of the function and ```pthread_mutex_unlock(&lock_table_latch)``` at the end of the function

### ```void lock_awake(lock_t lock)```
- Function that wakes the locks that is waiting because it is conflicted by the ```lock```(parameter)
- Make a ```bool conflict_matrix[2][2]``` with shows which lock_mode pair makes a conflict    

- ```if(lock->owner_trx_id != start->owner_trx_id && (lock->record_id == start->record_id && conflict_matrix[lock->lock_mode][start->lock_mode]))```
   - Conflict happen when trx_id is different and record_id is same and the pair of ```lock_mode``` makes a conflict(I can know it by ```conflict_matrix```)
   - We can know locks : ```lock_t* start```s that is conflicted by the ```lock```
- If lock is Xlock we can awake up only one ```start```
   - Xlock -> Xlock & Slock -> Xlock only wake one Xlock
- If lock is Slock we can keep awaking up ```start```s
   - Xlock -> Slock can wake lots of Slocks

trx.h
===
### ```struct trx_header_t```
- Used to make a linked list of ```trx_id```s 
   - to know what ```lock```s are happening in ```trx_id```

### ```int init_trx_table()```
- Setting the trx_table_latch for concurrency control

### ```int trx_conflict(lock_table_element_t* entry,lock_t* lock);```
- Return 0 if ```lock``` is conflict with the locks in the ```entry```
- Return 1 if conflict does not happen
- ``if(lock->owner_trx_id != start->owner_trx_id && (lock->record_id == start->record_id && conflict_matrix[lock->lock_mode][start->lock_mode]))```
  - shows if conflict happen or not

### ```int trx_dead_check(int trx_id)```
- I didn't implemented...
- check deadlock by making a cycle dection algorithm
  - make with the pair of the ```lock```'s trx_owner_id that makes trx_conflict
  - make a cycle and add pairs while ```trx_acquire``` and check dead lock
- return 0 if deadlock detected
- return -1 if no deadlock is deteched

### ```int trx_acquire(lock_t* lock,int trx_id)```
- Try to acquire lock to the linked list(```trx_header```)
- Return 0 if successfully acquired lock in the linked list with ```trx_id``` 
- Return -1 if failed acquiring lock
- If deadlock is detected while lock is acquired to the linked list FAIL
- If conflict happen when lock is trying to acquire wait the ```lock```
   - ```pthread_cond_wait(&lock->Conditional_variable,&trx_table_latch);``` 
- For concurrency control declare ```pthread_mutex_lock(&trx_table_latch)``` at the first of the function and ```pthread_mutex_unlock(&trx_table_latch)``` at the end of the function

### ```void trx_abort(int trx_id)```
- I didn't implemented...
- Undo the commit that is acquired before the deadlock is detected
  - to undo we need to add element ```log```(map) to the ```lock_t``` that records the commit when ```trx_acquire``` successed
  - when deadlock detected we need to undo the commit according to the ```log```
- Function is declared if deadlock detected 
  - ex. if(dead_check(trx_id)) trx_abort(trx_id);

### ```int trx_begin()```
- return ```unique_trx_id``` if successfully made trx_header of the linked list and add to the ```trx_table(unordered_map)```
- For concurrency control declare ```pthread_mutex_lock(&trx_table_latch)``` at the first of the function and ```pthread_mutex_unlock(&trx_table_latch)``` at the end of the function


### ```int trx_commit(int trx_id)```
- Release ```lock```s that is in the linked list of ```trx_id```
- Return trx_id if success
- Return 0 if fail
- To Release lock declare ```lock_release(lock)``` (```lock``` is the element of the linked list)

buffer.h
===
### ```void unpin_buf(buffer_block* buf)```
- Unlock the mutex of the ```buf```

### ```void pin_buf(buffer_block* buf)```
- Lock the mutex of the ```buf```
- NOT USED

### ```buffer_block* buffer_read_page_trx(int64_t table_id, pagenum_t pagenum, page_t* dest)```
- Gets the buffer that has ```table_id```, ```pagenum```
- And lock the mutex of the buffer (Because if this function is declared it means buffer is using)

### ```void buffer_write_page_trx(buffer_block* buf, int64_t table_id, pagenum_t pagenum, page_t* src)```
- Write the ```buf``` in the ```buf_pool``` (buffer management)
- And unlock the mutex of the buffer (If I write buffer it means that I all used up the buffer)

db.h
===
### ```int init db(int num_buf)```
- When db is made I need to make lock table and trx table also for concurrency control
- To use the stuffs in trx.h & lock_table5.h 
- Declared the function ```init_lock_table()``` & ```init_trx_table()```

### ```int db_find(int64_t table_id, int64_t key, char* ret_val,uint16_t* val_size, int trx_id)```
- Read the ```char* value``` and ```val_size``` of the ```key```  
![image](https://user-images.githubusercontent.com/88487885/213924066-2c0ba70b-f6a3-47c4-a2fa-981097f5eebd.png)

### ```int db_update(int64_t table_id, int64_t key, char* value, uint16_t new_val_size,uint16_t* old_value_size, int trx_id)```
- Update the ```char* value``` and ```val_size```(```old_val_size``` to ```new_val_size```) of the ```key```
![image](https://user-images.githubusercontent.com/88487885/213924072-bb800b37-d102-4cd9-aed0-fbbcae5228a1.png)