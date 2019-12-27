LGA1151插槽

内存和显卡金手指缺失

![](https://pic2.zhimg.com/80/v2-6177fd1f543372c68d0c232ffe415238_hd.jpg)

如果断了的是GND VCORE之类的，

少1-2个没关系，

有些针脚甚至是测试用的，

少太多肯定不行，会供电不足。

（几十W的功率，电压只有几伏，算下来电流是很大的

***

DDR3/4里都有NC脚，

这个是不用接线的

https://link.zhihu.com/?target=https%3A//wenku.baidu.com/view/598a9a0c3c1ec5da50e270de.html

https://link.zhihu.com/?target=https%3A//wenku.baidu.com/view/7d169103ac02de80d4d8d15abe23482fb4da02fe.html

如果只是断了NC，是没问题的

***

https://link.zhihu.com/?target=https%3A//wenku.baidu.com/view/105e4184b84ae45c3a358c30.html

PCIe前几个针脚不能断

但后面的其它通道的定义是可以断掉的，

只不过x4变x1而已。

但我不确定x16变成x15会不会正常工作。