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
