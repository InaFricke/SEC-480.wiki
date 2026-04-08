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

1. Create the inventory file

<img width="358" height="274" alt="{E19210BF-AA30-4213-8FFD-E47A6396F91C}" src="https://github.com/user-attachments/assets/c69cba3e-e5cb-4bba-9974-43563f60ef51" />

2. Create wazuh-install.yaml

<img width="586" height="534" alt="{058BF455-5683-45F3-9265-F248AC64D854}" src="https://github.com/user-attachments/assets/80003212-e769-4f4b-a41a-d431fd83a229" />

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

<img width="1271" height="383" alt="{2E247B8C-1B91-4064-8C88-A4E514D25554}" src="https://github.com/user-attachments/assets/68c91034-e779-4d61-8fe6-c19dafef1e89" />

10. 
<img width="1084" height="597" alt="{0E1D0945-0ACF-4E71-AB9D-316D9CB73726}" src="https://github.com/user-attachments/assets/8e587c7c-30d7-40a6-a28e-794f73fbb927" />


***

# Get credentials

1. On the wazuhh server `sudo tar -xvf /tmp/wazuh-install-files.tar && cat wazuh-install-files/wazuh-passwords.txt`

<img width="887" height="631" alt="{343888E0-5EF0-4FBD-A3EC-7EEEF23177DD}" src="https://github.com/user-attachments/assets/b179aff2-6e13-4ac9-8f1e-561db6c9d465" />

Username: admin

Password: m*NCaeiXqa9agrT82zPw2vxLS7.gwEuF

***

# Agent Install 

1. Check Rocky-3 IP

<img width="794" height="403" alt="{34E5FBF1-7A04-440F-991B-7B78E6DDDD9E}" src="https://github.com/user-attachments/assets/da876c4c-c9f2-4abe-a381-2ee2ee34bcb1" />

2. Update inventory-wazuh.yml

<img width="400" height="359" alt="{12A875C6-38FD-49FE-9C6B-65416EA0FD65}" src="https://github.com/user-attachments/assets/c3391c15-62ad-4a06-b455-5006a0d0f01e" />

3. create wazuh-agent.yml 

<img width="463" height="776" alt="{D5C4210F-12DD-4DFD-8DCB-4F7D1FCAED34}" src="https://github.com/user-attachments/assets/2e7b7f29-6c7e-4559-a542-490d1dc05bd7" />

4. Error
<img width="1257" height="528" alt="{76A24D33-F160-4962-89A7-234AFC89FDEB}" src="https://github.com/user-attachments/assets/5f0af665-52b3-4fa9-81c5-7298616e656c" />

FIX: Set DNS on Rocky-3 to 10.0.17.4

snapshot

<img width="1266" height="445" alt="{E0E29BAD-9416-47A6-87F0-FE8B904F19C0}" src="https://github.com/user-attachments/assets/cd5b8c28-4508-44ea-a944-980e18d6134d" />

<img width="911" height="495" alt="{AA411E7A-54EC-4FD8-827B-217B880CE15D}" src="https://github.com/user-attachments/assets/05ff0497-d4f9-4a70-a7ec-0845313bc9b2" />

# Logging Proof

1. Log in using the identified credentials

<img width="1259" height="937" alt="{00187844-8F13-4A35-84C2-DFEFA7CECC82}" src="https://github.com/user-attachments/assets/1691ae7a-eb26-4901-80ff-c52cbadd337d" />

2. Agent was not connecting so I had to revert the snapshot and update my script to the correct version number

3. Agent can now be seen on Wazuh!
<img width="836" height="779" alt="image" src="https://github.com/user-attachments/assets/941b0bdc-279c-4248-a8cc-ba6a4f002a05" />

4. Events are showing up

<img width="1705" height="725" alt="image" src="https://github.com/user-attachments/assets/74ea057c-afd8-4c4a-9364-027dd060befa" />

