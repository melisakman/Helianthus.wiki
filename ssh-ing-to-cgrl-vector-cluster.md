# Connecting to CGRL vector cluster for the first time
The first thing you would like to do is get access to cgrl. Here is the [form](http://qb3.berkeley.edu/qb3/cgrl/docs/CGRLApplication.pdf) to do that.

But first simply send an e-mail to Jason Huff (CGRL coordinator) at cgrl@berkeley.edu. 

After you get your log-in details, follow the steps [here](http://research-it.berkeley.edu/services/high-performance-computing/logging-savio). You need to install the google authenticator, a password generator that will allow you to connect to the cluster through ssh. Once you have that going open a  terminal window and ssh by:

`ssh yourUserName@hpc.brc.berkeley.edu`

You will be prompted for a password and now you enter your password followed by the 6-digit number created by google authenticator. I am afraid you need to do this every time you ssh to the cluster as well as when you are transferring files through scp (and we will talk about that too) You should be hooked to CGRL after you enter your password.

