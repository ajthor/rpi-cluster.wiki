Once you have installed Raspbian Jessie Lite on the SD Card you are going to use for your Raspberry Pi, the next step is to configure Raspbian.

1. Before you insert the SD Card into the Raspberry Pi, remount the SD Card on your computer and perform the following step to enable SSH on your Raspberry Pi. This allows us to interact with the Raspberry Pi in 'headless' mode, which means we don't have to connect a monitor and keyboard to use it.

    Open up a terminal and navigate to the SD Card directory.

    - On Linux, the SD Card is usually located in `/media/boot`
    - On Mac, the SD Card is usually located at `/Volumes/boot`

    ```Shell
    $ cd /media/boot
    ```

    Now type the command below.

    ```Shell
    $ touch ssh
    ```

    This will create a blank file on the SD Card that tells the Pi to enable SSH the next time it boots.

2. With the SD Card still on your computer, we can set up Wifi. This way, we don't need to connect the Raspberry Pi to the network with an ethernet cable.

    __NOTE:__ If you prefer to connect your Raspberry Pi via ethernet, you can skip this step.

    To set up WiFi, you will need to create a file on the SD Card called `wpa_supplicant.conf`.

    __NOTE:__ It is a good idea to generate a secure passphrase so that you don't use your actual WiFi password in your configuration files. You can do this using a tool such as `wpa_passphrase`. You can copy and paste the output of `wpa_passphrase` directly into the `wpa_supplicant.conf` file, but be sure to delete the line that contains your WiFi password. Complete instructions can be found [here](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md).
    ```Shell
    $ wpa_passphrase <my_ssid> <password>
    ```
    Be sure to change <my_ssid> and <password> to the SSID and password of your network.

    In order to edit the `wpa_supplicant.conf` file, we can use `nano`, a built-in editor that comes standard on most machines.

    ```Shell
    $ sudo nano wpa_supplicant.conf
    ```

    To exit the editor, press 'Ctrl-X' and be sure to select 'yes' to save your changes.

    Your `wpa_supplicant.conf` file should look something like this:

    ```
    country=US
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
      ssid="<my_ssid>"
      psk=131e1e221f6e06e3911a2d11ff2fac9182665c004de85300f9cac208a6a80531
    }
    ```

3. Eject the SD Card from your computer, insert the SD Card into the Raspberry Pi, and boot it up. This can take up to 90 seconds. Then, SSH into the node using the hostname of the Raspberry Pi. Usually, this is going to be the default, `raspberrypi`.

    ```Shell
    $ ssh pi@raspberrypi.local
    ```

    If you are asked to approve the connection, type 'yes'. The default password is `raspberry`.

    __NOTE:__ If you have more than one unconfigured Raspberry Pi connected to your network at the same time, you may have to connect to them using their IP addresses.

4. It can be a good idea to set a static IP, especially for the Master. When Docker creates a swarm, it advertises the address of the manager using the IP address assigned to the node. Making sure the IP address doesn't change in-between startup and shutdown of your cluster means that you won't have to create a new swarm each time you reboot.

    To give your device a static IP, we need to edit `/etc/dhcpcd.conf`.

    ```Shell
    $ sudo nano /etc/dhcpcd.conf
    ```

    Insert the following lines at the end of the file:

    ```
    interface eth0
    static ip_address=192.168.0.100/24
    static routers=192.168.0.1
    static domain_name_servers=192.168.0.1 8.8.8.8
    ```

    __NOTE:__ Be sure to change the interface if you are using WiFi. In most cases, the WiFi interface will be `wlan0`. Also, it can help to make the IP address something large, like 192.168.0.100, so that you can be sure the address won't be occupied by another device on the network.

5. Next, we need to change the hostname of the Pi. This way, we have a unique way of identifying our device. The easiest way to do this is using `raspi-config` and following the on-screen instructions to change it.

    ```Shell
    $ sudo raspi-config
    ```

    For the 'master', use the hostname `rpi-master`, and for each 'node', use `rpi-node-<#>`, where the '<#>' is replaced by a unique number for each node.

    You will be asked to reboot when you close `raspi-config`. Go ahead and reboot the device, which will close the SSH connection. Your Raspberry Pi is now ready to go!

That's it! You have now enabled SSH on the device, connected it to your network, given it an IP address, and changed the hostname of the device.

## Next Steps

In the next part of the tutorial, we will [install Salt](https://github.com/ajthor/rpi-cluster/wiki/Install-Salt) on the Master.
