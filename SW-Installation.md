## ℹ Introduction
Please, install the [**docker image**](#-instructions-to-run-the-docker-container-locally) we provide for the training (see below).

This is methodologically relevant as we aim to maximize the effectiveness of training hours by focusing on the content
of the course rather than spending time troubleshooting installation snags that may arise along the way.

By contrast, if you want to install the software yourself, you can browse our official [🌐 manual](https://icub-tech-iit.github.io/documentation/sw_installation). At any rate, to customize the installation to the specific needs of the training, you ought to inspect the steps in the [docker recipe](../blob/master/dockerfiles/Dockerfile) and apply the required options. 

## 🐳 Instructions to run the Docker container locally
To run the docker container, go through the following steps:
1. Make sure that you have installed [Docker](https://docs.docker.com/get-docker) correctly for your platform.
1. Pull the docker image:
    ```console
    docker pull ghcr.io/icub-training/sandbox:latest
    ```
    Tags older than `latest` are available at the [sandbox versions page](https://github.com/orgs/icub-training/packages/container/sandbox/versions).
1. Launch the container:
    ```console
    docker run -it -p 6080:6080 --name <container_name> ghcr.io/icub-training/sandbox:latest
    ```
    where `container_name` is an optional id that the user can specify to ease the later identification of the container.
1. From within the container shell, launch the following scripts:
    ```console
    start-vnc-session.sh
    ```
1. Open up the browser on your host and connect to **`localhost:6080`** to get to the workspace desktop GUI.
    | You should get the outcome below 🎉 |
    | :---: |
    | <img src="https://github.com/icub-training/icub-training.github.io/blob/master/assets/docker-desktop-gui.png" width="600" height="-1"> |

#### ⚙ Stop the container
Once done with the container, you can stop it in two different ways:
- Log out from the container shell straight away by pressing **CTRL+D**.
- Resorting to the docker command:
   ```console
   docker stop <container_name>
   ```

#### ⚙ Restart the container
```console
docker start <container_name>
docker attach <container_name>
```

#### ⚙ Remove a stopped container
```console
docker container rm <container_name>
```

#### ⚙ List containers
```console
docker container ls -a
```

#### ⚙ Trim the docker image
To permanently apply to a new image the changes you made to the docker container, you need to:
1. [Stop the container](#-stop-the-container).
1. Commit the changes to a new image:
    ```console
    docker commit <container_name> <image_name>
    ```
 
#### ⚙ Clean up all resources
```console
docker system prune -a
```

### 🔨 Troubleshooting docker
- Stick to standard terminals (opened via `docker attach <container_name>` or via the terminal in VNC) when launching docker commands. We spotted problems when dealing with terminals opened up from within the Docker GUI in Windows.
- If the graphical interface of the container stops somehow working, just start it over by launching again the following command:
    ```console
    start-vnc-session.sh
    ```

## ✔ Check your installation
Test whether the following tutorial runs as expected.
1. From the docker desktop GUI, open up a shell.
1. Within the shell terminal, type in the following:
    ```sh
    git clone https://github.com/vvv-school/tutorial_cartesian-interface.git
    cd tutorial_cartesian-interface/smoke-test
    ./test.sh
    ```
    ⚠ Copy-paste does not work from the host to the docker desktop GUI.
    To get around this, simply browse this web page from within the docker desktop straight away: this time, copy-paste will work!

| You should get the outcome below 🎉 |
| :---: |
| ![](https://github.com/vvv-school/tutorial_cartesian-interface/blob/master/assets/output.gif) |

## ☁ Instructions to run the Docker container on the web
You may consider relying on the [Gitpod Cloud IDE](https://gitpod.io) as infrastructure to run the docker image on the cloud:
- Use your GitHub credentials to sign up for Gitpod. You will have [**50 hours/month**](https://www.gitpod.io/pricing) free on public and private repositories.
- Visit the [Gitpod Integrations](https://gitpod.io/integrations) and make sure that all GitHub options are ticked in.
- Install the [Gitpod browser extension](https://www.gitpod.io/docs/browser-extension/#browser-extension).
- Learn how to deal with our [Gitpod-enabled repositories](https://github.com/robotology/community/discussions/459).
- Browse the hands-on repositories and try out Gitpod. 

## 🤔 Problems?
Should you experience any problem, don't hesitate to contact us by posting to our
[👋 **Q&A** system](https://github.com/icub-training/icub-training.github.io/issues).
