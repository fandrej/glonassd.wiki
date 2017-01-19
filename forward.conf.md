### forward.conf overwiev

Forward configuration file is plain text file "forward.conf".<br>
Path to this file stored in parameter **list** in section **forward** in main configuration file.<br>
Each parameter placed in new line. Strings with comments started with char ';' or '#'. Empty lines ignored.<br>
Example:

	#forward list of devices
	#strings format:
	#deviceID=server_name
	#where: device ID = ID or IMEI of the gps/glonass terminal
	#       server name = name of the server in [forward] paragraph of the glonassd.conf
	#up to 3 retranslation server for 1 device max

	71108=wialon_egts
	71098=wialon_nis

Each terminal can be retranslated to 3 servers maximum.