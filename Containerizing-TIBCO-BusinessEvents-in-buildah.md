Complete information about `buildah` is available [here](https://buildah.io/). This tool is supported only in linux variants, you can install from [here](https://github.com/containers/buildah/blob/master/install.md).

TIBCO BusinessEvents provides `build_image` script file to build a Container image of the TIBCO BusinessEvents application by using bundled Dockerfiles. For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile-for-TIBCO-BusinessEvents).

**Note:** When building the Red Hat Enterprise Linux based Container image, update the dockerfile \(`Dockerfile.rhel`\) with your subscribed Red Hat Container image before running the Build script. In the Dockerfile, replace the `<RHEL_IMAGE>` placeholder with the Red Hat Enterprise Linux Container image name.

### Prerequisites
See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)

### Procedure

**Marshall application artifacts ready for build**

  Copy BE Application EAR, CDD and any 3rd Party JAR files to a folder that will be referenced as the `apps-artifact-directory` value.

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` application Docker image building script.

  **Syntax:**

  ```
  build_image -i app -s <installers-directory/BE_HOME_location> -a <apps-artifact-directory> -t <app-image-name>:<app-image-version> -b <name-of-build-tool> [--gv-provider <names-of-GV-providers>] [-d <Dockerfile>] [-h]
  ```

-   **Using Software Installers**
    
    The source type should be installers directory location to build image using the installers.
    
    **Example:**

    ```
    ./build_image.sh -i app -s /home/user/tibco/installers -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t fdapp -b buildah
    ```

-   **Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build image from the installation.

    **Example:**

    ```
    ./build_image.sh -i app -s /home/user/tibco/be/5.6 -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t fdapp -b buildah
    ```

### Running in Local Environment

You can run image build from `buildah` tool in local, But this requires `podman` tool to do that. Complete information about `podman` is available [here](https://podman.readthedocs.io/en/latest/index.html).

### Deploying in cloud

Once the image is created, make sure to push that image to your image repository provider. Use [helm](Helm-Chart) to deploy in respective cloud provider.
