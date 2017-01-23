The daemon can transfer terminal data to another servers. Data can be transcoding to another terminal format (currently Wialon NIS or EGTS only) before transfering. Data can be stored for transfer later if remote server is down. The connection restoring to remote server if lost. The daemon can answer to remote server messages simulate behavior of the terminal. Each terminal can be transferring up to three servers.

### Set up forwarding

To enable forwarding edit glonassd.conf file first. Create section [forward] if not exists and add remote server parameters as described below.<br>
Example:

    [forward]
    list=forward.conf
    wialon_egts=193.193.165.165,20629,0,egts
    ;name=address,port,ip-protocol,terminal-protocol

Parameter _list_ point to file containing transfered terminals list.<br>
Next lines in this section describe remote servers. One line for one server.
In this example:
* _wialon_egts_ is a name of the server;
* _193.193.165.165_ is IP-address for server;
* _20629_ is port of the server;
* _0_ - tcp, 1 - udp (not available currently) protocol;
* _egts_ is terminal protocol wich server wait at the this address/port/protocol.

Then, create (or edit) _forward.conf_ file.
Example:

    ;ID=server_name
    71108=wialon_egts
    ;71108=server2
    ;71108=server3

Up to three server for one terminal available.<br>
The daemon will transcode terminal data from terminal protocol to server protocol if they do not match.

Restart daemon after edit any of *.conf files.

To disable forwarding commenting line with required server in _glonassd.conf_, or commenting lines with terminals ID in _forward.conf_ file. And restart daemon again.

To be continued.