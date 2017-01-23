Edit values in **server** section of the **glonassd.conf** file:<br>
**listen** - IP addres listen trackers interface<br>
**transmit** - IP addres retranslation to remote server interface<br>
**log_file** - full path to log file<br>
**db_host, db_port, db_name, db_schema, db_user, db_pass** - parameters for connect to PostgreSQL database<br>
Comment or uncomment terminals sections for used terminals and edit listeners ports.

See comments in **forward** section of the [[glonassd.conf|glonassd.conf]] file for retranslating terminals data to remote server.<br>
See comments about **timer** parameter in **server** section of the **glonassd.conf** file for schedule database tasks.