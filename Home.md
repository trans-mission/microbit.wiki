
### Dev log

**2017.07.02**

+ sourced bela hardware + bbb
+ following [getting started guide](https://github.com/BelaPlatform/Bela/wiki/Getting-started-with-Bela)
+ downloaded bela image, latest [v0.2.0b_stable](https://github.com/BelaPlatform/bela-image/releases/tag/v0.2.0b_stable)
+ on linux ubuntu 14.04 lts sys, formatted 16G SD card using [BBB instructions](https://github.com/linneman/planck/wiki/How-to-create-a-Boot-SD-Card-for-the-BeagleBone-black). 
 + added labels to partition names "boot" and "root" in the format command:
  ```
  mkfs.vfat -n "boot" /dev/<PARTITION_1>
  mkfs.ext4 -L "root" /dev/<PARTITION_2>
  ```

