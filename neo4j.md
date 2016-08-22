# Neo4j

Native graph databases provide a flexible and efficient way to store and query complex graph relations.
The tutorial below was executed on an Ubuntu Server 14.04 LTS.

Table of Contents

1. [Requirements](#requirements)

2. [Installation](#install)

3. [Web interface](#web)

4. [Cpyher](#cypher)
  4.1. [Load data](#load)
  4.2. [Example query](#query)


<a name="requirements"/>
### Requirements

* Java8

<a name="install"/>
### Installation

SSH into the node
<pre>
localhost$ ssh -i ~/.ssh/personal-aws.pem ubuntu@namenode-public-dns
</pre>

##### Install Java

<pre>
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo add-apt-repository ppa:webupd8team/java
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update && sudo apt-get install oracle-java7-installer
ubuntu@<b>&lt;public-ip&gt;</b>:~$ java -version 
java version "1.7.0_80"
Java(TM) SE Runtime Environment (build 1.7.0_80-b15)
Java HotSpot(TM) 64-Bit Server VM (build 24.80-b11, mixed mode)
</pre>

##### Install the Neo4j 3.0 Community Edition

<pre>
ubuntu@<b>&lt;public-ip&gt;</b>:~$ wget -O - http://debian.neo4j.org/neotechnology.gpg.key >> key.pgp
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-key add key.pgp
ubuntu@<b>&lt;public-ip&gt;</b>:~$ echo 'deb http://debian.neo4j.org/repo stable/' | sudo tee -a /etc/apt/sources.list.d/neo4j.list > /dev/null
ubuntu@<b>&lt;public-ip&gt;</b>:~$ sudo apt-get update && sudo apt-get install neo4j
</pre>

##### Modify some settings

Edit <b>/etc/security/limits.conf</b> and add these two lines:

<pre>
root   soft    nofile  40000
root   hard    nofile  40000
neo4j   soft    nofile  40000
neo4j   hard    nofile  40000
</pre>

Edit <b>/etc/pam.d/su</b> and uncomment the following line:

<pre>session    required   pam_limits.so</pre>

Edit <b>/etc/neo4j/neo4j.conf</b> and uncomment the following line:

<pre>dbms.connector.http.address=0.0.0.0:7474</pre>

Restart the machine:

<pre>ubuntu@<b>&lt;public-ip&gt;</b>:/$ sudo reboot</pre>

SSH back and restart Neo4j:

<pre>ubuntu@<b>&lt;public-ip&gt;</b>:/$ sudo /usr/bin/neo4j restart</pre>


<a name="web"/>
### Web interface

Open <b><public_ip>:7474/browser/</b> in a borwser.

If you connect to Neo4j for the first time, you’re asked to change the password for the default user account “neo4j/neo4j”.


<a name="cypher"/>
### Cpyher

Neo4j's query language allows 

<a name="load"/>
#### Load data from a CSV file

Create the file <b>friendships.csv</b> and copy the following lines to it:
<pre>
1,2
1,3
1,4
2,3
5,6
6,7
7,5
</pre>

Copy this file to <b>/var/lib/neo4j/data</b>

1. Via web interface
  For up to medium sized files we can use the web interface to import the graph

  <pre>
  LOAD CSV FROM 'file:///friendships.csv' AS line
  MERGE (n:person {user_id : line[0]})
  WITH line, n
  MERGE (m:person {used_id : line[1]})
  WITH m,n
  MERGE (n)-[:FRIEND]-(m);
  </pre>



2. Via command line

Install neo4jrestclient locally:

<pre>
sudo pip install neo4jrestclient
</pre>

Then run the following Python script to load the graph.

<pre>
from neo4jrestclient.client import GraphDatabase 

db = GraphDatabase("http://ec2-52-40-124-21.us-west-2.compute.amazonaws.com:7474")

upload = "LOAD CSV FROM 'file:///100000_people' AS line \
          MERGE (n:person100000 {uid : line[0]}) \
          WITH line, n \
          MERGE (m:person100000 {uid : line[1]}) \
          WITH m,n \
          MERGE (n)-[:COL100000]-(m); "

results = db.query(upload, returns=(string))
</pre>


<a name="query"/>
#### Example query

As an example let's calculate the shortes path distance between 2 users.


