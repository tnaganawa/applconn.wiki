Welcome to the applconn wiki!

# Table of Contents  
- [Usage](#Usage)  
- [Typical Usecase](#typical-usecase)  
- [Architecture](#architecture)
- [Ganglia integration](#ganglia-integration)
- [Kibana integration](#kibana-integration)
- [To add connectivity information for third party systems](#to-add-connectivity-information-for-third-party-systems)

# Usage

When you firstly open applconn, you'll see a web page like this:
![toppage](https://github.com/tnaganawa/applconn/wiki/images/toppage.png)

This is the top page of applconn and each element indicates following meaning:

1. Search Option  
 used to indicate the condition to search the nodes
2. Search Algorithm  
 used to specify the algorithm to search for nodes
3. dump raw data  
 used to see all the data in applconn

For test data, set '1' for key, and press 'DFS search', then you will see a diagram like this.
![searchresult](https://github.com/tnaganawa/applconn/wiki/images/searchresult.png)

Now, you've got to the successful first graph search :)  

For more detailed usage, please check this youtube video.  
https://youtu.be/ImkDwdXR_uw

# Typical Usecase

applconn meant to be several things, but most important usages are as follows:

1. programmatically readable, and editable CMDB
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
- a storage which get high load average and you want to see 

Historically, some telemetry visualization tools such as ganglia are used to analyze root cause of such kind of incidents, but it is also useful to see the telemetry parameters for neighbor nodes.  
applconn visualize which nodes are the neighbor of the target node, and make it easier to drill down the performance data for each incident.

## searchtag feature

To search the information effectively, you need to limit source of search (such as not overlay information but underlay)  
To achieve this, applconn uses searchtag feature.  
When you want to limit the nodes which you think they are relate to your incident, please set check boxes 'search tag'


# Ganglia integration

applconn search feature is integrated to ganglia, to get the node in search result has colour based on ganglia heatmap (based on load average).

![mid-average](https://github.com/tnaganawa/applconn/wiki/images/mid-average.png)
![high-average](https://github.com/tnaganawa/applconn/wiki/images/high-average.png)

Based on that feature, some complex incidents, such as apache consumes all the threads based on memcached, mysql, or elasticsearch high load, will be troubleshooted fairly well, since all the high load neighbourhood will be red if this feature is enabled.

To enable this feature, enable_ganglia and ganglia_url in applconn.py have to be set properly.


# Kibana integration

Since all the data is written in JSON, it is easily uploaded to ES and searched by Kibana.
Typical CMDB usage like searching for Centos7 servers, will be done through kibana UI.

![kibana-integration](https://github.com/tnaganawa/applconn/wiki/images/kibana-integration.png)


# To add connectivity information for third-party systems

When you want to deal with things that are not open source, in typical situation, you have to write down several scripts to see the detailed behaivor of that system, that include telemetry visualization and connectivity visualization scripts.

With the help of applconn and ganglia, you only need to write down plug-in to see the typical behaivor of your system.

To add telemetry to ganglia, you would like to read gmetric usage:  
https://github.com/ganglia/gmetric

To add connectivity to applconn, you have to add a script to batchregistery.py to analyze config files from that system.  
This example for haproxy might be informative.  
https://github.com/tnaganawa/applconn/commit/7fb8661e5fd8ecdd75be077ba8f3fdd4c6a1c477
