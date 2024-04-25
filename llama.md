llama1->llama2
1. 数据量token 1T->2T
2. 上下文长度 2048->4096
3. 引入了分组查询注意力机制GQA

llama2->llama3
1. 数据量token 2T—>15T
2. 上下文长度4096->8K 
3. 新的tokenizer和词表128k


llama在原始的transformer结构上的改动如下：
1. 采用RMSNorm作为layernorm方法，rmsnorm即在原本的考虑均值，标准差的基础上，去掉均值，只考虑标准差的方法，即只考虑rescale
2.
