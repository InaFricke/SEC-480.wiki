# Milestone 1   Hypervisor Setup

https://192.168.3.208/ui/#/host/vms/2

| Account | User | Password |
| :---         |     :---:      |          ---: |
| ESXi Host Client   | root    | RoxiRules32   |
| vyos     | vyso       | RoxiBoxi      |
| Xubuntu | ina, inag  | RoxiRules480, RoxiBoxi  |
| AD | deployer  |  RoxiRules32 |
# Topology

<img width="692" height="540" alt="image" src="https://github.com/user-attachments/assets/bf5e94a0-1ab4-401e-83b4-8016b798d68b" />


# ESXi Installation and Configuration Guide

## Overview

This guide covers the installation and configuration of ESXi on physical servers, including network setup and initial VM deployment.

Prepare: Boot to an ESXi8 Installer USB Stick

Create a bootable USB installer using one of the following tools:
- **RUFUS** (download from Microsoft Store)

1. Plug in USB to server 8

### Access the Server Console iKVM
Access your assigned server through the iKVM interface.

2. Open SUPER MICR > Remote control

<img width="1379" height="581" alt="{E60C1DA3-21D4-4915-892F-13415B8CE5DD}" src="https://github.com/user-attachments/assets/77a0d48c-0677-49a2-8320-fd09515140db" />


### Install ESXi
Follow the on-screen prompts to complete the ESXi installation.

3. Power control > Set power reset

 <img width="942" height="684" alt="{80B96EA1-0A4A-4F5D-B245-F510EB1DEA90}" src="https://github.com/user-attachments/assets/4714591b-ad98-47d7-ae2c-cb67b2841a5c" />

4. Spam F11 to enter the boot key on the keyboard

5. Find UEFI > select general udisk or sanddisk (choose usb drive) > Enter esxi installer

6. Accept the ULA press F11

