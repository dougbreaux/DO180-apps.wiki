# Building Custom Container Images with Containerfiles

[Building Custom Container Images with Containerfiles](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch05s03)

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