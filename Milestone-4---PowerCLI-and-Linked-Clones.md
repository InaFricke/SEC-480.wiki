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

1. 
<img width="425" height="128" alt="image" src="https://github.com/user-attachments/assets/107be1ac-1718-4bac-b19c-ee3ee1e064e4" />

2. 
<img width="666" height="225" alt="image" src="https://github.com/user-attachments/assets/4880ddd1-29db-41f1-b369-d86f25abb01e" />

<img width="643" height="135" alt="image" src="https://github.com/user-attachments/assets/3f4ad9ea-3a4f-46c1-8312-f0fa59da5bcb" />

<img width="515" height="240" alt="image" src="https://github.com/user-attachments/assets/96ef4904-ad7f-4fa0-a110-2e3629e57791" />

3. 
<img width="454" height="58" alt="image" src="https://github.com/user-attachments/assets/5ec3dbcc-c48a-4049-9e85-5721b8a9ff52" />

