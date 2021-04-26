Using the scripts provided at the TIBCO BusinessEvents GitHub repository, you can containerize TIBCO BusinessEvents with OCI container tools. Currently `buildah` tool is supported to containerize TIBCO BusinessEvents. Complete information about `buildah` is available [here](https://buildah.io/).

Before moving to containerizing make sure to follow below points:
-   This `buildah` tool is supported only in linux variants. You can install from [here](https://github.com/containers/buildah/blob/master/install.md).

-   `s2ibuilder` Image is not supported with `buildah` tool.

**Parent topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents#containerizing-tibco-businessevents-application-and-components)
