# Protecting Azure Resources with Resource Locks

## Objective

Apply a read-only lock at resource group scope and a delete lock on an Ubuntu virtual machine in East US, then validate that deletion of the virtual machine is blocked.

## Resources Created

- Virtual machine `vm1`, Standard_B2s, Ubuntu 24.04 LTS, East US
- Virtual network `vnet-eastus-1`, `172.16.0.0/16`, with subnet `snet-eastus-1`, `172.16.0.0/24`
- Network security group `vm1-nsg` with an inbound SSH rule on port 22
- Public IP address `vm1-ip`, Standard SKU, static allocation
- Network interface `vm1338`, private IP address `172.16.0.4`
- Read-only lock `Resource Read` at resource group scope
- Delete lock `vmdel` on virtual machine `vm1`
- Bicep file `iac/main.bicep` defining the resources and locks

## Implementation

### 1. Review the resource group locks

Opened the Locks page for the resource group and confirmed lock `Resource Read` with type Read-only at resource group scope, alongside lock `vmdel` with type Delete scoped to `vm1`.

![Resource group locks](images/01-resource-group-locks.png)

### 2. Review the virtual machine locks

Opened the Locks page for `vm1` and confirmed the `vmdel` Delete lock scoped to the virtual machine.

![Virtual machine locks](images/02-virtual-machine-locks.png)

## Validation

Attempted to delete `vm1` from the Azure Portal. The deletion failed because the locked scopes block the delete operation, and the portal asked for the lock to be removed before trying again.

![Delete blocked by lock](images/03-delete-blocked-by-lock.png)

## Key Learnings

- Read-only locks at resource group scope and lock inheritance
- Delete locks on individual resources
- Defining resource locks in Bicep
- Validating governance controls by attempting a blocked deletion
