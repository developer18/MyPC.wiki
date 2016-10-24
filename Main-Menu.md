Here are the features available in the main menu (click on the Orb) or when you click on the small icons on the ribbon, near the Orb :

* **Restart with privileges** : if YAPM is running on Vista or above and UAC is enabled, this button will cause YAPM to restart with full privileges. This will require an administrator account and will prompt the user to accept the elevation of YAPM. This elevation is required to enable all features of YAPM (job management and control of all processes).

* **Change connection type** : changes the type of connection YAPM is using. You can choose "local", "remote via WMI" or "remote via server". "Local" should be used to monitor the system on which YAPM is running. "WMI" should be used to monitor a remote machine on the same workgroup. It's a bit limited but does not require anything to be started on the remote machine. "Server" should be used to have full control on the remote machine, but it requires YAPM to be launched on the remote machine as a server. See Remote monitoring.

* **Emergency hotkeys** : adds custom hotkeys you will be able to use in case of emergency. For example, you can configure YAPM to kill the foreground application with Ctrl+Shift+Suppr shortcut. See Emergency hotkeys.

* **Save report** : saves a report about the local system.

* **About** : displays the 'about' window.

* **Free memory** : calls the garbage collector and tries to free some memory used by YAPM.

* **Preferences** : shows preferences window.

* **Quit** : closes YAPM.

* **Log file** : displays the history of new/killed processes.

* **System informations** : displays numerical informations about the local system.

* **Windows list** : displays the list of the windows opened by YAPM itself. You can show or close these windows.

* **Find Window' Process** : this allows to determine which process owns a particular window displayed on the screen

* **Bug report & feedbacks** : opens a window with some links to send feedbacks and contact me

* **Hidden processes feature** : shows hidden processes, e.g. rootkits. See Show hidden processes

* **Dependency viewer** : shows dependencies of a process/dll/driver

* **Pending tasks** : displays the list of pending tasks (e.g. the action launched by the user which are not yet completed)

* **Create service** : allows to create a new service. See Create Service.

* **Network statistics** : displays statistics about TCP/UDP traffic on the local machine.

* **Save System Snapshot File** : saves a snapshot of the local system.

* **Explore System Snapshot File** : allows to explore a snapshot file.