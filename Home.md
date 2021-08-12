What is a Docker?

1. Docker is an [Open platform](https://en.wikipedia.org/wiki/Open_platform) for developing, shipping and running applications.
2. Docker is the de facto standard to build and share containerized apps - from desktop, to the cloud.
 
**Containers are a standardized unit of software that allows developers to isolate their app from its environment, solving the “it works on my machine” headache. Docker is the de facto standard to build and share containerized apps - from desktop, to the cloud.**


Appendix:

Docker Commands\
a. Check docker version - `docker version`\
b. Check host information - `docker info`\
c. Pull Image - `docker pull registry:5000/alpine`\




containerd\
a. Check command help - `ctr`\
b. Check version - `ctr --version`\
c. Pull an image - ` ctr images pull --skip-verify --plain-http registry:5000/alpine:latest`\
d. Create container - `ctr container create registry:5000/alpine:latest alpine`. *NOTE - alpine is the name of the container.*\
e. List Container - `ctr container list`\
f. Check Container Info - `ctr container info`\
g. Start a task - `ctr task start alpine`\
i. Attach to a task - `ctr task attach alpine`\
j. List task - `ctr task list`\
k. Task Pause - `ctr task pause alpine`\
l. Task Resume - `ctr tasks resume alpine`\
m. Delete task - `ctr container delete alpine` \
n. Export image as tar archive - `ctr image export alpine.tar registry:5000/alpine:latest`\
o. Push image - `ctr image push --skip-verify --plain-http registry:5000/alpine:latest`\
p. Remove Image - `ctr image rm <Image REF>`

podman\
a. Check podman version - `podman --version`\
b. Pull image - podman pull registry:5000/alpine\
c. List Images - `podman images`\
d. Run Images in background - ` podman run -dt registry:5000/alpine`\
e. Run Image in an interactive mode - `podman run -it registry:5000/alpine sh`\
f. List running container - `podman ps`\
g. Inspect a container - `podman inspect`\
h. Manage container - `podman container --help`\
i. Manage Images - `podman image --help`\





