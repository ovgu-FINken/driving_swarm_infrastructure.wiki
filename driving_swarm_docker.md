[**Repository-Link**](https://github.com/ovgu-FINken/driving_swarm_docker).

# Description

This repository is for getting started quicker and developing more easily for Driving Swarm.
It utilises [`docker`](https://docker.com) to deploy (multiple) instances of ROS-environments, both for development (with a virtualised desktop) and for running simulations e.g. on a server for faster performance.

**TODO** screenshot dev-env

# Setup

- Install [`docker`](https://docs.docker.com/engine/install/)
- *Advanced:* Clone the repo (using [git](https://git-scm.com/downloads)) for using advanced setup or developing your own image
- *Advanced:* For using `docker-compose` you will have to [install](https://docs.docker.com/compose/install/) it (on the subsystem)
- *GPU-Support:* Have a somewhat recent version of Mesa, or, if using nvidia's proprietary driver, see [here](#with-a-nvidia-gpu)
- Use either the [quick method](#development-quickstart) or the method [using docker-compose](#docker-compose)

## On Windows

- Install the Windows Subsystem for Linux 2 ([WSL2](https://docs.microsoft.com/de-de/windows/wsl/install-win10)
- Install [docker on WSL2](https://docs.docker.com/docker-for-windows/wsl/)
- Replace the `$PWD` in the [command](#development-quickstart) with `%cd%`
- Following the default steps, you can just access your dev-environment with your browser

## With a nvidia-GPU

- Install [`nvidia-docker`](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#docker) and replace the `docker run`-command with `nvidia-docker run --gpus all`
- (Windows) you have to follow this [guide](https://docs.nvidia.com/cuda/wsl-user-guide/index.html) and then use docker from within WSL2 (untested)

# Usage

This repository includes several dockerfiles for different use-cases:
- Images that can be used directly:
  - `development` - for developing for Driving Swarm by accessing a virtualised desktop and the Theia code editor
  - `deploy` - for deploying a simple simulation with the file `deploy/basic_run.sh`
- Additionally images for building upon:
  - `base` -  for only providing packages from the official [ROS-image](https://hub.docker.com/_/ros) and GPU-support
  - `turtlebot` - for providing specific turtlebot3-packages and the latest gazebo-version
  - `turtlebot-slim` - for providing specific turtlebot3-packages **without** gazebo

For development you can access Theia (an IDE-like code editor) with your browser at `http://127.0.0.1:1900`
and a virtual desktop environment at `http://127.0.0.1:1800` (or with any VNC client like [Remmina](https://remmina.org/) at `127.0.0.1:5900`).

## Development-Quickstart

This will get the pre-built development-image from `https://hub.docker.com`.
Run the following command to start the development container with the directory `./workspace` mounted as `~/workspace`:

```bash
docker run --name ros-development -d -h ros-development \
  --device=/dev/dri \
  -p 127.0.0.1:1800:1800 \
  -p 127.0.0.1:1900:1900 \
  -p 127.0.0.1:5900:5900 \
  -v "$PWD/workspace:/home/docker/workspace" \
  ovgudrivingswarm/development
```

- To stop the container, run `docker stop ros-development`
- To restart it, run `docker start ros-development`
- To remove it completely, stop it and then run `docker rm ros-development`.

## docker-compose

For using more advanced options (via the `docker-compose.yaml`-file) or deploying containers on a server, you should use `docker-compose`

To start a docker-container named `image`:
```bash
git clone git@github.com:ovgu-FINken/driving_swarm_docker.git
cd driving_swarm_docker
docker-compose up image
```

- Add `-d` to start and detach
- To access a shell in a running container, you can use `docker-compose exec image bash`.
- You can also create a temporary container and run a command in it with `docker-compose run --rm image bash`

### Using make and manual builds

Manually building will take a long time (it is necessary for developing your own dockerfiles however).

To build a specific image with docker-compose use:

```bash
git clone git@github.com:ovgu-FINken/driving_swarm_docker.git
cd driving_swarm_docker
docker-compose build image
```

You can also just run `make image` to make the respective image (`make` should be included in any Linux environment).

## Develop and Deploy your own Image

**TODO**

# Known Issues, Bugs and Workarounds

- Did not test nvidia-GPU-support on WSL2 yet
- Nothing else yet :sweat_smile: 

# Help

- [Repository using a nvidia-accelerated docker-desktop](https://github.com/ehfd/docker-nvidia-egl-desktop)
