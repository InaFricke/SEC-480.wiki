# Milestone 2.1 - AD

Note: Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

## Windows Server

1. check that win server's ISO is on datastore2
<img width="1033" height="504" alt="{53E4D21B-DB1B-4C0C-A267-11F804E4E0E3}" src="https://github.com/user-attachments/assets/854172ab-4501-4143-9763-fb1118ab6388" />

Create a new virtual machine > 

Name: 480-AD, ESXI8.0 > Windows > MS 2019 (64 bit) >

Datastore2 >

2cpu > 4gb RAM, > 90gb HDD, Network adapter on VMNet for now > SELECT THIN PROVISION

Don’t enable Windows based virtualization security

2. Select the CDROM to boot

<img width="827" height="314" alt="{7A1342D2-AAB7-475B-84BA-BFFDD77EF626}" src="https://github.com/user-attachments/assets/db861ba1-4f7b-4364-8d7d-7eb812dec952" />

3. Start install 

<img width="665" height="285" alt="{549D8278-9C90-4B24-BB34-73A6A27C4B83}" src="https://github.com/user-attachments/assets/9a549c39-effe-444f-ab28-20c0b706e981" />

4. Select custom install

5. Run through defaults, Don’t set the admin password yet
On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode

6. Do NOT touch the small open dialogue (‘system preparation tool) for now

<img width="458" height="407" alt="{187009DC-FDE1-4011-8E89-209F343494C1}" src="https://github.com/user-attachments/assets/264b4dc9-396b-4e29-9cc2-3576dac200ab" />

7. Open Powershell, enter ‘sconfig’

Select 5: Change to manual windows updates

<img width="412" height="149" alt="{EE915B1E-0DDB-4280-B4EC-3448452272AF}" src="https://github.com/user-attachments/assets/6cf09576-5d4c-479b-9662-8e58cd9b48a8" />

Select 9: Change timezone to Eastern

<img width="434" height="243" alt="{56EA08E6-1441-4502-A40D-069190F44519}" src="https://github.com/user-attachments/assets/eea9e468-7fc0-47ed-b9b0-bf43ea6b21cd" />

Select 6: Search and Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)

<img width="502" height="177" alt="{2F697961-A408-4FF3-8038-83AA33F99A95}" src="https://github.com/user-attachments/assets/b9c0d709-0864-4673-b56b-18eaed82bfd6" />

8. Restart

## Install VM Tools

1. 480-AD, Actions, GuesOS, VM
 
<img width="1279" height="866" alt="{F96C95B1-7918-4FF2-8496-679ABAC2258C}" src="https://github.com/user-attachments/assets/9627f716-a1c9-4fd6-ae4d-5d9fd820e9a7" />

2. File explorer, DVD drive, Setup 64> Typical Setup type > Restart

3. On Internet Explorer, go to Sysprep script link: https://tinyurl.com/480sysprep 

```sh
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'

Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

Write-Host "Create a deployer user: Enter Password"

$pw = Read-Host -AsSecureString  (RoxiRules32)

New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true

Add-LocalGroupMember -Group Administrators -Member deployer

Write-Host "Pull down unattend.xml and then sysprep the box"

wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml

```
restart

```sh
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml

Write-Host "Set Power to High Performance"

powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```
4. 

<img width="252" height="181" alt="{8D2F7E7B-062D-42BA-A098-7AF7649B4D3C}" src="https://github.com/user-attachments/assets/1edc6594-6e51-406f-99d2-758dc6ab6778" />

5.  shut down and remove the CD/ISO from the VM in VM settings in ESXI

6. Remove the network adapter and add it again to get a 0000 MAC

<img width="765" height="182" alt="{F1B86852-E960-4243-8A8F-2A8814759919}" src="https://github.com/user-attachments/assets/1f0ab4e3-334e-406a-ad79-ebe7b933f84e" />

7. Powered off, take a baseline snapshot

## AD Setup

Administrator: RoxiRules32

1. Log on to set IP and hostname

<img width="396" height="121" alt="{2D806BD0-F82D-4403-B0B8-C6149E4F5235}" src="https://github.com/user-attachments/assets/22e19e06-065b-4248-8fab-cb17807da81c" />

<img width="784" height="203" alt="{2D8B7D46-0229-4A93-A943-1CDE63337C24}" src="https://github.com/user-attachments/assets/0c961038-f8c1-49e3-ae89-e7a830aa11c9" />

