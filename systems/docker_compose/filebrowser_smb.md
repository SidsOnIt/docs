```yaml
services:  filebrowser:    image: hurlenko/filebrowser:latest    environment:      - UID=1000      - GID=1000    ports:      - 8080:8080    volumes:      - /mnt/smbshare:/data      - /FileBrowser:/config    restart: unless-stoppednetworks: {}
```