Linux Control Groups (cgroups) are a powerful feature of the Linux kernel that allow administrators and applications to allocate, limit, and monitor resources (such as CPU, memory, disk I/O, and network bandwidth) for a set of processes.

Resources Managed by cgroups: Cgroups can manage a variety of system resources as below
1. CPU: Control the CPU time allocated to processes in a cgroup. This can be done using cpu and cpuacct subsystems.
2. Memory: Limit the maximum amount of memory used by processes in a cgroup. This can be done using memory and memory.oom_control subsystems.
3. Block I/O: Limit and monitor disk I/O operations. The blkio subsystem helps control disk throughput.
4. Network Bandwidth: Control and monitor network bandwidth using the net_cls and net_prio subsystems.
5. PIDs: Limit the number of processes (or threads) in a cgroup. The pids subsystem provides this control.
6. Freezer: Pause or resume processes within a cgroup.
7. Devices: Control access to devices for processes in a cgroup, useful for sandboxing or isolating device access.

Hierarchy and Subsystems
* Cgroups are organized in hierarchical structures. A hierarchy allows for inherited resource limits and policies.
* Each hierarchy is associated with a set of controllers or subsystems, each responsible for a specific resource type.
* A hierarchy can have multiple cgroups, each with its own configuration. Below is one such example
![image](https://github.com/user-attachments/assets/e36e7bea-e52a-422e-993f-f1a4dbd496d6)

Common Cgroup Subsystems
1. cpu) Controls CPU scheduling. Processes in a cgroup can be given different levels of CPU time based on the weight assigned to the cgroup.
	
       Example: Limit CPU usage to 50% of one CPU core
       Create a cgroup:
       #mkdir /sys/fs/cgroup/cpu/my_cgroup

       Set a CPU share value (weight):
       #echo 512 > /sys/fs/cgroup/cpu/my_cgroup/cpu.shares

       To limit the cgroup to a specific fraction of CPU, you can set the cpu.cfs_period_us and cpu.cfs_quota_us:
       #echo 100000 > /sys/fs/cgroup/cpu/my_cgroup/cpu.cfs_period_us   # Period is 100 ms
       #echo 50000 > /sys/fs/cgroup/cpu/my_cgroup/cpu.cfs_quota_us    # Limit to 50% of CPU

       Add a process to the cgroup:
       #echo <PID> > /sys/fs/cgroup/cpu/my_cgroup/cgroup.procs

2. cpuacct) Provides accounting of CPU usage for processes in a cgroup.

        Example: Monitor CPU usage
        Create a cgroup under cpuacct:
        #mkdir /sys/fs/cgroup/cpuacct/my_cgroup

        Once the cgroup is created, CPU usage can be monitored through the cpuacct.usage file:
        #cat /sys/fs/cgroup/cpuacct/my_cgroup/cpuacct.usage

3. memory) Manages memory limits. If processes use more memory than allowed, they might be killed (OOM - Out of Memory condition).

        Example: Limit memory usage to 500 MB
        Create a cgroup:
        #mkdir /sys/fs/cgroup/memory/my_cgroup

        Set the memory limit:
        #echo 500M > /sys/fs/cgroup/memory/my_cgroup/memory.limit_in_bytes

        You can also configure behavior when the cgroup exceeds the memory limit:
        To allow the system to terminate processes when the limit is exceeded:
        #echo 1 > /sys/fs/cgroup/memory/my_cgroup/memory.oom_control

        To monitor the current memory usage:
        #cat /sys/fs/cgroup/memory/my_cgroup/memory.usage_in_bytes

4. blkio) Limits the I/O bandwidth used by processes (disk reads/writes).

        Example: Limit disk write bandwidth
        Create a cgroup:
        #mkdir /sys/fs/cgroup/blkio/my_cgroup

        Set the maximum disk write limit (e.g., 1 MB/s for a specific block device, /dev/sda):
        #echo "8:0 1048576" > /sys/fs/cgroup/blkio/my_cgroup/blkio.throttle.write_bps_device
        8:0 represents the major and minor number for the block device.
        1048576 is the number of bytes per second (1 MB).

        To check the block I/O usage:
        #cat /sys/fs/cgroup/blkio/my_cgroup/blkio.throttle.io_service_bytes

5. pids) Limits the number of processes that can be created within a cgroup.

        Example: Limit the number of processes in a cgroup to 50
        Create a cgroup:
        #mkdir /sys/fs/cgroup/pids/my_cgroup

        Set the process limit:
        #echo 50 > /sys/fs/cgroup/pids/my_cgroup/pids.max

        To monitor the number of processes in the cgroup:
        #cat /sys/fs/cgroup/pids/my_cgroup/pids.current

6. freezer) Allows the suspension of processes within a cgroup.

        Example: Freeze all processes in a cgroup
        Create a cgroup:
        mkdir /sys/fs/cgroup/freezer/my_cgroup

        To freeze the processes in the cgroup:
        echo FROZEN > /sys/fs/cgroup/freezer/my_cgroup/freezer.state

        To resume the processes:
        echo THAWED > /sys/fs/cgroup/freezer/my_cgroup/freezer.state

7. devices) Controls which devices are available to processes in the cgroup (e.g., blocking access to raw block devices).

        Example: Block access to a specific device
        Create a cgroup:
        #mkdir /sys/fs/cgroup/devices/my_cgroup

        Deny write access to /dev/sda:
        #echo "b 8:0 rwm" > /sys/fs/cgroup/devices/my_cgroup/devices.deny
        b 8:0 refers to the block device (/dev/sda).
        rwm stands for read/write/mknod access.

        To allow a specific device:
        #echo "b 8:0 r" > /sys/fs/cgroup/devices/my_cgroup/devices.allow

