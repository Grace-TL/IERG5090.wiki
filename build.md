# Build From Source Code

Although import application into ONOS doesn't need to build the whole project ourselves, we leverage the experience of debugging the existing applications which are built in ONOS to learn how will applications work in ONOS. So we take time to figure out how to successfully build the whole project, which is a painstaking work.

We have tried multiple ways to build the source code, but finally we find using the following method we can successfully build and run with mininet.

* Command: 
  * `cd ~/onos`
  * `tools/build/onos-buck build onos --show-output`
* Build result: ![figs:build](figs/build.png)
* Tips:
  * It always take longer time to build the source code at the first time, but it will be faster in the following buildings.
  * Configure the virtual machine to have multi-cores will enable the building to use multi-threading, which will be faster. 
  * When multi-threading is enabled, it takes us about 1.5 min to finish the first building, 30 s to finish the following. 
