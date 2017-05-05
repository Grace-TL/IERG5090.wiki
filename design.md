# Design

* First idea
  * As we want to use sketch algorithms to collect statistics in network, so we are inclined to implement our own switch and run it in mininet.
  * The difficulty is about how we transmit the data between switch and controller.
  * As far as we learn, we should hack into the source code of the following systems
    * mininet - to create our own custom switch
    * openflow - to transmit data from switch to controller
    * onos - to create our application
  * The workload is too heavy for us to hack into all those systems, so we decided to impelement our measurement tool only in controller. Which means all the packet willbe sent to controller and controller use sketch algorithm to collect statistics.
* Final idea
  * Collect packets at the controller and filter the packet field values out, then pass them to the sketch algorithms.
