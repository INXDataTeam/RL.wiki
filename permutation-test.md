

[Permutation test](http://faculty.washington.edu/kenrice/sisg/SISG-08-06.pdf)

####Testing
In testing a null hypothesis we need a test statistic that will have different values under the null hypothesis and the alternatives we care about (eg. a relative risk of diabetes)

We then need to compute the sampling distribution of the test statistic when the null hypothesis is true. For some test statistics and some null hypotheses this can be done analytically. The p-value for the is the probability that the test statistic would be at least as extreme as we observed, if the null hypothesis is true.

A permutation test gives a simple way to compute the sampling distribution for any test statistic, under the strong null hypothesis that a set of genetic variants *has absolutely no effect on the outcome*. (Independent Test?)

#### Permutation
To estimate the sampling distribution of the test statistic we need many samples generated under the strong null hypothesis.

If the null hypothesis is true, changing the exposure would have no effect on the outcome. By randomly shuffling the exposures we can make up as many data sets as we like.

If the null hypothesis is true the shuffled data sets should look like the real data, otherwise they should look different from the real data.

The ranking of the real test statistic among the shuffled test statistics gives a p-value 

[R permute package](https://cran.r-project.org/web/packages/permute/permute.pdf)