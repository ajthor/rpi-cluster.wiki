Now that we have Salt installed on the Master, we need to change the Master's configuration. The Master is the only node in the cluster that needs to be set up manually.

1. To start, you will need to install a python library for interacting with Git, such as *pygit2*, *GitPython*, or *Dulwich*.

    As of 3/14/17, pygit2 is not packaged for Raspbian, though you can install it from source. GitPython and Dulwich have an updated source for Raspbian, and can be installed using apt or via pip.

    ```Shell
    $ sudo apt-get install python-git
    ```

2. Next, we will enable GitFS. The easiest way to maintain the latest configuration for the Salt Master is to use GitFS in place of the regular filesystem for Salt. This allows you to keep your Salt configuration in a Git repo, as opposed to on your local Salt Master. You will need to configure the Master to use Git as the fileserver. To do this, modify `/etc/salt/master`.

    ```Shell
    $ sudo nano /etc/salt/master
    ```

    Update the file with the following configuration changes:

    ```YAML
    file_roots:
      base:
        - /srv/salt

    fileserver_backend:
      - git
      - roots

    gitfs_remotes:
      - https://github.com/ajthor/rpi-cluster-salt.git
      - https://github.com/ajthor/rpi-cluster-docker.git

    pillar_roots:
      base:
        - /srv/pillar
    ```

    __NOTE:__ This project uses scripts found in [rpi-cluster-salt](https://github.com/ajthor/rpi-cluster-salt) and [rpi-cluster-docker](https://github.com/ajthor/rpi-cluster-docker) to help configure the cluster. If you create your own configuration for the cluster, either by forking the repositories or by creating your own git repo to hold your cluster configuration, be sure to change the remote repo. If you only want to change a small portion of the configuration, you can add your own git repo in place of (or above) the repos in the configuration file. Salt will pull from the list in order, so if there are two files with the same name, the file from the first item/repo in the list takes precedence.

    __NOTE:__ If you are curious or concerned about what the script is doing, check out the [rpi-cluster-salt repo](https://github.com/ajthor/rpi-cluster-salt) and [rpi-cluster-docker repo](https://github.com/ajthor/rpi-cluster-docker) for more information.

    Take a look at [Git Fileserver Backend Walkthrough](https://docs.saltstack.com/en/latest/topics/tutorials/gitfs.html#gitfs-per-remote-config) for more information on using the GitFS backend with Salt.

    If you only want to have a local configuration, that's fine, too! Take a look at the [Salt Documentation](https://docs.saltstack.com/en/latest/topics/tutorials/states_pt1.html) for more information on using Salt.

3. Even the Master, in most cases, will be managed by salt. However, the Master can't manage itself if you don't configure salt-minion on the device. The Master should have salt-minion installed, but in order to provision the node using Salt, we need to modify `/etc/salt/minion`.

    ```Shell
    $ sudo nano /etc/salt/minion
    ```

    Add this line to the file.

    ```YAML
    master: 127.0.0.1
    ```

    This tells the minion to attempt to reach the Master at the local loopback address, which points to the current device.

## The Bootstrap Script

There is a Salt configuration script which we will use in the next step to configure the other nodes in the cluster. It is also possible to run the script on the Master to reset the Master's configuration to the default state. If you have followed the tutorial up to this point, the Master should be in the default state. If you ever want to reset the device to this state, you can run the following command on the Master:

```Shell
$ sudo salt-run state.orchestrate salt.bootstrap
```

## Next Steps

Now that you have successfully configured the Master node, we can [add nodes](https://github.com/ajthor/rpi-cluster/wiki/Add-Nodes) to the cluster.  
