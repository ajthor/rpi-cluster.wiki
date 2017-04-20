Now that Salt is installed on all of the nodes in the cluster, we can provision the cluster and apply the latest 'state' to the nodes.

1. Accept the keys on the Master by using `salt-key`.

    ```Shell
    $ sudo salt-key -A
    ```

    This will allow Salt to configure the minions using the `salt` command.

    You should see an entry for each node that you have added to the cluster, including an entry for the Master. If you don't see an entry for a node, make sure that `/etc/salt/master` is configured properly and points to `rpi-master.local`.

2. Make sure that all node in the cluster are reachable by running:

    ```Shell
    $ sudo salt '*' test.ping
    ```

    You should see each node return 'True' if they are reachable by the Master.

3. Apply the default state to the nodes by using the command:

    ```Shell
    $ sudo salt '*' state.apply
    ```

    This may take some time to complete, so be patient while the command is running.

    __NOTE:__ You can also target specific nodes in the cluster by using globs. Take a look at Salt's documentation about [targeting minions](https://docs.saltstack.com/en/latest/topics/targeting/globbing.html) for more information.

    __NOTE:__ The default state in `rpi-cluster-salt` does several things. It installs some common tools, such as Git, Node.js, and GCC, installs Docker on the nodes, and configures the user groups and services to properly interact with Docker.

## Troubleshooting

You may run into some errors while provisioning the nodes. If you do, you can try to apply the state again, try to fix the problem directly from the Master using salt-ssh, or you can SSH into the nodes with the errors and try to fix the problems individually. You may also try increasing the timeout for Salt to ensure that the states run all the way through.

You might want start by reinstalling pip and reconfiguring dpkg using the following commands:

```Shell
$ sudo salt-ssh -i '*' cmd.run 'easy_install pip'
$ sudo salt-ssh -i '*' cmd.run 'dpkg --configure -a'
```

Once these commands have finished, try applying the state again.

```Shell
$ sudo salt '*' state.apply
```

## Next Steps

Congratulations! You have now successfully installed Salt and configured the nodes properly for the swarm. Take a look at other pages in this wiki for information on how to [start Docker Swarm](https://github.com/ajthor/rpi-cluster/wiki/Start-Docker-Swarm) on your cluster. 
