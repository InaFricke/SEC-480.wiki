# 9.1 Server Linked Clone & Static IP

## Created linked clone

1. Use 480-utils to create a linked clone of your server 2019 base, drop it on the BLUE-LAN and call it dc-blue1 

I am calling it dc-blue8

<img width="460" height="334" alt="image" src="https://github.com/user-attachments/assets/27c2451e-6cc9-4f52-9f94-e691763d33f0" />

Include the start lab function

<img width="295" height="64" alt="image" src="https://github.com/user-attachments/assets/d2c95282-f528-46ba-ad7a-e7144b40a73e" />

2. 
<img width="859" height="700" alt="{FB070094-F48E-4856-949D-33996E6DF857}" src="https://github.com/user-attachments/assets/65f9887e-235c-41d3-8e21-fd69e18268a3" />


<img width="864" height="674" alt="{EF1C6ECB-B789-4CFD-975B-A2E20361276A}" src="https://github.com/user-attachments/assets/b7929538-3d17-4fe3-b4a0-c9ccc832eb70" />

***

# Static IP

Create a new function in 480-utils that can set a static ip of for windows systems using the Invoke-VMScript powercli function.  
This function, in addition to guest credentials, can call an operating system command like netsh 
Set the blue1-dc's static ip to 10.0.5.5, set the netmask, gateway, and name server appropriately.

Attempt 1

1. Change Administrator Password RR32!, deployer RR32

check ipconfig /all to confirm Ethernet0 

<img width="686" height="487" alt="image" src="https://github.com/user-attachments/assets/88fadd57-96c2-4d6a-a376-200a6934691a" />

2. add to utils

Update the export line and add `Set-WindowsIP`

```sh
# Sets a static IP configuration on a Windows VM using Invoke-VMScript and netsh
function Set-WindowsIP {

    param (
        [string]$VMName,          # Name of the VM
        [string]$IPAddress,       # Static IP address
        [string]$SubnetMask,      # Subnet mask
        [string]$Gateway,         # Default gateway
        [string]$DNS,             # DNS server
        [string]$GuestUser,       # Guest OS username
        [string]$GuestPassword,   # Guest OS password
        [string]$Interface        # Network interface name
    )

    # Build netsh commands to set static IP and DNS
    $script = @"
netsh interface ip set address name="$Interface" static $IPAddress $SubnetMask $Gateway
netsh interface ip set dns servers name="$Interface" static $DNS
"@

    # Execute script inside the guest OS
    Invoke-VMScript `
        -VM $VMName `
        -ScriptText $script `
        -GuestUser $GuestUser `
        -GuestPassword $GuestPassword `
        -ScriptType Bat
}
```

3. add to driver

```sh
$securePass = Read-Host "Enter guest password" -AsSecureString
$cred = New-Object System.Net.NetworkCredential("deployer", $securePass)

Set-WindowsIP `
    -VMName $CloneName `
    -IPAddress "10.0.5.5" `
    -SubnetMask "255.255.255.0" `
    -Gateway "10.0.5.2" `
    -DNS "10.0.5.5" `
    -GuestUser $cred.UserName `
    -GuestPassword $cred.Password `
    -Interface "Ethernet0"
```

4. Run it

<img width="395" height="113" alt="image" src="https://github.com/user-attachments/assets/6b63aba2-a74d-4465-9e6a-cc8d85fa0c04" />


check on dc8

<img width="730" height="454" alt="image" src="https://github.com/user-attachments/assets/946bf99c-e0b4-48f9-8673-2892a056451d" />



# ISSUE DNS not set correctly getting random IPv6 fallback addresses


FIX change this line:

`netsh interface ip set dns servers name="$Interface" static $DNS`

to THIS:

`netsh interface ip set dns name="$Interface" static $DNS`

Run again and check the new DNS:

<img width="575" height="389" alt="image" src="https://github.com/user-attachments/assets/5899e0aa-4bf9-4df2-be0c-73bc0c9798ae" />



