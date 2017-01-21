The daemon can transfer terminal data to another servers. Data can be transcoding to another terminal format (currently Wialon NIS or EGTS only) before transfering. Data can be stored for transfer later if remote server is down. The connection restoring to remote server if lost. The daemon can answer to remote server messages simulate behavior of the terminal. Each terminal can be transferring up to three servers.

### Set up forwarding

To enable forwarding edit glonassd.conf file first. Create section [forward] if not exists and add remote server parameters as described below.<br>
Example:

    [forward]
    list=forward.conf
    wialon_egts=193.193.165.165,20629,0,egts

Parameter _list_ point to file containing transfered terminals list.<br>
Next lines in this section describe remote servers.


To be continued.