<img width="401" height="452" alt="{1FB4E67A-2BCC-48F6-A6FC-AE0EB6421C33}" src="https://github.com/user-attachments/assets/0285ec3e-d00c-41ea-bf80-f120233e9697" />

2. SSH from Xubuntu to dc1

<img width="559" height="275" alt="image" src="https://github.com/user-attachments/assets/acc8408c-056a-4344-81ce-496a440c9030" />

3. Check that you correctly changed the segment to 480-WAN set an ip of 10.0.17.4/24 and a hostname of dc1, and set DNS and Gateway pointing to vyos:10.0.17.2 initially 

### configurations:

1. Install
`Install-WindowsFeature -name AD-Domain-Services -IncludeManagementTools`

2. add (yourname.local) and dns

`Install-ADDSForest -DomainName "ina.local" -InstallDns`

4. Set the SafeAdmin Password and say yes

<img width="777" height="83" alt="image" src="https://github.com/user-attachments/assets/d13a9e79-da2f-48da-8c9a-28d96bd279c6" />

5. Check DNS Installed

`Get-WindowsFeature -Name DNS`

6. Add a reverse lookup zone for the PTR records

`Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"`

7. A records

```sh
# vcenter at 10.0.17.3
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address "10.0.17.3"

# 480-fw at 10.0.17.2
Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "yourname.local" -IPv4Address "10.0.17.2"

# xubuntu-wan at 10.0.17.100
Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "yourname.local" -IPv4Address "10.0.17.100"

```

8. Create PTR entries 

```sh
# vcenter PTR
Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.yourname.local"

# 480-fw PTR
Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.yourname.local"

# xubuntu-wan PTR
Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.yourname.local"

# dc1 PTR (A record already exists from AD installation)
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.yourname.local"
```

Check it worked

```sh
 # Verify all A records
Get-DnsServerResourceRecord -ZoneName "yourname.local" -RRType A

# Verify all PTR records
Get-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa" -RRType PTR
```

<img width="779" height="196" alt="image" src="https://github.com/user-attachments/assets/1d85741c-cd8e-4355-87e0-05d8fce7c9f4" />

<img width="783" height="170" alt="image" src="https://github.com/user-attachments/assets/3393aaeb-ff84-4dee-b0d9-c368d24e0d3b" />

9. enable remote desktop via powershell

```sh
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0

Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
10. install dhcp services

this is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7)

`Install-WindowsFeature -name DHCP -IncludeManagementTools`

<img width="694" height="114" alt="image" src="https://github.com/user-attachments/assets/eef1709e-9335-4cc0-a383-44a2db00ae7c" />

11. Authorize

`Add-DhcpServerInDC -DnsName dc1.yourname.local -IPAddress 10.0.17.4`

12. create a dhcp scope from 10.0.17.101-150 

`Add-DhcpServerv4Scope -Name "480-WAN-Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active`

13. Router should be 10.0.17.2

`Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2`


14. dns server should be 10.0.17.4

`Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4`

15. create a named domain admin (yourname-adm.yourlastname.local) 

```sh
# Create the user account
New-ADUser -Name "ina-adm" -SamAccountName "ina-adm" -UserPrincipalName "ina-adm@ina.local" -AccountPassword (ConvertTo-SecureString "RoxiRules32" -AsPlainText -Force) -Enabled $true

# Add the user to Domain Admins group
Add-ADGroupMember -Identity "Domain Admins" -Members "ina-adm"
```
<img width="787" height="142" alt="image" src="https://github.com/user-attachments/assets/de4c43c9-ef7e-4114-ae1c-f48555057033" />

# Deliverables
# 1. Network Configuration - Shows IP 10.0.17.4/24, gateway 10.0.17.2, hostname dc1
Get-NetIPConfiguration

# 2. Active Directory Domain - Confirms ina.local domain is installed
Get-ADDomain

# 3. DNS Records - Displays all DNS records in ina.local zone
Get-DnsServerResourceRecord -ZoneName "ina.local"

# 4. DHCP Scope - Shows active scope 10.0.17.101-150 with options
Get-DhcpServerv4Scope

# 5. All AD Users - Shows all domain users including ina-adm
Get-ADUser -Filter *

For some reason, it didn't show in the video but it does exist.

<img width="555" height="200" alt="image" src="https://github.com/user-attachments/assets/1efb9c8c-d0ad-4811-91da-e7bbb227b2df" />

# 6. Domain Admin Group - Verifies ina-adm is in Domain Admins
Get-ADPrincipalGroupMembership ina-adm
