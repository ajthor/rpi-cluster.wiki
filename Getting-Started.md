This tutorial introduces you to the Raspberry Pi Cluster and provides instructions on how to set up your Raspberry Pis, how to provision them using Salt, and how to get Docker Swarm running on your cluster.

This project assumes you have some familiarity with Linux, Raspian, Docker, technologies such as SSH, and familiarity with using commands in the terminal.

To get started using a Raspberry Pi cluster, you will need:

- [Three Raspberry Pis](#three-raspberry-pis)
- A network with internet access.
- A computer with SSH access.

## Three Raspberry Pis

For a cluster, you will usually need at least three machines. You don't need to use only Raspberry Pis for your cluster, and your cluster can include desktop machines, servers, and other SBCs, but this tutorial focuses on setting up a cluster using Raspberry Pi as its base.

Start by downloading Raspbian Jessie Lite from the [Raspberry Pi website](https://www.raspberrypi.org/downloads/raspbian/) and flashing it onto your SD Cards.

A useful tool for this is [Etcher](https://etcher.io) by [Resin.io](https://resin.io).

__NOTE:__ It is possible to operate a cluster with fewer than three machines, but to get the full benefits, you should have at least a cluster of three. This allows you to maintain a quorum of managers for Docker Swarm, so that if one machine goes down, the other managers in the swarm can keep the swarm going.

## Useful Resources

- [Raspberry Pi Documentation](https://www.raspberrypi.org/documentation/)
- [Salt in 10 Minutes](https://docs.saltstack.com/en/latest/topics/tutorials/walkthrough.html)
- [Get Started With Docker](https://docs.docker.com/engine/getstarted/)
- [Get Started With Swarm Mode](https://docs.docker.com/engine/swarm/swarm-tutorial/)

## Next Steps

Once you have your SD Card flashed with Raspbian, we can do some configuration to [set up the Raspberry Pi](https://github.com/ajthor/rpi-cluster/wiki/Set-up-the-Raspberry-Pi).
