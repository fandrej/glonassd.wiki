### Run
Use **./glonassd start** command for start daemon from daemon folder, **stop** | **restart** parameters for stop and restart daemon.<br>
Use -c path/to/config/file parameter for config file not in daemon folder.<br>
Use **service glonassd start** and **service glonassd stop** for start/stop if daemon configured to automatically startup.

### Autostart configure
Edit **DAEMON** variable in **glonassd.sh** file for correct path to daemon folder.<br>
Copy **glonassd.sh** file in **/etc/init.d** folder.<br>
Use **chmod 0755 /etc/init.d/glonassd.sh** for make it executable.<br>
Use **systemctl daemon-reload** and **update-rc.d glonassd.sh defaults** for enable autostart daemon.<br>
Use **update-rc.d -f glonassd.sh remove** for diasble autostart without delete glonassd.sh file.<br>
Delete /etc/init.d/glonassd.sh file and use **systemctl daemon-reload** for fully cleanup daemon info.
