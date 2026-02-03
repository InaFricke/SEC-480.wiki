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

5. 






