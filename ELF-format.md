### Format 

  * [elf.h](https://github.com/tyfkda/xv6/blob/master/kernel/elf.h)


### Check

```sh
$ readelf -l <elfpath>

Elf file type is EXEC (Executable file)
Entry point 0x60
There are 2 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  LOAD           0x00000000000000c0 0x0000000000000000 0x0000000000000000
                 0x0000000000001871 0x0000000000001b00  RWE    20
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RWE    10

 Section to Segment mapping:
  Segment Sections...
   00     .text .rodata .eh_frame .data .bss
   01
```

### How to load in XV6

  * [exec()](https://github.com/tyfkda/xv6/blob/master/kernel/exec.c#L54)

//
