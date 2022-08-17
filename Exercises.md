## Exercise 1: Approach to the platform
This exercise provides an introduction to the tutorial environment. 

Files that must be modified in this exercise:
* topo.py located on the path GITA-P4/mininet/topo.py
* main.p4 located on the path GITA-P4/p4src/main.p4
* flows file located on the path GITA-P4/p4src/flows

### Topology and Mininet
The exercise requires the creation of two links between two devices (H1 - H2) and one switch (SW), the following diagram shows the resulting topology:

![](https://github.com/nat-20/GITA-P4/blob/main/images/topology.png)

The first task to perform is to edit the file “topo.py” and the instructions can be found in the file with the comment code _”TO DO”_. 

After the previous step you can check that the topology was created correctly using the following commands:
The first task to perform is to edit the file “topo.py” and the instructions can be found in the file with the comment code ”TO DO”. 

After the previous step you can check that the topology was created correctly using the following commands:
* `make p4-build`
* `make start`
* `make mn-log`

> NOTE: Although the p4 file has not yet been edited, the command `make p4-build` is necessary because the command `make start` uses it to create the switch s1.

At the end of the last command, CLI output is expected to look like the following screenshot, the highlighted line indicates that the topology was successfully created with mininet:

![](https://github.com/nat-20/GITA-P4/blob/main/images/code1.png)

Another way to check that the topology was successfully created isto use the command `make mn-cli` to enter the mininet CLI and use the `net` command to visualize the topology currently running on Mininet. You would expect an CLI output similar to the following screenshot:

![](https://github.com/nat-20/GITA-P4/blob/main/images/code2.png)

> NOTE: Since the p4 program has not been modified, the ping between h1 and h2 is not successful yet.

