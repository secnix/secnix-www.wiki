It is in one's best interests to provision a box that is completely self contained. While this box bootstrap ensures one will have the latest and greatest, there are times where upstream congestion or bandwidth limitations -- amongst other things -- will cause delays in successful provisioning. 

Therefore, a `Vagrantfile.bootstrap` is supplied in the repository to enable one to create the self-contained box for faster use. In order to create a self-contained box, issue the following from an up-to-date clone of `secnix-www.git` repo:

```
$ vagrant up 
...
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

The box is successfully provisioned. Now, you need to package the box for further use. To do this, you will need to know the name of the box currently running.

```
$ VBoxManage list runningvms
"secnix-www_default_1488888235165_58566" {ad6549d0-6fa6-4f58-b93f-1dde4d19d213}
```

Insert this box name into the package command as well as specifying the correct Vagrantfile, or `Vagrantfile.bootstrap`:

```
$ vagrant package --base secnix-www_default_1488888235165_58566 --vagrantfile Vagrantfile.bootstrap
==> secnix-www_default_1488888235165_58566: Attempting graceful shutdown of VM...
==> secnix-www_default_1488888235165_58566: Forcing shutdown of VM...
==> secnix-www_default_1488888235165_58566: Clearing any previously set forwarded ports...
==> secnix-www_default_1488888235165_58566: Exporting VM...
==> secnix-www_default_1488888235165_58566: Compressing package to: /Users/jcook/repo/secnix-www/package.box
==> secnix-www_default_1488888235165_58566: Packaging additional file: Vagrantfile.bootstrap
```

After successful completion, there will be a `package.box` file in your local directory. In order to add this and use it locally, you will need to update Vagrant:

```
$ vagrant box add --name secnix/secnix-www package.box
==> box: Box file was not detected as metadata. Adding it directly...
==> box: Adding box 'secnix/secnix-www' (v0) for provider:
    box: Unpacking necessary files from: file:///Users/jcook/repo/secnix-www/package.box
==> box: Successfully added box 'secnix/secnix-www' (v0) for 'virtualbox'!
```

Now, create a directory elsewhere, create the necessary directories locally, and `vagrant up`:

```
$ mkdir -p ~/play/secnix-www
$ cd ~/play/secnix-www
$ vagrant init secnix/secnix-www
$ vagrant up
...
```

You can now point our browser to the same IP and domain name given the environment will be the same. If you need to update the box for any reason, you will need to delete the locally cached version which is always version `0` as well as the `package.box` file created earlier.

And, there is always a [recent version available from the Vagrant catalog](https://atlas.hashicorp.com/secnix/boxes/secnix-www/) as well if you don't need to bootstrap and package your own box!