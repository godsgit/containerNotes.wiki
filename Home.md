What is a Docker?

1. Docker is an [Open platform](https://en.wikipedia.org/wiki/Open_platform) for developing, shipping and running applications.
2. Docker is the de facto standard to build and share containerized apps - from desktop, to the cloud.
 
**Containers are a standardized unit of software that allows developers to isolate their app from its environment, solving the “it works on my machine” headache. Docker is the de facto standard to build and share containerized apps - from desktop, to the cloud.**


Appendix:

Docker Commands\
a. Check docker version - `docker version`\
b. Check host information - `docker info`\
c. Pull Image - `docker pull registry:5000/alpine` \



containerd\
a. Check command help - `ctr`\
b. Check version - `ctr --version`\
c. Pull an image - ` ctr images pull --skip-verify --plain-http registry:5000/alpine:latest`\
d. Create container registry - `ctr container create registry:5000/alpine:latest alpine`


