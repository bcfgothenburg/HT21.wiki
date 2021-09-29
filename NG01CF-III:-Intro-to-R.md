## Power and Sample Size

For the power analysis we need the R package `pwr`, and for calculating
the effect size we need the package `effsize`. Install and load these 2
packages. In this part we will revisit the dataset `ToothGrowth` from
the demo.

1.  For the dataset `ToothGrowth`, we have two supplements. If we want
    to statistically compare the two supplements we would perform a
    t-test. Now we will use this dataset to calculate effect size and
    power of this dataset.
    1.  Use the data to calculate the **Cohen’s d** (cohen.d),
    2.  then use the calculated effect size and the sample sizes of the
        dataset to calculate the power of a t-test. What is the power at
        this sample size?

2.  If we assume the same effect size and significance level are the
    same, how large samples are needed to obtain 80 % power?