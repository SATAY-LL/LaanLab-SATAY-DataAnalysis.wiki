## Introduction

Docker is an open platform for developing, shipping, and running applications. Docker provides the ability to package and run an application in a loosely isolated environment called a container. Containers are lightweight and contain everything needed to run the application, so you do not need to rely on what is currently installed on the host. You can easily share containers while you work, and be sure that everyone you share with gets the same container that works in the same way.

## Docker installation

Docker can be installed on Windows, macOS, and Linux. Please visit the [Docker website](https://docs.docker.com/get-docker/) for download and installation instructions.

### 

### Verify Docker installation

`docker --version`

`docker run hello-world`
If you haven't run this command before, you will receive the message _Unable to find image: 'hello-world:latest' locally_. Docker will then proceed by downloading and running the latest version from [DockerHub](https://hub.docker.com/_/hello-world).



How-to guide for users

- Access to terminal (Windows users can use GitBash)

### X Windows System
Docker doesn't have any build-in graphics, which means it cannot run desktop applications (such as the SATAY GUI) by default. For this,w erequire the X Windows System. The X Window System (X11, or simply X) is a windowing system for bitmap displays, common on Unix-like operating systems. X provides the basic framework for a GUI environment: drawing and moving windows on the display device and interacting with a mouse and a keyboard.

If you are on a desktop Linux, you already have one. For macOS, you can download [XQuartz](https://www.xquartz.org/), and for Windows, try [VcXsrv](https://sourceforge.net/projects/vcxsrv/).



For 
`docker run --rm -it -e DISPLAY=

### Verify Docker installation




## Developers

How-to guide for developers

