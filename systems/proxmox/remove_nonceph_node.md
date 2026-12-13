1.) Log info a different node on the cluster than the one to be removed
2.) Proxmox shell:

```bash
    pvecm nodes
```

Copy the name(s) of the node(s) to be deleted.

3.) turn off the node to be deleted

4.) wipe the node to be deleted, if it rejoins a network that can talk to your cluster it may try to partially join.

5.) Proxmox shell:

```bash
    pvecm delnode <nodename>
```
6.) Proxmox shell: Ensure the node is missing from output

```bash
    pvecm nodes
```

7.) Ensure the node path is deleted

```bash
    ls /etc/pve/nodes/
```

if the nodes path still exists run:

```bash
   rm -r /etc/pve/nodes/<nodename>
```

8.) Remove the ssh credentials from the authorized keys (node names are at the end of the line)
> (!) Ensure not to alter the lines of good nodes.

```bash
   nano /etc/pve/priv/authorized_keys
```

9.) In Proxmox UI go to Datacenter/HA/Affinity Rules and remove any references to the removed node(s).
If you do not do this and re-add the node later with the same name it will try to failback before the
disk is replicated which will cause a failure loop.

