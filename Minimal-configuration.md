In [glonassd.conf](/fandrej/glonassd/wiki/glonassd.conf) file in **server** section edit values for:<br>
**listen** - IP addres listen trackers interface<br>
**transmit** - IP addres retranslation to remote server interface<br>
**log_file** - full path to log file<br>
**db_host, db_port, db_name, db_schema, db_user, db_pass** - parameters for you PostgreSQL database<br>
Comment or uncomment terminals sections for used terminals and edit listeners ports.

For forwarding terminals data to remote server see comments in **forward** section of the [glonassd.conf](/fandrej/glonassd/wiki/glonassd.conf) file.<br>
For schedule database tasks see comments about **timer** parameter in **server** section of the **glonassd.conf** file.