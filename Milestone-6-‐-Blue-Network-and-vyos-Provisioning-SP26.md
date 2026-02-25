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

#### 480-driver.ps1
```sh
# Driver script to call utility functions
# Import module

Import-Module ./480-utils.psm1 -Force

# Connect to vCenter only if not connected
Disconnect-VIServer -Server * -Force -Confirm:$false -ErrorAction SilentlyContinue
Connect-VIServer -Server "vcenter.ina.local" -User "fricke-adm" -Password "RoxiRules32" # Prompts for credentials, if not already connected


# Define Clone Parameters (Edit these values as needed)

$CloneType     = "Linked"         # "Linked" or "Full"
$SourceVM      = "vyos base"        # target clone
$SnapshotName  = "baseline"       # Always baseline
$VMHostName    = "192.168.3.208"  # 192.168.3.208
$DatastoreName = "datastore2"     # Always datastore2
$NetworkName   = "480-internal"   # for connectivity 480-internal
$CloneName     = "Test-Clone-01"

# Execute Clone Function

New-VMClone `
    -CloneType $CloneType `
    -SourceVM $SourceVM `
    -SnapshotName $SnapshotName `
    -VMHostName $VMHostName `
    -DatastoreName $DatastoreName `
    -NetworkName $NetworkName `
    -CloneName $CloneName
```

#### 480-utils.psm1

```sh

# Utility functions for cloning VMs: Creates either a Linked or Full clone of a VM and assigns it to a specified network.
function New-VMClone {

    param (
        [string]$CloneType,          # "Linked" or "Full"
        [string]$SourceVM,           # Name of source VM
        [string]$SnapshotName,       # Snapshot to clone from
        [string]$VMHostName,         # Target ESXi host
        [string]$DatastoreName,      # Target datastore
        [string]$NetworkName,        # Network to attach
        [string]$CloneName           # Name of new VM
    )
    
    # Retrieve required objects
    # Get source VM object
    $vm = Get-VM -Name $SourceVM -ErrorAction Stop
    
    # Get snapshot object
    $snapshot = Get-Snapshot -VM $vm -Name $SnapshotName -ErrorAction Stop
    
    # Get host and datastore
    $vmhost = Get-VMHost -Name $VMHostName -ErrorAction Stop
    $ds = Get-Datastore -Name $DatastoreName -ErrorAction Stop
    
    # Prevent duplicate VM names
    if (Get-VM -Name $CloneName -ErrorAction SilentlyContinue) {
        throw "A VM named '$CloneName' already exists."
    }

    # Create Linked Clone

    if ($CloneType -eq "Linked") {

        $newVM = New-VM `
            -Name $CloneName `
            -VM $vm `
            -ReferenceSnapshot $snapshot `
            -VMHost $vmhost `
            -Datastore $ds `
            -LinkedClone
    }

    # Create Full Clone from a temporary linked clone

    elseif ($CloneType -eq "Full") {

        $tempName = "$CloneName-temp"

        # Step 1: Create a temporary linked clone
        $tempVM = New-VM `
            -Name $tempName `
            -VM $vm `
            -ReferenceSnapshot $snapshot `
            -VMHost $vmhost `
            -Datastore $ds `
            -LinkedClone

        # Step 2: Clone from temp to create full clone
        $newVM = New-VM `
            -Name $CloneName `
            -VM $tempVM `
            -VMHost $vmhost `
            -Datastore $ds

        # Step 3: Remove temporary VM
        Remove-VM -VM $tempVM -DeletePermanently -Confirm:$false

        # Step 4: Create baseline snapshot
        New-Snapshot -VM $newVM -Name "baseline" -Description "Initial snapshot"
    }

    # Assign Network

    Get-NetworkAdapter -VM $newVM |
        Set-NetworkAdapter -NetworkName $NetworkName -Confirm:$false

    # Return created VM object
    return $newVM
}

# Export function for use in driver

Export-ModuleMember -Function New-VMClone
```
