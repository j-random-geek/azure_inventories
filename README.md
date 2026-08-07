Azure inventory management for Ansible Automation Platform
==========================================================

Container here, there are two options for managing AAP inventories for Azure, where each inventory
has multiple sources. When using a Service Principal, the authentication needs the following:
  - Client ID
  - Client Secret
  - Tenant ID
  - Subscription ID

Of those four, only the Subscription ID changes across the entire tenant. Based on this, there are
two obvious possible paths to automate inventory. Note that I haven't tested these as I don't have
my very own Azure cloud to play with, so some verification will be necessary.

Both options will require a list of inventories and associated Azure Subscription IDs.

We assume that the inventory source configuration will be identical for all inventory sources in
a single inventory.

Two options are presented here.

Option 1
--------

In the [`option_1`](option_1) directory, this option uses a single credential for each inventory.
This credential is applied to all inventory sources, and the Azure subscription ID is specified
in the inventory plugin's configuration variables.

The inventories (and, optionally, credentials) are in [a vars file](option_1/vars/inventories.yml)
that is read by the playbook. If a credential is not specified in the `azure_credentials` variable,
it must already exist in AAP.


Option 2
--------

In the [`option_2`](option_2) directory, this option creates a new credential for each inventory
source, linking the unique credential to each source and all sources to the specified inventory.

The inventories are specified in [a vars file](option_2/vars/inventories.yml).

