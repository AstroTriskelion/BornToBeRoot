# Born2BeRoot Project
*This project has been created as part of the 42 curriculum by jcrespo-.*

## Description
The Born2BeRoot is a project that aims to introduce individuals to the world of virtualization.
Students create their first virtual machine in VirtualBox (or UTM if one can't use VirtualBox) through the usage of specific instructions. Then set up an operating system with the implemention of strict rules.

It was designed to empower individuals in regards to the essential skills of system administration and the fundamental principles of digital security. 
This is achieved by providing an interactive, hands-on learning platform for individuals who want to understand the intricacies of Unix-like operating systems along side thei security.

The main goal is to develop a comprehensive educational experience that enables participants to become proficient in managing and securing systems. Through challenges, this project fosters a deep understanding of root-level access, system configurations and network security.

To achieve the latter students work on concepts such as user permissions, file systems, shell scripting, network security and root privileges. By the end of this work, students gain a solid technical foundation but also develop a problem-solving mindset for identifying and mitigating system vulnerabilities.

## Instructions
In order to lauch the virtual machine, we first must select Oracle VM VirtualBox, then assuming the "Born2BeRoot" virtual machine is present, right click it then clone it so that we can work on a copy from the original. We would then select the Born2BeRoot clone and click start.

Once the machine opens it will ask to unlock the disk with a password which jcrespo- knows. Afterwards, the machine will ask for a username, that being the username of jcrespo- and finally the password of jcrespo- which only he knows.

Other commands that help with the execution of the work, while in the machine are as follows:

- sudo reboot (reboot virtual machine)
- sudo service ufw status (check if the UFW service started)
- sudo ufw status numbered (check UFW active rules)
- sudo service ssh status (check if the SSH service started)
- uname --kernel-version (check the OS)
- getent group sudo user42 (check that the user is within the "sudo" and "user42" group)
- sudo adduser username (create a new user)
- sudo addgroup newgroup (create a new group)
- sudo adduser username newgroup (add newuser to newgroup)
- sudo hostnamectl set-hostname newname (switch hostname to newname, afterwards reboot system so new hostname is displayed)
- lsblk (verify the partitions)
- nano /etc/sudoers.d/sudo_config (check sudo rules)
- cd /var/log/sudo  then  cat sudo_config (check sudo logs)
- sudo ufw allow XXXX (create a new rule for port XXXX, number of choice)
- sudo ufw delete NUMBER_RULE (delete NUMBER_RULE, number of choice based on available ufw numbers)4
- ssh newuser@localhost -p 2222 (connect via SSH with newuser in terminal of computer while machine is active)
- sudo crontab -u root -e (check the crontab of script and allows for modification)
- cd /usr/local/bin  then cat monitoring.sh (check the script)


## Resources
The references used related to this topic are as follows:
- https://github.com/chlimous/42-born2beroot_guide?tab=readme-ov-file#writing-the-cript
- https://www.youtube.com/watch?v=s2eM7L_etzo
- https://www.youtube.com/watch?v=eDZFMu6_PZk
- https://www.youtube.com/watch?v=3Vw0HlJHLTQ

AI was barely used, it's usage was as a tool to find the usage of a system that were hard to comprehend (AppArmor specifically).

## Project description

#### Chosen OS
In this project, the Debian operating system was used due to it being beginner-friendly and having extensive documentation. It's stable and reliable with a large community support.

The main design choices made during the setup are as follows:
#### Partitioning
For partitions, the LVM (Logical Volume Manager) was chosen because it allows for flexible resizing of partitions and a cleaner separation of system components with the filesystem of ext4. It was made with separate logical volumes (/ (root) , /home , /var , /tmp , /srv , /var/log , swap), this improves the security and maintainability and limits the damage if one of the partitions were to fill up.

There are primary partitions (basic type of partitions with a maximum of 4, which are used directly by the OS), which allow better system organization, improved security, easier maintenance/recovery, and prevention of system crashes due to full disks. The secondary partitions (extended partitions) bypass the limit of 4 partitions, but there can only be one of this type per disk, and these can contain logical partitions. Finally, there are logical partitions, a way to divide a single physical storage drive into multiple independent, manageable sections.

#### Security policies
- A password policy was implemented following specific conditions: the password must be at least 10 characters long and contain an uppercase letter, a lowercase letter, and a number. It must not contain more than 3 consecutive identical characters, and the password must not include the name of the user. It has to expire every 30 days, with a minimum number of 2 days allowed before the modification of a password, and the user has to receive a warning message 7 days before the password expires.

- The SSH (Secure Shell), a protocol/program for remote access to servers, is installed. This allows for a secure channel with encrypted data exchange between a client and a server, ensuring confidentiality and integrity.

- The UFW (uncomplicated firewall) is a user-friendly front end for managing iptables. It ensures that only the required ports are opened (SSH in this case) and denies all others by default.

- And AppArmor is also used, it's a Linux security module (LSMs) that enforce mandatory access control (MAC).

#### User management
This machine has a root account, but there is no SSH login associated, and it has limited direct usage. On the other side, there is a normal user who was added to the sudo group (controlled privilege escalation) and other custom groups. The users have sudo configuration associated (password required, limited retry attempts, the logging of sudo commands, and enforced secured path), which makes actions traceable.

#### Services installed
The services installed are SSH (remote administration), UFW (firewall), cron (for scheduled tasks), sudo (privilege management), and a script that runs via cron that shows CPU usage, memory usage, disk usage, CPU usage percentage, last reboot, LVM status, active connections, the number of users, and the number of commands done with sudo.

#### Debian vs Rocky Linux
Debian is aimed more for general purpose, using a cleaner, closer-to-upstream kernel, which aims for simplicity and flexibility (such as servers to desktops).
It's a stable OS with rigorous testing and efficient performance suitable for various types of applications. The different types of branches for its releases (versions) are *Stable* (production), *Testing* (upcoming stable version), and *Unstable* (in development). Debian has a very strong focus on security with frequent updates to maintain integrity. And it's highly customizable for various needs in which individuals can learn the Linux basics.

Rocky is an enterprise Linux distribution, made to be bug-for-bug compatible with Red Hat Enterprise Linux (RHEL). It focuses on being certified software with enterprise-grade stability and compatibility with its vendors. It uses Red Hat–specific kernel patches, meaning they are optimized for enterprise workloads such as large-scale servers and a long uptime.
But all of its software versions are extremely conservative, with major versions remaining unchanged for years; it has a predictable release cycle with regular releases and frequent security updates. On the other side, it's less customizable with a greater focus on stability and closely aligns with enterprise environments.

#### AppArmor vs SELinux
On one side, AppArmor is a Linux security module that enforces mandatory access controls using path-based rules. It uses profiles to define what individual programs can access; this makes it easy to configure. It's used in Ubuntu and other Debian-based distributions; it is recommended to beginners; the profiles are simpler to write and debug with lower overhead and simpler rule processing; and these are ideal for lightweight systems.

On the other side, SELinux (Security-Enhanced Linux) is another Linux kernel security module that enforces mandatory access controls (MAC) to restrict the actions that users and programs can perform. It uses a comprehensive security model based on security labels and a rich policy language. It offers granular control, which is preferred in enterprise and high-security environments with a steep learning curve, requiring detailed policy management.
Compared to AppArmor, it has more complexity and processing due to its labeling system but is optimized for enterprise systems; it has strong isolation in critical environments.

#### UFW vs firewalld
UFW and firewalld are both Linux firewall management tools, but they target different audiences and types of environments. UFW is aimed at beginners; for simple desktops and server firewalls, it defaults to Ubuntu, Debian, Kubuntu, and Linux Mint. It simplifies iptables and nftables with easy-to-read syntax with a rule-based configuration style. Unfortunately, it is less flexible for complex scenarios and has static rules. On the other hand, firewalld is aimed for dynamic environments, servers, and laptops needing different profiles; it defaults to RHEL, CentOS, Fedora, and OpenSUSE. It is used for zone-based (public, home, work) and service-based management and supports runtime changes. It works with modern nftables and iptables, it's dynamic and powerful, and it supports rich rules and zones for different network types, but unfortunately, it has a much more rigorous learning curve than UFW. 

#### VirtualBox vs UTM
First of all, VirtualBox and UTM are virtualization tools; the main difference is in platform focus, performance, and use cases.
VirtualBox is aimed towards Windows, Linux, and Intel macOS. It virtualizes x86/x64 operating systems, making it a strong choice for traditional desktop and server workloads on Intel/AMD hardware.

UTM is aimed towards macOS and iOS and is designed especially for Apple Silicon Macs. It is tightly integrated with macOS and offers a simple and native user experience compared to heavier enterprise tools.

A main key difference is the CPU architecture support. VirtualBox cannot run on Apple Silicon, while UTM fully supports it and can virtualize ARM operating systems (at a fast pace) or emulate x86 systems (at a slower pace).

Performance-wise, VirtualBox performs very well on compatible PC hardware. While UTM delivers near-native performance for ARM guests on Apple Silicon, it is much slower when emulating x86 systems.

Feature-wise, both feature snapshots, but the VirtualBox offers advanced networking, USB passthrough, and enterprise-oriented tooling, while the UTM focuses more on ease of use and experimentation, limited USB passthrough, basic networking, and limited guest tools with fewer advanced options. 