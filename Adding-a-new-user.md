adding a new user is fairly easy

```sudo adduser <username>```

adding them to the administrator group varies by system, with rocky the admin group is called Wheel so you have to do

```sudo usermod -aG wheel <username>```

for ubuntu the group is just called sudo so you do 

```sudo usermod -aG sudo <username>```
