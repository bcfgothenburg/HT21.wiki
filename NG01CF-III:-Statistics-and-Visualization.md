# Part I: Intro to Statistics

Download _Statistics_template.Rmd_ from Canvas and fill in your code in the template. To save your output as a html file click knit in RStudio. The html file is what you hand in and if you have problems with saving it as an html file you can hand in the rmd file.

## Tests comparing two groups

Here, we will use the built-in R data set named `ToothGrowth`. “The
response is the length of odontoblasts (cells responsible for tooth
growth) in 60 guinea pigs. Each animal received one of three dose levels
of vitamin C (0.5, 1, and 2 mg/day) by one of two delivery methods,
orange juice or ascorbic acid (a form of vitamin C and coded as VC).”

1. Start by assigning the object `ToothGrowth` to a new object called
`my_data`

### Examine the data

2. Create a histogram of the length variable `len` in the data frame `my_data` to
see how the data is distributed. Hint: use the `hist` function. Type `?hist` in the console for more info.



### Check normality

3. Use the `shapiro.test()` function to test if the variable `len` is normal distributed. The null hypothesis in this test is that data is normally distributed. If you can't reject the hypothesis you can assume it's normally distributed for further tests. Is it suitable to assume normal distribution when you analyze this
dataset?

### Visualize Data

We are going to compare the length of odontoblasts in guinea pigs which had their vitamin C delivered by orange juice (OJ) to those which had their vitamin C from ascorbic acid (VC). That is, we want to see if the variable `len` depends on the variable `supp`. We can write the relation as an R formula: `my_data$len ~ my_data$supp`.



4. Using the formula above and the `boxplot()` function, create a boxplot of the length variable `len` split into groups according to the supplement type `supp`

### Two sample test

5. Based on the result of your previous check of normality choose to make
either a t-test or a wilcoxon test. Test if the length of odotoblasts are equal for both supplements OJ and VC. If you select a t-test, first check if you can assume equal variances using the `var.test()` function before you perform your test.

   Hint: You can use the formula `my_data$len ~ my_data$supp` within the test function.

## ANOVA

Here we continue with the same dataset as in the previous part. Above we compared the two types of supplements. Here we will instead compare the different doses.

6. Make a boxplot of the variable len in the dataframe my_data, use the variable dose as grouping variable.

### One-way ANOVA

We are going to make a one-way anova with `dose` as independent variable. Since `dose` is a numerical variable we need to specify to the ANOVA function that it should be a factor variable. This can be done within the formula: `len ~ factor(dose)`.

7. Use the `aov()` function to do the ANOVA and assign the results into a variable. Use the `summary()` function to look at the results. Is there a significant difference between on tooth length based on the dose? 

## Linear regression
Here we will use the Orange dataset. The Orange dataset has 35 rows and 3 columns of records of the growth of orange trees.

8. Examine the dataset `Orange` using the functions `head`, `str` and `?Orange`

9. Make a scatterplot of the columns `age` and `circumference` using the `plot` function

10. Now make a linear regression using the function `lm()` with circumference as response and age as predictor. Use the function `summary` to get coefficient estimates and p-values. What is the coefficient for intercept and age? Is age significant?

```{r}
mymodel <- lm(your_response ~ your_predictor, data=Orange)
summary(mymodel)
```

## Multiple testing correction - adjusting p-values

Multiple testing correction adjust p-values from multiple statistical tests to correct for the occurrence of false positives. Assume you have performed 10 t-tests which resulted in the following p-values 

`0.0311, 0.7845, 0.8539, 0.0013, 0.1731, 0.2986, 0.0591, 0.0432, 0.4376, 0.0001`. 

11. Create the vector `pval` containing these pvalues using the `c` function in `R`

`pval <- c(...)`

12. Adjust the p-values using the `p.adjust` function with the argument `method="bonferroni"` and store the adjusted p-values in a vector called `adj_pval`

`adj_pval <- p.adjust(..., method="bonferroni")`

13. Use `R` to count how many of the unadjusted and adjusted pvalues are significant (<0.05)

```{r}
sum(...<0.05)
sum(...<0.05)
```

# Part II: Experimental design and visualization

## Power and Sample Size

For the power analysis we need the R package `pwr`, and for calculating
the effect size we need the package `effsize`. Install and load these 2
packages. In this part we will use the dataset `ToothGrowth`. Type `?ToothGrowth` in the console for more info about the dataset. For the dataset `ToothGrowth`, we have two supplements (supp variable). If we want to statistically compare the two supplements we would perform a t-test. Now we will use this dataset to calculate effect size and power of this dataset.

14.  Calculate the effect size using the len and supp variables and the function `cohen.d` from the `effsize` package
15.  Use the calculated effect size and the sample sizes of the dataset, as we did in the demo, to calculate the power of a t-test. What is the power at this sample size? Hint: Use `pwr.t.test`  with the arguments `d=?, n=?, sig.level=?` (question marks should be replaced with appropriate input)
16.  If we assume the same effect size and significance level are the same, how large samples are needed to obtain 80 % power?

## ggplot basics

Here we will use the Pima Indians Diabetes dataset from the mlbench R package

17. Install and load the `mlbench` R package
18. Run `data(PimaIndiansDiabetes2)` to load the dataset
19. Examine the dataset `PimaIndiansDiabetes2` using the functions `head` and `str`

### Create a scatterplot
20. Create a scatterplot with glucose on the x-axis and insulin on the y-axis using the following command:

`ggplot(PimaIndiansDiabetes2, aes(x=..., y=...)) + 
geom_point()`

where the dots need to be replaced with the variable names.

21. The plot function uses the column names from the data frame as labels for the axis. Now change the x-label and y-label to "Plasma Glucose Concentration" and "Serum insulin (mu U/ml)" by adding the `labs` layer to the previous lines of code. Hint:

`+ labs(x = "...", y = "...")`

22. Next color the points by their diabetes status by adding `col=diabetes` within the `aes()` in the ggplot call

`aes(x=..., y=..., col=diabetes)`

### Histogram
23. Create a histogram with glucose on the x-axis using the following command:

`ggplot(PimaIndiansDiabetes2, aes(x=...)) + geom_histogram()`

24. Make another histogram where you color the bars by diabetes status by adding `fill=diabetes` within the `aes()`. Which group has the largest number of samples?

## Boxplot
25. Make a boxplot with diabetes on the x-axis and glucose on the y-axis using the following command:

`ggplot(PimaIndiansDiabetes2, aes(x=..., y=...)) + geom_boxplot()`

Which group has the highest glucose levels?

26. Now save the previous boxplot using the ggsave command.

`ggsave("My_boxplot.pdf")`

The file will be saved in your working directory. Check your working directory with `getwd()`. Note: If you are using a rmarkdown-file, as we are doing in this course, the file will be saved in the same directory as the rmarkdown-file.

## Heatmap

27. Create a basic heatmap using the built in dataset `mtcars` using the function `heatmap`. Which car is most similar (clusters next to) to the car Valiant?

`heatmap(scale(...), scale="none", cexRow=0.7)`

## PCA

28. Create a PCA plot using the built in dataset `mtcars` using the function `autoplot` from the library `ggfortify`. Hint: Install the package using `install.packages(ggfortify)` and then load it with `library(ggfortify)`. Which car is most similar (lies closest to) to the car Valiant in the PCA plot?

`autoplot(prcomp(...), shape=FALSE)`