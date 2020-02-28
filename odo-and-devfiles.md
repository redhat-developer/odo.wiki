- [odo and devfiles](#sec-1)
  - [odo catalog list components](#sec-1-1)
    - [Supported vs Unsupported s2i builder images](#sec-1-1-1)
    - [Supported vs Unsupported devfiles](#sec-1-1-2)
  - [odo component create (odo create)](#sec-1-2)
    - [Devfile component](#sec-1-2-1)
    - [*LocalConfig* (s2i) component](#sec-1-2-2)
  - [odo push](#sec-1-3)
    - [Running `odo push` for the fist time](#sec-1-3-1)
    - [Running `odo push` for the second time](#sec-1-3-2)

# odo and devfiles<a id="sec-1"></a>

Before the implementation is completed (feature parity with s2i *LocalConfig* components) this will be "hidden" behind experimental flag. After that there will be a transitional period where both will work together as we don't want to break current users. At some point the we will deprecate the *LocalConfig* components in favor of devfiles.

**This documents describes how odo should behave in the transitional period (both devfile and *LocalConfig* components co-exist).**

This is considering devfile v1 only. Once Devfile v2 is ready some thinks will change, like for example all Devfile v2 should be fully supported by odo.

## odo catalog list components<a id="sec-1-1"></a>

List available s2i builder images together with available devfiles from devfile registry. Both s2i builder images and devfiles are grouped into two groups (supported and unsupported).

```
$ odo catalog list components

Devfile based components:

ID                SUPPORTED  NAME
java-gradle         YES      Java Stack with OpenJDK 11 and Gradle 5.2.1
java-maven          YES      Java Stack with OpenJDK 11 and Maven 3.6.0
apache-camel-k      NO       Apache Camel K
golang              NO       Stack with Go 1.12.10


Legacy odo components based on s2i builder images:

NAME              PROJECT     SUPPORTED       TAGS 
java              openshift     YES           1.11.5,latest
nodejs            openshift     YES           2.4,latest
python            openshift     NO            2.7,3.6,latest
ruby              openshift     NO            2.4,2.5,latest


NOTE: To create new Legacy odo component use --provisioner flag (example: odo create nodejs:8 mycomponent --provisioner s2i)  
```

### Supported vs Unsupported s2i builder images<a id="sec-1-1-1"></a>

Supported s2i builder images are those that we thoroughly test odo with and that support debug mode.

### Supported vs Unsupported devfiles<a id="sec-1-1-2"></a>

Supported devfiles are those where it is possible to just run `odo push` without any arguments. `odo` needs to be able to reliably detect build and run command in devfile in order to consider devfile fully supported in odo.

## odo component create (odo create)<a id="sec-1-2"></a>

Initializes new odo component. Initialization means that it creates new `devfile.yaml` in the current directory for devfile based component. For *LocalConfg* components it creates `.odo/config.yaml`. Devfile based components are used by default. But this can be changed by `--provisioner` flag (`--provisioner=s2i~`).

This command should not require any communication with the Kubernetes cluster

### Devfile component<a id="sec-1-2-1"></a>

    $ odo component create java-maven
    
     ✓ ./devfile.yaml sucessfully created
    
    Please use `odo push` command to create the component with source deployed

### *LocalConfig* (s2i) component<a id="sec-1-2-2"></a>

    $ odo component create java:8 --provisioner s2i
    
     ✓  Validating component [262ms]
    
    Please use `odo push` command to create the component with source deployed

## odo push<a id="sec-1-3"></a>

This is the main command where most of the actions happen. It tries to use devfile first. If there is no devfile in the current directory it tries legacy *LocalConfig*.

### Running `odo push` for the fist time<a id="sec-1-3-1"></a>

1.  Read information from `devfile.yaml`. If it doesn't exist try `.odo/config.yaml`. Based on the information from the file create Kubernetes resources (Deployment, Service, Ingress &#x2026;) and wait for Pod to be in *Running* state.
2.  Upload the source code into the build container (Volume).
3.  Execute the *build* command and wait for it to finish.
4.  Execute the *run* command and fork it into the background so odo doesn't have to keep connection to the container and application process keeps running.

### Running `odo push` for the second time<a id="sec-1-3-2"></a>

1.  Read information from `devfile.yaml`. If it doesn't exist try `.odo/config.yaml`. Regenerate Kubernetes resources (Deployment, Service, Ingress &#x2026;) based on the information form file if there were changes that required Pod restart wait for Pod to finish restarting and get back the *Running* state.
2.  Upload changed files into the build container (Volume).
3.  Execute the *build* command and wait for it to finish.
4.  Stop the application process if it is running.
5.  Execute the *run* command and fork it into the background so odo doesn't have to keep connection to the container and application process keeps running.
