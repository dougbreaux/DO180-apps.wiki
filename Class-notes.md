# [Overview of Container Architecture](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch01s03)

## Introducing Container History

### Namespaces

A namespace isolates specific system resources usually visible to all processes. Inside a namespace, only processes that are members of that namespace can see those resources. Namespaces can include resources like network interfaces, the process ID list, mount points, IPC resources, and the system's host name information.

### Control groups (cgroups)

Control groups partition sets of processes and their children into groups to manage and limit the resources they consume. Control groups place restrictions on the amount of system resources processes might use. Those restrictions keep one process from using too many resources on the host.

### Seccomp

Developed in 2005 and introduced to containers circa 2014, Seccomp limits how processes could use system calls. Seccomp defines a security profile for processes, whitelisting the system calls, parameters and file descriptors they are allowed to use.

### SELinux

Security-Enhanced Linux (SELinux) is a mandatory access control system for processes. Linux kernel uses SELinux to protect processes from each other and to protect the host system from its running processes. Processes run as a confined SELinux type that has limited access to host system resources.

## Describing Linux Container Architecture

From the Linux kernel perspective, a container is a process with restrictions. However, instead of running a single binary file, a container runs an image. An image is a file-system bundle that contains all dependencies required to execute a process: files in the file system, installed packages, available resources, running processes, and kernel modules.

# [Overview of Kubernetes and OpenShift](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch01s05)

## Limitations of Containers

Containers provide an easy way to package and run services. As the number of containers managed by an organization grows, the work of manually starting them rises exponentially along with the need to quickly respond to external demands.

When using containers in a production environment, enterprises often require:

-    Easy communication between a large number of services.
-    Resource limits on applications regardless of the number of containers running them.
-    Responses to application usage spikes to increase or decrease running containers.
-    Reaction to service deterioration.
-    Gradual roll-out of new release to a set of users.

Enterprises often require a container orchestration technology because container runtimes (such as Podman) do not adequately address the above requirements.

## Kubernetes Features

Kubernetes offers the following features on top of a container infrastructure:

- Service discovery and load balancing
- Self-healing
- Automated rollout
- Secrets and configuration management
- Operators

## OpenShift Features

OpenShift adds the following features to a Kubernetes cluster:

- Integrated developer workflow - RHOCP integrates a built-in container registry, CI/CD pipelines, and S2I, a tool to build artifacts from source repositories to container images.
- Routes
- Metrics and logging
- Unified UI

# [Using Rootless Containers](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch02s03)

## Advantages of Rootless Containers

Rootless containers are a new concept of containers that do not require root privileges to run. Rootless containers are advantageous from a security perspective for several reasons, including:

-    Allows code to run inside a rootless container with root privileges, without having to run as the host's root user.
-    Adds a new security layer; if the container engine is compromised, then the attacker will not gain root privileges on the host.
-    Allows multiple unprivileged users to run containers on the same machine.
-    Allows isolation inside nested containers.

Despite all of these advantages, running rootless containers has several limitations, including:

-    Dropped capabilities
-    Binding to ports less than 1024
-    Volume mounting other content

## Understanding Rootless Containers

To understand how rootless containers work, consider the following concepts.

### User Namespaces

Containers use Linux namespaces to isolate themselves from the host on which they run. In particular, the User namespace is used to make containers rootless. This namespace maps user and group IDs so that a process inside the namespace might appear to be running under a different ID.

Rootless containers use the User namespace to make application code appear to be running as root. However, from the host's perspective, permissions are limited to those of a regular user. If an attacker manages to escape the user namespace onto the host, then it will have only the capabilities of a regular, unprivileged user.

### Networking

To allow proper networking inside a container, a Virtual Ethernet device is created. This poses a problem for rootless containers because only a real root user has the privileges to create this and similar devices.

On a rootless container, networking is usually managed by Slirp. It works by forking into the container's user and network namespaces and creating a tap device that becomes the default route. Then, it passes the device's file descriptor to the parent, who runs in the default network namespace and can now communicate with both the container and the internet.

### Storage

By default, container engines use a special driver called Overlay2 (or Overlay) to create a layered file system that is efficient in both capacity and performance. This cannot be done with rootless containers, because most Linux distributions do not allow mounting overlay file systems in user namespaces.

