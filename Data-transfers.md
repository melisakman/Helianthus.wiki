There are several ways to transfer data to the cluster storage space. The login node to do this is different from your regular login node. You connect to this node by:

$ ssh UserName@dtn.brc.berkeley.edu

But you still use the same system for the password. Yep, the combination of your password and the 6-digit number from google authenticator.

Another way to get to this node is to directly ssh from the login node. So after you do:

$ ssh UserName@hpc.brc.berkeley.edu

You simply do:

$ ssh dtn

And this will take you to the data transfer node (dtn)