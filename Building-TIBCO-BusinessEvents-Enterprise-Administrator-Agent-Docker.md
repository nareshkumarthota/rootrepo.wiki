TIBCO BusinessEvents provides `build_image` script file to build TIBCO BusinessEvents Enterprise Administrator Agent container image by using bundled Dockerfiles.

### Prerequisites
  1. See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)
  
  2. See [Guidelines for building image with docker](Guidelines-Using-Docker)

### Procedure

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` script.

  **Syntax**:

  ```
  build_image -i teagent \
  -s <installers-directory/BE_HOME_location> \
  -t <teagent-image-name>:<teagent-image-version> \
  -d <Dockerfile> \
  -h
  ```
- **Container Image by Using Software Installers**

    The source type should be installers directory location to build teagent image using the installers.

  **Example**:

  ```
  ./build_image.sh -i teagent \
  -s /home/user/tibco/installers \
  -t teagent:01
  ```

- **\(*Linux Only*\) Container Image by Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build teagent image from the installation.

  **Example**:

  ```
  ./build_image.sh -i teagent \
  -s /home/user/tibco/be/5.6 \
  -t teagent:01
  ```

**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).

**Parent topic:** [Containerizing TIBCO BusinessEvents Enterprise Administrator Agent](Containerizing-TIBCO-BusinessEvents-Enterprise-Administrator-Agent)
