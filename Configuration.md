Here are some configuration file template for **Kendryte OpenOCD**.

1. J-Link
```
# debug adapter
interface jlink

transport select jtag
adapter_khz 3000

# server port
gdb_port 3333
telnet_port 4444

# add cpu target
set _CHIPNAME riscv

jtag newtap $_CHIPNAME cpu -irlen 5 -expected-id 0x04e4796b

set _TARGETNAME $_CHIPNAME.cpu
target create $_TARGETNAME riscv -chain-position $_TARGETNAME

# command
init
halt
```

**Reference**
>[Config File Guidelines](http://openocd.org/doc/html/Config-File-Guidelines.html)</br>
>[Debug Adapter Configuration](http://openocd.org/doc/html/Debug-Adapter-Configuration.html)