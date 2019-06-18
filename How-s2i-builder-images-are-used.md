## Component creation

- Basic odo Component is represented as DeploymentConfig (DC)
   - one "main" container and 2 initContainers
   - the "main" container is started from the s2i  builder image
   - there are 2 volume mounts in this DC 
       - one emptyDir named odo-supervisord-shared-data 
       - and one with PVC named s2idata
   - the first initContainer uses the same s2i builder image as the "main" container
      - purpose of this container is to copy the content of the /opt/app-root from the s2i builder image into the s2idata volume
      - s2idata volume is later mounted into the same location in the "main" container
   - the second initContainer uses special (odo image)[https://github.com/ochinchina/supervisord]. This image contains the [SupervisorD](https://github.com/openshift/odo-supervisord-image) binary and some other wrapper scripts.
       - SupervisorD and scripts are copied to the odo-supervisord-shared-data  volume
   - when both initContainers are done, the main container is started
      - s2idata  volume is mounted to /opt/app-root
       - odo-supervisord-shared-data is mounted to /var/lib/supervisord
      - the SupervisorD process is executed as the main process (pid1)
         - SupervisorD is configured with one service. This service is constantly trying to run the s2i "run" script



#### odo assemble wrapper 

- Some images are copying build artifact to a different directory. 
   Most of the java based builder images do that. They use /deployment dir. Once assemble builds the jar file, it MOVES it to the /deployment.
    The `run` script then runs jar files from /deployment.
    This is a problem for odo. If we need to restart container for some reason (adding env variables) then we will lose the content of that directory.
    The current solution is to backup /deployment into the  /opt/app-root/ (this is where PVC is mounted) after assembling is finished, and then restore the content of that directory before triggering `run`.
    This is not ideal as it adds time to the assemble script execution. Optimization that is currently worked on is to mount s2idata volume into the /deployment using [subPath](https://github.com/openshift/odo/issues/1471)
- Most of the images use /tmp/src as a destination dir. This is a directory where assemble script expects the source code to be.
    Problem is that most of the assemble scripts are moving files from destination dir to somewhere else (usually /opt/app-root/src).
    There are two problems with this for odo. 
    One is the same as with the /deployment dir (we loos this if the container is restarted)
    The second one is that in the case of `odo watch` command, odo copies just files that were changed and then the rebuild (assemble) is executed.
    If files are moved from the destination dir by assemble script than the next time there is a change and odo uploads just changed files, the source code in the destination dir is not complete.
    Also, this causes a lot of problems when trying to delete files that were deleted locally.
    The current workaround is similar to the /deployment dir problem. The backup dir in  /opt/app-root is used to back up the destination dir and then restore it after the assemble is finished.
    
