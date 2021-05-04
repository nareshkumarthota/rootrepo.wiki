By using the TIBCO BusinessEvents Container Image, you can run the TIBCO BusinessEvents components in `Podman`. If you build the container image using `buildah` tool, you need to install `podman` tool to run it. Complete information about `podman` is available [here](https://podman.readthedocs.io/en/latest/index.html).

### Prerequisites
-   Build the TIBCO BusinessEvents components container image. See [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents#containerizing-tibco-businessevents-application-and-components).

-   If you build image using `buildah` you need `Podman` tool to run it. Install `Podman` tool from [here](https://podman.io/getting-started/installation).

### Procedure
1.  Execute the `run` command on the machine where you have created the container image.

    ```
    podman run -p <CONTAINER_PORT>:<HOST_PORT> \
    -v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
    -e <ENVIRONMENT_VARIABLES> \
    <APPLICATION_IMAGE_NAME>:<IMAGE_VERSION>
    ```

    For details about the `podman run` command options, see [Podman Run Command Reference](Podman-Run-Command-Reference).

### Example

```
podman run -p 8110:8110 -e PU=default "HOSTNAME=localhost" imagename:tag
```

**Parent topic:** [Running-TIBCO-BusinessEvents](Running-TIBCO-BusinessEvents)
