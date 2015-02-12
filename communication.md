# Elements

* **Host** - A system with docker installed, hosting containers
* **Container C** - A Container running on **Host** spawned a user
* **Container Z** - A Container running on **Host**, spawned by **Container C**

Inter container communication can be file based or network (TCP/UDP) based.

To connect on file level folders need to be mounted or docker volumes need to be attached between containers.

To communicate on network level ports need to be exposed and containers need to be linked.

# note

A container can spawn new containers. The container needs to install the docker client and the user needs to bind these Host files and folders to the container:

* /var/run/docker.pid
* /var/run/docker.sock
* /var/lib/docker

Example:
```
docker run -ti \
		-v /var/run/docker.pid:/var/run/docker.pid \
		-v /var/run/docker.sock:/var/run/docker.sock \
		-v /var/lib/docker:/var/lib/docker \
		radioastro/docker \
		bash
```

**note**: the docker version on the host and in container C need to match.
 


# Communication

## File based

**A** -> **B** means **A** accesses a file on **B**

### Host -> Container C

Using the `--volume/-v` flag a user can bid a volume to the Container C. Files written by the container can then be accessed by the Host. 

You can also copy a file from the container (running or not):

`docker cp <container ID>:/etc/passwd .`

### Container C -> Host

Host files can be exposed to the container using `--volume/-v`

### Container C - Container Z

### Container Z - Container C

### Container Z -> Host

### Host -> Container Z


## Network based

### Host -> Container C

### Container C -> Host

### Container C - Container Z

### Container Z - Container C

### Container Z -> Host

### Host -> Container Z


