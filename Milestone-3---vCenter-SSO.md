# Milestone 3 - vCenter Cont. (Updates & SSO)

### SSO Integration


1. Navigate to https://10.0.17.3:5480

login: root
PW: RR32!

2. No updates necessary

3. Select time

<img width="1278" height="758" alt="{BB0DB7B6-904E-43C3-9325-2C7CB7429A5B}" src="https://github.com/user-attachments/assets/7ab4842a-01c1-4251-8b03-6241cfcef868" />

Looks correct, I had issues in the previous lab with 

3. Open a terminal

ssh administrator@10.0.17.4

4. 
<img width="435" height="202" alt="{C674588B-32F6-4981-A3FE-E0D7DDEED848}" src="https://github.com/user-attachments/assets/1b7dcbb4-5f39-4298-b8dd-acdfef125b88" />

```sh
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:YES /update
net stop w32time
net start w32time
w32tm /resync
```


<img width="436" height="263" alt="{4808BE69-D27F-4466-A4CC-3B4DDC8DF08F}" src="https://github.com/user-attachments/assets/8e7fd503-e038-4952-a2b4-ff0f815d0184" />

