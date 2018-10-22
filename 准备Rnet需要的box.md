# 准备RNet需要的Box

1. 找到PNet训练model里的最后一个checkpoint，将其训练好的参数载入Pnet模型里。

2. 读取Wider数据集,将每张图片地址和图片对应的box放入一个词典

3. 