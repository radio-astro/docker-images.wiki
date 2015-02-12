# Elements

* **Host** - A system with docker installed, hosting containers
* **Container C** - A Container running on **Host** spawned a user
* **Container Z** - A Container running on **Host**, spawned by **Container C**

Inter container communication can be file based or network (TCP/UDP) based.

To connect on file level folders need to be mounted or docker volumes need to be attached between containers.

To communicate on network level ports need to be exposed and containers need to be linked.


# Communication

## File based

### Host -> Container C

### Container C -> Host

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


