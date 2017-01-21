### Protocols
GPS/GLONASS terminals has own communicate protocol usually or use one from lot of standard protocols, such as GPS103. You must have library for processing this protocols. The daemon used plugin modules for this. One module for one protocol. Plugin module has two function for decode terminal data to database record and encode database record into terminal data format.

### decode function
* void terminal_decode(char *parcel, int parcel_size, ST_ANSWER *answer);

Parameter _parcel_ is pointer to the bytes array contains raw data received from terminal.
The length of this array is **socket_bufsize** defined in glonassd.conf file.

Parameter _parcel_size_ is number of received bytes from terminal, raw data length in another words.

Parameter _answer_ is pointer to ST_ANSWER structure, defined in **de.h** file. This structure contains array of decoded records, buffer for answer to terminal, etc.

The code in _terminal_decode_ function must decode raw data from terminal and put data to the ST_RECORD array in _answer_ record by record. Maximum decoded records in array is MAX_RECORDS defined in **de.h** file. Field _count_ of the _answer_ is number of decoded records. Field _answer_ of the _answer_ structure must contains answer to terminal if requierd and field _size_ must contains size of answer in bytes. If answer not required this fields are zero.

### encode function
* int terminal_encode(ST_RECORD *records, int reccount, char *buffer, int bufsize)

Parameter _records_ is array of the ST_RECORD structure.<br>
Parameter _reccount_ is number of the records in array _records_.<br>
Parameter _buffer_ is buffer for encoded data.<br>
Parameter _bufsize_ is length of the _buffer_ in bytes.

This function encode data from records in interior format to terminal format. The function return number of bytes of the encoded data or zero if no data encoded.

Simle example for this functions in **soap.c** file.

### Sorce file headers
The source file must contains three headers:

	#include "glonassd.h"
	#include "de.h"
	#include "logger.h"

### Log errors
To log errors you can call log-function like this:

	logging("database thread[%ld]: error %d: %s\n", syscall(SYS_gettid), errno, strerror(errno));

### Compile plugin library
Compile can be like this:

	gcc -c -std=gnu99 -D_REENTERANT -m64 -fpic -Wall -Werror -O2 -flto -g0 -I/usr/include/nptl -lpq -lpthread -L/usr/lib/nptl -rdynamic -ldl -lrt -lm module.c -o module.o
	gcc -shared -o module.so module.o

where module.c is source file and module.so is plugin library.

### Use plugin library with daemon
To connect plugin library to daemon create new listener section in glonassd.conf file with name of the .so file. E.g. [module]. Add parameters for protocol, port, etc, to this section. Enable protocol and port in firewall. And restart daemon.


To be continued.