# NWCheckPRTG
Scans an ip-range from a windows client and sends the result to a prtg server.

If you want to monitor, that a specific client is not able to access another subnet, you can do this with NWCheck.
You can run the program as a scheduled task or run it over a script.

For example:
You have a client-network 10.0.0.X and a server-network 20.0.0.X, and the clients should not be able to access the server-network.
Run this application on one of the clients with the parameters NWCheck 20.0.0.0 255.255.255.0 myPrtgHostname 5050 SENSOR_ID loop.
Then you need to add a push data sensor on your prtg server and add this to the parameters.
If you configure your firewall afterwards, and your server network has been opened by mistake, you would get a notification on your prtg server.
