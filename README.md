rennesmetropole.vsphere_template_linux
======================================

This role intend to create vsphere virtual machines templates with linux inside. RedHat and Debian are actually supported.
The partitioning scheme is as follow using paritionless disks for sdb,sdc and sdd:

- sda:
  - sda1: 512MB, mounted on /boot/efi
- sdb: 10GB, mounted on /
- sdc: 15GB, mounted on /var
- sdd: 2GB, swap

Requirements
------------

You will need the ansible collection :

- [community.vmware](https://docs.ansible.com/ansible/latest/collections/community/vmware/index.html)

Example Inventory
-----------------

```ini
[templates_linux:children]
templates_debian
templates_redhat

[templates_debian]
debian12-template   vsphere_template_linux_OS_version=bookworm
debian13-template   vsphere_template_linux_OS_version=trixie

[templates_redhat]
redhat10-template    vsphere_template_linux_OS_version=10
redhat9-template    vsphere_template_linux_OS_version=9
redhat8-template    vsphere_template_linux_OS_version=8
```

Example Playbook
----------------

```yaml
- name: Template creation
  hosts: templates_linux
  gather_facts: false
  become: true
  serial:
  - 1

  vars_files:
  - '{{ inventory_dir }}/../common/user_vars/infra_systeme.yml'

  tasks:
  - name: Import du rôle de creation
    ansible.builtin.import_role:
      name: rennesmetropole.vsphere_template_linux
```

[TODO]

A playbook for provisionning from a created template.

Role Variables
--------------

Many variables can be changed to control how this roles behave.
You must look at the [defaults](defaults/main.yml) file before using it.

It should be self-explanatory. However, here are some extra explanations :

- You must set in your inventory `vsphere_template_linux_OS_version` as it can't guess it alone. It is directly used by debootstrap tools, so naming convention comes by it:

  - Debian: you must use plain text version name: trixie, bookworm.
  - RedHat: you must use major number version : 8, 9, 10.

- Many variables are full content script, copied and executed as is. You shouldn't modify it if you don't really know why you are doing it.
- MAC Address aren't random. It's generated from a seed and it use the inventory_hostname. It can lead to strange behavior when you are reusing the same names.
- It uses cloud-init, systemd-networkd and systemd-resolved. It is bind to version shipped in distribution still maintained (without Debian extra support).
- Some variables are specific to cloud-init, notably a list of users injected for SSH access. Example in [defaults](defaults/main.yml#L60).
- Locales and timezone are defined too, defaults to en_US and UTC. Example in [defaults](defaults/main.yml#L32)
- RedHat comes with SELinux enforced after installation. Set as permissive with `vsphere_template_linux_redhat_selinux_permissive=true`

See [defaults/main.yml](defaults/main.yml)

Contributions
-------------

Feel free to raise an issue, contribute, fork, submit PR. No guarantee that we'll be reactive thought.

License
-------

[LGPLv3](https://www.gnu.org/licenses/lgpl-3.0.html)

Author Information
------------------

- ClementJ35