For rootless containers, the solution is to create a new storage driver. The FUSE-OverlayFS is a user-space implementation of Overlay, which is more efficient than the VFS storage driver used before and can run inside user namespaces.

# [Attaching Persistent Storage to Containers](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch03s03)

## Preparing Permanent Storage Locations

A running container gets a new layer over its base container image, and this layer is the container storage. At first, this layer is the only read/write storage available for the container, and it is used to create working files, temporary files, and log files. Those files are considered volatile. An application does not stop working if they are lost. The container storage layer is exclusive to the running container, so if another container is created from the same base image, it gets another read/write layer. This ensures the each container's resources are isolated from other similar containers.

Ephemeral container storage is not sufficient for applications that need to keep data beyond the life of the container, such as databases. To support such applications, the administrator must provide a container with persistent storage.

### Preparing the Host Directory

Podman can mount host directories inside a running container.

A container runs as a host operating system process, under a host operating system user and group ID, so the host directory must be configured with ownership and permissions allowing access to the container. In RHEL, the host directory also needs to be configured with the appropriate SELinux context, which is container_file_t. Podman uses the container_file_t SELinux context to restrict which files on the host system the container is allowed to access. This avoids information leakage between the host system and the applications running inside containers.

One way to set up the host directory is described below:

1.    Create a directory:
```shell
    [user@host ~]$ mkdir /home/student/dbfiles
```
2.    The user running processes in the container must be capable of writing files to the directory. The permission should be defined with the numeric user ID (UID) from the container. For the MySQL service provided by Red Hat, the UID is 27. The podman unshare command provides a session to execute commands within the same user namespace as the process running inside the container.
```shell
    [user@host ~]$ podman unshare chown -R 27:27 /home/student/dbfiles
```
3.    Apply the container_file_t context to the directory (and all subdirectories) to allow containers access to all of its contents.
```shell
    [user@host ~]$ sudo semanage fcontext -a -t container_file_t '/home/student/dbfiles(/.*)?'
```
4.    Apply the SELinux container policy that you set up in the first step to the newly created directory:
```shell
    [user@host ~]$ sudo restorecon -Rv /home/student/dbfiles
```
The host directory must be configured before starting the container that uses the directory.

# [Building Custom Container Images with Containerfiles](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch05s03)

* EXPOSE indicates that the container listens on the specified network port at runtime. The EXPOSE instruction defines metadata only; it does not make ports accessible from the host. The -p option in the podman run command exposes container ports from the host.
* ENTRYPOINT specifies the default command to execute when the image runs in a container. If omitted, the default ENTRYPOINT is /bin/sh -c.
* CMD provides the default arguments for the ENTRYPOINT instruction. If the default ENTRYPOINT applies (/bin/sh -c), then CMD forms an executable command and parameters that run at container start.

## CMD and ENTRYPOINT

ENTRYPOINT and CMD instructions have two formats:

* Exec form (using a JSON array):
```Dockerfile
    ENTRYPOINT ["command", "param1", "param2"]
    CMD ["param1","param2"]
```
* Shell form:
```Dockerfile
    ENTRYPOINT command param1 param2
    CMD param1 param2
```
Exec form is the preferred form. Shell form wraps the commands in a /bin/sh -c shell, creating a sometimes unnecessary shell process. Also, some combinations are not allowed or may not work as expected. For example, if ENTRYPOINT is ["ping"] (exec form) and CMD is localhost (shell form), then the expected executed command is ping localhost, but the container tries ping /bin/sh -c localhost, which is a malformed command.

The Containerfile should contain at most one ENTRYPOINT and one CMD instruction. If more than one of each is present, then only the last instruction takes effect. CMD can be present without specifying an ENTRYPOINT. In this case, the base image's ENTRYPOINT applies, or the default ENTRYPOINT if none is defined.

Podman can override the CMD instruction when starting a container. If present, all parameters for the podman run command after the image name form the CMD instruction.

Another approach is using the default ENTRYPOINT and the CMD instruction to define the initial command. 

## ADD and COPY

The ADD and COPY instructions have two forms:

