## Power and Sample Size

For the power analysis we need the R package `pwr`, and for calculating
the effect size we need the package `effsize`. Install and load these 2
packages. In this part we will use the dataset `ToothGrowth`. Type `?ToothGrowth` in the console for more info about the dataset.

1.  For the dataset `ToothGrowth`, we have two supplements (supp variable). If we want
    to statistically compare the two supplements we would perform a
    t-test. Now we will use this dataset to calculate effect size and
    power of this dataset.
    1.  Calculate the effect size using the len and supp variables and the function `cohen.d` from the `effsize` package
    2.  Use the calculated effect size and the sample sizes of the
        dataset, as we did in the demo, to calculate the power of a t-test. What is the power at
        this sample size? Hint: Use `pwr.t.test`  with the arguments `d=?, n=?, sig.level=?, type=?` (question marks should be replaced with appropriate input)

2.  If we assume the same effect size and significance level are the
    same, how large samples are needed to obtain 80 % power?