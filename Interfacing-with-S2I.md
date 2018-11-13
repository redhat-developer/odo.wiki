
### Labels currently used:

#### `io.openshift.s2i.scripts-url`
Path where `assemble` and `run`scripts are located.

#### `io.openshift.s2i.destination`
The directory where source code should be placed. The default destination is `/tmp`
 
### Labels that odo should use:

#### `com.redhat.deployments-dir` and `org.jboss.deployments-dir`
Where compiled artifacts are stored. There is no standard label for this functionality. Some images are using  `com.redhat.deployments-dir` some `com.jboss.deployments-dir`, some have both.

This directory is important to know because we need in order to "preserve" compiled artifacts between supervisord pod restarts