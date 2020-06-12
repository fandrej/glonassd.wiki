### Compilation
**glonassd** written in C.
Use Makefile for compilation.

**make all** for compile daemon + database library + terminals libraries<br>
**make glonassd** for compile daemon only<br>
**make pg** for compile database (PostgreSQL) library<br>
**make name** for compile terminal **name** library

This project was compiled with gcc 6.3.0 for x86_64-linux-gnu.

<br>
### Add Redis library (hiredis) to compilation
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
-I/usr/local/include/hiredis rds.c -lhiredis<br>
to compilation parameters.