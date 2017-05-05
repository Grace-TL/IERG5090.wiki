# Create a new application

* `cd ~`
* `onos-create-app`
  * ![figs:create](figs/create.png)
  * Then we can get this src-tree:
  * ![figs:tree](figs/tree.png)
* We first create a toy application to get our hands dirty in ONOS application development.
  * Idea: In our application, we want to periodically increment a variable after sleep for some time.
  * Source Code Tree:
  * ![figs:tree2](figs/tree2.png) 


  * Edit pom.xml
    * `cd ~/lalmeasure; vim pom.xml` 

```
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <onos.version>1.8.0</onos.version>
        <onos.app.name>org.lal.app</onos.app.name>
        <onos.app.title>LAL Measurement App</onos.app.title>
        <onos.app.origin>LAL, Inc.</onos.app.origin>
    </properties>
```

  * Build App: 
    * `cd ~/lalmeasure; mvn clean install`
  * Install our App to ONOS:
    * `cd ~/lalmeasure; onos-app 192.168.123.1 install target/lalmeasure-1.0-SNAPSHOT.oar`

![figs:installapp](figs/installapp.png) 

  * Activate our App in ONOS:
    * `onos> app activate org.lal.app`
    * ![figs:test1](figs/test1.png)
    * From the system log we can see that the counting variable works as we like.
 
* Then we would like to create command line for our user so that they can get the "statistic" whenever they want to check
  * `cd ~/lalmeasure; onos-create-app cli org.lal.app lalmeasure 1.0.0`
  * ![figs:tree3](figs/tree3.png)
  * Edit source code and reinstall our application
    * `cd ~/lalmeasure; onos-app 192.168.123.1 reinstall target/lalmeasure-1.0-SNAPSHOT.oar`
  * Then we can run our command line `lalmeasure`
    * ![figs:command](figs/command.png) 
