installing Git is very easy, for systems with apt you use the syntax

```sudo apt-get install git```

for systems with dnf you use 

```sudo dnf install git```

and for windows systems you go to https://git-scm.com/install/windows and download the installer

you use git clone <url> to clone a repository, you can then make changes, when you want to push them, first use 

```git add .```

followed by 

```git commit -m "<comment about what you're adding>"```

and 

```git push```

it will prompt you for a username and a password, you know your username, use your token instead of the password