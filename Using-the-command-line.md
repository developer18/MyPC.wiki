Here are the different arguments which can be used in command line to start MyPC :

 * To start MyPC as a server :
     * -server [-hide] -port PORT_NUMBER
          *  -server : specifies server mode to be used
          *  -hide : hide the GUI of the server (optional)
          *  -port PORT_NUMER : specifies the port number to use for network communication
          *  Example : MyPC.exe -server -hide -port 12700

  * Other parameters :
    * -nodriver : MyPC won't use its driver in kernel mode
    * -ssfile FILE_NAME : does not start MyPC but only create a snapshot file of the system, and save it as
      FILE_NAME file (relative or absolute path).