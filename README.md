# HSV图像二值掩码调试工具

思路：

1. 将传统的[rgb](https://so.csdn.net/so/search?q=rgb&spm=1001.2101.3001.7020)转化为hsv，并定义篮球的颜色的范围

2. 根据颜色范围创建[掩码](https://so.csdn.net/so/search?q=掩码&spm=1001.2101.3001.7020)，即满足颜色变为白色，其余为黑色

3. 查找轮廓

<img src="./README.assets/image-20250805122059047.png" alt="image-20250805122059047" style="zoom: 80%;" />
