For systemd sandboxing to work perfectly you need to respect linux expectations.

/etc/<servicename>/[ .envs and config files ]
/var/lib/<servicename>/[ application data ]

---

STAGE A: Scafford file structure for systemd service

1.) Scaffold a Service in Linux for Systemd
```bash
    sudo adduser --system --group --no-create-home --shell /usr/sbin/nologin <servicename>
```

3.) Generate Configuration Directory and Set Permissions
```bash
    sudo mkdir -p /etc/<servicename>
```

```bash
    sudo chown root:<serviceuser> /etc/<servicename>
```

```bash
    sudo chmod 0750 /etc/<servicename>
```

4.) Generate Data Directory and Set Permissions
```bash
    sudo mkdir -p /var/lib/<servicename>
```

```bash
    sudo chown <serviceuser>:<servicegroup> /var/lib/<servicename>
```

```bash
    sudo chmod 0750 /var/lib/<servicename>
```

---

STAGE B: Prepare files

1.) Ensure your binary is in /usr/local/bin/<servicename>

2.) Ensure the permissions:
```bash
    sudo chown root:root /usr/local/bin/<servicename>
```
3.) Set Permissions
```bash
    sudo chmod 0755 /usr/local/bin/<servicename>
```

STAGE C: Create System-d Service File

STAGE D(FINAL): Reload Systemd
