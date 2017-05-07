Welcome to the applconn wiki!


# Usage

When you firstly open applconn, you'll see a web page like this:
![toppage](https://github.com/tnaganawa/applconn/wiki/images/toppage.png)

This is the top page of applconn and each element indicates following meaning:

1. Search Option  
 used to indicate the condition to search the nodes
2. Search Algorithsm  
 used to specify the algorithm to search for nodes
3. dump raw data  
 used to see all the datas in applconn

For test data, set '1' for key, and press 'DFS search', then you will see a diagram like this.
![searchresult](https://github.com/tnaganawa/applconn/wiki/images/searchresult.png)

Now, you've got to the successful first graph search :)

# Typical Usecase

applconn meant to be several things, but most important usages are as follows:

1. programatically readable, and editable CMDB
1. visualize connectivity with the help of graph theory related things
1. search CMDB contents from web browser

To achieve all the three things with simplest data structure, applconn uses JSON as the data structure (not RDB), and use networkx and kibana to visualize the content of them.


# Architecture

applconn use several scripts to reach the final result.

1. batchregister.py  
This script is used to import all the data to the JSON and ES.  
You need to make all the data to be available to this script, to visualize connectivity and use them as CMDB data.

2. CGI(applconn.py)  
This script is used to extract the data based on your input, typically nodes connected to the things which you are interested in.  
Some examples are like this:
- a server or network hardware which get high load average and you want to see the reason of this incident
- an application which get high load average and you want to see the reason of this incident
- a storage which get high load avetage and you want to see 

Historically, some telemetry visualization tools such as ganglia are used to analyze root cause of such kind of incidents, but it is also useful to see the telemetry parameters for neighbor nodes.  
applconn visualize which nodes are the neighbor of the target node, and make it easier to drill down the performance data for each incident.

## searchtag feature

To search the infromation effectively, you need to limit source of search (such as not overlay information but underlay)  
To achieve this, applconn uses searchtag feature.  
When you want to limit the nodes which you think they are relate to your incident, please set check boxes 'search tag'


# Ganglia integration

![mid-average](https://github.com/tnaganawa/applconn/wiki/images/mid-average.png)
![high-average](https://github.com/tnaganawa/applconn/wiki/images/high-average.png)


# To add connectiviy information for third-party systems

When you want to deal with things that are not open source, in typical situation, you have to write down several scripts to see the detailed behaivor of that system, that include telemetry visualization and connectivity visualization scripts.

With the help of applconn and ganglia, you only need to write down plugin to see the typical behaivor of your system.

To add telemetry to ganglia, you would like to read gmetric usage:  
https://github.com/ganglia/gmetric

To add connectivity to applconn, you have to add a scirpt to batchregistery.py to analyze config files from that system.  
This example for haproxy might be useful.  
https://github.com/tnaganawa/applconn/commit/7fb8661e5fd8ecdd75be077ba8f3fdd4c6a1c477


# Deployment with Apache

````
## Batch
$ sudo mkdir /usr/local/applconn
$ sudo chown apache.apache /usr/local/applconn
$ sudo chmod 777 /usr/local/applconn
$ sudo cp -i batchregister.py /usr/local/bin

## (Optional)CGI
$ sudo mkdir /var/www/html/applconn
$ sudo chown apache.apache /var/www/html/applconn
$ sudo chmod 644 /var/www/html/applconn
$ sudo cp -iR cgi-bin/ index.html /var/www/html/applconn

## (Optional)Kibana
$ curl -XPUT ${elasticsearchurl}:9200/applconn
````

