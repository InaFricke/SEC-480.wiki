# Milestone 5 - 480 Utils

## Install vscode 

1. Install vscode on xubuntu-wan

<img width="1205" height="809" alt="{F0C729A1-67F9-4EE7-9EBC-A92573A5F3B7}" src="https://github.com/user-attachments/assets/2d33eb8d-f6d7-485f-85ff-97d94ebf068a" />

1.5 add Github pull request 

<img width="560" height="287" alt="{3552AD98-CD4D-4571-8E2F-44DD5B53B1E5}" src="https://github.com/user-attachments/assets/df814f59-26b1-4d8a-b504-a6d44d35f327" />

2. Update and install git

`apt-get install git`

<img width="523" height="250" alt="{597793BD-5FC5-4D5C-94E3-AA366E2E3949}" src="https://github.com/user-attachments/assets/3e676cfd-70c2-4abb-8b25-f0ea30e8a8c6" />

3. 
<img width="190" height="76" alt="{45F2FB67-67B0-4371-B186-A55E0CC8472F}" src="https://github.com/user-attachments/assets/46f109b3-992e-4b80-8515-27e32956bb2a" />

## Build a module skeleton 

1. Add functions to your 480Utils.psm1 module that allow you to do the following:

2. Create a linked or full clone

Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.
A linked clone from the "Base" snapshot
The script will be able to gather other parameters either interactively (Read-Host) or via your configuration file.
The esxi server on which this clone is to run
The datastore where the clone should be stored
It makes sense to ask the user the name of the new clone
You should fail gracefully and let the user know if any parameters are in error.