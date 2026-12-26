# 02: Environment Preparation

## Overview

In this phase, we will set up **Rocky Linux on Oracle VirtualBox** to prepare the virtualized environment for our Wazuh SIEM lab.

## Objectives

- Install Oracle VirtualBox.
- Download and configure Rocky Linux.
- Create and configure a Rocky Linux virtual machine.
- Install VirtualBox Guest Additions.
- Configure basic network connectivity.
- Prepare the VM for subsequent Wazuh installation.

## Implementation

### 1. Install VirtualBox

Download Oracle VirtualBox for your operating system:

https://www.virtualbox.org/

### 2. Download Rocky Linux

Download the Rocky Linux ISO image:

https://rockylinux.org/download

### 3. Configure the Virtual Machine

- Create a new virtual machine in VirtualBox.
- Allocate CPU, RAM, and storage resources.
- Attach the Rocky Linux ISO.
- Configure the network adapter.
- Install Rocky Linux.

### 4. Post-Installation Configuration

- Update the system.
- Install VirtualBox Guest Additions.
- Configure SSH access.
- Verify network connectivity.
- Take a clean VM snapshot.

## Implementation Evidence

Check the `screenshots/` folder for screenshots documenting the implementation process.

## Additional Resources

For the complete step-by-step installation process, configuration details, and troubleshooting, refer to my Medium article:

[How to Prepare the Perfect Environment for a Wazuh SIEM Lab](https://medium.com/@MS-Cyberknight/how-to-prepare-the-perfect-environment-for-a-wazuh-siem-lab-9e549ae51c9f)

## Next Phase

Proceed to the Wazuh installation and configuration phase.
