__REQUIRES:__ [`rpi-cluster-docker`](https://github.com/ajthor/rpi-cluster-docker)

Once your cluster is provisioned properly, we can turn the group of Raspberry Pis, which aren't connected in a swarm yet, into a cluster using Docker Swarm.

In the Rasperry Pi Cluster, you have two options for starting the swarm:
1. (Recommended) Use the rpi-cluster-docker Salt Formulas.
2. Set up the swarm manually.

For convenience, there is a formula in the `rpi-cluster-docker` repo that allows you to start the swarm automatically. It will make `rpi-master` a manager and initialize the swarm, and add the remaining nodes to the cluster, attempting to make a few of the nodes managers and add the rest of the nodes as workers.

1. Bootstrap your cluster. Start by adding the `rpi-cluster-docker` repo to `/etc/salt/master`. This is usually done automatically when you set up Salt. Once the repo is added, you will need to run the docker bootstrap formula to install Docker and to configure the nodes.

    ```Shell
    $ sudo salt-run state.orchestrate docker.bootstrap
    ```

    __NOTE:__ If you want to modify a few of the Salt pillar configuration settings before you run the bootstrap formula, you can run the following command to copy the default pillar configuration files and then edit them before running the bootstrap script.

    ```Shell
    $ sudo salt-run state.orchestrate docker.pillar
    ```

    The pillar files are located in `/srv/pillar/docker`.

2. Run the following command to start the swarm automatically.

    ```Shell
    $ sudo salt-run state.orchestrate docker.swarm.up
    ```

__NOTE:__ There is a preliminary script in the same folder, `docker.swarm.down`, that will try to force all of the nodes in the cluster to leave the swarm in case you want to spin up a cluster for testing and then stop the swarm for whatever reason. The script isn't recommended for use, and you should use caution if you choose to run it.

__NOTE:__ If you choose to set up the swarm manually, you will wind up doing a lot of SSHing into the nodes to configure them individually. You should follow the tutorials at [Getting Started With Swarm Mode](https://docs.docker.com/engine/swarm/swarm-tutorial/) on the Docker website to set up the swarm.

There are a few guidelines for the Raspberry Pi Cluster that you should follow:

- Initialize the swarm on the Master, so that you have a consistent entry-point into your cluster. This means this is the only node that you will need to interact with for provisioning with Salt and for managing your swarm.
- It is a good idea to have multiple managers in your swarm for redundancy. This means that if one manager goes down, it has others it can rely upon to keep the swarm running.
