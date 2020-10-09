# RAM layout

> 2K RAM =

* 192 bytes Firmware zero page ($0000-$00C0) +
* 64 bytes Free zero page space ($00C0-$0100) +
* Firmware RW buffer #1
* 65C02 stack area
* 524 bytes Host communication buffer - Format sector buffer 1 ($0200-$040C)

