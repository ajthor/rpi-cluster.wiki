The Raspberry Pi Cluster project has a number of Salt Stack Formulas which you can use to manage the cluster and expand its capabilities, such as adding Docker support, installing specific applications, etc.

To use Salt Functions in your cluster, all you need to do is add the repository for the formula to the Salt Pillar configuration file and run the update formula included by default in the `rpi-cluster-salt` repo.

By default, the salt bootstrap script will include two Salt formula repositories in the Salt `master` configuration file: [`rpi-cluster-salt`](https://github.com/ajthor/rpi-cluster-salt) and [`rpi-cluster-docker`](https://github.com/ajthor/rpi-cluster-docker).

The Salt formula repo contains formulas for managing the cluster using Salt. It contains formulas for installing Salt on each node in the cluster, and for managing packages across all nodes.

The Docker formula repo contains formulas for installing Docker, building base images for different languages, and for starting swarm mode on your cluster.

Generally, these two repos are required by your cluster to function, and you will likely need to include these two repos, hence why they are included by default. However, if you want to set up your cluster differently, that's fine, too.

To add or edit the formulas included in your cluster, you will need to do one of two things:

- Change the `config` pillar file, located at `/srv/pillar` to include the details of your formula repo and run the update script.
- Edit `/etc/salt/master` directly and add the formula repos under `gitfs_remotes` manually.
