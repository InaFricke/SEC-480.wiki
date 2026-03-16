Milestone 6 - Part 2 - Vyos Provisioning with Ansible

# Prep and check

1. I had to change it to a static IP on eth1

```sh
configure
set interfaces ethernet eth1 address 10.0.17.200/24
delete interfaces ethernet eth1 address dhcp
commit
save
```
2. Take a new snapshot Snapshot name: before ansible

Static IP: 10.0.17.200

3. Update the inventory file with the correct IP

<img width="242" height="58" alt="image" src="https://github.com/user-attachments/assets/e243ca5d-835f-4c98-a737-dbbf8ef100db" />

# Create new playbook

### Prep

1. check ssh works

2. Exit and enter the Ansible folder on MGMT

3. Scrape the contents of the file over

`scp vyos@10.0.17.200:/config/config.boot config.boot.j2`

<img width="802" height="96" alt="image" src="https://github.com/user-attachments/assets/2956592d-c22a-46b5-8b10-9b879f559ea5" />

### Playbook

1. add, commit, and push to GitHub (bad password practice, but I understand, so it's fine)

2. In github add variables to the config.bootj2

```sh
{{ wan_ip }} — IP address for eth0 (Blue1-Network)
{{ lan_ip }} — IP address for eth1 (480-internal)
{{ lan }} — the network range for NAT and DNS
{{ gateway }} — default route so traffic can leave
{{ name_server }} — points to your DC for DNS resolution
{{ hostname }} — the firewall's hostname
{{ password_hash }} — the sha512 hashed password, calculated dynamically by the playbook at runtime
```

3. Create the `vars.yml` file. This is where you enter inputs for the variables in the  config.bootj2


4. Create the `vyos-config.yml`


