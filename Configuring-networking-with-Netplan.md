use nano to edit the file located at /etc/neplan/00-installer-config.yaml and use the following syntax
```network:
  version: 2
  ethernets:
    <interface>:  (Use 'ip addr show' to check interface name)
      dhcp4: no
      addresses:
        - <ip/netmask>
      routes:
        - to: default
          via: <upstream>
      nameservers:
        addresses:
          - <dns>``
```
after that probably install nmtui because its easier, you might have to go into /etc/NetworkManager/NetworkManager.conf and set managed=true and restart Network Manager