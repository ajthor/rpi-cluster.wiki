__REQUIRES:__ [`rpi-cluster-docker`](https://github.com/ajthor/rpi-cluster-docker)

Docker doesn't automatically share images built on the master nodes with the other nodes in the cluster. To get the images from one node to the other, you'll need to start a registry service to push and pull the local images to/from.

1. In order to build the registry image, you will need the `alpine` and `golang` images on your system first. Make sure you build those images first by running:

    ```Shell
    $ sudo salt-run state.orchestrate docker.alpine.build
    $ sudo salt-run state.orchestrate docker.golang.build
    ```

2. Once you have the necessary images on your system, run the following commands to build and start the registry:

    ```Shell
    $ sudo salt-run state.orchestrate docker.registry.build
    $ docker service create --name registry --publish 5000:5000 rpi-cluster/registry
    ```

    __NOTE:__ The command may take some time to complete, depending on the size of your cluster, because it needs to find a node with the `rpi-cluster/registry` image on it, which is likely your master node. Check the status of the registry by using the command:

    ```Shell
    $ docker service ps registry
    ```

    When the registry is done setting up, it will show something like:

    ```
    ID                  NAME                IMAGE                  NODE                DESIRED STATE       CURRENT STATE            ERROR                              PORTS
    k0qmadl3uqpc        registry.1          rpi-cluster/registry   rpi-master          Running             Running 1 second ago                                         
    nftaohjofwbj         \_ registry.1      rpi-cluster/registry   rpi-node-1          Shutdown            Rejected 25 seconds ago   "No such image: rpi-cluster/re…"
    ```

3. Once the registry is running, you can push an image to the registry by tagging the image with the local loopback address (usually 127.0.0.1) on port 5000 and pushing the newly tagged image:

    ```Shell
    $ docker tag rpi-cluster/alpine:latest 127.0.0.1:5000/rpi-cluster/alpine:latest
    $ docker push 127.0.0.1:5000/rpi-cluster/alpine:latest
    ```

    Once the image is properly tagged, you can pull the image on any node that is part of the swarm by running:

    ```Shell
    $ docker pull 127.0.0.1:5000/rpi-cluster/alpine:latest
    ```

    __NOTE:__ Images pushed to the registry do not persist when the service is stopped, destroyed, or moved to another node in the cluster due to load balancing, for example. If you turn the Raspberry Pi's off, you will likely need to push the image to the registry again in order to make it accessible to the other nodes in the cluster. However, if a node has already pulled the image from the registry, it will still be accessible to that node even after the registry service is restarted.

4. You can do this for any images you want to share among the nodes in the cluster, and the images will be able to pull from the local registry when you start a container if you use the image tagged with `127.0.0.1:5000`.

    For example, if you want to start a Node.js container after you have tagged it and pushed it to the registry, you can use the command:

    ```Shell
    $ docker run --rm -it 127.0.0.1:5000/rpi-cluster/node:latest
    ```
