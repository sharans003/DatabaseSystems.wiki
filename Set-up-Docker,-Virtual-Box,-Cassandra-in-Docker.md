## Step 1 : Installing Docker
https://docs.docker.com/install/linux/docker-ce/ubuntu/

- Install Xernial 16.04
- Stop before "Install using the convenience script"
- Then do this : https://docs.docker.com/install/linux/linux-postinstall/
- Shutdown the VM and restart



## Step 2: Installing Cassandra into docker
https://hub.docker.com/_/cassandra/
(Replace tag by 2.1)

- sudo docker run --name sharan_cass --link some-cassandra:cassandra -d cassandra:2.1

