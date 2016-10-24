When you double-click on a service (list of the services on the main form), it opens a form which shows all available informations about the service. There are 4 tabs :

* **General - 1** : displays general informations ('Get online infos' displays online informations about the service, depending on its name)

* **General - 2** : some other informations

* **Dependencies** : displays dependencies of the service

* **Informations** : displays informations as text (RTF)


### Detailed view for jobs

When you double-click on a job (list of the jobs on the main form), it opens a form which shows all available informations about the job. There are 3 tabs :

* **General** : displays processes in the job

* **Statistics** : displays statistics about the job

* **Limitations** : displays limits applied to the job. It also allows user to specify new limits for the job.


### Log feature

This feature allows to monitor all changes made by/on a process (Process detail view -> Log tab). Check 'Activate log' to enable the feature to collect the changes.
Click on 'Options' and choose the desired options :

* **Capture** : the changes to monitor. For example, if you check 'Handles', it will monitor the handles opened/closed by the process. Check 'Created' and/or 'Deleted' to monitor new objects and/or deleted objects (in our example : opened handles and/or closes handles).

* **Show** : the items to show on the list. If you uncheck all boxes, nothing will be displayed, and if you check all boxes, all collected changes will be displayed. This option should be used for two reasons : to see only specific changes (example : you monitor everything and just want to see new threads), and to economize CPU usage (when all options are activated, display all changes may require a lot of CPU time)

* **Interval** : the interval between two 'snapshots of informations'. If you specify a small value, it may will require a lot of CPU time.

* **Auto scroll** : automatically scroll (or not) the view (i.e. ensure that the last item of the listview is available).


### Dependency viewer

This feature allows to view dependencies of an executable/*.dll/*.sys. If the Dependency viewer is shown with Module->Show dependencies or Process->Show dependency, there is no need to select the file, otherwise you will have to use 'Open...' menu.

Once your file is opened, you will see the import/export tables and all informations available in a classical Dependency viewer.


### System Snapshot Feature

This feature is designed for remote assistance (for example on an Internet forum). Here is how you should use it :

* You have a problem on your computer (for example it's slow, or buggy, or you don't know how to remove a malware)
* You download MyPC and install it
* you start MyPC and save a snapshot of your system using the associated menu
* You  upload your System Snapshot File on a website such as http://megaupload.com/
* You post a message on a computer Internet forum explaining what is your problem, and you give a link to download your System Snapshot File
* anyone who has MyPC installed on his computer can download your System Snapshot File and use it to determine what is the problem of your system :

   * First step is to connect MyPC to the System Snapshot File (using Change connection type -> Snapshot -> Select the System Snapshot File -> Connect)
   * **Then it is possible to analyze the system as if the user is running MyPC to analyze a local machine**, and it's easy to determine what is the problem of the system

It is also possible to explore a System Snapshot File to see which data are stored in it by using the Explore System Snapshot File menu.


