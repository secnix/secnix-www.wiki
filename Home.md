## What is this?
This repository contains the environment used to develop and deploy artefacts upstream to CI/CD and origin for www.secnix.com. 

## How does it work?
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
==> default: + ansible-playbook '--private-key=~vagrant/.ssh/id_rsa' -i hosts/development -u vagrant secnix-www-dev.yml
==> default:  [WARNING]: Not prompting as we are not in interactive mode
==> default:
==> default: PLAY [all] *********************************************************************
==> default:
==> default: TASK [setup] *******************************************************************
==> default: ok: [localhost]
==> default:
==> default: TASK [common : Register to RHEL and Auto-Consume Subscription(s)] **************
==> default: skipping: [localhost]
==> default:
==> default: TASK [common : Update all packages] ********************************************
==> default: ok: [localhost]
==> default:
==> default: TASK [common : Create the secnix user] *****************************************
==> default: changed: [localhost]
==> default:
==> default: PLAY [frontend] ****************************************************************
==> default:
==> default: TASK [setup] *******************************************************************
==> default: ok: [localhost]
==> default:
==> default: TASK [nginx : Create /etc/nginx directories] ***********************************
==> default: changed: [localhost] => (item=sites-enabled)
==> default: changed: [localhost] => (item=global)
==> default:
==> default: TASK [nginx : Place the nginx configuration files] *****************************
==> default: changed: [localhost] => (item=nginx.conf)
==> default: changed: [localhost] => (item=fastcgi.conf)
==> default: changed: [localhost] => (item=mime.types)
==> default:
==> default: TASK [nginx : Place the nginx global configuration files] **********************
==> default: changed: [localhost] => (item=restrictions.conf)
==> default:
==> default: TASK [nginx : Place the sites-enabled configuration files] *********************
==> default: changed: [localhost] => (item=example.com)
==> default:
==> default: TASK [nginx : Create the nginx log directory] **********************************
==> default: changed: [localhost]
==> default:
==> default: TASK [nginx : Place the nginx systemd service file] ****************************
==> default: changed: [localhost]
==> default:
==> default: TASK [nginx : Place the nginx systemd socket file] *****************************
==> default: changed: [localhost]
==> default:
==> default: TASK [nginx : update systemd] **************************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [nginx : Allow port 80/tcp from public] ***********************************
==> default: changed: [localhost]
==> default:
==> default: TASK [nginx : enable and start secnix-nginx] ***********************************
==> default: changed: [localhost]
==> default:
==> default: PLAY [wpdb] ********************************************************************
==> default:
==> default: TASK [setup] *******************************************************************
==> default: ok: [localhost]
==> default:
==> default: TASK [mariadb : Create the mysql group] ****************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Create the mysql user] *****************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Create the database volume] ************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Set correct context on the volume] *****************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Set the mariadb systemd service file] **************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : systemctl daemon-reload] ***************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Enable port 3306/tcp public] ***********************************
==> default: changed: [localhost]
==> default:
==> default: TASK [mariadb : Enable and start mariadb] **************************************
==> default: changed: [localhost]
==> default:
==> default: PLAY [wordpress] ***************************************************************
==> default:
==> default: TASK [setup] *******************************************************************
==> default: ok: [localhost]
==> default:
==> default: TASK [wordpress : Set the secnix-wordpress systemd file] ***********************
==> default: changed: [localhost]
==> default:
==> default: TASK [wordpress : systemctl daemon-reload] *************************************
==> default: changed: [localhost]
==> default:
==> default: TASK [wordpress : Enable port 9000/tcp public] *********************************
==> default: changed: [localhost]
==> default:
==> default: TASK [wordpress : Enable and start secnix-wordpress] ***************************
==> default: changed: [localhost]
==> default:
==> default: PLAY RECAP *********************************************************************
==> default: localhost                  : ok=28   changed=23   unreachable=0    failed=0
==> default: + cleanup
==> default: + yum clean all
==> default: Loaded plugins: fastestmirror, product-id, search-disabled-repos, subscription-
==> default:               : manager
==> default: This system is not registered with Subscription Management. You can use subscription-manager to register.
==> default: Cleaning repos: base centos-sclo-rh centos-sclo-sclo extras updates
==> default: Cleaning up everything
==> default: Cleaning up list of fastest mirrors
==> default: Running provisioner: reload...
==> default: Attempting graceful shutdown of VM...
==> default: Forcing shutdown of VM...
==> default: Checking if box 'jhcook/centos7' is up to date...
==> default: Clearing any previously set forwarded ports...
==> default: Clearing any previously set network interfaces...
==> default: Preparing network interfaces based on configuration...
    default: Adapter 1: nat
    default: Adapter 2: hostonly
==> default: Forwarding ports...
    default: 22 (guest) => 2200 (host) (adapter 1)
==> default: Running 'pre-boot' VM customizations...
==> default: Booting VM...
==> default: Waiting for machine to boot. This may take a few minutes...
    default: SSH address: 127.0.0.1:2200
    default: SSH username: vagrant
    default: SSH auth method: private key
    default: Warning: Remote connection disconnect. Retrying...
==> default: Machine booted and ready!
==> default: Checking for guest additions in VM...
==> default: Configuring and enabling network interfaces...
==> default: Mounting shared folders...
    default: /vagrant => /Users/jcook/repo/secnix-www
==> default: Machine already provisioned. Run `vagrant provision` or use the `--provision`
==> default: flag to force provisioning. Provisioners marked to run always will still run.
==> default: Running provisioner: shell...
    default: Running: inline script
==> default: +++ cat /sys/class/net/eth1/operstate
==> default: ++ isup=down
==> default: ++ '[' down '!=' up ']'
==> default: ++ systemctl stop secnix-nginx.service
==> default: ++ systemctl stop secnix-wordpress.service
==> default: ++ systemctl stop secnix-mariadb.service
==> default: ++ ifup eth1
==> default: ++ systemctl start secnix-mariadb.service
==> default: ++ systemctl start secnix-wordpress.service
==> default: ++ systemctl start secnix-nginx.service
==> default: Running provisioner: shell...
    default: Running: inline script
==> default: +++ cat /sys/class/net/eth1/operstate
==> default: ++ isup=up
==> default: ++ '[' up '!=' up ']'
```

At this point, the contents of the secnix-www/site directory are available on http://192.168.33.10 from the host machine. If you were so inclined, you can enter the box and edit/make changes to commit.

```
$ vagrant ssh
[vagrant@centos7-vbox ~]$ ip addr show eth1
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
    link/ether 08:00:27:f3:04:fb brd ff:ff:ff:ff:ff:ff
    inet 192.168.33.10/24 brd 192.168.33.255 scope global eth1
       valid_lft forever preferred_lft forever
    inet6 fe80::a00:27ff:fef3:4fb/64 scope link
       valid_lft forever preferred_lft forever
```

Finally, you can halt and reload the box and everything will return as it was configured as well as retain any changes you have made. 

```
$ vagrant reload
...
==> default: Running provisioner: shell...
    default: Running: inline script
==> default: ++ ifup eth1
==> default: ++ systemctl stop secnix-nginx.service
==> default: ++ systemctl stop secnix-wordpress.service
==> default: ++ systemctl stop secnix-mariadb.service
==> default: ++ systemctl start secnix-mariadb.service
==> default: ++ systemctl start secnix-wordpress.service
==> default: ++ systemctl start secnix-nginx.service
```

### Docker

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