# Layout of a Simulation container 

version: 0.1

## introduction

This page describes the layout of a simulation container. 


## requirements

* Entrypoint of the container should be a script in the root wit the name `/run.sh`.
* The simulation can accept parameters which can be defined by a file `/parameters.json` which will be
  bound into the container at runtime.
* The paramaters file is a json file, which contain nested structures. The root structure should be a
  dictionary/mapping where the key is the parameter to set and the value.
* Simulator Dockerfile should be in public repository and buildable without intervention.
* All logging should go to STDOUT and STDERR.



## options

We distinguish 2 different type of containers, split IO containers and joined IO containers. The only difference is that split IO has one read only `input` and one read/write `output` folder, while joined IO combines these in one `work` folder.

It is important that you only write important files to the output and work folder, since these may be automatically processed and stored in next steps in the pipeline.

## commands:
Command to run the split IO simulator:
```
docker run \
    -v <input_folder>/input:ro \
    -v <output_folder>/output:rw \
    -v <paramatersfile>/parameters.json:ro \
    <container_name>
    /run.sh
```

Command to run the joined IO simulator:
```
docker run \
    -v <inputfiles>/work:rw \
    -v <paramatersfile>/parameters.json:ro \
    <container_name>
    /run.sh
```