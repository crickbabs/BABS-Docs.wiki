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