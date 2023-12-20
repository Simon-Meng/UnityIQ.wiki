## 分离轴定理 SAT(Separating Axis Theorem)
[Demo](https://github.com/Simon-Meng/UnityIQ/tree/main/Unity/Assets/%E7%A2%B0%E6%92%9E%E6%A3%80%E6%B5%8B/SAT)

### 定义：
用于判断两个 **凸多边形** 是否相交。<br>
该算法还可用于查找 **最小穿透矢量**。<br>
是一种快速通用算法，无需为每个形状类型对编写碰撞检测代码，从而减少代码和维护。

### 凸性：
如果对于穿过该形状绘制的任何线，<br>
该形状 **仅相交两次**，则该形状被视为 **凸形**。<br>
如果一条线可以穿过该形状并 **交叉两次以上**，则该形状是 **非凸(或凹)** 的。<br>

### 点积：
它可以用来计算一个向量在另一个向量方向上的投影的大小。

### 示例：
在图1中，这两个形状不相交，画一条线来说明这一点。<br>
如果我们选择图1中分隔两个形状的线的垂直线，并将形状投影到该线上，我们可以看到它们的投影没有重叠。<br>
**形状的投影（阴影）不重叠的线称为分离轴。**<br>
图2中的投影不重叠，因此根据SAT，这两个形状不相交。<br>

![图1](https://github.com/Simon-Meng/UnityIQ/assets/57084810/8cacdfdb-e4bc-47b9-a09e-792b10e8d547)
![图2](https://github.com/Simon-Meng/UnityIQ/assets/57084810/bfe24dea-8a68-4dae-882b-4ab78f3f1055)

### 圆形和多边形：
**从多边形上最近的顶点到圆的中心的轴。**<br>
![image](https://github.com/Simon-Meng/UnityIQ/assets/57084810/3c5e94b0-e9a4-4a95-80a6-a2ea41c1a6ef)
![image](https://github.com/Simon-Meng/UnityIQ/assets/57084810/8794e0e5-91dc-494d-8157-aaa88d44a0dd)



