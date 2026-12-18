# Create a system user with no login shell and no home directory
```bash
sudo useradd --system --no-create-home --shell /bin/false myappuser
```

### Name and Open the file
``` bash
sudo nano /etc/systemd/system/myapp.service
```
### Write the systemd config
```ini
# comments address the line below
# if there there is no comment then the setting it is always to be included

# DELETE ALL COMMENTS WHEN DONE prior to save

[Unit]
# name your service
Description=myapp
# if your app depends on networking
After=network.target

[Service]
# "simple" or "oneshot" (daemon/service or task/job)
Type=simple
# service user
User=myappuser
# service user
Group=myappuser

WorkingDirectory=/opt/myapp
# where is the program/execuatable
ExecStart=/opt/myapp/executable.file
# omit the leading "-" if you want the .env to be mandatory, and remove the whole line if you  
EnvironmentFile=-/opt/myapp/.env
# restart "always" or only "on-failure"
Restart=always
# seconds after cold until a restart is trigger
RestartSec=5s
# 4. Explicitly allow writes to directors, space separated, does it need to write anything at all?
ReadWritePaths=/opt/myapp/db

# LOCK THE SYSTEM FROM YOUR APP
ProtectSystem=strict
PrivateTmp=yes
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```
### Reload systemd and enable the service
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapp.service
```
### Check that it's running
```bash
sudo systemctl status myapp.service
```
### Check that it starts on boot with a client
```bash
sudo reboot now
```
### Check that it's running again
```bash
sudo systemctl status myapp.service
```