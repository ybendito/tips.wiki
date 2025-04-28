# [gdb](https://github.com/ybendito/tips/wiki/gdb)
# [bash](https://github.com/ybendito/tips/wiki/bash)
# Common
## Network sharing

***
### nfs
* Server: install nfs-utils, edit /etc/exports + `sudo exportfs -rav`+ ensure nfs-server.service is running
* Client: `mount -vvvv <server address>:<path on server> <path on client>`
***
### smb
* Server: install samba, start smb.service, `sudo smbpasswd -a <username>`
* Client:<br>
mount -t cifs -o username=user //192.168.1.122/myshare /mnt/share
***
### qemu custom parameters (2 variants)
* `<domain type='kvm' xmlns:qemu='http://libvirt.org/schemas/domain/qemu/1.0'>`
* `<qemu:commandline>`
* `<arg value='-global'/>`
* `<arg value='e1000.mitigation=off'/>`
* `<env name='ID' value='wibble'/> `
* `</qemu:commandline>`<br>
     **OR**
* `<commandline xmlns="http://libvirt.org/schemas/domain/qemu/1.0">`
* `<arg value='-global'/>`
* `<arg value='e1000.mitigation=off'/>`
* `<env name='ID' value='wibble'/> `
* `</commandline>`

***
### virsh hmp commands
* `virsh -c qemu:///system qemu-monitor-command --hmp <domain> '<command> [...]'`
* `v qemu-monitor-command --hmp red 'system_powerdown'`

*** 
### port scan
* for TCP `nmap -sT -p5900-5960 virtlab1009.lab.eng.rdu2.redhat.com`

### SR-IOV configuration
* `echo 2 > /sys/class/net/enp1s0f0/device/sriov_numvfs`
* `ip link set enp1s0f0 vf 0 mac 52:54:00:ac:39:e2`

