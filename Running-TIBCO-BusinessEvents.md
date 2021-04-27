By using the TIBCO BusinessEvents Container Image, you can run the TIBCO BusinessEvents components in `Docker` or `Podman`. If you build the container image using `buildah` tool, you need to install `podman` tool to run it. Complete information about `podman` is available [here](https://podman.readthedocs.io/en/latest/index.html).

### Prerequisites
-   Build the TIBCO BusinessEvents components container image. See [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents#containerizing-tibco-businessevents-application-and-components).
-   \(Linux containers only\) Ensure that a network bridge exists for internal communication between Container images. You can use the `docker network create` command to create the network bridge. For details about the command, see [Docker Documentation](https://docs.docker.com/v17.12/engine/reference/commandline/network_create/).
-   If you build image using `buildah` you need `Podman` tool to run it. Install `Podman` tool from [here](https://podman.io/getting-started/installation).

### Procedure
1.  Execute the `run` command on the machine where you have created the container image.

    ```
    docker run --net=<BRIDGE_NETWORK> \
    -p <CONTAINER_PORT>:<HOST_PORT> \
    -v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
    -e <ENVIRONMENT_VARIABLES> \
    <APPLICATION_IMAGE_NAME>:<IMAGE_VERSION>
    ```
    or
    ```
    podman run --net=<BRIDGE_NETWORK> \
    -p <CONTAINER_PORT>:<HOST_PORT> \
    -v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
    -e <ENVIRONMENT_VARIABLES> \
    <APPLICATION_IMAGE_NAME>:<IMAGE_VERSION>
    ```

    For details about the `docker run` command options, see [Docker Run Command Reference](Docker-Run-Command-Reference). Same applies to `podman` as well.


### Example

```
docker run -p 8110:8110 -e PU=default "HOSTNAME=localhost" imagename:tag
```
or
```
podman run -p 8110:8110 -e PU=default "HOSTNAME=localhost" imagename:tag
```
