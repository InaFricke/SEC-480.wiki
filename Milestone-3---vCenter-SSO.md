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

4. (DIDNT WORK)
<img width="435" height="202" alt="{C674588B-32F6-4981-A3FE-E0D7DDEED848}" src="https://github.com/user-attachments/assets/1b7dcbb4-5f39-4298-b8dd-acdfef125b88" />

```sh
w32tm /config /manualpeerlist:"pool.ntp.org" /syncfromflags:manual /reliable:YES /update
net stop w32time
net start w32time
w32tm /resync
```

5. Through the GUI on Windows

Open Server Manager > Click Tools → Services > Find Windows Time service > Right-click → Stop

<img width="804" height="589" alt="{2D44E7E3-994D-480E-AD17-0438BA96DEFF}" src="https://github.com/user-attachments/assets/1d0c2931-1a3d-4184-809c-cd144dd304e1" />

Then go to Control Panel → Date and Time > Click Internet Time tab > Click Change settings
Enter server: pool.ntp.org

<img width="436" height="263" alt="{4808BE69-D27F-4466-A4CC-3B4DDC8DF08F}" src="https://github.com/user-attachments/assets/8e7fd503-e038-4952-a2b4-ff0f815d0184" />

Restart the windows time service

<img width="451" height="181" alt="{1A986C5B-BEC0-4CD3-A608-5ADAD7A761CB}" src="https://github.com/user-attachments/assets/ecb12551-7649-42da-a5c3-f9ffc287bc47" />


It would not connect to pool.ntp.org so I am moving on. 
