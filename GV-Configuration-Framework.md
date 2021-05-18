Your TIBCO BusinessEvents application deployed on a cloud platform can use global variables from gv configuration framework. This framework allows customers to configure and pull GV values from various end-stores (also referred as GV provider in this document) when running the BE application in container mode. Framework supports following types of GV providers:

1. HTTP - Use this type when end-store has an http based API to access it. Example: AWS S3, Azure Blob, github, etc...
2. Consul - Use this type when end-store is Consul
3. Custom - Use this type to provide custom implementation to pull GV values from an end-store of user choice

### Prerequisites
1.  See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)
2.  If you choose to build container image with `docker` check the [Guidelines for building image with docker](Guidelines-Using-Docker)
3.  If you choose to build container image with `buildah` check the [Guidelines for building image with buildah](Guidelines-Using-Buildah)

### Procedure
GV configuration framework can be used with `docker` or `buildah`. For detailed usage see following topics:

1. [Using GV Configuration Framework With Docker](GV-Configuration-Framework-docker)
2. [Using GV Configuration Framework With Buildah](GV-Configuration-Framework-buildah)


**Parent topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents)