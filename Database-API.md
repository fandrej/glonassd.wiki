### Plugin library for database

Current build worked with PostgreSQL database.<br> 
Database module has name **pg.so**, it is dinamyc load plugin.<br>
To use another database your must write library with two functions: 
* void *db_thread(void *arg)
* void *timer_function(void *ptr)

### db_thread
This function running in a separate thread and doing all the work:
* open and close database connection
* create a message queue
* wait massage with decoded terminal data
* write data to database

### Message queue
Queue created with function [mq_open](http://man7.org/linux/man-pages/man3/mq_open.3.html) and has name defined in constant QUEUE_WORKER (in glonassd.h).<br>
Each terminal processing library also open this queue and write decoded terminal data (messages) into it.<br>
Messages for this queue described in file **de.h** (ST_RECORD stucture).

Each POSIX message queue in linux has fixed size, known as "POSIX message queues" and you can see it by use command "ulimit -a". For 64-bit system this size, by default, is 819200 bytes.<br>
Size of ST_RECORD structure is 224 bytes. Like this queue can contain, in theory, 819200 / 224 = 3657 messages maximum (in fact less). 3657 / 60 seconds = maximum 60 terminals parcels can be processing and written in the database at the same time.

But if the user on whose behalf the running daemon has root privilege or can change POSIX message queue size, this restriction may be lifted. Also system administrator can change default POSIX message queue size by editing RLIMIT_MSGQUEUE size in /etc/security/limits.conf file.