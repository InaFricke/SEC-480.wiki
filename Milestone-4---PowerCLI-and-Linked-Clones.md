# Milestone 4   PowerCLI and Linked Clones

### PowerShell & PowerCLI Installation

#### Ansible Dependencies

```sh
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version
```
<img width="651" height="227" alt="image" src="https://github.com/user-attachments/assets/4a8b67e1-8e90-41fc-8579-e8f1a25efd69" />

```sh
cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

##### PowerCLI Dependencies

logout an in if you've just installed snapd, so that is added to path for current user.

Powershell Snap
```sh
sudo snap install powershell --classic
pwsh

Write-Host $PSVersionTable
```

##### PowerCLI Libraries

```sh
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

##### Connect with vcenter

<img width="453" height="220" alt="image" src="https://github.com/user-attachments/assets/8d7f8fa5-af75-4a0d-8ec6-7305adbfbf79" />

<img width="407" height="160" alt="image" src="https://github.com/user-attachments/assets/371a1221-702d-4a01-8fad-ad773bb4a6a0" />

##### Extracting base snapshots

<img width="814" height="579" alt="image" src="https://github.com/user-attachments/assets/242b82a9-b76c-478b-b92e-f6464bcd6dfa" />

<img width="819" height="45" alt="image" src="https://github.com/user-attachments/assets/077c5314-0940-458f-bf8f-363dd8cd1a06" />

The linked clone is now created.

##### Create base vm from the linked clone (independent versions)

<img width="903" height="25" alt="image" src="https://github.com/user-attachments/assets/74320b14-adbe-4827-a1a4-ebd807c3a15c" />


<img width="442" height="101" alt="image" src="https://github.com/user-attachments/assets/6d7303d8-12ee-4275-ba95-c46a947c0ce3" />


<img width="535" height="106" alt="image" src="https://github.com/user-attachments/assets/8d2947a9-0fc7-46dc-9ba8-720c2eea319a" />

Remove linked clone

<img width="731" height="495" alt="image" src="https://github.com/user-attachments/assets/3291076d-72c2-4be8-9a86-e2d663b7e789" />

### Script Creation

1. New-Item cloner.ps1

2. Invoke-Item cloner.ps1

<img width="569" height="833" alt="image" src="https://github.com/user-attachments/assets/2be28322-36db-4966-8e31-6bf3b23330cc" />

Vyos Base

<img width="838" height="701" alt="image" src="https://github.com/user-attachments/assets/cadafcb4-e37c-4ac8-8888-e4e3b0674b49" />

Xubuntu Base

<img width="843" height="481" alt="image" src="https://github.com/user-attachments/assets/fb18d5da-6f54-4483-9e48-937cc09784db" />

### Org

1. Create PROD and BASEVM folders

<img width="742" height="345" alt="image" src="https://github.com/user-attachments/assets/dd9d551c-928e-4ccc-b64d-fe5c85902aa5" />

<img width="343" height="360" alt="image" src="https://github.com/user-attachments/assets/798cfd15-a93c-4a8c-9494-aee151968bea" />

2. 
<img width="340" height="189" alt="image" src="https://github.com/user-attachments/assets/b97a669a-5a59-4bdb-abc3-3f10b5e920ef" />


### Xubuntu Base

1. upload to the ISO folder

<img width="742" height="507" alt="image" src="https://github.com/user-attachments/assets/bf1a7a42-cc75-4d3e-994b-2b03fdbbd534" />

2. Create a new VM in the Base folder > defaults until 6 > 

<img width="773" height="302" alt="image" src="https://github.com/user-attachments/assets/4b127f87-ebcd-4711-91b9-69896134a8a0" />

<img width="761" height="510" alt="image" src="https://github.com/user-attachments/assets/5b696722-42ca-4005-8b69-fa069aee3fc1" />

<img width="464" height="450" alt="image" src="https://github.com/user-attachments/assets/b6f0edb5-54a9-4f31-ade8-483310babc03" />

<img width="333" height="163" alt="image" src="https://github.com/user-attachments/assets/68caf9ba-37d7-4918-b52d-1a40046ab8ff" />

<img width="1361" height="556" alt="image" src="https://github.com/user-attachments/assets/ab5e1076-9f73-4574-95ca-11a6d7e1ce77" />

3. Power it on

<img width="1361" height="556" alt="image" src="https://github.com/user-attachments/assets/bd1de676-5cac-4df9-8cb0-541dd8b4dfb3" />

4. Create user, RoxiRules32

<img width="1100" height="307" alt="image" src="https://github.com/user-attachments/assets/1cea31e7-a12e-40fe-be50-e16219ba0c10" />

5. Install openssh

<img width="825" height="231" alt="image" src="https://github.com/user-attachments/assets/0f83043f-51a0-40bb-9210-630556955840" />


