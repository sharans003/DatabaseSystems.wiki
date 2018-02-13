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


```
    1  sudo apt-get remove docker docker-engine docker.io
    2  sudo apt-get update
    3  sudo apt-get install     apt-transport-https     ca-certificates     curl     software-properties-common
    4  curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    5  sudo apt-key fingerprint 0EBFCD88
    6  sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    7     $(lsb_release -cs) \
    8     stable"
    9  sudo apt-get update
   10  sudo apt-get install docker-ce
   11  apt-cache madison docker-ce
   12  pt-cache madison docker-ce
   13  docker-ce | 17.12.0~ce-0~ubuntu | https://download.docker.com/linux/ubuntu xenial/stable amd64 Packages
   14  apt-cache madison docker-ce
   15  sudo apt-get install docker-ce=<VERSION>
   16  sudo apt-get install docker-ce
   17  sudo docker run hello-world
   18  sudo groupadd docker
   19  sudo usermod -aG docker $USER
   20  docker run hello-world
   21  sudo docker run hello-world
   22  sudo chown "$USER":"$USER" /home/"$USER"/.docker -R
   23  sudo chown "$USER":"$USER" /ho
   24  docker
   25  docker ps
   26  sudo docker ps
   27  docker ps
   28  docker run --name some-cassandra -d cassandra:tag
   29  docker run --sharan_cass some-cassandra -d cassandra:2.1
   30  docker run --name sharan_cass some-cassandra -d cassandra:2.1
   31  sudo docker run --name sharan_cass some-cassandra -d cassandra:2.1
   32  docker run --name some-app --link some-cassandra:cassandra -d app-that-uses-cassandra
   33  docker run --name sharan-app --link some-cassandra:cassandra -d app-that-uses-cassandra
   34  sudo docker run --name sharan-app --link some-cassandra:cassandra -d app-that-uses-cassandra
   35  docker run --name my-cassandra -d cassandra:2.1
   36  docker container ps
   37  docker container ls
   38  docker exec -it  my-cassandra 
   39  docker exec -it  my-cassandra  bash

```

