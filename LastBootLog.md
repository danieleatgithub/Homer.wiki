Fix RTC driver, no hungs. Add ina219 sensor. Here he first valid boot with current buildroot and kernel [[FirstBootLog]]
<pre>
RomBOOT


AT91Bootstrap 3.7-00029-ge79aea3 (lun 11 lug 2016, 20.24.41, CEST)

SD/MMC: Image: Read file zImage to 0x22000000
Cmd: 0x1 Response Time-out
SD: Card Capacity: High or Extended
SD: Specification Version 3.0X
SD/MMC: dt blob: Read file at91-sama5d3_acqua.dtb to 0x21000000
Cmd: 0x1 Response Time-out
SD: Card Capacity: High or Extended
SD: Specification Version 3.0X

Booting zImage ......
zImage magic: 0x16f2818 is found

Using device tree in place at 0x21000000

Starting linux kernel ..., machid: 0xffffffff

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 4.4.16 (daniele@debian64-devel) (gcc version 4.9.4 (Buildroot 2016.11) ) #7 Tue Jun 6 19:03:49 CEST 2017
[    0.000000] CPU: ARMv7 Processor [410fc051] revision 1 (ARMv7), cr=10c53c7d
[    0.000000] CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
[    0.000000] Machine model: Acqua A5 SoM
[    0.000000] Memory policy: Data cache writeback
[    0.000000] CPU: All CPU(s) started in SVC mode.
[    0.000000] Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 65024
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rw rootwait
[    0.000000] PID hash table entries: 1024 (order: 0, 4096 bytes)
[    0.000000] Dentry cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.000000] Inode-cache hash table entries: 16384 (order: 4, 65536 bytes)
[    0.000000] Memory: 245828K/262144K available (5411K kernel code, 370K rwdata, 1852K rodata, 312K init, 5878K bss, 16316K reserved, 0K cma-reserved)
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
[    0.000000]     vmalloc : 0xd0800000 - 0xff800000   ( 752 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xd0000000   ( 256 MB)
[    0.000000]     modules : 0xbf000000 - 0xc0000000   (  16 MB)
[    0.000000]       .text : 0xc0008000 - 0xc071ffec   (7264 kB)
[    0.000000]       .init : 0xc0720000 - 0xc076e000   ( 312 kB)
[    0.000000]       .data : 0xc076e000 - 0xc07ca8b8   ( 371 kB)
[    0.000000]        .bss : 0xc07ca8b8 - 0xc0d88130   (5879 kB)
[    0.000000] NR_IRQS:16 nr_irqs:16 16
[    0.000000] Main crystal frequency not set, using approximate value
[    0.000000] clocksource: pit: mask: 0xfffffff max_cycles: 0xfffffff, max_idle_ns: 14480172490 ns
[    0.000000] sched_clock: 32 bits at 100 Hz, resolution 10000000ns, wraps every 21474836475000000ns
[    0.000000] Console: colour dummy device 80x30
[    0.000000] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
[    0.000000] ... MAX_LOCKDEP_SUBCLASSES:  8
[    0.000000] ... MAX_LOCK_DEPTH:          48
[    0.000000] ... MAX_LOCKDEP_KEYS:        8191
[    0.000000] ... CLASSHASH_SIZE:          4096
[    0.000000] ... MAX_LOCKDEP_ENTRIES:     32768
[    0.000000] ... MAX_LOCKDEP_CHAINS:      65536
[    0.000000] ... CHAINHASH_SIZE:          32768
[    0.000000]  memory used by lock dependency info: 5151 kB
[    0.000000]  per task-struct memory footprint: 1536 bytes
[    0.050000] Calibrating delay loop... 348.97 BogoMIPS (lpj=1744896)
[    0.050000] pid_max: default: 32768 minimum: 301
[    0.050000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.050000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes)
[    0.050000] CPU: Testing write buffer coherency: ok
[    0.050000] Setting up static identity map for 0x20008200 - 0x20008258
[    0.050000] devtmpfs: initialized
[    0.100000] VFP support v0.3: implementor 41 architecture 2 part 30 variant 5 rev 1
[    0.100000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.100000] pinctrl core: initialized pinctrl subsystem
[    0.110000] NET: Registered protocol family 16
[    0.110000] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.120000] AT91: Detected SoC family: sama5d3
[    0.120000] AT91: Detected SoC: sama5d31, revision 2
[    0.150000] No ATAGs?
[    0.160000] gpio-at91 fffff200.gpio: at address d0856200
[    0.160000] gpio-at91 fffff400.gpio: at address d0858400
[    0.160000] gpio-at91 fffff600.gpio: at address d085a600
[    0.170000] gpio-at91 fffff800.gpio: at address d085c800
[    0.170000] gpio-at91 fffffa00.gpio: at address d085ea00
[    0.170000] pinctrl-at91 ahb:apb:pinctrl@fffff200: initialized AT91 pinctrl driver
[    0.180000] clocksource: tcb_clksrc: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 115841380325 ns
[    1.470000] at_hdmac ffffe600.dma-controller: Atmel AHB DMA Controller ( cpy set slave sg-cpy ), 8 channels
[    1.470000] at_hdmac ffffe800.dma-controller: Atmel AHB DMA Controller ( cpy set slave sg-cpy ), 8 channels
[    1.480000] SCSI subsystem initialized
[    1.480000] usbcore: registered new interface driver usbfs
[    1.480000] usbcore: registered new interface driver hub
[    1.480000] usbcore: registered new device driver usb
[    1.480000] at91_i2c f0014000.i2c: using dma0chan0 (tx) and dma0chan1 (rx) for DMA transfers
[    1.490000] at91_i2c f0014000.i2c: AT91 i2c bus driver (hw version: 0x402).
[    1.490000] i2c-gpio[[ t usbse USB Serial suppo [    3.130000] atmel_mci f0000000.mmc: Atmel MCI controller at 0xf0000000 irq 25, 1 slots
[    3.140000] atmel_aes f8038000.aes: version: 0x135
[    3.160000] atmel_aes f8038000.aes: Atmel AES - Using dma1chan0, dma1chan1 for DMA transfers
[    3.170000] atmel_sha f8034000.sha: version: 0x410
[    3.180000] atmel_sha f8034000.sha: using dm[  [    3.  No soundcards found.
[    3.390000] EXT4-fs (mmcblk0p2): couldn't mount as ext3 due to feature inco[    3.430000] EXT4-fs[    3.460000] devtmpfs: mounted
[    3.460000] Freeing unused kernel memory: 312K (c0720000 - c076e000)
INIT: version 2.88 booting
[    3.740000] EXT4-fs (mmcblk0p2): re-mounted. Opts: (null)
INIT: Entering runlevel: 3
[    5.770000] bmp085 0-0077: Successfully initialized bmp085!
[    5.830000] ina2xx 0-0040: power monitor ina219 (Rshunt = 1000 uOhm)
ln: failed to create symbolic link '/var/www/data/data': Operation not permitted
Starting syslog-ng daemon: [    7.060000] random: syslog-ng urandom read with 55 bits of entropy available
OK
Starting irqbalance: OK
Initializing random number generator... done.
Starting system message bus: done
Starting network: Internet Systems Consortium DHCP Client 4.3.5
Copyright 2004-2016 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/

[    9.660000] IPv6: ADDRCONF(NETDEV_UP): eth0: link is not ready
[   10.690000] macb f802c000.ethernet eth0: link up (100/Full)
[   10.690000] IPv6: ADDRCONF(NETDEV_CHANGE): eth0: link becomes ready
Listening on LPF/eth0/fc:c2:3d:0a:c8:a6
Sending on   LPF/eth0/fc:c2:3d:0a:c8:a6
Sending on   Socket/fallback
DHCPDISCOVER on eth0 to 255.255.255.255 port 67 interval 7
DHCPREQUEST on eth0 to 255.255.255.255 port 67
DHCPOFFER from 192.168.1.1
DHCPACK from 192.168.1.1
bound to 192.168.1.200 -- renewal in 9133 seconds.
OK
[   13.990000] random: nonblocking pool is initialized
Starting chrony: OK
Starting lighttpd: OK
ssh-keygen: generating new host keys: RSA [   19.280000] Adjusting tcb_clksrc more than 11% (1765296643 vs -2037524668)
DSA ECDSA ED25519
Starting sshd: OK
Starting homerd: OK
Starting atd: OK

Welcome to Homer
homer login: root
Password:
Last login: Sat Jun 10 09:28:32 on console
[root@homer ~]# uname -a
Linux homer 4.4.16 #7 Tue Jun 6 19:03:49 CEST 2017 armv7l GNU/Linux
[root@homer ~]# cat /etc/homer.version
99.99.1-build2017-06-10-090418
[root@homer ~]#

</pre>
The first valid boot with current buildroot and kernel [[FirstBootLog]]
