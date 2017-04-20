## Rebuilding the Salt Master

In the event that you have a problem with the salt master and need to do a fresh install of Raspbian, there are a few steps you will need to take to get the master node back up and running.

1. Delete the master keys from the minions and re-add the keys on the master.

    On the minions:
    ```Shell
    $ sudo systemctl stop salt-minion
    $ sudo rm -rf /etc/salt/pki/minion/minion_master.pub
    $ sudo systemctl start salt-minion
    ```

    On the master:
    ```Shell
    $ sudo salt-key -D
    $ sudo salt-key -A
    ```

2. Then, you'll need to re-join the master into the Docker Swarm (if you have one).

    On a swarm manager node:
    ```Shell
    $ docker swarm join-token manager
    ```

    On the master, use the output provided by the previous command to join the master to the swarm as a manager, and then remove the old manager by using `docker node ls` to find the ID of the `unreachable` master node.

    Once you have this id, use the following commands on a swarm manager node:
    ```Shell
    $ docker node demote <ID>
    $ docker node rm <ID>
    ```
