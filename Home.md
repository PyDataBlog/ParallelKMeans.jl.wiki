# Useful links

## Knor

It was found in this stackoverflow question: https://stackoverflow.com/questions/20416944/parallel-k-means-in-r

R package can be found here: https://cran.r-project.org/web/packages/knor/index.html

It is based on this research paper: https://arxiv.org/abs/1606.08905

From abstract

> k-means is one of the most influential and utilized machine learning algorithms. Its computation limits the performance and scalability of many statistical analysis and machine learning tasks. We rethink and optimize k-means in terms of modern NUMA architectures to develop a novel parallelization scheme that delays and minimizes synchronization barriers. The _k-means NUMA Optimized Routine_ `knor` library has (i) in-memory `knori`, (ii) distributed memory `knord`, and (iii) semi-external memory `knors` modules that radically improve the performance of k-means for varying memory and hardware budgets. `knori` boosts performance for single machine datasets by an order of magnitude or more. `knors` improves the scalability of k-means on a memory budget using SSDs. `knors` scales to billions of points on a single machine, using a fraction of the resources that distributed in-memory systems require. `knord` retains `knori`'s performance characteristics, while scaling in-memory through distributed computation in the cloud. `knor` modifies Elkan's triangle inequality pruning algorithm such that we utilize it on billion-point datasets without the significant memory overhead of the original algorithm. We demonstrate `knor` outperforms distributed commercial products like H2O, Turi (formerly Dato, GraphLab) and Spark's MLlib by more than an order of magnitude for datasets of 107 to 109 points. 