TIBCO BusinessEvents provides `build_image` script file to build a Container image of the TIBCO BusinessEvents application by using bundled Dockerfiles. For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfiles for TIBCO BusinessEvents](Dockerfiles-for-TIBCO-BusinessEvents).

**Note:** When building the Red Hat Enterprise Linux based Container image, update the dockerfile \(`Dockerfile.rhel`\) with your subscribed Red Hat Container image before running the build script. In the Dockerfile, replace the `<RHEL_IMAGE>` placeholder with the Red Hat Enterprise Linux Container image name.

### Prerequisites
  1. See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)
  
  2. See [Guidelines for building image with buildah](Guidelines-Using-Buildah)

### Procedure

**Marshall application artifacts ready for build**

  Copy BE Application EAR, CDD and any 3rd Party JAR files to a folder that will be referenced as the `apps-artifact-directory` value.

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` script.

  **Syntax:**

  ```
  build_image -i app \
  -s <installers-directory/BE_HOME_location> \
  -a <apps-artifact-directory> \
  -t <app-image-name>:<app-image-version> \
  -b <name-of-build-tool> \
  --gv-provider <names-of-GV-providers> \
  -d <Dockerfile> \
  -h
  ```

-   **Using Software Installers**
    
    The source type should be installers directory location to build image using the installers.
    
    **Example:**

    ```
    ./build_image.sh -i app \
    -s /home/user/tibco/installers \
    -a /home/user/tibco/be/5.6/examples/standard/FraudDetection \
    -t fdapp \
    -b buildah
    ```

-   **Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build image from the installation.

    **Example:**

    ```
    ./build_image.sh -i app \
    -s /home/user/tibco/be/5.6 \
    -a /home/user/tibco/be/5.6/examples/standard/FraudDetection \
    -t fdapp \
    -b buildah
    ```

**Parent topic:** [Containerizing TIBCO BusinessEvents Application](Containerizing-TIBCO-BusinessEvents-Application)