7. Selects the smaller of the 2 drives (If there is an astric the last person did not wipe it. DO NOT SELECT

<img width="684" height="324" alt="{05B7BCEC-E320-4101-8D52-021F17F08432}" src="https://github.com/user-attachments/assets/1eae5144-888f-44ca-824a-b7aeba131e71" />

8. Set root password

Password: RoxiRules32

9. Accept warnings and allow disk repartitioning F11

10. Success, Remove USB, press enter

<img width="487" height="312" alt="{8909799A-818A-456B-AC40-DCE56263CC42}" src="https://github.com/user-attachments/assets/e093f462-0f02-4361-9ab7-db3a1ea21646" />


### Configure the Management Network

<img width="815" height="593" alt="{DE016323-D85D-41D6-BC66-CCB31DE3A82E}" src="https://github.com/user-attachments/assets/4dbc21fa-4205-46f7-9d4f-7a20200db89e" />

1. Press F2 > Enter Password > Network Adapters

<img width="629" height="343" alt="{B92FE661-03B0-465F-A365-5D2C95303D36}" src="https://github.com/user-attachments/assets/5ea26a4a-a534-4dad-b95e-2d34514c5a5b" />



2.  **Use a static IP assignment** based on the host IP provided in the course IP spreadsheet
<img width="617" height="296" alt="{0DDBE5B1-8709-4ADC-955A-D9C5C2A7C634}" src="https://github.com/user-attachments/assets/17caf9d2-f492-4fab-aeed-fe3a13d770f4" />

3. DNS 

<img width="625" height="265" alt="{3C68BABD-010E-4CA8-A475-9F66F95C317D}" src="https://github.com/user-attachments/assets/9e27f337-f764-4012-9d35-95887c3d6c53" />

4. Reset to save and apply changes

### Access the ESXi Web Interface

Navigate to the ESXi web interface using your configured management IP address.

<img width="1274" height="925" alt="{A647340C-C711-4E28-84B4-4337C8FC1AE9}" src="https://github.com/user-attachments/assets/57cf491c-979a-4456-8167-5e97cf83072e" />

### SKIP FOR NOW Remove the IPMI Interface Connection (Optional)
- This step is optional
- There are currently enough interfaces on the course rack switches for everyone to leave the IPMI connection connected if desired

### 7. Configure Secondary Datastores

Check for any secondary datastores available

Storage > new datastore > name: datastore2 > use full disk 

<img width="1263" height="295" alt="{847FCBC5-1F70-4A1A-AE83-6AF825836457}" src="https://github.com/user-attachments/assets/f9ea35b5-ff8a-46ec-acc1-989cedd3b1c0" />

datastore2 > Datastore browser > create directory > name: ISO > X:\ISOs\SP26\SEC480

**<img width="461" height="392" alt="{74F06F41-58A3-4075-9441-9A650CB7C8C7}" src="https://github.com/user-attachments/assets/c6d30eb3-27c7-4d31-ace0-1b538c6ce25f" />**

**cd X:\ISOs\SP26\SEC480**

- vyos-rolling-latest.iso 
- WINDOWS_SERVER_EVAL_x64FRE_en-us_1.iso 
- xubuntu-25.04-desktop-amd64.iso 

<img width="1034" height="516" alt="{27264F7D-9AAE-4732-AFF8-E846A7065472}" src="https://github.com/user-attachments/assets/b6bb196f-2c77-48f9-a16d-15a5e1d18836" />

### 8. Create a Virtual 480-WAN

Reference the ISOs & Networking demo for guidance

1. ESXI Host Client > Networking > Virtual switches > Add standard virtual switch > Remove the part with an x keep defaults 

<img width="801" height="370" alt="{CFF3C96E-EF86-45F2-B258-0476CFA9BDC2}" src="https://github.com/user-attachments/assets/8cb26c58-f5e7-42c4-bf3b-e731d1af50b8" />

2. Add a port group > named 480 internal 

<img width="499" height="308" alt="{FEC00D7F-B8BB-4428-8F88-ED2329B265FD}" src="https://github.com/user-attachments/assets/c55bf765-500b-4c57-abb2-8404c22c7119" />


### Deploy Virtual Systems

Deploy the following virtual machines:

#### 480-fw Your cyber.local gateway system

<img width="673" height="449" alt="{1F10E2D9-9F4C-4DEC-954C-C1E5DA74A43A}" src="https://github.com/user-attachments/assets/7ee2cd24-1016-4df2-bb47-a90501dcba5f" />

<img width="678" height="344" alt="{1C35F6BB-FF0F-4F6E-A4FC-F5EE9F9F36FC}" src="https://github.com/user-attachments/assets/15aa0df4-72ae-469a-a54f-aec964d49c6d" />

<img width="688" height="391" alt="{4C26F943-B1FC-4A4C-BB2A-092B72E7FAC4}" src="https://github.com/user-attachments/assets/6211a1d8-2f0f-403c-9792-2ab6e1632928" />

<img width="647" height="59" alt="{9825D519-4424-43D9-999B-9AF0A35E6DEC}" src="https://github.com/user-attachments/assets/daaa8526-bb94-4289-8a07-7d9376d81cbe" /> (Route to freeman)

CDROM data store iso connect at power on

<img width="700" height="353" alt="{2905D2BD-5053-4AC4-A3E1-7D324C83EE57}" src="https://github.com/user-attachments/assets/c834724e-ca21-4def-89d3-dfeeafda64a3" />

Add a new network adapter.

#### xubuntu-wan: A 480-WAN based virtual machine

Name: 480-MGMT-Ina (xubuntu-wan) WONKY

<img width="947" height="600" alt="{B75587BE-7758-4B81-95B3-549439B73F1F}" src="https://github.com/user-attachments/assets/65905d57-c8ec-4fe8-86af-36f5e88b5c61" />

Select Datastore2 > 1cpu > 20 GB > Network adapter (480 internal) > Disk provisioning (thin provisioned)

<img width="657" height="256" alt="{F326F906-ACBC-430F-91F5-2A26677E98D4}" src="https://github.com/user-attachments/assets/adfc6271-4b32-4856-bd7e-803af748ca9d" />

CD DVD change to datastore iso file data store 2 Isos
xbuntu

<img width="586" height="488" alt="{597D72D9-513D-4E0F-966D-8AFF462F7E93}" src="https://github.com/user-attachments/assets/21d4779b-7157-4038-a688-7403aedd59a1" />
<img width="662" height="433" alt="{97C8783F-4473-4E42-9C84-2A253CFA759D}" src="https://github.com/user-attachments/assets/7ee4a28c-f296-41d0-b8ac-8fbdc45a78c3" />

### Firewall Setup

1. 
<img width="962" height="544" alt="image" src="https://github.com/user-attachments/assets/305bb8c9-8cee-48ba-9adb-167bd1681391" />

2. Power on

user: vyos

passwd: vyos 

3.

```sh

install image

yes

skip defaults

Choose the image

passwd: RoxiBoxi

reboot

```

4. 

```sh
configure

show interfaces

delete interfaces ethernet eth0 hw-id

delete interfaces ethernet eth1 hw-id

commit

save

show interfaces

set service ssh listen-address 0.0.0.0

commit

save

exit

poweroff
```



5. Take a snapshot named baseline

6. Add a new network adapter and change it to 480WAN

7. 
<img width="628" height="153" alt="image" src="https://github.com/user-attachments/assets/89c9fad5-b3eb-46f1-8fc2-df599f9261ab" />

8.

```sh

configure

set interfaces ethernet eth0 address 192.168.3.18/24

set interfaces ethernet eth1 address 10.0.17.2/24

set protocols static route 0.0.0.0/0 next-hop 192.168.3.250

set interfaces ethernet eth0 description ClassGW

set interfaces ethernet eth1 description CyberLab(480-wan)

set system name-server 192.168.4.4

set system name-server 192.168.4.5

set service dns forwarding listen-address 10.0.17.2

set service dns forwarding allow-from 10.0.17.0/24

set service dns forwarding system

set nat source rule 10 source address 10.0.17.0/24

set nat source rule 10 outbound-interface eth0

set nat source rule 10 translation address masquerade

set system host-name 480-fw

commit save

```
 
#### Refrences
	
fw-eth0: 192.168.3.18

room gateway: 192.168.3.250

fw-eth1: 10.0.17.2

cyber dns: 192.168.4.4, 192.168.4.5


9. Reboot then, check interfaces and connectivity

<img width="314" height="325" alt="image" src="https://github.com/user-attachments/assets/082bfcb4-1271-4bc8-a119-3f35479b25f3" />


<img width="597" height="164" alt="image" src="https://github.com/user-attachments/assets/082afd54-ac46-40b0-8b22-551654514225" />


### xubuntu-wan setup 

1. create new vm > set name to Xubuntu-WAN, 7.0 vm, Linux, Ubuntu Linux 64-bit > place in data store 2 > 2 CPU, 3 GB RAM, 30 GB hard disk, Thin provisioned, network adapter VM network, Datastore ISO of Xubuntu we copied over.

2. set it on the VM network to start

<img width="478" height="236" alt="image" src="https://github.com/user-attachments/assets/1c50806a-5fba-4841-bdc0-89b636834544" />

3. Do a basic install, update if available (close installer and restart)

<img width="83" height="96" alt="image" src="https://github.com/user-attachments/assets/58ab9863-f55d-4160-9b4d-872feed50b05" />

4. Naming

computername: inaXU

Username: ina

Password: RoxiRules480

<img width="294" height="292" alt="image" src="https://github.com/user-attachments/assets/5b3c4ebf-decf-43e3-890a-05b4b79983cc" />

5. It would not load so I repeated the whole process on a new VM with 2 CPU. This fixed my issue.

<img width="205" height="151" alt="image" src="https://github.com/user-attachments/assets/6fc02d95-49fe-4f19-8162-05951c57780b" />


6. On xubuntu firefox, visit gmcyber/RangeControl'src/scripts/base-vms/ubuntu-desktop.sh'

<img width="533" height="475" alt="image" src="https://github.com/user-attachments/assets/7c60182f-417b-46b4-b2ec-b8f60976d1df" />

```sh
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/refs/heads/main/src/scripts/base-vms/ubuntu-desktop.sh
bash ubuntu-desktop.sh
shutdown -h now
```

7. Edit settings,remove CD-ROM connection to ISO, and switch to the host device

<img width="616" height="80" alt="image" src="https://github.com/user-attachments/assets/17f4d866-cbb2-43b1-83ed-b564d78bc80f" />

8. Take snapshot

9. Rehost on WAN

<img width="607" height="98" alt="image" src="https://github.com/user-attachments/assets/b513462e-75c6-432b-be13-132c14b2017c" />

10. Create a named user

```sh
sudo adduser inag
sudo usermod -aG sudo inag
```
name: inag
passwd: RoxiBoxi

<img width="553" height="46" alt="image" src="https://github.com/user-attachments/assets/08cb0d23-b4d8-4d6b-8413-2b38aeafbdd6" />

11. I was getting a 192.168 ip from DHCP for some reason. I manually forced a 10.0. I am not sure this is right.

```sh
sudo nmcli connection modify netplan-ens160 ipv4.method manual ipv4.addresses 10.0.17.100/24 ipv4.gateway 10.0.17.2 ipv4.dns 10.0.17.2
sudo nmcli connection down netplan-ens160
sudo nmcli connection up netplan-ens160
sudo ip addr del 192.168.3.60/24 dev ens160
ip addr
```
<img width="595" height="362" alt="image" src="https://github.com/user-attachments/assets/5664eeba-f9aa-44d5-aab6-2e1403dfa941" />

Still did not work, created a whole new connection.

<img width="608" height="555" alt="image" src="https://github.com/user-attachments/assets/e587fb89-1f3e-4ced-94ce-7e1ea683d846" />

Now DNS is not working.

<img width="664" height="291" alt="image" src="https://github.com/user-attachments/assets/ff73501d-4dc3-467d-b048-2c2345807e0c" />

<img width="786" height="410" alt="image" src="https://github.com/user-attachments/assets/d115bb95-07ec-473c-995e-e5d72a4ea2a5" />

RESET both, and it's working for some reason

# Deliverables

# Video Demonstration Requirements

## Test Case Demonstration

Create a video that demonstrates the test case shown in the proof video.

### Required Demonstrations

#### 1. Network Connectivity Test

- From **xubuntu-wan**, run `tracepath` to `champlain.edu`
- Must show **4 hops**

`tracepath -bm 4 champlain.edu`

#### 2. System Information
- Show the named **xubuntu-wan** administrative user
- Verify your IP address is **10.0.17.100**

ip addr
whoami
groups inag
hostname

<img width="781" height="579" alt="image" src="https://github.com/user-attachments/assets/cc26a6db-4259-4422-8369-7edee6bf121c" />


#### 3. Web Connectivity
- Browse to or `curl` **champlain.edu**
