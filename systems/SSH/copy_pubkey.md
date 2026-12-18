```bash
ssh-copy-id user@ipaddr
```

manual (only if above fails):

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@ipaddr 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'
```