8. net_cls) Assigns a network class identifier (classid) to network packets generated by processes in the cgroup for traffic shaping.

        Example: Set a class ID for a cgroup
        Create a cgroup:
        #mkdir /sys/fs/cgroup/net_cls/my_cgroup

        Assign a network class ID (e.g., 0x1001):
        #echo 0x1001 > /sys/fs/cgroup/net_cls/my_cgroup/net_cls.classid

9. net_prio) Prioritizes network traffic for processes in a cgroup.

        Example: Set the priority of network traffic for a cgroup
        Create a cgroup:
        #mkdir /sys/fs/cgroup/net_prio/my_cgroup

        Set the network priority for a specific network interface (e.g., eth0):
        #echo 1 > /sys/fs/cgroup/net_prio/my_cgroup/net_prio.ifpriomap
        1 represents the priority for eth0.

How to Use cgroups
Cgroups can be managed using:
* Direct manipulation of the cgroup filesystem (via /sys/fs/cgroup directory).
* System utilities like cgcreate, cgexec, and cgclassify (part of the cgroup-tools package).
* systemd: Many modern Linux distributions use systemd, which integrates cgroups management for system and service-level resource management.

For example, the following sequence of commands will setup a cgroup named “Charlie”, containing just CPUs 2 and 3, and Memory Node 1, and then start a subshell ‘sh’ in that cgroup:

![image](https://github.com/user-attachments/assets/3cdedaf2-907b-4d77-8c67-1e0b247f4260)

# Control Cgroups using systemd
By default, systemd automatically creates a hierarchy of slice, scope and service units to provide a unified structure for the cgroup tree. With the systemctl command, you can further modify this structure by creating custom slices. Also, systemd automatically mounts hierarchies for important kernel resource controllers in the /sys/fs/cgroup/ directory.
All processes running on the system are child processes of the systemd init process. Systemd provides three unit types that are used for the purpose of resource control

1) Service — A process or a group of processes, which systemd started based on a unit configuration file. Services encapsulate the specified processes so that they can be started and stopped as one set.
name.service
2) Scope — A group of externally created processes. Scopes encapsulate processes that are started and stopped by arbitrary processes through the fork() function and then registered by systemd at runtime. For instance, user sessions, containers, and virtual machines are treated as scopes. Scopes are named as follows:
name.scope
3) Slice — A group of hierarchically organized units. Slices do not contain processes, they organize a hierarchy in which scopes and services are placed. The actual processes are contained in scopes or in services. In this hierarchical tree, every name of a slice unit corresponds to the path to a location in the hierarchy. The dash ("-") character acts as a separator of the path components. For example, if the name of a slice looks as follows:
parent-name.slice

Services, scopes, and slices are created manually by the system administrator or dynamically by programs. By default, the operating system defines a number of built-in services that are necessary to run the system. Also, there are four slices created by default:
* -.slice — the root slice;
* system.slice — the default place for all system services;
* user.slice — the default place for all user sessions;
* machine.slice — the default place for all virtual machines and Linux containers.

From the systemd's perspective, a cgroup is bound to a system unit configurable with a unit file and manageable with systemd's command-line utilities. Depending on the type of application, your resource management settings can be transient or persistent.
1. To create a transient cgroup for a service, start the service with the systemd-run command. This way, it is possible to set limits on resources consumed by the service during its runtime. Applications can create transient cgroups dynamically by using API calls to systemd.

     #systemd-run --unit=name --scope --slice=slice_name command

     #systemd-run --unit=toptest --slice=test top -b

2. To assign a persistent cgroup to a service, edit its unit configuration file. The configuration is preserved after the system reboot, so it can be used to manage services that are started automatically. To configure a unit to be started automatically on system boot, execute the systemctl enable command. Running this command automatically creates a unit file in the /usr/lib/systemd/system/ directory. To make persistent changes to the cgroup, add or modify configuration parameters in its unit file. This default behavior can be changed with the DefaultControllers parameter in the /etc/systemd/system.conf configuration file.

     #systemctl stop name.service

     #systemctl kill name.service --kill-who=PID,... --signal=signal

     #systemctl disable name.service

     #systemctl set-property name parameter=value

Example : Using systemctl set-property
To limit the CPU and memory usage of httpd.service from the command line, type:

     #systemctl set-property httpd.service CPUShares=600 MemoryLimit=500M

To make this a temporary change, add the --runtime option:

     #systemctl set-property --runtime httpd.service CPUShares=600 MemoryLimit=500M

To display the whole cgroup hierarchy on your system, type:

     $systemd-cgls

     #cat proc/PID/cgroup

Note: The libcgroup package use it only when you need to manage controllers not currently supported by systemd, such as net_prio. The net_prio controller is not compiled in the kernel like the rest of the controllers, rather it is a module that has to be loaded before attempting to mount it. To load this module, type as root:

     #modprobe netprio_cgroup

The default /etc/cgconfig.conf file installed with the libcgroup package does not contain any configuration settings, only information that systemd mounts the main resource controllers automatically.

Example: Creating a mount entry

To attach the net_prio controller to the default cgroup tree, add the following text to the /etc/cgconfig.conf configuration file:

     mount {
          net_prio = /sys/fs/cgroup/net_prio;
     }

Then restart the cgconfig service to apply the setting:

     #systemctl restart cgconfig.service

     #lssubsys -am