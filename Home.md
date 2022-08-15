https://mp.weixin.qq.com/s?__biz=MzIxOTczOTM4NA==&mid=2247551790&idx=3&sn=06c2af0873516037d311df75cea252b1&chksm=97d4eeb9a0a367af97e268591ad9b0ab6ff319863cc1bddac94c9a125f023a1f0fe95807c98f&mpshare=1&scene=1&srcid=0801Ga02pOw67vUGHmFwftA6&sharer_sharetime=1659334118604&sharer_shareid=27659cfc69b2d1e23cce8713b78021ba&version=4.0.8.6027&platform=win#rd

摘要
全景部件分割（PPS）旨在统一全景分割和部件分割。先前的工作主要使用不同的方法来单独处理thing、stuff和part，并未进行任何的计算共享和任务关联。因此本文搭建了一个统一的框架，即Panoptic-PartFormer来实现上述工作。本文在 Cityscapes PPS 和 Pascal Context PPS数据集上取得了最先进的结果，同时减少了70%的计算量和50%的参数量。相比于以往方法，在 Pascal Context PPS 数据集上，ResNet50主干下取得3.4%的提升，使用 Swin Transformer后，获得了10%的性能提升。

贡献
本文的贡献主要有以下几点：

1、Panopic-PartFormer为全景部件分割提供一个新颖、简单且有效的基线算法，据本文所知，这是该任务的第一个统一的端到端模型；

2、本文提出一个新的解耦的解码器和一个联合查询更新和推理框架，用于thing、stuff和part的联合特征学习，此外，提出了一个新的损失函数来监督整个模型；

3、大量的实验和分析表明了Panopic-PartFormer的有效性和泛化性。本文通过联合训练显著改善部件分割的性能。在Pascal Context PPS 数据集上，使用ResNet101的PartPQ增益约6-7%，使用swin Transformer  的 PartPQ 增益约为 10%，在Cityscapes PPS数据集上获得了1-2的PartPQ增益，并在Mapillary 和 BDD数据集上表现出更好的泛化能力。