*    The Shell form:
```Dockerfile
    ADD <_source_ >... <_destination_ >
    COPY <_source_ >... <_destination_>
```
*    The Exec form:
```Dockerfile
    ADD ["<_source_ >",... "<_destination_ >"]
    COPY ["<_source_ >",... "<_destination_>"]
```
If the source is a file system path, it must be inside the working directory.

The ADD instruction also allows you to specify a resource using a URL.
```Dockerfile
ADD http://someserver.com/filename.pdf /var/www/html
```
If the source is a compressed file, then the ADD instruction decompresses the file to the destination folder. The COPY instruction does not have this functionality.

> **Warning** 
> Both the ADD and COPY instructions copy the files, retaining permissions, with root as the owner, even if the USER instruction is specified. Red Hat recommends using a RUN instruction after the copy to change the owner and avoid permission denied errors. |

# Guided Exercise: Creating a Basic Apache Container Image

> **Note**
> Podman creates many anonymous intermediate images during the build process. They are not be listed unless -a is used. Use the --layers=false option of the build subcommand to instruct Podman to delete intermediate images.

# Chapter 6. Deploying Containerized Applications on OpenShift

[Chapter 6. Deploying Containerized Applications on OpenShift](Chapter 6. Deploying Containerized Applications on OpenShift)

## Networking

Each container deployed in a Kubernetes cluster has an IP address assigned from an internal network that is accessible only from the node running the container. Because of the container's ephemeral nature, IP addresses are constantly assigned and released.

Kubernetes provides a software-defined network (SDN) that spawns the internal container networks from multiple nodes and allows containers from any pod, inside any host, to access pods from other hosts. Access to the SDN only works from inside the same Kubernetes cluster.

Containers inside Kubernetes pods should not connect to each other's dynamic IP address directly. Services resolves this problem by linking more stable IP addresses from the SDN to the pods. If pods are restarted, replicated, or rescheduled to different nodes, services are updated, providing scalability and fault tolerance.

External access to containers is more complicated. Kubernetes services can be set as a NodePort service type. With this type of service, Kubernetes allocates a network port from a predefined range in each of the cluster nodes and proxies it into your service. Unfortunately, this approach does not scale well.

OpenShift makes external access to containers both scalable and simpler by defining route resources. A route defines external-facing DNS names and ports for a service. A router (ingress controller) forwards HTTP and TLS requests to the service addresses inside the Kubernetes SDN. The only requirement is that the desired DNS names are mapped to the IP addresses of the RHOCP router nodes.

# Red Hat OpenShift I: Containers & Kubernetes

[Red Hat OpenShift I: Containers & Kubernetes](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch06s03)

## Describing Service Resource Definition Syntax

* ports is an array of objects that describes network ports exposed by the service. The targetPort attribute has to match a containerPort from a pod container definition, and the port  attribute is the port that is exposed by the service. Clients connect  to the service port and the service forwards packets to the pod targetPort.
* selector is how the service finds pods to  forward packets to. The target pods need to have matching labels in  their metadata attributes. If the service finds multiple pods with  matching labels, it load balances network connections between them.

Each service is assigned a unique IP address for clients to connect to. This IP address comes from another internal OpenShift SDN, distinct from the
 pods' internal network, but visible only to pods. Each pod matching the  <code class="code">selector</code> is added to the service resource as an endpoint.

## Discovering Services

An application typically finds a service IP address and port by using environment variables. For each service inside an OpenShift project, the following environment variables are automatically defined and injected into containers for all pods inside the same project:

*    SVC_NAME_SERVICE_HOST is the service IP address.
*    SVC_NAME_SERVICE_PORT is the service TCP port.

Another way to discover a service from a pod is by using the OpenShift internal DNS server, which is visible only to pods. Each service is dynamically assigned an SRV record with an FQDN of the form:
```
SVC_NAME .PROJECT_NAME.svc.cluster.local
```
When discovering services using environment variables, a pod has to be created and started only after the service is created. If the application was written to discover services using DNS queries, however, it can find services created after the pod was started.

## Labelling Resources

When using templates to generate resources, labels are especially useful. A template resource has a `labels` section separated from the `metadata.labels` section. Labels defined in the `labels` section do not apply to the template itself, but are added to every resource generated by the template:

