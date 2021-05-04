By using the TIBCO BusinessEvents Container Image, you can run the TIBCO BusinessEvents components in `Docker`.

### Prerequisites
-   Build the TIBCO BusinessEvents components container image. See [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents#containerizing-tibco-businessevents-application-and-components).
-   \(Linux containers only\) Ensure that a network bridge exists for internal communication between Container images. You can use the `docker network create` command to create the network bridge. For details about the command, see [Docker Documentation](https://docs.docker.com/v17.12/engine/reference/commandline/network_create/).

### Procedure
1.  Execute the `run` command on the machine where you have created the container image.

    ```
    docker run --net=<BRIDGE_NETWORK> \
    -p <CONTAINER_PORT>:<HOST_PORT> \
    -v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
    -e <ENVIRONMENT_VARIABLES> \
    <APPLICATION_IMAGE_NAME>:<IMAGE_VERSION>
    ```
    For details about the `docker run` command options, see [Docker Run Command Reference](Docker-Run-Command-Reference).


### Example

```
docker run -p 8110:8110 -e PU=default "HOSTNAME=localhost" imagename:tag
```

**Parent topic:** [Running TIBCO BusinessEvents](Running-TIBCO-BusinessEvents)
