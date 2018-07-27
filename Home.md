## memo
### fs

  * Block size(`BSIZE`): 512B
  * inodestart = 32, ninodes = 200
    * inode info: 0x4000~ (= inodestart * BSIZE)
  * bmapstart: 57, size=1 (= FSSIZE / (BSIZE * 8) + 1)
  * freeblock: 58~


### Process switch

  1. Timer interrupt (100ms)
  2. trap.c `trap()`, `case T_IRQ0 + IRQ_TIMER:`
  3. proc.c `yield()`
  4. proc.c `shed()`
  5. swtch.S `swtch`

.
