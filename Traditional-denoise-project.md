Welcome to the denoise wiki!
1. Camera Sensor Analysis:
* Target: 对RAW|YUV|RGB|wavelet domain的噪声进行测量，得到相对于灰度或者其他物理量之间的关系，作为自适应降噪的guide。
* Paper:
* Code：
噪声测量相关论文。
2. Camera Pipeline Noise Distribution Analysis:
* Target: 主要观察高通的各节点算法对噪声分布的影响。
* Method: 给定某种形式的噪声,运行仿真，dump某个节点的结果后对噪声进行测量。
* Code: Add noise.
3. H wavelet noise reduction Analysis:
* Target: 研究小波域的降噪方法（细节图和近似图），算法含义。最好能用一种统计的理论解释（极大似然参数估计，贝叶斯参数估计，最小二乘参数估计）。
* Paper:     
*Code:     
4.