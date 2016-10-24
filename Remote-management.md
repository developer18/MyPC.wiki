### Change connection type

The first thing to do to monitor a remote system is to change the connection type. There are three different connection types :

* **Local** : this is the default connection type. It is used to monitor the local system only.

* **Remote via WMI** : this is used to monitor a remote system via WMI (Windows Management Instrumentation).

* **Remote via MyPC server** : this is used to monitor a remote system via a client-server architecture.

To change the connection type, you have to open the 'Connection window' (Menu -> Change connection type). Then, disconnect from current machine, choose the new connection, configure it and click on 'Connect'.

### Which connection type should I choose ?

If you want to monitor the local machine, use 'local connection'.
 
If you want to monitor a remote machine, there are different points you should consider

* If you only want the list of processes/services with basic informations, Start/Stop features, you should use WMI

* If you do not have an account on the remote machine, you have to use MyPC server

* If you want to use Windows Performance Counters, you have to use WMI

* If you want to monitor the remote system and manage handles, memory or use some other advanced features, you have to use the server

* If you want to save reports about the remote system, you have to use the server

* If you want to search something with Search feature, you have to use the server

* In other cases, keep in mind that :

1. The server should always work (even if WMI is not installed for example), this is not the case of WMI

2. WMI might be easiest to use (nothing to start manually on the remote machine)


### WMI method

WMI method is the easiest way to monitor a remote system. You only need an account with a password on the remote machine. WMI must also be available in the remote machine (RPC server must be started). Here are the steps you should follow to connect MyPC to the remote machine :

* Start the remote machine and launch MyPC on the local machine
* Disconnect MyPC from the local machine
* Choose 'WMI connection'
* Enter the name of the remote machine
* Enter your username and your password (empty passwords are NOT allowed)
* Connect to remote machine ('Connect' button)

WMI is a nice way to monitor remote computers, but it is really limited. Only some informations/features are available :

* List of processes (but some informations are not available)
* List of services (but some informations are not available)
* List of modules (but some informations are not available)
* List of threads (but some informations are not available)
* New process / Kill process / Change process priority
* Some actions on services (start, stop, pause...)


### Client-server method

Client-server method is more complex than WMI and it requires to run something (MyPC as a server) on the remote machine. But it allows to monitor the processes/services/modules/... and all related objects just as if you were monitoring a local machine : all features/informations are available (except performance counters).

Here are the steps you should follow to connect MyPC to the remote machine :

* Start the remote machine and launch MyPC on the local machine
* start MyPC as a server on the remote machine (you could use launch server.bat, it launches MyPC with -server option).
disconnect MyPC from the local machine
* Choose 'Client-server connection'
* Enter the IP of the remote machine, and select the port number you used when starting the server (8085 by default)
* Connect to remote machine ('Connect' button)

