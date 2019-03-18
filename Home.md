All credits goes to @ewwhite for his original guide https://github.com/ewwhite/zfs-ha/wiki

This guide is in early alpha version, mostly written for myself

ZFS High-Availability vNAS
=========================


Objectives
---------
____

The key to this high-availability  is
Physical setup
--------------

The purpose of the shared JBOD in this setup is to have a multipath configuration that provides cabling, controller, host adapter and path redundancy. 

The most basic recommended setup between two head nodes and a single JBOD enclosure is a single 2-port SAS HBA in each host and four SAS cables with the following arrangement.

> node1 HBA port 1 -> JBOD controller1 port 2  
> node1 HBA port 2 -> JBOD controller2 port 2 
> 
> node2 HBA port 1 -> JBOD controller1 port 1  
> node2 HBA port 2 -> JBOD controller2 port 1  

_Examples of how to scale with multiple enclosures and SAS cabling rings._
![Oracle SAS cabling diagram](http://i.imgur.com/5bpqh3Z.png)

Cluster configuration
---------

**Assumptions and requirements:**

- Root access.
- Two server systems with RHEL or CentOS 7 installed on local disks.
- The ZFS filesystem configured via the [ZFS on Linux repository](https://github.com/zfsonlinux/zfs/wiki/RHEL-and-CentOS).
- Familiarity with basic ZFS operations: zpool/zfs filesystem creation and modification.
- Understanding of network bonding under RHEL Linux.

These steps describe the construction of a two host, single JBOD cluster that manages a single ZFS pool comprised of 10 data drives *(9 pool+hot spare)* and separate SLOG (ZIL) and L2ARC drives. 
___
**ESXi hardware:**  

**VM Setup:**  

**Storage node setup (both nodes):**  

***OS Setup***

Install latest CentOS 7  
https://wiki.centos.org/Download  

Update and install open-vm-tools 

    yum -y install open-vm-tools
    yum -y update

Install epel with some handy tools 

    yum -y install mc nano wget epel-release

Install elrepo 

    rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
    yum -y install https://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm

Update kernel to kernel-lt (4.4) and install kernel-devel and headers (will need it later)

    yum -y --enablerepo=elrepo-kernel install kernel-lt kernel-lt-devel kernel-lt-headers

Edit _/etc/default/grub_ and set `GRUB_DEFAULT=0`

Update grub config

    grub2-mkconfig -o /boot/grub2/grub.cfg

Reboot with new kernel

    reboot

Install the ZFS filesystem
_it will take some time_
  
    yum -y localinstall http://download.zfsonlinux.org/epel/zfs-release.el7_6.noarch.rpm
    yum install zfs

**Corosync/Pacemaker setup:**  
_Additional information about the [RHEL High Availability Add-On](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/High_Availability_Add-On_Reference/ch-overview-HAAR.html)._

For simplification, disable firewalld for the build process. This can definitely be modified later.

    systemctl stop firewalld
    systemctl disable firewalld



Install the RHEL cluster suite

    yum -y install pcs fence-agents-all

Start the Pacemaker and Corosync services.

    systemctl enable pcsd
    systemctl enable corosync
    systemctl enable pacemaker
    systemctl start pcsd
   
The multipath daemon will not start without a configuration file present.

    touch /etc/multipath.conf

Edit multipath configuration for node #1

    defaults {
      user_friendly_names no
      find_multipaths yes
      reservation_key 0x1
    }

For node #2

    defaults {
      user_friendly_names no
      find_multipaths yes
      reservation_key 0x2
    }

Enable and start multipathd

    systemctl start multipathd
    systemctl enable multipathd

Download the [ZFS zpool Pacemaker OCF agent](https://github.com/skiselkov/stmf-ha).
This allows the ZFS pool to be exported and imported to each cluster node during failover.

    cd /usr/lib/ocf/resource.d/heartbeat/
    wget https://raw.githubusercontent.com/Tualua/stmf-ha/master/heartbeat/ZFS
    chmod +x ZFS

Networking depends on how clients will consume data from this NAS.

Populate `/etc/hosts` files with the cluster members' hostnames and add a second heartbeat address ring for Corosync.

    # Management addresses of both nodes
    10.224.31.31    stor-node1.homelab.mvdnet.org   stor-node1
    10.224.31.32    stor-node1.homelab.mvdnet.org   stor-node2

    # Data
    192.168.90.1    stor-node1-data
    192.168.90.2    stor-node2-data

    # Heartbeat
    192.168.99.1    stor-node1-hb
    192.168.99.2    stor-node2-hb

Ensure each of the addresses can be reached from either host.

___

**Determine a drive layout:** 

Due to the use of `dm-multipath`, we want to build the ZFS pool using the device mapper disk identifiers rather than the normal /dev entries. 

There are a few ways to determine the drive layout and identify disks. This will depend on the HBAs and JBOD enclosure in use. It makes sense to record the SAS [WWN](https://en.wikipedia.org/wiki/World_Wide_Name) of each of the disks you'll be using.

The output of `multipath -ll` should show the paths, selection policy, SCSI device name and /dev/mapper device name (_e.g. 35000c500236061b3_) for each of the drives in the enclosure.

    [root@stor-node1 etc]# multipath -ll
    35000c50097d336f7 dm-8 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:5:0  sdg 8:96  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:13:0 sdn 8:208 active ready running
    35000a72030071051 dm-9 STEC    ,ZeusRAM
    size=7.5G features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:6:0  sdh 8:112 active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:14:0 sdo 8:224 active ready running
    35000c50097de6b6f dm-6 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:3:0  sde 8:64  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:11:0 sdl 8:176 active ready running
    35000c5008e90d647 dm-3 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:0:0  sdb 8:16  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:8:0  sdi 8:128 active ready running
    35000c50097913fe3 dm-4 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:1:0  sdc 8:32  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:9:0  sdj 8:144 active ready running
    35000c50083abebd3 dm-5 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:2:0  sdd 8:48  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:10:0 sdk 8:160 active ready running
    35000c50097d065c3 dm-7 SEAGATE ,ST6000NM0034
    size=5.5T features='0' hwhandler='0' wp=rw
    |-+- policy='service-time 0' prio=1 status=active
    | `- 33:0:4:0  sdf 8:80  active ready running
    `-+- policy='service-time 0' prio=1 status=enabled
      `- 33:0:12:0 sdm 8:192 active ready running
 
The `lsscsi` command can also help display topology. 
_Note how the drives appear twice in the SAS layout._

    [root@stor-node1 etc]# lsscsi
    [2:0:0:0]    cd/dvd  NECVMWar VMware SATA CD00 1.00  /dev/sr0
    [26:0:0:0]   disk    VMware   Virtual disk     2.0   /dev/sda
    [33:0:0:0]   disk    SEAGATE  ST6000NM0034     MS2A  /dev/sdb
    [33:0:1:0]   disk    SEAGATE  ST6000NM0034     MS84  /dev/sdc
    [33:0:2:0]   disk    SEAGATE  ST6000NM0034     MS2A  /dev/sdd
    [33:0:3:0]   disk    SEAGATE  ST6000NM0034     MS84  /dev/sde
    [33:0:4:0]   disk    SEAGATE  ST6000NM0034     MS84  /dev/sdf
    [33:0:5:0]   disk    SEAGATE  ST6000NM0034     MS84  /dev/sdg
    [33:0:6:0]   disk    STEC     ZeusRAM          C018  /dev/sdh
    [33:0:7:0]   enclosu HP       D2600 SAS AJ940A 0144  -
    [33:0:8:0]   disk    SEAGATE  ST6000NM0034     MS2A  /dev/sdi
    [33:0:9:0]   disk    SEAGATE  ST6000NM0034     MS84  /dev/sdj
    [33:0:10:0]  disk    SEAGATE  ST6000NM0034     MS2A  /dev/sdk
    [33:0:11:0]  disk    SEAGATE  ST6000NM0034     MS84  /dev/sdl
    [33:0:12:0]  disk    SEAGATE  ST6000NM0034     MS84  /dev/sdm
    [33:0:13:0]  disk    SEAGATE  ST6000NM0034     MS84  /dev/sdn
    [33:0:14:0]  disk    STEC     ZeusRAM          C018  /dev/sdo
    [33:0:15:0]  enclosu HP       D2600 SAS AJ940A 0144  -

Once there's some idea of the SAS address layout of the drives, we can create a zpool. 

    # Create a zpool using the /dev/mapper devices.
    #
    # The most critical cluster pool creation option is cachefile=none
    # It allows the HA agents to manage the pool versus the OS.
    #
    # Set ashift=12 if using 4k-sector disks.
    # Set ashift=13 for NVMe or certain SSD drives.
    #
    zpool create vol0 -f -o ashift=12 -o autoexpand=on -o autoreplace=on -o cachefile=none \
    mirror 35000c5008e90d647 35000c50097913fe3 \
    mirror 35000c50083abebd3 35000c50097de6b6f \
    mirror 35000c50097d065c3 35000c50097d336f7 \
    log 35000a72030071051

The result:

    [root@stor-node1 etc]# zpool status -v
      pool: vol0
     state: ONLINE
      scan: none requested
    config:

        NAME                   STATE     READ WRITE CKSUM
        vol0                   ONLINE       0     0     0
          mirror-0             ONLINE       0     0     0
            35000c5008e90d647  ONLINE       0     0     0
            35000c50097913fe3  ONLINE       0     0     0
          mirror-1             ONLINE       0     0     0
            35000c50083abebd3  ONLINE       0     0     0
            35000c50097de6b6f  ONLINE       0     0     0
          mirror-2             ONLINE       0     0     0
            35000c50097d065c3  ONLINE       0     0     0
            35000c50097d336f7  ONLINE       0     0     0
        logs
          35000a72030071051    ONLINE       0     0     0

    errors: No known data errors

**Recommended ZFS filesystem settings for EL7.x**

There are some ZFS filesystem settings that make sense to set at the pool level when working with RHEL/CentOS 7.x.

Disable access times, change acltype to enable filesystem ACLs, enable `xattr=sa` workaround for [file space reclamation bug](https://github.com/zfsonlinux/zfs/issues/1548) under SELinux and to prevent certain performance issues in edge cases.

    zfs set atime=off vol0
    zfs set acltype=posixacl vol0
    zfs set xattr=sa vol0
    zfs set compression=lz4 vol0

I enable [lz4 compression](http://cyan4973.github.io/lz4/) on almost all ZFS filesystems by default. I set this at the pool level so descendant and automatically-created filesystems inherit the property. The impact is low; essentially trading CPU for storage efficiency.



**Cluster initialization:**

The EL6/EL7 Corosync and Pacemaker packages install a service account named "hacluster".  Assign a password to the user. This will be used later for the cluster authorization and the management GUI.

_Set this password on each cluster node!_

    passwd hacluster

Enable and start the Pacemaker and Corosync system services.

    systemctl enable pcsd
    systemctl enable corosync
    systemctl enable pacemaker
    systemctl start pcsd
    
Authorize the cluster nodes. 
Here, I use the name "stor-cluster", but choose something appropriate.

    pcs cluster auth stor-node1-data stor-node2-data
    pcs cluster setup --start --name stor-cluster stor-node1-data,stor-node1-hb stor-node2-data,stor-node2-hb

Set the quorum policy to "ignore" since this is a two-node cluster:

    pcs property set no-quorum-policy=ignore

Create a STONITH device using SCSI reservations of the ZFS pool disks. List all of the devices that should be associated with this specific pool. Personally, I have encountered a lot of errors like
    [  801.191590] sd 14:0:1:0: reservation conflict
    [  801.191604] sd 14:0:1:0: [sdc] FAILED Result: hostbyte=DID_OK driverbyte=DRIVER_OK
    [  801.191610] sd 14:0:1:0: [sdc] CDB: Read(32)
    [  801.191615] sd 14:0:1:0: [sdc] CDB[00]: 7f 00 00 00 00 00 00 18 00 09 20 00 00 00 00 00
    [  801.191620] sd 14:0:1:0: [sdc] CDB[10]: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 08
    [  801.191625] blk_update_request: critical nexus error, dev sdc, sector 0

After some googling i found this article https://access.redhat.com/solutions/316073 which recommends using 



    pcs stonith create fence-vol1 fence_scsi pcmk_monitor_action="metadata" pcmk_host_list="zfs-node1,zfs-node2" devices="/dev/mapper/35000c500236061b3,/dev/mapper/35000c500236032f7,/dev/mapper/35000c5007772e5ff,/dev/mapper/35000c50023614aef,/dev/mapper/35000a7203008de44,/dev/mapper/35000c500236004a3,/dev/mapper/35000c5002362ffab,/dev/mapper/35000c500236031ab,/dev/mapper/35000c50023605c1b,/dev/mapper/35000c500544508b7,/dev/mapper/35000c5002362f347" meta provides=unfencing 

Create a ZFS pool resource to correspond to the zpool configuration. The pool name here is "vol1".

    pcs resource create vol0 ZFS params pool="vol0" importargs="-d /dev/mapper/" op start timeout="90" op stop timeout="90" --group=group-vol0

Define a virtual IP that floats between nodes. This is associated with the ZFS pool. 
A benefit is that this gives you the option to run dual-active clustering with mutual failover by pinning a ZFS pool to a head node.

    pcs resource create vol0-ip IPaddr2 ip=192.168.90.10 cidr_netmask=24 --group group-vol0

Set a default "stickiness" value to prevent flapping between nodes after a failover event.

    pcs resource defaults resource-stickiness=100

The result from the `pcs status` command should look like:

    [root@zfs1-1 ~]# pcs status 
    Last change: Tue Jul 19 19:29:16 2016 by root via crm_attribute on zfs1-1 Stack: corosync Current DC: zfs1-2 (version 1.1.13-10.el7_2.2-44eb2dd) - partition with quorum 2 nodes and 3 resources configured
    
    Online: [ zfs1-1 zfs1-2 ]
    
    Full list of resources:
    
     fence-vol1	(stonith:fence_scsi):	Started zfs1-1  Resource Group: group-vol1
         vol1	(ocf::heartbeat:ZFS):	Started zfs1-1
         vol1-ip	(ocf::heartbeat:IPaddr2):	Started zfs1-1
    
    PCSD Status:   zfs1-1: Online   zfs1-2: Online
    
    Daemon Status:   corosync: active/enabled   pacemaker: active/enabled  pcsd: active/enabled

**NFS export**

The elegance of this design comes from eschewing the traditional NFS cluster resources and instead relying on the ZFS `sharenfs` property for exports. 

The old way of doing this would mean having separate resources for:

- The ZFS zpool
- The zpool virtual IP
- The NFS server daemon
- An exportfs resource for _each_ NFS server export
- An NFS notify resource to inform clients during failover
- And Pacemaker cluster constraints to maintain the ordering of the above resources.

In this design, we just use a fencing/STONITH resource, a resource for the zpool and the virtual IP.

For NFS exports, just define the `sharenfs` property on the filesystem(s) you wish to export.

	zfs set sharenfs=rw=@192.168.77.0/24,sync,no_root_squash,no_wdelay vol1/management

This condenses the NFS daemon, exports and NFS notify steps into the zpool export/import process and speeds up failover times.

Here's a demonstration of the following actions on the array while a CentOS VMware virtual machine is being installed. The average failover time is 7 seconds.



Tuning
------

(in progress)

- `tuned` profiles.
- 4k advanced sector disks.
- ZFS filesystem parameters.
- `/etc/modprobe.d/zfs.conf` options.
- [Multiple queue I/O scheduling](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/7.2_Release_Notes/storage.html) under EL7.2+.

Operations
----------

(in progress)

**Monitoring**

- [zfswatcher](http://zfswatcher.damicon.fi) for ZFS filesystem and pool status/health.
- [netdata](http://netdata.firehol.org) for realtime system analytics.
- [M/Monit](https://mmonit.com) and [Monit](https://mmonit.com/monit/) for thresholding, daemon management and alerts.
- [New Relic](https://newrelic.com/server-monitoring) for external monitoring and thresholding.

**CLI operations**

    # Get cluster status
    pcs status

	# Place cluster node in standby (manual failover)
    pcs cluster standby [node name]

	# Remove cluster node from standby state
    pcs cluster unstandby [node name]

	# Clean up cluster resources
    pcs resource cleanup

**Web GUI**

The Red Hat High Availability Add On also presents a Web GUI for cluster management.
This is enabled by default and is accessible via https port 2224 on either cluster node.

https://nodename:2224

Log on using the `hacluster` account and corresponding password.
Add the nodes by hostname.
Most cluster monitoring and management functions are available here, and it's possible to initiate planned failover (for maintenance) using this interface.

[![enter image description here](http://i.imgur.com/iCJ6gls.png)](http://i.imgur.com/iCJ6gls.png)