# Milestone 1   Hypervisor Setup

# ESXi Installation and Configuration Guide

## Overview

This guide covers the installation and configuration of ESXi on physical servers, including network setup and initial VM deployment.

Prepare: Boot to an ESXi8 Installer USB Stick

Create a bootable USB installer using one of the following tools:
- **RUFUS** (download from Microsoft Store)

1. Plug in USB to server 8

### Access the Server Console iKVM
Access your assigned server through the iKVM interface.

2. Open SUPER MICR > Remote control

<img width="1379" height="581" alt="{E60C1DA3-21D4-4915-892F-13415B8CE5DD}" src="https://github.com/user-attachments/assets/77a0d48c-0677-49a2-8320-fd09515140db" />


### Install ESXi
Follow the on-screen prompts to complete the ESXi installation.

3. Power control > Set power reset

 <img width="942" height="684" alt="{80B96EA1-0A4A-4F5D-B245-F510EB1DEA90}" src="https://github.com/user-attachments/assets/4714591b-ad98-47d7-ae2c-cb67b2841a5c" />

4. Spam F11 to enter the boot key on the keyboard

5. Find UEFI > select general udisk or sanddisk (choose usb drive) > Enter esxi installer

6. Accept the ULA press F11

7. Selects the smaller of the 2 drives (If there is an astric the last person did not wipe it. DO NOT SELECT

<img width="684" height="324" alt="{05B7BCEC-E320-4101-8D52-021F17F08432}" src="https://github.com/user-attachments/assets/1eae5144-888f-44ca-824a-b7aeba131e71" />

8. Set root password

Password: RoxiRules32

9. Accept warnings and allow disk repartitioning F11

10. Success, Remove USB, press enter

<img width="487" height="312" alt="{8909799A-818A-456B-AC40-DCE56263CC42}" src="https://github.com/user-attachments/assets/e093f462-0f02-4361-9ab7-db3a1ea21646" />


### Configure the Management Network

<img width="815" height="593" alt="{DE016323-D85D-41D6-BC66-CCB31DE3A82E}" src="https://github.com/user-attachments/assets/4dbc21fa-4205-46f7-9d4f-7a20200db89e" />

1. Press F2 > Enter Password > Network Adapters

<img width="629" height="343" alt="{B92FE661-03B0-465F-A365-5D2C95303D36}" src="https://github.com/user-attachments/assets/5ea26a4a-a534-4dad-b95e-2d34514c5a5b" />



2.  **Use a static IP assignment** based on the host IP provided in the course IP spreadsheet
<img width="617" height="296" alt="{0DDBE5B1-8709-4ADC-955A-D9C5C2A7C634}" src="https://github.com/user-attachments/assets/17caf9d2-f492-4fab-aeed-fe3a13d770f4" />

3. DNS 

<img width="625" height="265" alt="{3C68BABD-010E-4CA8-A475-9F66F95C317D}" src="https://github.com/user-attachments/assets/9e27f337-f764-4012-9d35-95887c3d6c53" />

4. Reset to save and apply changes

### Access the ESXi Web Interface

Navigate to the ESXi web interface using your configured management IP address.

<img width="1274" height="925" alt="{A647340C-C711-4E28-84B4-4337C8FC1AE9}" src="https://github.com/user-attachments/assets/57cf491c-979a-4456-8167-5e97cf83072e" />

### SKIP FOR NOW Remove the IPMI Interface Connection (Optional)
- This step is optional
- There are currently enough interfaces on the course rack switches for everyone to leave the IPMI connection connected if desired

### 7. Configure Secondary Datastores

Check for any secondary datastores available

Storage > new datastore > name: datastore2 > use full disk 

<img width="1263" height="295" alt="{847FCBC5-1F70-4A1A-AE83-6AF825836457}" src="https://github.com/user-attachments/assets/f9ea35b5-ff8a-46ec-acc1-989cedd3b1c0" />

### 8. Create a Virtual 480-WAN
- Reference the ISOs & Networking demo for guidance

### 9. Deploy Virtual Systems
Deploy the following virtual machines:
- **480-fw**: Your cyber.local gateway system
- **xubuntu-wan**: A 480-WAN based virtual machine



















# Deliverables

# Video Demonstration Requirements

## Test Case Demonstration

Create a video that demonstrates the test case shown in the proof video.

### Required Demonstrations

#### 1. Network Connectivity Test
- From **xubuntu-wan**, run `tracepath` to `champlain.edu`
- Must show **4 hops**
- Print out the IP address (refer to switches shown in the video)

#### 2. System Information
- Show the named **xubuntu-wan** administrative user
- Verify your IP address is **10.0.17.100**

#### 3. Web Connectivity
- Browse to or `curl` **champlain.edu**

### Wiki Content Walkthrough

At the end of your video demonstration, capture a structured walkthrough of all the wiki content you generated in support of this milestone.

## Tech Journal Expectations

Expectations and advice for your tech journal can be found in this **document** and include:

### Configuration Documentation
- Detailed configuration and build steps
- Links to any configuration files you need to generate

### Chronological Diary
- Daily log of events
- Document accomplishments by day[Claude is AI and can make mistakes. Please double-check responses.](https://support.anthropic.com/en/articles/8525154-claude-is-providing-incorrect-or-misleading-responses-what-s-going-on)