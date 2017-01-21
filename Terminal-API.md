### Protocols
GPS/GLONASS terminals has own communicate protocol usually or use one from lot of standard protocols, such as GPS103. You must have library for processing this protocols. The daemon used plugin modules for this. One module for one protocol. Plugin module has two function for decode terminal data to database record and encode database record into terminal data format.

### decode function
* void terminal_decode(char *parcel, int parcel_size, ST_ANSWER *answer);

Parameter _parcel_ is pointer to the bytes array contains raw data received from terminal.
The length of this array is **socket_bufsize** defined in glonassd.conf file.

Parameter _parcel_size_ is number of received bytes from terminal, raw data length in another words.

Parameter _answer_ is pointer to ST_ANSWER structure, defined in **de.h** file. This structure contains array of decoded records, buffer for answer to terminal, etc.