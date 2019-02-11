# How to use scripts:

Try it first in test infrastructure! I have tested the scripts on mine.
The responsibility is on your own - Take care !

## Connect_Vcenter:

The command require some arguments that are mandatory like the Vcenter Name/IP, the username, the password.
On argument is not mandatory: the log path 
The script must be called from PowerCLI command line. From PowerShell, it's necessary to import the Vmware module fisrt or run manually the shortcut for PowerCLI.

Example with log file: .\Connect_Vcenter.ps1 -vcserver 10.10.10.1 -user administrator@vsphere.local -password 'Pa$$w0rdVC01!' -logspath C:\connect_vcenter.txt

Example without log file: .\Connect_Vcenter.ps1 -vcserver 10.10.10.1 -user administrator@vsphere.local -password 'Pa$$w0rdVC01!'

NOTE: the password should NOT contain any simple quote. Simple-quotes are used to escape specials characters but could also encapsulate the all password.
Find more information about PowerCLI Commandlet on : https://code.vmware.com/tool/vmware-powercli/6.5

## TakeSnapshot

The command require some arguments that are mandatory like the cluster name and the snapshot name.
On argument is not mandatory: the log path 

Example with a specific cluster: .\TakeSnapshot.ps1 -snapname SnapshotBeforeChange -cluster MyCluster -logpath C:\CreateSnapshotlog.txt

Example with all cluster: .\TakeSnapshot.ps1 -snapname SnapshotBeforeChange -cluster * -logpath C:\CreateSnapshotlog.txt

Find more information about PowerCLI Commandlet on : https://code.vmware.com/tool/vmware-powercli/6.5

## RemoveSnapshot

The command require some arguments that are mandatory like the cluster name and the snapshot name.
On argument is not mandatory: the log path 

Example with a specific cluster: .\RemoveSnapshot.ps1 -snapname SnapshotBeforeChange -cluster MyCluster -logpath C:\CreateSnapshotlog.txt

Example with all cluster: .\RemoveSnapshot.ps1 -snapname SnapshotBeforeChange -cluster * -logpath C:\CreateSnapshotlog.txt

Find more information about PowerCLI Commandlet on : https://code.vmware.com/tool/vmware-powercli/6.5

## RevertSnapshot

In development