# Start ONOS

There are also multiple methods to start ONOS, we try to start ONOS with mininet, so that we can leverage the network topology in mininet.

* To start onos-mininet:
  * Command:
    * `cd ~/onos/tools/dev/mininet`
    * `sudo mn --custom onos.py --controller onos,1 --topo tree,2,2`
  * Start result: ![figs:start](figs/start.png)
  * Tips:
    * As we learn from the second Homework, this is a mininet command. We start the mininet in the custom method.
    * onos.py is a python script developed by ONOS community, which will turn OVSSwitch in mininet into ONOSSwitch.
    * We set the remote controller of mininet to onos, and start a tree topology which contains 4 end-hosts and 3 switches.
* To start onos prompts:
  * Command:
    * `ssh -p 8101 karaf@192.168.123.1`
  * Start result: ![figs:onosprompt](figs/onosprompt.png)
  * Tips:
    * The default passwork is `karaf`
* To show all the applications:
  * Command:
    * `onos> apps -s`
  * Result: There are too many applications which have registered in onos, we don't screencatch them.
* To show all the activated applications:
  * Command:
    * `onos> apps -s -a`
    * Result: ![figs:activatedapp](figs/activatedapp.png)
