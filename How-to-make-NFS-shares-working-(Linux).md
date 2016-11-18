Although there are many tutorials on the net, if you're a wannabe developer like me who wants to get hands on the CE app ASAP and don't know anything about NFS, this may come in handy. Usually, today's Linux distros come with the NFS server/client packages preinstalled (and so does your device's Raspbian) so all it boils down is configuration.

This is useful for two scenarios:

1. You want to test source code you're just editing and don't want to use Raspbian's console (remember, there still isn't a verified cross compiler setup available, see [#64](https://github.com/atarijookie/ce-atari/issues/64))
1. You want to setup the shared drive in CE_CONF.PRG

Assuming you have all the packages installed, let's dive into configuration. You need to edit two files: `/etc/exports` and `/etc/fstab` on the server side (i.e. your PC) and mount it on the client side as a shared folder (i.e. your RPi).

### Server side ###

First let's find out what is our UID and GID:

`[mikro@manjaro ~]$ id`

You should see something as
> uid=1000(mikro) gid=1001(mikro)

Then we need to setup the mount point, i.e. some empty directory on your filesystem, usually under `/srv`:

`sudo mkdir -p /srv/nfs/ce-atari.git` (used for development)

`sudo mkdir -p /srv/nfs/ce-share` (used for sharing files between Atari and PC)

Now, let's open `/etc/exports` and set the appropriate user mapping:

`/srv/nfs              *(rw,fsid=root,no_subtree_check,all_squash,anonuid=1000,anongid=1001)`

`/srv/nfs/ce-atari.git *(rw,no_subtree_check,nohide,all_squash,anonuid=1000,anongid=1001)`

`/srv/nfs/ce-share     *(rw,no_subtree_check,nohide,all_squash,anonuid=1000,anongid=1001)`

See the 1000 and 1001 numbers? That's my UID and GID. That means that if the RPi will access those folders, it will convert RPi's UID/GID (which is usually root = 0) to mine. Run `sudo exportfs -rav` to register your changes.

If not done before, start and enable the NFS service:

`sudo systemctl start nfs-server.service`

`sudo systemctl enable nfs-server.service`

Now only thing left is to setup `/etc/fstab`:

`/home/mikro/atari/projects/ce-atari.git   /srv/nfs/ce-atari.git none bind         0       0`

`/home/mikro/atari/ce-share                /srv/nfs/ce-share none bind             0       0`

and reboot.

### Client side ###

Client side is easy. For the shared folder you don't need to do anything, just set the path (`/srv/nfs/ce-share`) and IP in CE_CONF.PRG.

For development, you can mount the git folder like this:

`mount -vv -t nfs -o nolock IP_ADDRESS_OF_YOUR_PC:/srv/nfs/ce-atari.git /mnt/ce`

`/mnt/ce` must exist. Now, if you do `ls -l /mnt/ce`, you see the UID and GID doesn't really match (it's `pi` and `1001`) but don't worry. Try to do `touch /mnt/ce/hello_there` -- and do `ls -l hello_there` on your PC -- the flags and the UID/GID will be set correctly, to your PC user (and not `root` or `pi` or whatever else).

## Mounting taking too long ##

With the update to Linux 4.4 I'd experienced awfully long mounting times. This was caused by the fact that nfs mount has started using NFSv4 as default which isn't set up on my server. It's easily solvable, just add `-overs=3` to your `mount` command line.