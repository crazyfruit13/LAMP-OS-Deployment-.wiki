![](https://imgur.com/zclK7Me.png)
# Virtual Machines
Our server will be utilizing virtualized workspaces to run many services and Operating Systems at once. This will allow us to mimic an enterprise set-up with a single physical server.
### PROXMOX
PROXMOX is the operating system that our server will be running to create and manage the virtual machines.
### LAMP
Why LAMP? LAMP is an incredibly versatile web service stack that we can use as the backbone for our OS deployment server alongside other applications that the enterprise may require. 
### Windows Server
Windows Server will still be required to deploy the desktop Operating Systems, but with a powerful Linux backbone, our server is capable of doing much more for the business.
# Client
### Windows Desktops
Throughout our testing, utilizing a variety of computers to check connecting to the server, receiving an operating system image, and other functionality can provide a more thorough test case.

### Hypervisor 
Proxmox (as mentioned above) is like an operating system, which lets a computer host a number of virtual machines while allowing them to have more direct access to the dedicated hardware compared to a virtualization software running on an operating system. Since most corporate environments typically use a hypervisor to run multiple servers on one physical hardware server, using such a system will help mirror a real-life scenario. 

### Software
We have not yet fully determined a comprehensive list of what software programs will be required to create this functionality, so further research of additional tools will be required. 

### Command Line Tools
The Proxmox hypervisor and many of the linux software used in this project will have many granular programs in the command line which can provide more control over desktop graphical programs. 

# Network

### Pfsense
Pfsense will allow us to create a dedicated firewall and network rules for each of our virtual machines.

### VYOS
VYOS is another dedicated firewall operating system with even further advanced configuration options. It will allow for further testing a variety of network variables and environments, while also testing some security aspects too.

