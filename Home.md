Welcome to the CaOntheGo wiki!
# Debug in IDEA
Useful Link:[Running Cassandra on IDEA](https://wiki.apache.org/cassandra/RunningCassandraInIDEA)
## Configration
### 1. cassandra/conf/cassandra-env.sh 
(add this if you're having trouble connecting:)
JVM_OPTS="$JVM_OPTS -Djava.rmi.server.hostname=127.0.0.1"

To fix the ERROR:
cindy@Cindy:~/workspace/cassandra-cassandra-2.2.0/bin$ ./nodetool status
nodetool: Failed to connect to '127.0.0.1:7199' - ConnectException: 'Connection refused'.
### 2. conf/cassandra.yaml
listen_address:
### 3. conf/cassandra.yaml
seed_provider:
    # Addresses of hosts that are deemed contact points. 
    # Cassandra nodes use this list of hosts to find each other and learn
    # the topology of the ring.  You must change this if you are running
    # multiple nodes!
    - class_name: org.apache.cassandra.locator.SimpleSeedProvider
      parameters:
          # seeds is actually a comma-delimited list of addresses.
          # Ex: "<ip1>,<ip2>,<ip3>"
          - seeds: "172.xx.xx.xxx"
