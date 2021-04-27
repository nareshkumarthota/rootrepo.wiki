TIBCO BusinessEvents provides `build_image` script file to build the RMS Container image by using bundled Dockerfiles. You can build the Container image either by using existing TIBCO BusinessEvents installation \(BE_HOME\) from your computer or by using the software installer of TIBCO BusinessEvents and other required products.

For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfiles for TIBCO BusinessEvents](Dockerfiles-for-TIBCO-BusinessEvents).

### Prerequisites
  1. See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)
  
  2. See [Guidelines for building image with docker](Guidelines-Using-Docker)

### Procedure

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` script.

  **Syntax:**

  ```
  build_image -i rms \
  -s <installers-directory/BE_HOME_location> \
  -a <rms-artifact-directory> \
  -t <rms-image-name>:<rms-image-version> \
  -d <Dockerfile> \
  -h
  ```
  Note: If you have your own RMS EAR, CDD and any 3rd Party JAR files, place them to a folder that will be referenced as the `rms-artifact-directory` value. If you didn't use `-a` then default `RMS.cdd` and `RMS.ear` is used.

- **RMS Container Image by Using Software Installers**

    The source type should be installers directory location to build rms image using the installers.

  **Example:**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/installers
  ```

- **\(*Windows and Linux Only*\) RMS Container Image by Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build rms image from the installation.

  **Example:**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/be/5.6
  ```

**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).

**Parent topic:** [Containerizing TIBCO BusinessEvents RMS](Containerizing-RMS)
