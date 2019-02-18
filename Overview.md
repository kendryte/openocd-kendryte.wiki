The **Kendryte OpenOCD** forks from `riscv-openocd`, improved for Kendryte K210.

### Why need **Kendryte OpenOCD**

Because the debug protocol used by our chip is [RISC-V External Debug Support Version 0.11](https://sifive.cdn.prismic.io/sifive%2F645ebcda-d46b-47e4-80fc-29fe673dcc68_riscv-debug-spec-0.11nov12.pdf), and [the official openocd](https://github.com/riscv/riscv-openocd) does not support multi-core debugging for this version. So we made a lot of changes, so that **Kendryte OpenOCD** can be used for debugging kendryte chips as much as possible. This is really difficult, I hope everyone can understand, thanks!

### Compatibility

The **Kendryte OpenOCD** can only be used to debug kendryte chips, not compatible with other chips.