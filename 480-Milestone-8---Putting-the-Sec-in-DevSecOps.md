# 480 Milestone 8   Putting the Sec in DevSecOps

***

I spoke with you (Ryan) in class, and you told me it was fine to use the ubuntu box I already created in milestone 7. 

***
AD RoxiBoxi32

### Post-deployment configuration: Prepping the server for Ansible

I will use a previously deployed server. Ubuntu-1 to do this lab (with the permission of Ryan). 

1. Change hostname

`set-hostname wazuhh-server`

<img width="423" height="38" alt="{E93BB1CF-1C5D-49EF-8989-74552320BFFC}" src="https://github.com/user-attachments/assets/c0115d06-4421-44d5-987d-f03f88ff02c1" />

2. set static IP and delete all the extras
<img width="264" height="29" alt="image" src="https://github.com/user-attachments/assets/1b2a8b1b-3fd7-44f6-b0ac-cb63e3ece831" />
<img width="255" height="177" alt="image" src="https://github.com/user-attachments/assets/21883ad7-a470-400c-bbb7-96a8616ad084" />


3. `sudo netplan apply`

<img width="521" height="211" alt="image" src="https://github.com/user-attachments/assets/58050dfc-7fb5-46db-b7a2-189b900af410" />

4. Up the RAM Wazuh wants atleast 4

<img width="712" height="676" alt="image" src="https://github.com/user-attachments/assets/188d240b-d856-490b-afb4-51c1a8e801b4" />

5. Restart box 

***

1. Update the inventory file


2. Create wazuh-install.yaml

3. Test ping

<img width="836" height="216" alt="image" src="https://github.com/user-attachments/assets/999b6f97-2004-4d74-8f3d-2ec2c4fc7414" />

4. Check if I need to add --ask-become-pass

<img width="846" height="148" alt="image" src="https://github.com/user-attachments/assets/7c319355-dd7a-4379-87b3-68a6d439ddbb" />

5. troubleshooting playbook errors, checking the log

<img width="428" height="65" alt="image" src="https://github.com/user-attachments/assets/6081841a-be02-42d1-a7a7-697e5d6c6dbe" />

6. problem full disk 

<img width="383" height="125" alt="image" src="https://github.com/user-attachments/assets/191a067d-1aa8-4cb6-a725-e95d8a734628" />

7. Added a new hard disk because it would not let me increase the original to 40

<img width="515" height="153" alt="image" src="https://github.com/user-attachments/assets/e6ac5068-3a60-4290-a907-fc61914c81e8" />

```sh
sudo pvcreate /dev/sdb
sudo vgextend ubuntu-vg /dev/sdb
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```
8. 

<img width="424" height="119" alt="image" src="https://github.com/user-attachments/assets/743d76b5-0225-4286-b5ee-e8ee444b58fb" />

9. Run `ansible-playbook -i inventory-wazuh.yml wazuh-install.yml`

<img width="1265" height="407" alt="{08839ECC-BE34-43A4-83A3-4D4F6AF7436C}" src="https://github.com/user-attachments/assets/20ac2509-7287-454e-ad6c-eb42e71c6bfa" />

