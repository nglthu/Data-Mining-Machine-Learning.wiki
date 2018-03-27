[Previous](https://github.com/nglthu/DataMiningMachineLearning)
# The law of large numbers:
## Definition:
It is about the mean of the sampling distribution. If the sample size is larger, the mean of sampling distribution becomes more and forwarding more to the expectation (Yakir, 2011, Chapter 7, p.125).
For example: uniform distribution of runif(N,2,4) in which N is 10, 100, 1000 respectively
## Test
The mean:

> > mean(uniform.10)
> [1] 2.999501

> > mean(uniform.100)
> [1] 3.000032

> > mean(uniform.1000)
> [1] 3.000058

Variance:
> > var(uniform.10)
> [1] 0.03351723

> > var(uniform.100)
> [1] 0.003343146

> > var(uniform.1000)
> [1] 0.0003319267


# The central limit theorem:
## Definition
It is in the shape of the distribution of sampling distribution (Yakir, 2011, Chapter 7, p.126). It states that when the sample size is increased, the sample average converges comes to the standard normal distribution. 

## Demonstration
 ![](https://github.com/nglthu/DataMiningMachineLearning/blob/master/img/CLT_exp_p127.png)

Central Normal Theorem extracted from Figure 7.3 (Yakir, 2011, chapter7, p.127) for exponential distribution being examined the increase in sample size of 10, 100, 1000 in red, green and blue respectively. Normal distribution in black. It shows that the sample size increased in 1000, its distribution converges to the normal distribution. 

**Reference:**
Yakir, B. (2011). Introduction to statistical thinking (with r, without calculus). The Hebrew University.

[Previous](https://github.com/nglthu/DataMiningMachineLearning)