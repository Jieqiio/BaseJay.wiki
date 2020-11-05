# JayBox-007 4G及以太网带宽测试

## 工具：

1. JayBox-007 硬件 +工业增强天线，安装好iPerf3

2. 电信eSim卡

3. 本地台式机一台，安装好iPerf3

4. 测试iPerf3服务器：

   | Server Host       | iPerf3 Server                                               | Location    | Port | IP Version |
   | ----------------- | ----------------------------------------------------------- | ----------- | --------------- | ---- |
   | 介器 AWS      | **iperf3.jieqi.ltd** | 宁夏        | 5201 TCP/UDP | IPv4 |
## 基本信息

   1. 介器盒子Jaybox-007 使用高通工业用专用1Gbps网络处理芯片，配合HanRun千兆接口
   2. 台式机为安装为Ubuntu Linux，配有千兆接口
   3. 台式机为iPerf3服务器，JayBox-007为客户端（以下JayBox-007均为iPerf3客户端）
   4. 测试地点：中国杭州人工智能小镇介器（杭州）互联科技有限公司办公室

## 以太网网络性能测试
1. TCP 测试

    ![](images/Ethernet-TCP.png)         
2. UDP 测试

    ![](images/Ethernet-TCP.png)

## 4G 网络性能测试


### 简单描述

本次测试仅适用于介器盒子JayBox-007（配电信eSIM卡），在介器互联办公室内的测试，下面是一些可能会影响JayBox-007网络性能的因素：

- 电信4G在室内和高楼的信号强度

- AWS EC2的实例物理邻近度。位于同一地区的EC2，在地理上相互最为接近，本次的EC2服务器，物理位置在宁夏，介器盒子的物理位置在上海。

- AWS EC2实例的最大传输单位（MTU）

- AWS EC2的实例大小，本例为t2.Nano。

  由于这些因素，不同环境下的性能会有显著的差异，本次测试以iPerf3作为工具进行网络基准测试。

### 基本步骤

- JayBox-007透过电信4G网络，经过BlueJay Tunnel加密通道连接到EC2后进行iPerf3测试
- JayBox-007 透过电信4G公网，直接使用iPerf3进行测试

### 测试过程及结果
#### 公网测试

1. TCP 测试
 
 ![](images/shanghai_TCP.jpeg)         
 
2. UDP 测试

![](images/shanghai_UDP.jpeg)
#### 通过BlueJayTunnel连接测试

| 名称       | IPv4地址     |
| ---------- | ------------ |
| JayBox-007 | 10.100.77.13 |
| AWS EC2    | 10.100.77.1  |

1. TCP 测试

    ![](images/BlueJay_Internal_TCP.png)

2. UDP 测试
    ![](images/BlueJay_Internal_UDP.jpeg)
      
      