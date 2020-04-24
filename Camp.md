## Storage Utilization
To get an overview of amount of space taken up by project work
```bash
module load babstools
babstools space
```

For the `outputs` directory
```bash
du -d 2 -h /camp/stp/babs/outputs | sort -h
```

## Accessing babs and int nodes

`ssh` key pair must be created to access nodes from a login node. Create the key-pair on a CAMP login node and add it to the authorised keys list. Don't use a password to create the key.

See [X11 section of HPC wiki](https://wiki.thecrick.org/display/HPC/Graphical+Display+-+Visualisation) for more details.

```bash
ssh-keygen
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```