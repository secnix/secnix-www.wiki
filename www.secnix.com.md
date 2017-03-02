# What is this?
This repository contains the environment used to develop and deploy artefacts upstream to CI/CD and origin for www.secnix.com. 

# How does it work?
In order to use this repo efficiently, you need to install Virtualbox, the Virtualbox extension pack and Vagrant with the vagrant-reload plugin. An example with macOS Homebrew is:
```
$ brew cask install virtualbox-extension-pack
$ brew cask install vagrant
$ vagrant plugin install vagrant-reload
```

Then, simply check it out the repository, change to that directory and `vagrant up`. 

```
$ git clone git@github.com/secnix/secnix-www.git
...
$ cd secnix-www
$ vagrant up
...
$ vagrant ssh
[vagrant@centos7-vbox ~]$ ip addr show eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 08:00:27:f3:04:fb brd ff:ff:ff:ff:ff:ff
    inet 192.168.33.10/24 brd 192.168.33.255 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fef3:4fb/64 scope link
       valid_lft forever preferred_lft forever
```

## Docker

Docker is installed by default, and the users host machine directory containing the repo is present as `/vagrant` in the guest.

```
[vagrant@centos7-vbox ~]$ ls /vagrant/
ansible  LICENSE  README.md  secnix-www.sh  site  Vagrantfile
```

This means a Docker image can be downloaded and run with access from the host machine:

```
vagrant@centos7-vbox ~]$ sudo docker run --name secnix-nginx -v /vagrant/site:/usr/share/nginx/html:ro -d -p 80:80 nginx
Unable to find image 'nginx:latest' locally
Trying to pull repository docker.io/library/nginx ...
latest: Pulling from docker.io/library/nginx
693502eb7dfb: Pull complete
6decb850d2bc: Pull complete
c3e19f087ed6: Pull complete
Digest: sha256:52a189e49c0c797cfc5cbfe578c68c225d160fb13a42954144b29af3fe4fe335
25e87110710d5446366c66dcd011ac109b751a2e2978085ddbbad7dea661b924
```

At this point, the contents of the secnix-www/site directory are available on http://192.168.33.10 from the host machine.