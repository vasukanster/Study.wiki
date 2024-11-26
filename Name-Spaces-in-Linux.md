A namespace wraps a global system resource in an abstraction that makes it appear to the processes within the namespace that they have their own isolated instance of the global resource. Changes to the global resource are visible to other processes that are members of the namespace, but are invisible to other processes. One use of namespaces is to implement containers. Nowadays, containers make extensive use of Linux namespaces to be able to group processes and provide resource isolation for them. Some of the most popular and user-friendly container engines at the moment are Docker or Podman. The following table shows the namespace types available on Linux.
>        Namespace Flag            Page                  Isolates
>        Cgroup    CLONE_NEWCGROUP cgroup_namespaces(7)  Cgroup root
>                                                        directory
>        IPC       CLONE_NEWIPC    ipc_namespaces(7)     System V IPC,
>                                                        POSIX message
>                                                        queues
>        Network   CLONE_NEWNET    network_namespaces(7) Network
>                                                        devices,
>                                                        stacks, ports,
>                                                        etc.
>        Mount     CLONE_NEWNS     mount_namespaces(7)   Mount points
>        PID       CLONE_NEWPID    pid_namespaces(7)     Process IDs
>        Time      CLONE_NEWTIME   time_namespaces(7)    Boot and
>                                                        monotonic
>                                                        clocks
>        User      CLONE_NEWUSER   user_namespaces(7)    User and group
>                                                        IDs
>        UTS       CLONE_NEWUTS    uts_namespaces(7)     Hostname and
>                                                        NIS domain
>                                                        name

In order to create a namespace in Linux, we have to use the unshare command to run a process in a new namespace. The /proc/pid/ns/ directory. Each process has a /proc/pid/ns/ subdirectory containing one entry for each namespace that supports being manipulated by setns(2):

           $ ls -l /proc/$$/ns | awk '{print $1, $9, $10, $11}'
           total 0
           lrwxrwxrwx. cgroup -> cgroup:[4026531835]
           lrwxrwxrwx. ipc -> ipc:[4026531839]
           lrwxrwxrwx. mnt -> mnt:[4026531840]
           lrwxrwxrwx. net -> net:[4026531969]
           lrwxrwxrwx. pid -> pid:[4026531836]
           lrwxrwxrwx. pid_for_children -> pid:[4026531834]
           lrwxrwxrwx. time -> time:[4026531834]
           lrwxrwxrwx. time_for_children -> time:[4026531834]
           lrwxrwxrwx. user -> user:[4026531837]
           lrwxrwxrwx. uts -> uts:[4026531838]

In Linux 3.7 and earlier, these files were visible as hard links. Since Linux 3.8, they appear as symbolic links. If two processes are in the same namespace, then the device IDs and inode numbers of their /proc/pid/ns/xxx symbolic links will be the same; an application can check this using the stat.st_dev and stat.st_ino fields returned by stat(2). The content of this symbolic link is a string containing the namespace type and inode number as in the following example:

           $ readlink /proc/$$/ns/uts
           uts:[4026531838]

When a namespace is created, the object is also accounted against ancestor namespaces. More precisely:

          •  Each user namespace has a creator UID.

          •  When a namespace is created, it is accounted against the
             creator UIDs in each of the ancestor user namespaces, and
             the kernel ensures that the corresponding namespace limit
             for the creator UID in the ancestor namespace is not
             exceeded.

          •  The aforementioned point ensures that creating a new user
             namespace cannot be used as a means to escape the limits in
             force in the current user namespace.
			
Containers create an illusion that could make you think that you’re actually running a virtual machine on your host, but this is far from the truth. When you run a virtual machine on your host , you are actually booting a new OS distribution on your machine, with the difference being that this OS will make calls to a middleware provided by the virtualization engine you use (Virtual Box, QEMU, etc).

![image](https://github.com/user-attachments/assets/6e79e35d-a676-4574-a88f-ad6851e9abe9)

On the other hand, a Linux container makes use of Linux namespaces to provide this illusion of running a different operating system. When we create an image based a any known Linux distribution, we are actually mounting its  filesystem, giving us the impression of being on a new operating system. But actually we’re just inside of a new namespace!

![image](https://github.com/user-attachments/assets/269fcc12-a38f-4073-9d4a-60059a2be040)

Important Notes:

1) Namespaces implementation started in about 2002; the last one, true for today, (user namespaces) was completed in February 2013, in kernel 3.18.
2) Each namespace is assigned a unique inode number when it is created. A namespace is terminated when all its processes are terminated and when its inode is not held.
3) Apart from kernel, there were also some user space additions to give userspace support for namesapces, like ip netns add/ip netns del
4) A member named uts_ns (uts_namespace object) was added to it, for IPC namespaces, the same principle as in UTS namespace was held, added a member named ipc_ns (ipc_namespace object) to the nsproxy object.
	static inline struct new_utsname *utsname(void)
	{
	return &current->nsproxy->uts_ns->name;
	}
5) A network namespace is logically another copy of the network stack, with its own routing tables, firewall rules, and network devices. The network namespace is represented by a huge struct net (defined in include/net/net_namespace.h). Struct net includes all network stack ingredients, like:
	– Loopback device.
	– SNMP stats. (netns_mib)
	– All network tables:routing, neighboring, etc.
	– All sockets
	– /procfs and /sysfs entries
6) creating a network namespace makes empty folders in /var/run/netns/ with namespace name. Below are some commands
    - ip netns add myns1
    - ip netns del myns1
	- ip netns list
	- ip netns monitor
	- ip link set eth0 netns myns1
	- ip netns exec myns1 bash
	- ip -all netns exec ip link
7) there can be many userspace daemons which set cgroups sysfs entries (like systemd, libvirt, lxc, docker, and others) to guarantee that one will not override entries written by the other is via cgmanager, which is a userspace daemon based on DBUS messages.


Ref:

1.https://man7.org/linux/man-pages/man7/namespaces.7.html

2.https://theboreddev.com/understanding-linux-namespaces/
