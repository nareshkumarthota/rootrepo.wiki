The rule management server \(RMS\) is an integral part of BusinessEvents for using TIBCO BusinessEvents WebStudio and Decision Manager. You can containerize RMS using `docker` or `buildah` tool.

### Prerequisites
1.  See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)
2.  If you choose to build container image with `docker` check the [Guidelines for building image with docker](Guidelines-Using-Docker)
3.  If you choose to build container image with `buildah` check the [Guidelines for building image with buildah](Guidelines-Using-Buildah)

### Procedure
1.  Build the RMS Container image using the script provided by TIBCO BusinessEvents.

    See [Building RMS Container Image Using Docker](Building-RMS-Docker) or See [Building RMS Container Image Using Buildah](Building-RMS-Buildah)

2.  Run the RMS image in `Docker` or `Podman`.

    See [Running RMS](Running-TIBCO-BusinessEvents).

**Parent topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents)
