Now that we have Raspbian installed on our Raspberry Pis and they are configured to connect to the network, we can install an application to manage and provision the cluster.

It is always possible to configure each node in the cluster manually, but as you cluster grows, it can become tedious to manage each node individually.

Configuration automation and orchestration applications allow us to manage installed packages and configuration settings across the entire cluster, making sure that all nodes have the same packages, package versions, and configuration files. Think of it like copy/paste for an entire device's 'state'.

There are several available packages which are used for managing and provisioning computers on a network, such as:

- [Chef](https://www.chef.io)
- [Puppet](https://puppet.com)
- [SaltStack](https://saltstack.com)
- [Ansible](https://www.ansible.com)

However, not all of them actively support Raspbian and ARM architecture, and to use them on Raspberry Pi, they require you to build from source to install them, and have little to no support for Raspberry Pi.

This project uses SaltStack (Salt), which has great support for Raspbian, and the developers at SaltStack release regular builds with a super [easy installation](https://repo.saltstack.com/#raspbian).

1. To install the latest version of Salt, we can take advantage of the [Salt Bootstrap Script](https://docs.saltstack.com/en/latest/topics/tutorials/salt_bootstrap.html#debian-and-derivatives), available to us from the wonderful developers at SaltStack.

    The process is pretty straightforward, and requires only two commands. SSH into the Master, run the commands below to download the install script into the `tmp` directory and install the latest version of salt-minion and salt-master for Raspbian.

    ```Shell
    $ curl -o /tmp/bootstrap-salt.sh -L https://bootstrap.saltstack.com
    $ sudo sh /tmp/bootstrap-salt.sh -M
    ```

    The bootstrap script will install salt-minion automatically, and by adding the `-M` tag, we elect to install salt-master as well.

2. You will also want to install salt-ssh after completing this step so that we can use it in later steps. Use the following command to install it.

    ```Shell
    $ sudo apt-get install salt-ssh
    ```

__NOTE:__ If you are using this method to install Salt on a node that is not the Master, don't add the '-M' flag when running the bootstrap script, and don't install salt-ssh.

That's it! Once you are finished, you have successfully installed Salt on the Raspberry Pi.

## Next Steps

Now that you have Salt installed on the Master, we can [configure the Master node](https://github.com/ajthor/rpi-cluster/wiki/Configure-the-Master-Node).
