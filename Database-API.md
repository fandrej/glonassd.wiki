### Plugin library for database

Current build working with PostgreSQL database.<br> 
Database module has name **pg.so**, it is dinamyc load plugin.<br>
To use another database your must write library with two functions: 
* void *db_thread(void *arg)
* void *timer_function(void *ptr)

### Sorce file headers
The source file must contains three headers:

	#include "glonassd.h"
	#include "de.h"
	#include "logger.h"

### db_thread function
This function running in a separate thread and doing all the work:
* open and close database connection
* create a message queue
* wait massage with decoded terminal data
* write data to database

Function called from main module like this:<br>
_pthread_create(&db_thread, NULL, db_thread_func, &stConfigServer);_<br>
where _stConfigServer_ is pointer to main configuration structure ST_CONFIG_SERVER (glonassd.h).<br>
ST_CONFIG_SERVER contains database parameters, such as host, port, name, user, password, etc.

### Message queue
Queue created with function [mq_open](http://man7.org/linux/man-pages/man3/mq_open.3.html) and has name defined in constant QUEUE_WORKER (in glonassd.h).<br>
Each terminal processing thread also open this queue and write decoded terminal data (messages) into it.<br>
Messages for this queue described in file **de.h** (ST_RECORD stucture).

Each POSIX message queue in linux has fixed size, known as "POSIX message queues" and you can see it by use command "ulimit -a". For 64-bit system this size, by default, is 819200 bytes.<br>
Size of ST_RECORD structure is 224 bytes. Like this, queue can contain, in theory, 819200 / 224 = 3657 messages maximum (in fact less) at the same time. 

But if the user on whose behalf the running daemon has root privilege or can change POSIX message queue size, this restriction may be lifted. Also system administrator can change default POSIX message queue size by editing _msgqueue_ value in /etc/security/limits.conf file.

So, message queue create like this:

	queue_workers = mq_open(QUEUE_WORKER, O_RDONLY | O_CREAT, S_IRUSR | S_IWUSR, &queue_attr);

After message queue was created, database thread must wait messages like this:

	while( 1 ) {
		msg_size = mq_receive(queue_workers, msg_buf, buf_size, NULL);
		if( msg_size > 0 )
			write_data_to_db(db_connection, msg_buf, sql_insert_point);	// write message to database
	}

where _sql_insert_point_ is text of the SQL-operator for insert record in the database.

### timer_function function
The timer_function is timer triggered function. It also work in separate thread and usually call script, specified in configuration file glonassd.conf in section **server** to parameter **timer**.<br>
The argument _ptr_ is pointer to timer structure ST_TIMER (glonassd.h). This structure contains path to the fired script. Before calling script, function can connect to database if needded.

### Log errors
To log errors you can call log-function like this:

	logging("database thread[%ld]: error %d: %s\n", syscall(SYS_gettid), errno, strerror(errno));

### Compile plugin library
Compile can be like this:

	gcc -c -std=gnu99 -D_REENTERANT -m64 -fpic -Wall -Werror -O2 -flto -g0 -I/usr/include/nptl -lpq -lpthread -L/usr/lib/nptl -rdynamic -ldl -lrt -lm db.c -o db.o
	gcc -shared -o db.so db.o

where db.c is source file and db.so is plugin library.

### Use plugin library with daemon
To connect plugin library to daemon set parameter **db_type** in glonassd.conf file to name of the .so file. E.g. db_type=pg for pg.so.


To be continued.