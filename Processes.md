These features are available in the 'Processes' tab of the main form. Use the icons on the ribbon, or use the popup menu (right-click on the listview). All actions are available for all the different processes you select in the list. Depending of the type of connection MyPC uses (local, WMI...), some actions are disabled.

* **Kill** : it will terminate the process instantly using the standard NtTerminateProcess method.

* **Kill process tree** : it will kill the selected process and all of its child processes.

* **Kill process by method** : this allows to kill the selected process using non-standard methods, in case of protected processes such as antivirus softwares.

* **Stop** : pauses the selected process. Use "resume" to resume it.

* **Resume** : resumes the selected process after a "stop".

* **Change priority** : changes the priority of the selected process.

* **Reanalize** : this will refresh the "fixed" informations about a process, for example the path of the executable. It should be used when these informations are not available. For example, if the path or the user name is not displayed, just reanalize the process to get the informations another time.

* **Other -> Reduce working set size** : this will reduce the working set size used by the selected process.

* **Other -> Set affinity** : you will be able to select the processor(s) that the process will use.

* **Other -> Create dump file** : creates a custom dump file of the process' memory.

* **Job -> Add to job** : adds the selected processes to a job. See Jobs.

* **Job -> Control job** : opens a window with detailed informations about the job related to the selected process

* **File properties** : opens the Windows property dialog box about the executable file.

* **Open directory** : opens the directory which contains the executable file

* **File details** : shows details of the executable in the 'File' tab.

* **Internet search** : searches for the executable name on the Internet.

* **View dependencies** : opens the Dependency viewer to see dependencies of the selected process.

**Double-click on a process to open a detailed view of the process.**

