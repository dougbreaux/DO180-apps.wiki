# Building Custom Container Images with Containerfiles

[Building Custom Container Images with Containerfiles](https://rol.redhat.com/rol/app/courses/do180-4.6/pages/ch05s03)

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