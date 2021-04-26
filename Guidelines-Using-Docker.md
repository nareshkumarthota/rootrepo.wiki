Using the scripts provided at the TIBCO BusinessEvents GitHub repository, you can containerize and run a TIBCO BusinessEvents application by using Docker.

Docker provides a way to run applications securely isolated in a container, packaged with all its dependencies and libraries. Your application can run in any environment as all the dependencies are already present in the image of the application. For details about Docker, see [Docker Documentation](https://docs.docker.com/).

Before moving to containerizing make sure to follow below points:
-   Install Docker and initial setup based on your operating system, to generate Docker images. For complete information about Docker installation, see [Docker Documentation](https://docs.docker.com/).

-   Docker version 18.09 introduces `BuildKit` for the improved docker build performance. By default `build_image` script uses `BuildKit` for the better build time. It can be disabled by using `export DOCKER_BUILDKIT=0`.

-   Openshift's Source-to-image toolkit can be downloaded from [here](https://github.com/openshift/source-to-image#installation). This toolkit is used to build TIBCO BusinessEvents application image from TIBCO BusinessEvents S2I Builder image.

**Parent topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents#containerizing-tibco-businessevents-application-and-components)
