file.h
===
### ```#define FREE_PAGE_NUMBER ((INITIAL_DB_FILE_SIZE / PAGE_SIZE) -1)```  
- the number of the free page number appears when file is created

### ```typedef struct page_t ```
- It is the struct of the page the will be moving like a linked list 

- It needs to point next page and etc...

- So, I made it ```char data[PAGE_SIZE]``` and to put or get ```pagenum_t``` data, I used ```set_data``` and ```get_data``1 that will be explained below
  
### ```#define SIZE_TYPE sizeof(pagenum_t)```  
- I used it to define the sizeof the ```pagenum_t``` type because when we change the basic unit we will change the ```pagenum_t```  

 ```cpp
#define header_magic_number 0  
#define header_next_free_page_number sizeof(pagenum_t)*1  
#define header_number_of_free_page sizeof(pagenum_t)*2  
#define free_page_next_free_page_number 0   
```  
- I also define the other words to match with the basic unit


file.cc
===

### ```std::vector<int> opened_fd;```
- used vector to know what files we opened  
### ```void put_data(void*dest, pagenum_t source)```  
- Put ```pagenum_t source``` type data in a ```*dest``` which is ```data[]``` in ```page_t```   
### ```void get_data(pagenum_t *num, const void* source)```   
- Get ```pagenum_t num``` which is in ```source``` 

### ```int file_open_database_file(const char* pathname)```

- This function opens the datebase file OR make file
- **Check if file with the pathname exists we need to read it**   
by : ```cpp int fd = open(pathname, O_RDWR | O_SYNC ,0644); ```  
1. ```fd > 0```  = the file exists  
2. ```fd == 0```  = we have to make a new page  

- When there is no file that belongs to the pathname I used ``` fd =  open(pathname, O_RDWR | O_CREAT | O_SYNC,0644);```  to create fd of the file

- Made ```header_page``` first 
- Then, I used ```for``` to create ```free_page``` amount of ```FREE_PAGE_NUMBER```
- used ```file_write_page``` to write page on the file  
  
### ```pagenum_t file_alloc_page(int fd)```

- Returns the allocated page  

- I returned the page which header pointed   

- Then made the header to point the another page which was pointed by the original page that header was pointing(which is now allocated page)
  
- If header is pointing 0x0000 then it means no free page is left in the file

- So, I double the file size ```data_header_number_of_free_page*2``` and created free pages amount of ```ata_header_number_of_free_page```  
- Also, made the last page to point 0


### ```void file_free_page(int fd, pagenum_t pagenum)```
- This function make allocate page which is addressed in ```pagenum``` into free page
  
- I made it allocaed by joining by using header page to point the allocate page   

- Allocate page is now connected so I made the page which is been freed to point the page which header page was pointing  

- Since, page is now freed I cleared the page which was allocated by ```free_page.data[0] ={0,}```    

### ```void file_read_page(int fd, pagenum_t pagenum, struct page_t* dest)```

- Read the page which is in ```fd``` file and that has addressed in ```pagenum*PAGE_SIZE``` read as much as ```PAGE_SIZE``` and give it to ```dest```

- Used ```pread``` to implement

### ```void file_write_page(int fd, pagenum_t pagenum, const struct page_t* src)```

- It is same as the ```void file_read_page()```

- But, I have to write the ```src``` to the page So, I used ```pwrite``` to implement

### ```void file_close_database_file()```

- I used ```open()``` so I used ```close()``` to close file  
- We don't know how many files we opened so I used vector ```opened_fd``` to make sure  I will close all the file that I have opened

file_test.cc
===
### ```TEST(FileInitTest, HandlesInitialization)```
- Checked the file size using ```lseek(fd,(off_t)0,SEEK_END)``` and checked if it is same as ```INITIAL_DB_FILE_SIZE```

- Checked the file number that is made by getting data of ```header_page.data[header_number_of_free_page]``` and check if it is same as ```INITIAL_DB_FILE_SIZE / PAGE_SIZE```

### ```TEST_F(FileTest, HandlesPageAllocation)```

- Checked that function: ```file_alloc_page``` and ```file_free_page``` works correctly

- ```file_alloc_page``` returns 2559 which I excepted and ```file_free_page``` puts the page into the page linked 

- I check that freed page is linked and allocated page is not linked by putting all linked page's address in the vector ```std::vector<pagenum_t> free_page_list``` and checked that I can't find the allocated page's address in the vector and can find the freed page's address in the vector by the function ```find()```

### ```TEST_F(FileTest, CheckReadWriteOperation)```

- Check if  function ```file_write_page()``` and ```file_read_page()``` works correctly

- I checked by writing ```page_t src``` which has 'a' amount of the ```PAGE_SIZE / sizeof('a')``` in the file
- Read the file and put it into ```dest``` 
- Then, Compared each element of the matrix which are ```src``` , ```dest```by using ```for``` function

### ```TEST_F(FileTest, CheckDoubledFileSize)```

- Checked if file size is doubled when file has no free page

- I made file to have no free page by allocating all page by ```file_alloc_page``` function repeating as the amount of file size

- Then get the file size which is recorded in the header page [16-23] and compare if it is really doubled