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


### Setting up Vcenter

1. 
<img width="519" height="109" alt="image" src="https://github.com/user-attachments/assets/2be327af-ea10-4905-bbb3-dc62403883b2" />

2. 
<img width="527" height="358" alt="image" src="https://github.com/user-attachments/assets/03a616c4-4777-4b12-9ec0-24ec0a4a7c0b" />

3. 
<img width="610" height="443" alt="image" src="https://github.com/user-attachments/assets/45ab980a-cc3b-4093-b5dd-adee1d7c6c62" />

4. Visit https://vcenteer.ina.local 

login: administrator@vcenter.ina.local

PW: RR32!

5. Select Administration > Under Single Sign-On, click Configuration

<img width="1160" height="809" alt="image" src="https://github.com/user-attachments/assets/c2d7f740-d357-432b-a16e-6771d1bcf352" />

6. click AD warning

<img width="851" height="523" alt="image" src="https://github.com/user-attachments/assets/4f3c6058-f618-4fed-87a0-3d5d75d81fa4" />

7. administrator@ina.local
<img width="670" height="508" alt="image" src="https://github.com/user-attachments/assets/9fb1487a-ca79-4dab-b557-a88d32cf91e2" />

8. Reset the box

9. Add identity source

<img width="759" height="428" alt="image" src="https://github.com/user-attachments/assets/51cebe86-8ede-4c16-88e4-1dadc0f353a6" />

10. 

<img width="166" height="127" alt="image" src="https://github.com/user-attachments/assets/6f8773dd-1e65-4991-8cef-6d4fcabc4489" />

11. 

<img width="575" height="469" alt="image" src="https://github.com/user-attachments/assets/db09e916-c94a-4df8-bd3f-7433724dae26" />

12. 

<img width="572" height="318" alt="image" src="https://github.com/user-attachments/assets/896b7a94-837f-4137-abe4-66b0d71be5bb" />

13. Set as default, repeat
<img width="706" height="505" alt="image" src="https://github.com/user-attachments/assets/0db2e638-7f01-42c5-89e7-53f6543aaa24" />
<img width="572" height="470" alt="image" src="https://github.com/user-attachments/assets/f2d375cb-d8f6-47ad-b36f-0b9a5a1ac5b9" />


14. It will not let ina-adm in so I am creating a new user to troublshoot.

fricke-adm@ina.local
RoxiRules32

add to the domain admins group

<img width="426" height="371" alt="image" src="https://github.com/user-attachments/assets/bd0303e3-6462-4b16-bf1e-6f679315be65" />
<img width="452" height="252" alt="image" src="https://github.com/user-attachments/assets/9f1fabf9-7f32-4a55-aeb7-d91fbb3b0196" />

15. 
<img width="244" height="68" alt="image" src="https://github.com/user-attachments/assets/f48bb777-18a7-4557-8f7a-67227935a912" />

16. Permissions were not right, so I had to log in as administrator and go in and manually add fricke-adm

<img width="1568" height="674" alt="image" src="https://github.com/user-attachments/assets/1467652c-97ce-43b9-8286-5ec059e2c160" />

<img width="1331" height="367" alt="image" src="https://github.com/user-attachments/assets/d3fccb0c-71c0-401f-851c-cc617764af69" />

<img width="1272" height="793" alt="image" src="https://github.com/user-attachments/assets/536474cc-2b9d-4dca-a1eb-80ccbd978739" />

### Final thoughts

1. I could not get the ntp pool to work but they are only off by a minute and I think 5 minutes is when it starts to matter.

2. my ina-adm would not work so I had to make a new one, now I know it was not added in groups (I think)


### Video Requirements

Deliverable Checklist:

1. Show you're logged in as a domain administrator

Display the vCenter interface

Point out in the top-right corner that you're logged in as fricke-adm@ina.local (or administrator@ina.local)

2. Show the AD connection and identity provider


Administration → Single Sign On → Configuration → Identity Provider tab

Show that ina.local is listed as an Active Directory identity source
Show it's set as default (if applicable)

3. Show Domain Admins in Global Permissions


Administration → Access Control → Global Permissions
Show that ina.local\Domain Admins has Administrator role


