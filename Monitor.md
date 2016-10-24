These features are available in the 'Monitor' tab of the main form. Use the icons on the ribbon, or use the popup menu (right-click on the treeview). This feature allows to use the "performance counters" of Windows available on the system (local system if connection type is local, or remote system if connection type is remote via WMI). Here are the available actions :

* **Add** : adds a counter. You will have to select a category, a counter and an instance (if required). You have to set the interval of refreshment (1000 ms by default).

* **Remove selection** : removes the counters selected in the tree

* **Start/Stop** : starts or stops the counters selected in the tree

* **Save report** : saves a report

To see a "performance counter", select it in the tree. Then the associated graph will be displayed.

* If you do not check 'Automatic' box, the left side of the graph will represent the date/time you specified

* If you check 'Now' box, the right side of the graph will represent the current date/time, else it will represent the date/time you selected

* If you check 'Automatic', or do not check 'Now', or check both, the number of values displayed will be determined by the number you specified (Max. values).