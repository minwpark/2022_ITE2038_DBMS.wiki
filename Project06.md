
### I didn't made the deadlock detection


db.h
===

### ```int init_db(int buf_num,int flag,int log_num,char* log_path,char* logmsg_path)```
- Used the same api & code from the project05
- But by the new parameters I tried to find a log file and make a recovery with that log_path

log.h
===
### ```#define RECOVER 0```
- define the Recover mode noraml recover as 0

### ```#define REDO_CRASH 1```
- define the REDO_CRASH as 1

### ```#define UNDO_CRASH 2```
- define the UNDO_CRASH as 2

```
#define Log_Size 0
#define LSN 4
#define Prev_LSN 12
#define Transaction_ID 20
#define Type 24

#define Table_ID 28
#define Page Number 36
#define Offset 44
#define Data_Length 46 // N 을 의미
#define Old_Image 48
#define New_Image 48 // +N
#define Next_Undo_LSN 48+8 //+2N

struct log_record{
    char* data;
};

struct log_record log_record;
```
- by making this struct I wanted to make a log record format
- also by defining the numbers that points the data[k] ( k : start of the format )
- I wanted to make it similar to the ```page.h``` that shows the each data by the 1 : 1 matching function

