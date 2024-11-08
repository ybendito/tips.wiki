[GDB cheat sheet](https://darkdust.net/files/GDB%20Cheat%20Sheet.pdf)
* attach: gdb -p $(pidof qemu-system-x86_64)
* info threads
* `thread <id>`
* `memdump: x/8xg <mem>`
* breakpoint:<br>
b procedure -> c -> break <br>
i r a5 (info registers a5) -> si (step instruction)
* vs.QEMU stub: qemu-riscv -s -S ... <br>
riscv-gdb riscv.elf <br>
target extended-remote localhost:1234 <br>

* signal processing (example): <br>
handle SIGUSR1 nostop print pass (to just prevent break on this signal)
* coredump analysis: (especially when the dump is lz4) <br>
`coredumpctl list` <br>
`coredumpctl info <pid>` <br>
`coredumpctl gdb <pid>` <br>
