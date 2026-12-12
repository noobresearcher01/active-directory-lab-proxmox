# Active Directory Configuration and installation

[← Back to main README](../README.md) · [Next: Active Directory Tasks →](02-active-directory-tasks.md)

---

This we are going to do this on Proxmox server with one Domain controller (DC01) which is windows server 2019 and Client machine (CLIENT01) which is Windows 10 pro.

First lets start by installing DC01 and configuring it:

Install from [windows server 2019 ISO](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-server-2019)

then upload it on proxmox as following

![Upload ISO on Proxmox](../images/images_dc01_config/01_proxmox.png)

and then you can create a vm by clicking "Create VM" visible on the top

Then now we can name the VM as DC01 and mark "Start at boot" this will make sure our VM starts up once it boots up

Under the OS section check where the ISO image is loacated which we uploaded and then give cores 2, socket 1, Disk storage - 60gb and memory 4096 and choose the network - we will create a new network for the lab so that it doesnt collide with any of our previous projects and the host network.

vmbr1 is the one we are going to create first and then assign that to our DC for the Active Directory Lab

Go to Host then to networks and then create a new one using linux Bridge and name it accordingly

![Create Linux Bridge](../images/images_dc01_config/adlab_new_network_config.png)

Now we can select the network we just created which will be internal:

![Select network in Create VM](../images/images_dc01_config/proxmox_network_bridge.png)

Details of the VM DC01:

![DC01 VM hardware details](../images/images_dc01_config/vm_DC01_config.png)

When we start the vm we will go through some process where we are choosing Windows server Eval 2019 Desktop version and also to make everything smoother download the virtio drivers from [here](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/?C=M;O=D)(virtio.iso)

Now we can go install and it will take some time after that it will ask us to choose the drivers which we need to do. Dont panic when you see nothing as your disk it's normal choose the virtio drivers by clicking Ok and choosing your version of windows server in my case it is 2k19

And at the end we can create an admin password which should be strong and save this somewhere so that you don't forget.

![Administrator login screen](../images/images_dc01_config/initial_login_page_dc01_asking_pass.png)

Server Manager will be opened:

![Server Manager dashboard](../images/images_dc01_config/server_manager_being_opened_initial_boot_dc01.png)

OS installed successfully

After that go to your CD folder where virtio is stored then click on it and install it and then restart after this gets installed completely without this many drivers will be missing and we cant do much stuff.

## Networking and Active Directory Configuration

Now we go to networking and sharing center and there we click change adapter settings then we can find our connected options here it is one and it is Ethernet.

![Network Connections](../images/images_dc01_config/configuring_dc01_network-1.png)

Now just right click Ethernet and then click properties and then click Internet Protocol Version 4 (TCP/IPv4) and go to it's properties by clicking properties below.

![IPv4 properties](../images/images_dc01_config/assigning_ips_dc01_network-2.png)

Now here we are going to give it static IP address which I will be giving:

- IP: 192.168.100.10
- Subnet: 255.255.255.0
- Default Gateway: empty
- DNS: 127.0.0.1

and now click OK.

![Static IP assigned](../images/images_dc01_config/assigned_ips_dc01_network-3.png)

Now lets rename this server as DC01 in the server manager

By going to local server and then clicking on the Computer name and a system property window will pop up there's the change option click that and name the server as "DC01" click OK and then we need to restart to make the changes

![Renaming server to DC01](../images/images_dc01_config/changing_machine_name_to_dc01.png)

After restarting we install the Active Directory Domain Services (AD DS)

First go to add roles and feaures located under manage on top right hand side

![Add Roles and Features](../images/images_dc01_config/initial_add_features_sm_page.png)

select your server usually one so automatically selected and click next and now search Active Directory Domain Services which will show to add features add them and then click next next next and install. If you see you can't tick the box and in brackets it shows not installed then just restart once and it will be fine.

Keep the window upon until installation gets completed

![Confirm installation selections](../images/images_dc01_config/installing_ADDS.png)

This is done, Now lets promote this DC01 server to Domain Controller

Select Promote this server to domain controller on the pop up where the caution mark is shown

![Promote this server to a domain controller](../images/images_dc01_config/promoting_to_dc.png)

Now after clicking that we select Add a new forest to add a new forest and set the root domain name to `corp.local`

![Add a new forest](../images/images_dc01_config/adding_a_new_forest.png)

Now we should create a DSRM pssword and save it on your password manager (if you dont have one you should - suggested is Nordpass paid and bitwarden for opensource) which stands for Directory Services Restore Mode and then click next.

![DSRM password](../images/images_dc01_config/creating_dsrm_pass.png)

Skip additionals keep them default for now and click next next next and install

![Installation progress](../images/images_dc01_config/config_complete_installing_ADDS.png)

Now the server will reboot automatically after the configuration and installation is done.

![Signed out notice](../images/images_dc01_config/signed_out_popup_ADDS_installation_complete.png)

Now once you installed and configured you should take a snapshot of the vms using the snapshot feature on the proxmox - this feature is extremely useful and lets us to get back to the snapshot taken here in this case it's gonna be right after we configured everything and none rules, roles and configs are made yet for the network.

![Proxmox snapshot](../images/images_dc01_config/snapshot_of_the_dc01_vm.png)

**We have successfully created the Domain Controller (DC01)**

We will install Client Machine (CLIENT01)

Here we are using Windows 10 which we can get from the following link: Windows 10

And we are going to use WIndows 10 Pro and when asked for the name for the local machine just give any here I gave `SysLab_user` and it follows the same process as above on proxmox so I am not repeating the installation process

Hardware specs:

![CLIENT01 hardware specs](../images/images_client01_config/client01_hardware_specs.png)

Now after installing lets set network configurations

We need to set DNS as DC01's IP because we will be using DC01 as DNS

So go to Network and Sharing Center and then change adapter settings and go to properties of the adapter and then select Internet Protocol Version 4 (TCP/IPv4)

Here we are going to add the IP address of the Domain controller (DC01) as the DNS server address, we do this because we need the client machine to find the Domain Controller in our case it is DC01 if we don't add DC01 as the domain controller then we can't connect or join the Active Directory or forest

So the IP of DC01 was `192.168.100.10`

we are  changing the IP of the client machine to 192.168.100.20 manually because it should be on the same network as the DC01

![Setting IP and DNS on CLIENT01](../images/images_client01_config/settng_ip_and_dns_client01.png)

Now lets Join CLIENT01 to the Domain

First Lets Rename the machine first to CLIENT01 by going to the about section and once you change the name you need to restart the machine.

![Renaming machine to CLIENT01](../images/images_client01_config/renaming_machine_to_client01.png)

Once it restarts we can Join the Domain:

We can go to the about section again and then go to "Rename this PC (advanced)"

![Rename this PC (advanced)](../images/images_client01_config/joining_the_domain_in_renaming_section.png)

click change and then click Domain and add the domain that we kept which is `corp.local` which was root domain which we kept while configuring DC01

![Joining the domain](../images/images_client01_config/joining_the_domain.png)

If some pop-up errors occur after doing this saying domain doesn't exist then once try restarting the domain controller (DC01)

![Domain join credentials](../images/images_client01_config/logging_in_using_admin_dc01_initially_for_setup.png)

YAYYYYYY

Now we joined the corp.local domain

finally, now we need to restart for the changes to take place and once we restart we can see this

![Login screen after joining the domain](../images/images_client01_config/joined_the_domain_syslabuser_screen.png)

---

[← Back to main README](../README.md) · [Next: Active Directory Tasks →](02-active-directory-tasks.md)
