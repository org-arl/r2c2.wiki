# Pre-requisites

* Vagrant 2.2.x (or later)
    * https://www.vagrantup.com/
* VirtualBox 6.1.x (or later)
    * https://www.virtualbox.org/
    * Install the **VirtualBox Extension Pack** as well

# dashing

Sets up a Vagrant Ubuntu 18.04 Desktop box with:
* VirtualBox Guest Additions
* ROS2 Dashing Desktop
* ROS2 Dashing CycloneDDS RMW implementation
* Development tools and ROS tools

```
git clone https://github.com/ngyewch/ros2-desktop-vagrant.git
cd ros2-desktop-vagrant/dashing
vagrant up --provider virtualbox
```

Estimated time: ~30m
* Vagrant box download (first-time download): ~10m
* Provisioning (first-time): ~15m

Credentials:
* Username: `vagrant`
* Password: `vagrant`

See also https://github.com/ngyewch/ros2-desktop-vagrant/blob/master/dashing/README.md