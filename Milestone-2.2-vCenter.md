# Milestone 2.2 - vCenter

### Requirements

The rough steps you will take, document and test include:

- Download the vCenter to your datastore

- Run the installer on xubuntu-wan

- Create a datacenter called 480-yourname

- Add your superX esxi system to your datacenter as a host

### Objective

Install and configure vCenter Server 8.0 on ESXi host and add ESXi to a datacenter.

### Prerequisites

- Domain: ina.local
- DC IP: 10.0.17.4
- ESXi IP: 192.168.3.208
- xubuntu-wan IP: 10.0.17.100
- vCenter DNS record: 10.0.17.3

### Step 1: Verify Prerequisites

1.  Verify DNS Resolution

```bash
nslookup vcenter.ina.local
```
<img width="361" height="127" alt="image" src="https://github.com/user-attachments/assets/84220106-c8f2-4d5f-b2c0-8864706bbafe" />

2. Configure NTP on ESXi: Click Edit NTP Settings > Add NTP server: pool.ntp.org > Save
Then Services > select ntpd > start

<img width="840" height="686" alt="image" src="https://github.com/user-attachments/assets/924dca02-768f-427e-bb27-8eaf896fc878" />

<img width="607" height="661" alt="image" src="https://github.com/user-attachments/assets/724cada6-0d16-4fc4-92af-ae1c83cf2582" />

<img width="611" height="468" alt="image" src="https://github.com/user-attachments/assets/e3b41bc5-ba1c-4796-bbfa-73e1b5d6c246" />

<img width="493" height="244" alt="image" src="https://github.com/user-attachments/assets/10f24233-f1bd-4c65-946f-ddfd1fb0a9d9" />

3. Add your ESXi host to /etc/hosts

<img width="667" height="261" alt="image" src="https://github.com/user-attachments/assets/460835d6-fe66-4205-9af5-9f8875d7ccbe" />

### Step 2: Mount VCSA ISO on xubuntu-wan

1. 
<img width="685" height="501" alt="image" src="https://github.com/user-attachments/assets/47402c0b-8c3e-4f34-a3cc-cba9b8d05521" />

2. Click on your xubuntu-wan VM > Edit > select CD/DVD Drive 1 > change it to Datastore ISO file > Browse > select [datastore2] VMware-VCSA-all-8.0.0-20519528.iso > check Connect > check Connect at power on > Save

<img width="689" height="631" alt="image" src="https://github.com/user-attachments/assets/1dd9fbde-2835-44e7-a661-72c941addfe7" />

3. 
<img width="651" height="523" alt="image" src="https://github.com/user-attachments/assets/a72c4224-2ff5-43ab-a472-6bf89304b924" />

4. Run the installer, in terminal

`cd /media/inag/VMware\ VCSA/vcsa-ui-installer/lin64`

`./installer --no-sandbox`

<img width="1032" height="824" alt="image" src="https://github.com/user-attachments/assets/57e194cd-584a-4b51-98bb-b218a19205a0" />

5. Select install > Deploy > accept

6. 
<img width="1014" height="588" alt="{654157F4-F26C-44D1-8937-8391E5B3B3E7}" src="https://github.com/user-attachments/assets/6d221222-1fe6-4383-9740-99bbd004476c" />

RoxiRules32


7. 
<img width="1007" height="576" alt="{EB0AC78A-6196-4F5C-AB74-AA33A8CAC611}" src="https://github.com/user-attachments/assets/0237160a-2ec4-4b31-a63b-6ce00d671b46" />

RoxiRules32

8. Select Tiny and default > Select datastore 2

<img width="1014" height="652" alt="{270C7B57-4349-4437-9FA8-C2261B1C2B9F}" src="https://github.com/user-attachments/assets/e826c1f5-5dad-4685-bbc4-8d7037ea0f37" />

9. 
<img width="1005" height="743" alt="{D9E4F012-3B5D-4495-B933-5C6423175978}" src="https://github.com/user-attachments/assets/bf64ffed-85b3-4d65-9108-474fc467f41c" />

10.
<img width="700" height="599" alt="{81AF5F4A-E045-4034-8C84-65C21E9B40B1}" src="https://github.com/user-attachments/assets/bbfa1f8b-cfb6-44e0-9bf6-b77080772249" />

11. 
<img width="923" height="226" alt="{CC4CC46C-81C7-4873-A553-7EE651027702}" src="https://github.com/user-attachments/assets/6abbdf3f-a2ca-4fb0-baf6-dbd01d471ea3" />

12. Proceed to Stage 2

13. 
<img width="1013" height="529" alt="{7188993E-B963-40C8-84A2-0665F56133E6}" src="https://github.com/user-attachments/assets/2d326967-299d-40d8-aa4c-cda5d5588852" />

14. Error
<img width="1015" height="507" alt="{8ECF6156-2C7D-4E73-A6BD-D366F1BF677A}" src="https://github.com/user-attachments/assets/f1c60511-dbbf-4191-8293-74663d68efe9" />
<img width="536" height="79" alt="{9601E78D-BE91-4071-8551-BEB53F199B32}" src="https://github.com/user-attachments/assets/9f17cfd2-5628-491c-8f74-4e22edee2483" />


