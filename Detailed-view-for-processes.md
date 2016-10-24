When you double-click on a process (on the list of the processes on the main form), it opens a form which shows all available informations about the process. There are 16 different tabs :

* **General** : general informations about the process ('Get online infos' displays online informations about the process, depending on its name)

* **Statistics** : all numerical informations available about the process

* **Performances** : three performance graphs (Cpu usage with average cpu usage, physical memory usage, I/O delta)

* **Token** : displays privileges. Enable/Disable/Remove menus allows to enable/disable/remove the selected privileges

* **Memory** : displays all the memory regions of the process. 'View memory' menu opens the hex editor and shows the memory at the region' base address. 'Jump to peb' menu opens the hex editor and shows the memory at the PEB address. You can also free/decommit memory regions and even change memory protection type.

* **Informations** : displays informations as text (RTF)

* **Services** : displays services owned by the process

* **Network** : displays TCP/UDP connections opened by the process

* **Strings** : displays strings readable in the image file (on the disk) or in memory. It is possible to save the results and search a sub-string.

* **Environment** : displays all the environment variables of the process

* **Modules** : displays loaded modules. 'View memory' menu opens the hex editor and shows the memory at the module' base address.

* **Threads** : displays threads of the process

* **Windows** : displays windows of the process

* **Handles** : displays handles opened by the process. "File" handles are only shown if MyPC kernel driver is loaded. Double-click on a handle to display detailed informations about the handle and some available actions, depending of the type of handle you've selected.

* **Log** : powerful tool to monitor all changes made by/on a process. See Log feature.

* **History** : displays the history of one or more numerical counter(s). Select the desired counters on the left to display the associated graphs on the right. The history of all processes is collected in memory in real time and there is no need to open the detail view of the processes to collect informations, but the size of informations collected is limited. By default, only 100KB of history data are stored by process. You can configure it (or set it as unlimited) in the 'Preferences' window.

* **Heaps** : displays the list of heap nodes of the process. You will have to unlock this feature using the specific button on the listview. Please note that for now, MyPC could crash when trying to enumerate heaps of some specific processes. When heap nodes are displayed, you can view associated blocks by double-clicking on a heap node. You can then view the memory of the process (using the hex-editor) by double-clicking on a heap block.