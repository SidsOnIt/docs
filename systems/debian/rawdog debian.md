### upon root, update.
```bash
apt update & apt upgrade -y
```
### add sudo.
```bash
apt install sudo
```
## Generate an admin password in your password manager, and ensure it's saved, then copy it to the clipboard.
### create admin user.
```
useradd admin
```
### turn admin into sudoer.
```bash
usermod admin -aG sudo
```
## Generate a root password in your password manager, and ensure it's saved, then copy it to the clipboard.
## change root password

```bash
passwd
```