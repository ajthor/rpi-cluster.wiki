Make sure that you have completed [configuring the Master node](https://github.com/ajthor/rpi-cluster/wiki/Configure-the-Master-Node) before adding more nodes to the cluster. If the Master node has Salt installed and is properly configured with GitFS, the steps for adding new nodes to the cluster is straightforward.

We need to install salt-minion on each node. This can be done a number of ways:

- (Recommended) Install salt-minion using salt-ssh.
- Install salt-minion manually.

If you choose to install salt-minion using salt-ssh, you can install salt-minion via the bootstrap script, directly from the master node.

1. Edit the roster file on `rpi-master`, located at `/etc/salt/roster`.

    ```Shell
    $ sudo nano /etc/salt/roster
    ```

    Edit the file to include the Raspberry Pi nodes by adding each node as shown below:

    ```YAML
    rpi-node-<#>:
      host: rpi-node-<#>.local
      user: pi
      passwd: raspberry
      sudo: True
    ```

2. Bootstrap the node and update the configuration using the command:

    ```Shell
    $ sudo salt-ssh -i 'rpi-node-<#>' state.orchestrate salt.bootstrap
    ```

__NOTE:__ Be sure to change '<#>' in the above commands to the unique number you assigned to the node earlier.

__NOTE:__ If you would like to install salt-minon manually, you should follow the instructions for using the [bootstrap script](https://github.com/ajthor/rpi-cluster/wiki/Install-Salt), just like you did for the Master.

Repeat this step for each node that you add to the cluster. If you have multiple nodes that you want to add all at once, edit the roster file and run the command above with a comma-separated list of all of the node names or use glob patterns.

For example:
- 'rpi-node-[1,3]' matches nodes 1 and 3
- 'rpi-node-[1-3]' matches nodes 1, 2, and 3.

## Next Steps

The next step is to [provision the nodes](https://github.com/ajthor/rpi-cluster/wiki/Provision-the-Nodes) in the cluster.
