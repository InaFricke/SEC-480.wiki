# 7.1 Create a Rocky 9.1 Base VM

### Create a Rocky Linux Minimal Base VM 

Create a [Rocky Linux](https://rockylinux.org/download) Minimal Base VM (be sure to select minimal on the download page), you should have enough information to make this happen.

Make sure it is thin-provisioned.  

1. Download 

2. Upload to datastore 2

3. create new VM

<img width="945" height="492" alt="{A6BF6AD9-F5E8-49CB-B21D-DC149FA3DB92}" src="https://github.com/user-attachments/assets/21cbd7d1-4a1d-4d30-8e77-e6528ff2f47b" />

4. Put it on datastore 2

5. Configure

<img width="941" height="550" alt="{C9760219-BB4C-459F-9FCB-558DB77F5F12}" src="https://github.com/user-attachments/assets/f30d7fcc-c7dd-408a-9cf9-8b9156fe01ed" />

<img width="687" height="295" alt="{BFA81968-AD21-4C5F-93C6-2D9F3D09AE48}" src="https://github.com/user-attachments/assets/dd6e3cf9-8ae1-493e-80b9-4b759029087b" />

6. Create a normal user and a root user

Username: ina
PW: RB

Username: root
PW: RB

Enable SSH
<img width="754" height="456" alt="{FA33313A-7505-4DA5-8240-7A6669398AC6}" src="https://github.com/user-attachments/assets/7c0c7ed3-b5db-4c9b-be21-e9329f239895" />

6. do installation 

7. login as admin

`curl -O https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh`

8. `sudo yum install wget`

9. `bash rhel-sealer.sh`

10. Login

11. Poweroff

12. Snapshot

# 7.2 DHCP on Blue8fw and a static (or dynamic) route on 480-fw

1. Log in to 480-fw

2. `configure`

3. `set protocols static route 10.0.5.0/24 next-hop 10.0.17.200` commit and save

<img width="666" height="316" alt="{8AA87974-A4AB-4B83-B8C0-8FEEA3716BBD}" src="https://github.com/user-attachments/assets/27a6da4a-56e5-4e84-b0ab-dbfb1dc18d43" />

ISSUE X FIX
```sh
configure
set interfaces ethernet eth0 address 10.0.5.2/24
delete interfaces ethernet eth0 address 10.0.8.1/24
commit
save
```
<img width="293" height="198" alt="image" src="https://github.com/user-attachments/assets/13c207ed-5995-4121-ab53-6359ee61f83f" />

4. `show protocols static route`
***

### PlayBook

1. inventory + vars, playbook vyos-dhcp-config.yml 

<img width="844" height="433" alt="image" src="https://github.com/user-attachments/assets/2562711f-26fd-49b3-9d4d-55584de0d6b5" />

Documentation is up to date

2. Screenshot of DHCP config on Vyos

<img width="479" height="298" alt="image" src="https://github.com/user-attachments/assets/d881a377-8c46-4e54-90a8-9e8a06a4d15b" />


***

### 3 rocky linked clones

1. Confirm base snapshot

2. log in to vcenter
<img width="839" height="112" alt="image" src="https://github.com/user-attachments/assets/ca13ed99-bfc1-4682-a526-6ba7056f20cf" />

3. Added Get-IPs function to the utils file

```sh
function Get-IPs {
    param (
        [string[]]$VMNames
    )
    foreach ($name in $VMNames) {
        Get-IP -VMName $name
    }
}
```
4. update the driver file, comment out unnecessary parts ( vcenter connection, adapters, networks)

<img width="294" height="335" alt="image" src="https://github.com/user-attachments/assets/405fd10e-5ec0-4d2f-ada0-76c107ce08c6" />

5. Import the module `Import-Module ./480-utils.psm1 -Force`

6. run it .\480.driver.ps1

7. 
<img width="360" height="35" alt="image" src="https://github.com/user-attachments/assets/77f2f33b-432b-4560-b814-d6e7d7f0767a" />


# 7.3 Post Provisioning Rocky-1-3 with Ansible

1. check if you have a key `ls ~/.ssh/`

2. make key `ssh-keygen -t rsa -b 4096`

3. create playbook named rocky-provision.yml

4. Create `inventory-ricky.yml` using IPs from get-IP function, double check those are the same as ens34 because the nmcli used interface not variable.

<img width="375" height="96" alt="image" src="https://github.com/user-attachments/assets/58afc1a7-405c-4377-ba9c-db5a04bab33a" />
<img width="462" height="433" alt="image" src="https://github.com/user-attachments/assets/1854161b-1e4c-4b8e-ac26-7b00df34be11" />

5. Run it
<img width="856" height="405" alt="image" src="https://github.com/user-attachments/assets/a5593ab7-eb5b-457b-b7c3-6bc422b49018" />
<img width="713" height="412" alt="image" src="https://github.com/user-attachments/assets/4a0c71f5-5c74-4bc1-99ff-3551b2cbe291" />

6. Ended it early because it could not reconnect and confirm reboot after IPs changed (confirmed they rebooted on the console)

7. Static IPs set
<img width="838" height="135" alt="image" src="https://github.com/user-attachments/assets/be4fb132-4661-4a4f-b3ef-a335db79c838" />

8. SSH


***

Video

1. Get-IPs before (DHCP addresses)
2. The playbook run
3. Get-IPs after (static addresses)
4. SSH into one VM as deployer with no password
5. sudo -i to show passwordless root

# Post Provisioning Ubuntu 1-2 with Ansible

### Cloning of Ubuntu base server

1. Update driver file.

$SourceVM = "ubuntu.base.server"

$CloneName = "ubuntu-1"

<img width="492" height="321" alt="image" src="https://github.com/user-attachments/assets/e16e5001-ac57-4c4b-912b-b81b7f843209" />

2. Repeat with ubuntu-2

3. Get the IP's
<img width="641" height="125" alt="image" src="https://github.com/user-attachments/assets/4f6147a0-4b4f-408f-8d7e-cdbc4741ca37" />

4. login to check IP's

user:rangeuser
PW: RR32

ubuntu 1 - 10.0.5.83

ubuntu 2 - 10.0.5.84

<img width="525" height="176" alt="image" src="https://github.com/user-attachments/assets/ab9e04df-7885-47c1-93e5-3eab80c5870c" />

<img width="569" height="169" alt="image" src="https://github.com/user-attachments/assets/0727b1dc-8d36-49d4-9eb8-36401913b5f0" />

5. Create, 

inventory-ubuntu.yml: defines the two Ubuntu hosts, their DHCP IPs, usernames, and static IPs as variables

ubuntu-provision.yml: the playbook with all the tasks

netplan.j2: the Jinja2 template that generates the static IP network config for each Ubuntu VM

6. Pull from GitHub

7. run in the ansible directory

<img width="1140" height="659" alt="image" src="https://github.com/user-attachments/assets/886d6092-8ef1-4f66-b98d-a2ce363a6027" />

9. Staticaly assigned 

<img width="714" height="124" alt="image" src="https://github.com/user-attachments/assets/69379c12-44ee-4f04-a45c-c4f31a9f4a14" />

10. sudo -i with no password needed

<img width="221" height="53" alt="image" src="https://github.com/user-attachments/assets/5f193530-6b5b-475b-909b-3640a00b85d6" />


***

Video

Before — run Get-IPs showing the DHCP addresses (10.0.5.83 and 10.0.5.84)

Run the playbook — show the successful output

After — run Get-IPs showing the static addresses (10.0.5.30 and 10.0.5.31)

SSH in as deployer to one of the VMs without a password and run sudo -i

Walk through all 3 files — inventory-ubuntu.yml, ubuntu-provision.yml, and netplan.j2

