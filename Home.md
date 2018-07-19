## memo
### fs

  * Block size(`BSIZE`): 512B
  * inodestart = 32, ninodes = 200
    * inode info: 0x4000~ (= inodestart * BSIZE)
  * bmapstart: 57, size=1 (= FSSIZE / (BSIZE * 8) + 1)
  * freeblock: 58~


### Process switch

(Investigate how process switching is executed.)

.
