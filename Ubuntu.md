# Ubuntu

## Initial server setup

Create a new user `adduser seppo`

Root privileges `usermod -aG sudo seppo`

As the **root** user, temporiraly switch to the new user `su - seppo`

Create a new directory called `.ssh` and restrict its permissions with the following commands

`mkdir ~/.ssh`

`chmod 700 ~/.ssh`

Open a file in `.ssh` called `authorized_keys` with a text editor `nano ~/.ssh/authorized_keys`

Insert your public key and hit `CTRL-X` to exit, then `y` to save changes that you made

Now restrict the permissions of the authorized_keys file with this command 

`chmod 600 ~/.ssh/authorized_keys`

Type this command once to return to the root user `exit`

### Disable password authentication

As **root** or **your new sudo user**, open the SSH daemon configuration

`sudo nano /etc/ssh/sshd_config`

```
sshd_config — Disable password authentication

PasswordAuthentication no
```

```
sshd_config — Important defaults

PubkeyAuthentication yes

ChallengeResponseAuthentication no

PermitRootLogin no
```

Exit `CTRL-X`, `Y`, `ENTER`

Reload SSH daemon `sudo systemctl reload sshd`

### Set up timezone

List available timezones `timedatectl list-timezones` `Space` scroll to the next page `b` scroll back a page

Set the desired timezone `sudo timedatectl set-timezone desired_timezone`

Verify `timedatectl`

### Set up a basic firewall

`sudo ufw app list`

```
Output
Available applications:
  OpenSSH
```

`sudo ufw allow OpenSSH`

`sudo ufw enable`

`sudo ufw status`

```
Output
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
OpenSSH (v6)               ALLOW       Anywhere (v6)
```

##### Useful commmands

`sudo ufw status verbose`

Delete rule `sudo ufw status numbered` `sudo ufw delete <number>`

Reset `sudo ufw reset`

Block speficic IP `sudo ufw deny from 15.15.15.51`

SSH `sudo ufw allow 22` `sudo ufw allow ssh`

HTTP `sudo ufw allow 80` `sudo ufw allow http`

HTTPS `sudo ufw allow 443` `sudo ufw allow https`

HTTP & HTTPS `sudo ufw allow proto tcp from any to any port 80,443`

Allow incoming SSH from specific IP or subnet `sudo ufw allow from 15.15.15.0/24  to any port 22`

Allow specific port ranges `sudo ufw allow 6000:6007/tcp`

Block outgoing SMTP Mail `sudo ufw deny out 25`

### CHMOD

| Permission | File | Directory |
| ------------- | ------------- | ----- |
| Read | read a file | list files |
| Write | write a file | create/rename/delete a file |
| Execute | execute a script | execute/read/write file |

|  | User | Group | World |
| ------------- | ------------- | ----- | ------ |
| Read | 4 | 4 | 4 |
| Write | 2 | 2 | 2 |
| Execute | 1 | 1 | 1 |

`chmod 777 example.html` will set the file named example in the current directory to read write and execute for everyone

`chmod  755 *.cgi` will set all the files with the extension cgi in the current directory to read write and execute for the user read and execute for the group and world.

`chmod  777  directory` will set the permissions for all files and sub directories of the directory named directory to read, write and execute for everyone.

#### Summary

`chmod 644` to all files

`chmod 644` to all .htaccess files

`chmod 644` to all robots.txt files

`chmod 711` to all directories

`chmod 755` to all directories with directory listing (.htaccess Options +Indexes)

`chmod 755` to all directories that users can upload files to, (ex: /uploads/)

### Grep

`-i` ignore the case

`-r` searches directories recursively

`-w` word search

`-A` prints specified N lines after the match

`-B` prints specified N lines before the match

`-C` prints specified N lines before AND after the match

`-v` display all lines NOT matching the specified pattern

`-c` display only a count of matching lines

`-n` precedes each line with the relative line number in the file

#### Examples

`grep -A 3 -i -r "mau mau" irclogs/`

`grep -irw "mau" irclogs/`

`grep -ir -n "miu" irclogs/`