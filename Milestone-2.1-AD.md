# Milestone 2.1 - AD

Note: Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

## Windows Server

1. check that win server's ISO is on datastore2
<img width="1033" height="504" alt="{53E4D21B-DB1B-4C0C-A267-11F804E4E0E3}" src="https://github.com/user-attachments/assets/854172ab-4501-4143-9763-fb1118ab6388" />

Create a new virtual machine > 

Name: 480-AD, ESXI8.0 > Windows > MS 2019 (64 bit) >

Datastore2 >

2cpu > 4gb RAM, > 90gb HDD, Network adapter on VMNet for now > SELECT THIN PROVISION

Don’t enable Windows based virtualization security

2. Select the CDROM to boot

<img width="827" height="314" alt="{7A1342D2-AAB7-475B-84BA-BFFDD77EF626}" src="https://github.com/user-attachments/assets/db861ba1-4f7b-4364-8d7d-7eb812dec952" />

3. Start install 

<img width="665" height="285" alt="{549D8278-9C90-4B24-BB34-73A6A27C4B83}" src="https://github.com/user-attachments/assets/9a549c39-effe-444f-ab28-20c0b706e981" />

4. Select custom install

5. Run through defaults, Don’t set the admin password yet
On the screen where you are prompted to set an admin password, use CTRL+SHIFT+F3 to enter audit mode

6. Do NOT touch the small open dialogue (‘system preparation tool) for now

<img width="458" height="407" alt="{187009DC-FDE1-4011-8E89-209F343494C1}" src="https://github.com/user-attachments/assets/264b4dc9-396b-4e29-9cc2-3576dac200ab" />

7. Open Powershell, enter ‘sconfig’

Select 5: Change to manual windows updates

<img width="412" height="149" alt="{EE915B1E-0DDB-4280-B4EC-3448452272AF}" src="https://github.com/user-attachments/assets/6cf09576-5d4c-479b-9662-8e58cd9b48a8" />

Select 9: Change timezone to Eastern

<img width="434" height="243" alt="{56EA08E6-1441-4502-A40D-069190F44519}" src="https://github.com/user-attachments/assets/eea9e468-7fc0-47ed-b9b0-bf43ea6b21cd" />

Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)

<img width="502" height="177" alt="{2F697961-A408-4FF3-8038-83AA33F99A95}" src="https://github.com/user-attachments/assets/b9c0d709-0864-4673-b56b-18eaed82bfd6" />

