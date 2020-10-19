
### 1. 格式化EMMC
#### 1.1 确认EMMC已加载
```shell
ls /dev/mmcb*
/dev/mmcblk0      /dev/mmcblk0rpmb
```
#### 1.2 创建分区

```shell
fdisk /dev/mmcblk0

The number of cylinders for this disk is set to 238592.
There is nothing wrong with that, but this is larger than 1024,
and could in certain setups cause problems with:
1) software that runs at boot time (e.g., old versions of LILO)
2) booting and partitioning software from other OSs
   (e.g., DOS FDISK, OS/2 FDISK)

Command (m for help): n (输入n，添加新分区)

Command action
   e   extended
   p   primary partition (1-4)
p (输入p，添加新分区为主分区)
Partition number (1-4): 1 (输入1，添加分区号为1)

First cylinder (1-238592, default 1): (回车，使用默认值）
Using default value 1
Last cylinder or +size or +sizeM or +sizeK (1-238592, default 238592): (回车，使用默认值）
Using default value 238592

Command (m for help): w (输入w，回写分区信息并退出程序）

The partition table has been altered.
Calling ioctl() to re-read partition table
```

#### 1.3 查看块设备

上一步骤完成后会新生成一个mmcblk0p1的块设备，如下

```shell
ls /dev/mmc*
/dev/mmcblk0      /dev/mmcblk0p1    /dev/mmcblk0rpmb
```

### 2.制作ext4文件系统

```shell
mkfs.ext4 /dev/mmcblk0p1
```
### 3.挂载
手动挂载命令，
```shell
mount -t ext4 /dev/mmcblk0p1 /media/card
```
或重启设备，由系统开机自动挂载。

