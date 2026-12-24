# Manual setup

The goal is to have as little manual setup as required but as we're working with raspberry pis or other physical hardware there will always be some level of manual overhead.

For us we only have 3 manual steps.

## Flashing SD card

There is a great guide [here](https://www.raspberrypi.com/documentation/computers/getting-started.html) for flashing your SD card and installing the correct OS.

## Connecting to the internet

After you have flashed your SD card you will boot up your system and ensure you have a connection to the local internet.

## Setup ansible config

You will need to add the `ANSIBLE_CONFIG` environment variable to you default shell and point it to the `./ansible/ansible.cfg`. This will allow the playbook to pick up hosts and variables other default options.


## Create private key

In order for us to connect securely to our hosts without user:password we need to create a private key

```bash
ssh-keygen -t ed25519 -C "ansible-control-node" -f ~/.ssh/ansible_key
```

Once this is created ensure the new host is listed in the `homelab` group in `ansible/inventory/hosts.yaml`. The `distribute_ssh_keys.yaml` playbook creates the `ansible` user on every host in that group, adds the public key and grants it passwordless sudo.

When running this playbook you will be asked to enter the password at runtime. This is ideal for this initial one time setup.

```bash
ansible-playbook ./ansible/playbooks/distribute_ssh_keys.yaml -u pi --ask-pass -K
```

### Wifi Ip range

As we're using MetalLB we need to set boundaries for our local internet in the route settings. We have updated the end IP to 192.168.18.200

![alt text](images/route-settings.png)