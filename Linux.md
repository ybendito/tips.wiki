# [gdb](https://github.com/ybendito/tips/wiki/gdb)
# [bash](https://github.com/ybendito/tips/wiki/bash)
# Common
## Network sharing
### nfs
* Server: /etc/exports + `sudo exportfs -rav`
* Client: `mount -vvvv <server address>:<path on server> <path on client>`
