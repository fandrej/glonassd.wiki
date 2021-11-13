### Compilation
**glonassd** written in C.
Use Makefile for compilation.

**make all** for compile daemon + database library + terminals libraries<br>
**make glonassd** for compile daemon only<br>
**make pg** for compile database (PostgreSQL) library<br>
**make name** for compile terminal **name** library

This project was compiled with gcc 6.3.0 for x86_64-linux-gnu.



### Add Postgresql library (libpq-fe.h) to compilation
sudo apt-get install libpq-dev<br>
<br>
In your *.c file:<br>
#include <libpq-fe.h><br>
<br>
In your Makefile:<br>
Add:<br>
-I/usr/include/postgresql -lpq<br>
to compilation parameters.


### Add Redis library (hiredis.h) to compilation
cd /opt/glonassd (or your dir.)<br>
git clone https://github.com/redis/hiredis.git<br>
cd hiredis<br>
make<br>
sudo make install<br>
sudo mkdir /usr/include/hiredis<br>
sudo cp libhiredis.so /usr/lib/<br>
sudo cp hiredis.h /usr/include/hiredis/<br>
sudo cp read.h /usr/include/hiredis/<br>
sudo cp sds.h /usr/include/hiredis/<br>
sudo ldconfig<br>
<br>
In your *.c file:<br>
#include <hiredis/hiredis.h><br>
<br>
In your Makefile:<br>
Add:<br>
-I/usr/local/include/hiredis -lhiredis<br>
to compilation parameters.



### Add Oracle client library (ODPI-C) to compilation

#### Oracle Database Programming Interface for C (ODPI-C) help:
https://oracle.github.io/odpi/<br>
https://oracle.github.io/odpi/doc/installation.html#id8<br>


##### Install Oracle client from zip
https://oracle.github.io/odpi/doc/installation.html#id9<br>
<br>
cd /opt/glonassd (or your dir.)<br>
mkdir -p /opt/oracle<br>
cd /opt/oracle<br>
wget https://download.oracle.com/otn_software/linux/instantclient/214000/instantclient-basic-linux.x64-21.4.0.0.0dbru.zip<br>
unzip instantclient-basic-linux.x64-21.4.0.0.0dbru.zip<br>
sudo apt-get install libaio1<br>
sudo sh -c "echo /opt/oracle/instantclient_21_4 > /etc/ld.so.conf.d/oracle-instantclient.conf"<br>
sudo ldconfig<br>
cd /opt/glonassd<br>
mkdir -p /opt/oracle/instantclient_21_4/network/admin<br>
nano /opt/oracle/instantclient_21_4/network/admin/tnsnames.ora<br>
```
ORABASE =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = TCP)(HOST = 192.168.1.x)(PORT = NNNN))
    )
    (CONNECT_DATA =
      (SERVICE_NAME = orcl)
    )
  )
```

##### install ODPI-C
git clone https://github.com/oracle/odpi.git<br>
cd odpi<br>
make<br>
sudo make install<br>

_installed to:_<br>
_/usr/local/share/odpi_<br>
_/usr/local/include/dpi.h_<br>

cd /opt/glonassd<br>
rm -rf odpi<br>

cd /opt/glonassd<br>
make -B oracle<br>


##### Modifi database settings in glonassd.conf
```
# database: Oracle
db_type=oracle
db_name=ORABASE
db_schema=
db_user=database_user
db_pass=database_user_password
# Next 2 parameters not used for connectivity, for log messages only:
db_host=192.168.1.x
db_port=NNNN
```
