## Introduction
Official guidelines for installing the software on different platforms can be browsed on our online [🌐 manual](https://icub-tech-iit.github.io/documentation/sw_installation).

⚠ However, we warmly recommend that you proceed with installing the [**docker image**][1] we provide for the training (see below).
This is methodologically relevant as we aim to maximize the effectiveness of training hours by focusing on the content
of the course rather than spending time troubleshooting installation snags that may arise along the way.

[1]: #-instructions-to-run-the-docker-image

### 🐳 Instructions to run the Docker image
To run the docker container, go through the following steps:
1. Make sure that you have installed [Docker](https://www.docker.com) correctly for your platform.
1. Pull the docker image:
    ```sh
    $ docker pull ghcr.io/vvv-school/gitpod:latest
    ```
1. Launch the container:
    ```sh
    $ docker run -it --rm -p 6080:6080 --user gitpod ghcr.io/vvv-school/gitpod:latest
    ```
1. From within the container shell, launch the following scripts:
    ```sh
    $ init-icubcontrib-local.sh
    $ start-vnc-session-local.sh
    ```
1. Open up the browser on your host and connect to **`localhost:6080`** to get to the workspace desktop GUI.
1. You can log out from the container shell by pressing **CTRL+D**.

## Problems?
🤔 Should you experience any problem, don't hesitate to contact us by posting to our
[👋 **Q&A** system](https://github.com/icub-training/icub-training.github.io/issues).
