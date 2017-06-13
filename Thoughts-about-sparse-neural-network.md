Scalable and Sustainable Deep Learning via Randomized Hashing
这篇文章结合了Adaptive Dropout 和 Randomized Hashing 的思想，将计算的网络复杂度降低到总体的5%，而保持了原模型的精度。能这么做是基于一个观测：**update is always sparse**.  用Hashing来完成Adaptive Dropout（Winner-take-all）的过程。

Dropout：Dropout的提出是为了避免过拟合。通常来说放弃太多节点将会使得效果变得更差，所以常常采用50%的Dropout率。Adaptive Dropout 的提出使得舍弃更多的节点还能保证效率；有一种 Winner-take-All 的思想是选取前k%大的非零节点，这种方法效果也还可以。上面的方法都需要很大的计算量，在速度优化方面 Fast Dropout 提出了一种用伯努利分布近似的想法。这篇文章则是用哈希的方法去近似取前k%大的节点。

上面的部分提供了两个思路：
* 神经网络本来就是一个近似的过程，适当采用随机能提高效率的话也未尝不可。
* 神经网络内部很稀疏，实际上很少的权值就能完成较复杂的工作。

减少网络规模的两种方法：一种是通过低秩（Low-Rank），一种是通过值的稀疏（Sparse）
【待续】