## Creating Routes

### Working with Routes

OpenShift routes are implemented by a cluster-wide router service, which runs as a containerized application in the OpenShift cluster. OpenShift scales and replicates router pods like any other OpenShift application.

> Note
> In practice, to improve performance and reduce latency, the OpenShift router connects directly to the pods using the internal pod software-defined network (SDN).

The router service uses HAProxy as the default implementation.

An important consideration for OpenShift administrators is that the public DNS host names configured for routes need to point to the public-facing IP addresses of the nodes running the router.

* host is a string containing the FQDN associated with the route. DNS must resolve this FQDN to the IP address of the OpenShift router. 

> Important
> Unlike services, which use selectors to link to pod resources containing specific labels, a route links directly to the service resource name.

### Creating Routes

Another way to create a route is to use the `oc expose service` command, passing a service resource name as the input. The --name option can be used to control the name of the route resource.

By default, routes created by oc expose generate DNS names of the form: `route-name-project-name.default-domain`

> Note
> The DNS server that hosts the wildcard domain knows nothing about route host names. It merely resolves any name to the configured IP addresses. Only the OpenShift router knows about route host names, treating each one as an HTTP virtual host. The OpenShift router blocks invalid wildcard domain host names that do not correspond to any route and returns an HTTP 404 error.

#### Leveraging the Default Routing Service

The default routing service is implemented as an HAProxy pod. Router pods, containers, and their configuration can be inspected just like any other resource in an OpenShift cluster

By default, router is deployed in `openshift-ingress` project. Use `oc describe pod` command to get the routing configuration details

The subdomain, or default domain to be used in all default routes, takes its value from the `ROUTER_CANONICAL_HOSTNAME` entry.

## Creating Applications with Source-to-Image

### The Source-to-Image (S2I) Process

