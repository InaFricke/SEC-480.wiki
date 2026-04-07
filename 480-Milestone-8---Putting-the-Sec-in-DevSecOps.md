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

<img width="323" height="149" alt="image" src="https://github.com/user-attachments/assets/38778404-0753-4442-8f5b-b89d61667fb4" />


2. Create wazuh-install.yaml

<img width="576" height="583" alt="image" src="https://github.com/user-attachments/assets/0887e9d2-2dcf-48be-bc1b-7c824d994fe8" />

