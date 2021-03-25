TIBCO BusinessEvents provides `build_image` script file to build TIBCO BusinessEvents Enterprise Administrator Agent Docker image by using bundled Dockerfiles.

You can build the Docker image either by using existing TIBCO BusinessEvents installation \(`BE_HOME`\) from your computer or by using the software installer of TIBCO BusinessEvents and other required products.

### Prerequisites

See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)

## Procedure

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` TIBCO BusinessEvents Enterprise Administrator Agent Docker image building script.

  **Syntax**:

  ```
  build_image -i teagent -s <installers-directory/BE_HOME_location> [-t <teagent-image-name>:<teagent-image-version>] [-d <Dockerfile>] [-b <name-of-buildtool>] [-h]
  ```
**Note:** For the Linux platform you can use `buildah` tool to build image instead of `docker`. The `buildah` tool can be installed from [here](https://github.com/containers/buildah/blob/master/install.md). After installation pass in `--build-tool` flag with `buildah` as value to the `build_image.sh` script.

- **Docker Image by Using Software Installers**

    The source type should be installers directory location to build teagent image using the installers.

  **Example**:

  ```
  ./build_image.sh -i teagent -s /home/user/tibco/installers -t teagent:01
  ```

- **\(*Linux Only*\) Docker Image by Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build teagent image from the installation.

  **Example**:

  ```
  ./build_image.sh -i teagent -s /home/user/tibco/be/5.6 -t teagent:01
  ```

**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).

### What to do Next

Run the TIBCO BusinessEvents Enterprise Administrator Agent Docker image in Kubernetes based on your preferred cloud platform. For details, see:

-   [Monitoring TIBCO BusinessEvents Applications](Monitoring-TIBCO-BusinessEvents-Applications)

**Parent topic:** [Dockerize TIBCO BusinessEvents](Dockerize-TIBCO-BusinessEvents)

