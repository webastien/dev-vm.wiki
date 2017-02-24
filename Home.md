# Development virtual machine

## Files organisation
You can find in the root folder:
* *Vagrantfile*, the main Vagrant script which calls the playbook
* *configuration* folder, which contains... the default configuration and eventually your one
* *provisioning* folder, which contains the Ansible playbook and associated tasks, roles, ...
* *downloads* folder, which contains all downloaded files during the installation
* *sites* folder, which contains all generated websites source code

The 2 last folders are created (by default) after the `vagrant up` execution.

## Modify / extend
The *configuration* folder contains 2 sub-folders: *default* and *yours*. The first one holds the default configuration files, templates and starters (all files in *configuration/default/settings* are commented to explain each option).

To override the default configuration, replicate the *default* folder structure (or only files/folders you need) in the *yours* folder.

* All files from *configuration/yours/settings* will be merge with the default configuration.
* All files from *configuration/yours/templates* will replace the default templates.
* All files from *configuration/yours/starters* will replace the default starters, and others YAML files not existing in *configuration/default/starters* will be detected as new starters.