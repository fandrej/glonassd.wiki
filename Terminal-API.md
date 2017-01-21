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


To be continued.