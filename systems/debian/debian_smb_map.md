Create truenas share correctly, create data set, then make user adding sudo permissions and create a home directory, create the share and add permissions recursively, if you don’t add a home directory you won’t be able to change permissions

```
sudo apt-get install cifs-utils
```

```
sudo nano ~/.smbcredentials
```


add the following lines, replace “username" and "password"

```
username=“username”

password=“password”
```

```
sudo chmod 600 ~/.smbcredentials
```

```
cd /mnt
```

```
sudo mkdir smbshare
```

```
cd
```

```
sudo nano /etc/fstab
```


add the following to the end of the fstab

and make sure the IP address at the start

there is a space between the sharename and /mnt/smbshare

```
//192.168.86.95/“ShareName” /mnt/smbshare cifs credentials=/home/sid/.smbcredentials

//192.168.86.95/ShareName /mnt/smbshare cifs credentials=/home/sid/.smbcredentials,uid=1000,gid=1000,file_mode=0777,dir_mode=0777 0 0
```

```
sudo reboot now
```

this is prolly uneeded (likely everything past this)

sudo chown *USER*:USER /mnt/smbshare

sudo chmod -R 777 /mnt/smbshare

(you can just restart, to do it live your can TRY AT YOUR OWN RISK)

mount it

sudo mount -a

check it

df -h | grep /mnt/smbshare

sudo reboot now