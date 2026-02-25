# Milestone 6 - Blue Network and vyos Provisioning SP26

## Milestone Overview

This lab we will be starting to branch off from our core environment to develop a new infrastructure for our end users called ‘BlueX’ (where X is your super #)

In order to segment this new environment and its hypothetical users from our existing infrastructure, we’ll segment it with a new virtual switch that we will create by adding the functionality into our 480-utils.

We will also clone a new firewall for our environment and write additional 480 utils functionality to do the following:
Start & stop VMs by name
Set VM network adapter settings

Finally, we will get an initial setup for Ansible with Ansible Ping.


### Script revamp

Before starting the lab I need to update/ replace cloner1. It does not make sense to continue with prompting. I need to split the script into a Module File and a Driver File