![image](https://user-images.githubusercontent.com/25640850/188330219-25c76fbf-8325-4259-9839-113d9d4bcd55.png)

*    Patching: S2I allows for rebuilding all the applications consistently if a base image needs a patch due to a security issue. For example, if a security issue is found in a PHP base image, then updating this image with security patches updates all applications that use this image as a base.
*    Speed: With S2I, the assembly process can perform a large number of complex operations without creating a new layer at each step, resulting in faster builds.

### Describing Image Streams

OpenShift deploys new versions of user applications into pods quickly. To create a new application, in addition to the application source code, a base image (the S2I builder image) is required. If either of these two components gets updated, OpenShift creates a new container image. Pods created using the older container image are replaced by pods using the new image.

OpenShift detects when an image stream changes and takes action based on that change. If a security issue arises in the rhel8/nodejs-10 image, it can be updated in the image repository, and OpenShift can automatically trigger a new build of the application code.

The build configuration (`bc`) is responsible for defining input parameters and triggers that are executed to transform the source code into a runnable image. 

The third resource is the deployment object that is responsible for customizing the deployment process in OpenShift. It may include parameters and triggers that are necessary to create new container instances, and are translated into a replication controller from Kubernetes. Some of the features provided by Deployment objects are:

*    User customizable strategies to transition from the existing deployments to new deployments.
*    Have as many active replica set as wanted and possible.
*    Replication scaling depends of the sizes of old and new replica sets.

The last item is the service, already covered in previous chapters

> **Note**
>
> By default, the oc new-app command does not create a route. You can create a route after creating the application. However, a route is automatically created when using the web console because it uses a template.

After creating a new application, the build process starts. Use the oc get builds command to see a list of application builds

Trigger a new build with the oc start-build build_config_name command

### Relationship Between Build and Deployment

The `BuildConfig` and `Deployment` resources do not interact directly. The `BuildConfig` resource creates or updates a container image. The `Deployment` reacts to this new image or updated image event and creates pods from the container image.

# Creating Applications with the OpenShift Web Console

## Accessing the OpenShift Web Console

The OpenShift web console runs as one or more pods, each pod running on a Control Plane.

# [Chapter 7. Deploying Multi-Container Applications](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch07)

## Considerations for Multi-Container Applications

### Discovering Services in a Multi-Container Application

#### Rootfull containers

Podman uses Container Network Interface (CNI) to create a software-defined network (SDN) between all containers in the host. Unless stated otherwise, CNI assigns a new IP address to a container when it starts.

Each container exposes all ports to other containers in the same SDN. As such, services are readily accessible within the same network. The containers expose ports to external networks only by explicit configuration.

#### Rootless containers

Rootless containers do not support software-defined network (SDN). Therefore, the container's IP address is not available to communicate with other containers on the host. We can achieve networking between rootless containers by using port-forwarding. Port-forwarding allows external access to a container service from the host.

# [Deploying a Multi-Container Application on OpenShift](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch07s03)

## Comparing Podman and Kubernetes

Using environment variables allows you to share information between containers with Podman. However, there are still some limitations and some manual work involved in ensuring that all environment variables stay in sync, especially when working with many containers. Kubernetes provides an approach to solve this problem by creating services for your containers

## Services in Kubernetes

Pods are attached to a Kubernetes namespace, which OpenShift calls a project. When a pod starts, Kubernetes automatically adds a set of environment variables for each service defined on the same namespace.

Any service defined on Kubernetes generates environment variables for the IP address and port number where the service is available. Kubernetes automatically injects these environment variables into the containers from pods in the same namespace. 

These are the environment variables generated by Kubernetes for a service:

-    <SERVICE_NAME>_SERVICE_HOST: Represents the IP address enabled by a service to access a pod.
-    <SERVICE_NAME>_SERVICE_PORT: Represents the port where the server port is listed.
-    <SERVICE_NAME>_PORT: Represents the address, port, and protocol provided by the service for external access.
-    <SERVICE_NAME>_PORT_<PORT_NUMBER>_<PROTOCOL>: Defines an alias for the <SERVICE_NAME>_PORT.
-    <SERVICE_NAME>_PORT_<PORT_NUMBER>_<PROTOCOL>_PROTO: Identifies the protocol type (TCP or UDP).
-    <SERVICE_NAME>_PORT_<PORT_NUMBER>_<PROTOCOL>_PORT: Defines an alias for <SERVICE_NAME>_SERVICE_PORT.
-    <SERVICE_NAME>_PORT_<PORT_NUMBER>_<PROTOCOL>_ADDR: Defines an alias for <SERVICE_NAME>_SERVICE_HOST.

## Summary

In this chapter, you learned:

*    Software-defined networks enable communication between containers. Containers must be attached to the same software-defined network to communicate.
*    Containerized applications cannot rely on fixed IP addresses or host names to find services.
*    Podman uses Container Network Interface (CNI) to create a software-defined network and attaches all containers on the host to that network. Kubernetes and OpenShift create a software-defined network between all containers in a pod.
*    Within the same project, Kubernetes injects a set of variables for each service into all pods.
*    OpenShift templates automate creating applications consisting of multiple resources. Template parameters allow using the same values when creating multiple resources.

# [Chapter 8. Troubleshooting Containerized Applications](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch08)

## Introduction to the S2I Process

It is important to understand the basic workflow for most of the programming languages supported by OpenShift. The S2I image creation process is composed of two major steps:

*    Build step: Responsible for compiling source code, downloading library dependencies, and packaging the application as a container image. Furthermore, the build step pushes the image to the OpenShift registry for the deployment step. The BuildConfig (BC) OpenShift resources drive the build step.
*    Deployment step: Responsible for starting a pod and making the application available for OpenShift. This step executes after the build step, but only if the build step succeeded. The Deployment OpenShift resources drive the deployment step.

For the S2I process, each application uses its own BuildConfig and Deployment objects, the name of which matches the application name. The deployment process aborts if the build fails.

The S2I process starts each step in a separate pod. The build process creates a pod named <application-name>-build-<number>-<string>. For each build attempt, the entire build step executes and saves a log. Upon a successful build, the application starts on a separate pod named as <application-name>-<string>.

Deployment logs can be checked with the oc command:
```shell
$ oc logs deployment/<application-name>
```
If the deployment is running or has failed, the command returns the logs of the process deployment process. Otherwise, the command returns the logs from the application's pod.

## Describing Common Problems

### Troubleshooting Permission Issues

OpenShift runs S2I containers using Red Hat Enterprise Linux as the base image, and any runtime difference may cause the S2I process to fail. Sometimes, the developer runs into permission issues, such as access denied due to the wrong permissions, or incorrect environment permissions set by administrators. S2I images enforce the use of a different user than the root user to access file systems and external resources. Also, Red Hat Enterprise Linux 7 enforces SELinux policies that restrict access to some file system resources, network ports, or process.

Some containers may require a specific user ID, whereas S2I is designed to run containers using a random user as per the default OpenShift security policy.

To solve this issue, relax the OpenShift project security with the command oc adm policy:
```shell
[user@host ~]$ oc adm policy add-scc-to-user anyuid -z default
```
This oc adm policy command enables OpenShift executing container processes with non-root users. But the file systems used in the container must also be available for the running user. This is specially important when the container contains volume mounts.

To avoid file system permission issues, local folders used for container volume mounts must satisfy the following:

*    The user executing the container processes must be the owner of the folder, or have the necessary rights. Use the `chown` command to update folder ownership.
*    The local folder must satisfy the SELinux requirements to be used as a container volume. Assign the `container_file_t group` to the folder by using the `semanage fcontext -a -t container_file_t <folder>` command, then refresh the permissions with the `restorecon -R <folder>` command.

### Troubleshooting Volume Mount Errors

When redeploying an application that uses a persistent volume on a local file system, a pod might not be able to allocate a persistent volume claim even though the persistent volume indicates that the claim is released.

To resolve the issue, delete the persistent volume claim and then the persistent volume. Then recreate the persistent volume:
```shell
oc delete pv <pv_name>
oc create -f <pv_resource_file>
```
### Troubleshooting Obsolete Images

OpenShift pulls images from the source indicated in an image stream unless it locates a locally-cached image on the node where the pod is scheduled to run. If you push a new image to the registry with the same name and tag, you must remove the image from each node the pod is scheduled on with the command `podman rmi`.

Run the `oc adm prune` command for an automated way to remove obsolete images and other resources.

## Enabling Remote Debugging with Port Forwarding

Another use for the port forwarding feature is enabling remote debugging. Many integrated development environments (IDEs) provide the capability to remotely debug an application.

## OpenShift Events

OpenShift events signal significant actions like starting a container or destroying a pod.

To read OpenShift events, use the get subcommand with the events resource type for the oc command, as follows:
```shell
$ oc get events
```
Events listed by the oc command this way are not filtered and span the whole RHOCP cluster. Using a pipe to standard UNIX filters such as grep can help, but OpenShift offers an alternative in order to consult cluster events. The approach is provided by the describe subcommand.

For example, to only retrieve the events that relate to a mysql pod, refer Events field from the output of oc describe pod mysql command:
```shell
$ oc describe pod mysql
```

## Transferring Files To and From Containers

### podman cp

The cp subcommand allows users to copy files both into and out of a running container. To copy a file into a container named todoapi, run the following command.
```shell
    $ podman cp standalone.conf todoapi:/opt/jboss/standalone/conf/standalone.conf
```
To copy a file from the container to the host, flip the order of the previous command.
```shell
    $ podman cp todoapi:/opt/jboss/standalone/conf/standalone.conf .
```

###  podman exec

For containers that are already running, the podman exec command can be piped to pass files both into and out of the running container by appending commands that are executed in the container. The following example shows how to pass in and execute a SQL file inside a MySQL container:
```shell
    $ podman exec -i <container>  mysql -uroot -proot < /path/on/host/db.sql < db.sql
```
Using the same concept, it is possible to retrieve data from a running container and place it in the host machine. A useful example of this is the usage of the mysqldump utility, which creates a backup of MySQL database from the container and places it on the host.
```shell
    $ podman exec -it <containerName> sh \
    > -c 'exec mysqldump -h"$MYSQL_PORT_3306_TCP_ADDR" \
    > -P"$MYSQL_PORT_3306_TCP_PORT" \
    > -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD" items' > db_dump.sql
```
The previous command uses the container environment variables to connect to the MySQL server to execute the mysqldump command and redirects the output to a file on the host machine. It assumes that the container image provides the mysqldump utility, so there is no need to install the MySQL administration tools on the host.

The `oc rsync` command provides functionality similar to `podman cp` for containers running under OpenShift pods.