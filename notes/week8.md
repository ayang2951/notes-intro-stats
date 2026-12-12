<div class="solution-visibility" data-show-solutions="true"></div>

## Regression

So far, the estimation we've looked at involves having a bunch of data from a distribution and using them to estimate some unknown parameter from that distribution. One of the most prominent examples was estimating the expectation of the distribution: if we had iid random variables $Y_1, Y_2, \ldots, Y_n$, we often wanted to know $\mathbb E[Y]$ and estimated it using $\bar Y_n$.

Regression adds another variable into the equation (literally): suppose we have, paired with each datapoint $Y_i$, auxiliary information $X_i$. If $Y$, our outcome, and $X$, the auxiliary information, are related, we should be able to use $X$ to estimate $Y$ *better* than using data about $Y$ alone. 

Generally, in regression, $X$ is information that we can obtain about an individual even if we cannot observe $Y$. For example, we can collect data on a patient's age prior to a surgery, but we can't collect data on how many days a stitched-up wound takes to heal before we actually observe it. Age is probably associated with how fast someone heals, so knowing someone's age should help us better guess how many days someone needs to heal compared to if we knew nothing about the patient at all.

Regression is all about estimating what we expect the outcome $Y$ to be if we know additional information in the form of $X$.

### Simple Linear Regression

Simple linear regression is the setting where we have the outcome $Y$ and one single predictive feature $X$. We want to use $X$ to help predict $Y$.

The typical "line" formula, as we can recall from pre-algebra, is

$$
y = \beta_1 x + \beta_0,
$$

where $\beta_1$ is the slope and $\beta_0$ is the intercept. If we think that the relationship between $X$ and $Y$ is captured well by a line, we can assume a linear relationship, then try to estimate the slope and intercept parameters. 

How do we do this? How do we find the "best" estimator we can? What criteria can we use to judge whether one line is better than others? If we have a cloud of datapoints, some lines just *look* like they're clearly better than others. What exactly makes a good line look good?

<div class="callout definition">
<div class="label">Definition: Sum of Squared Errors</div>

For iid data $(y_i, x_i)_{i = 1}^n$, suppose we have estimators $\widehat\beta_1$ and $\widehat\beta_0$.

The value $y_i$ is called the ***observed value*** or outcome, while the ***fitted value*** is defined as

$$
\widehat y_i := \widehat\beta_1 x_i + \widehat\beta_0.
$$

The ***sum of squared errors*** is defined as

$$
\operatorname{SSE}=\sum_{i=1}^n(y_i-\hat y_i)^2.
$$

</div>

It turns out that the sum of squared errors is a natural quantity to minimize. It makes sense that we want our line's predicted values to be close to what we actually observe. A line where the sum of squared errors is small should be considered a better line than one where it is large. Why square? Because squaring makes calculus easy. The absolute value is not a differentiable function, whereas the square is differentiable and easy to optimize over.

Hence, we can define the estimators that we will use for $\beta_1$ and $\beta_0$ for the remainder of this section.

<div class="callout definition">
<div class="label">Definition: The Least-Squares Estimators</div>

For iid data $(y_i, x_i)_{i = 1}^n$, the ***least-squares estimators*** $\widehat\beta_1$ and $\widehat\beta_0$ for the slope $\beta_1$ and the intercept $\beta_0$ minimize the sum of squared errors.

</div>

How do we calculate these estimators given a sample? You can formally derive what the estimators should be using calculus, specifically by minimizing the sum of squared errors by taking the derivatives with respect to $\beta_1$ and $\beta_0$ and setting them equal to zero. As long as we have two or more datapoints where the $x_i$ are distinct, we can define 

$$
S_{xx}=\sum_{i=1}^n(x_i-\bar x)^2,
\qquad
S_{xy}=\sum_{i=1}^n(x_i-\bar x)(y_i-\bar y).
$$

The following defines the least-squares estimators in simple linear regression.

<div class="callout proposition">
<div class="label">Proposition: The Least-Squares Slope and Intercept</div>

The least-squares estimators are defined by

$$
\widehat \beta_1 := \frac{S_{xy}}{S_{xx}}, \qquad \widehat \beta_0 := \bar y - \widehat\beta_1 \bar x.
$$

The fitted model is defined by

$$
\hat y = \widehat\beta_1 x + \widehat\beta_0.
$$

</div>

### Residuals

Unless all the datapoints lie perfectly on a two-dimensional line, we will have nonzero errors. What do these look like?

Let us define the error for each datapoint as the predicted value $\widehat y_i$ using our regression estimators subtracted from the observed value $y_i$:

$$
e_i := y_i - \widehat y_i.
$$

A ***residual plot*** plots the predictor $x_i$ on the horizontal axis and puts $e_i$ on the vertical axis. The horizontal line at zero represents a perfect prediction, meaning there is zero difference between the predicted value and the observed one.

However, if we can see clear patterns in the residual plots, we might have to reconsider a few assumptions. For example, if there's a clear relationship or trend between $x$ and the errors, this means that we could be farther off for some values of $x$ than others. Perhaps the relationship between $X$ and $Y$ is not actually linear.

### Confidence & Testing for Regression

When we estimate $\beta_1$, we are asking how much the outcome $Y$ changes with one unit change in $X$ on average. As before, for any estimated quantity, we can construct confidence intervals and conduct hypothesis tests.

Let's pause before we start thinking about that. Have we specified any distributions when talking about the regression estimators above? Perhaps surprisingly, we haven't. This is because minimizing the sum of squared errors doesn't require distributional assumptions on any of the regression quantities&mdash;it's just calculus. However, if we want to build confidence intervals, conduct hypothesis tests, or talk about probabilities in any way, we'll need to think about putting a distribution on some of the variables.

The common distributional assumption is the following:

$$
Y_i = x_i\beta_1 + \beta_0 + \varepsilon_i,
$$

where $\varepsilon_i$ are iid from some distribution with mean zero and variance $\sigma^2$. For example, if we assume that $\varepsilon_i \overset{iid}\sim \mathcal N(0, \sigma^2)$, then we have that

$$
Y_i \sim \mathcal N(x_i\beta_1 + \beta_0, \sigma^2).
$$

If we place this assumption or a similar one on $Y$, we can talk about probabilities. 

To introduce confidence intervals and hypothesis testing on the regression estimators, we first need to define a few preliminary quantities.

<div class="callout definition">
<div class="label">Definition: Estimated Error Standard Deviation</div>

For a least-squares line with an intercept, $n>2$, and $S_{xx}>0$, the ***estimated error standard deviation*** is

$$
s_e=\sqrt{\frac{\operatorname{SSE}}{n-2}}.
$$

It estimates $\sigma$, the standard deviation of outcomes at a fixed $x$, in the same units as $Y$.

</div>

Why is the number of degrees of freedom $n-2$ now? Recall that, when we estimated the variance with the sample variance previously, we used the estimate for the mean $\bar x$. Using the estimated quantity imposed one linear constraint on the data and lost us one degree of freedom. Now, however, we're using $\operatorname{SSE}$, which uses the estimated quantity $\hat y_i$ for each index $i$. This value is hiding *two* estimated quantities, as $\hat y_i = \widehat\beta_1 x_i + \widehat\beta_0$. Estimating *two* quantities, both the slope and the intercept, imposes two linear constraints

$$
\sum_{i=1}^n e_i=0,\qquad
\sum_{i=1}^n x_i e_i=0.
$$

and loses us *two* degrees of freedom.

<!-- <div class="callout definition">
<div class="label">Definition: Forecast Error and Mean Absolute Error</div>

For a new observation $j$, the ***forecast error*** is $y_j-\widehat y_j$, where we made the prediction $\widehat y_j$ before observing $y_j$. Across $m$ new observations, the ***mean signed error*** and the ***mean absolute error*** are

$$
\frac{1}{m}\sum_{j=1}^m(y_j-\widehat y_j)
\qquad\text{and}\qquad
\operatorname{MAE}=\frac{1}{m}\sum_{j=1}^m|y_j-\widehat y_j|.
$$

</div> -->

Using $s_e$, we can now define the standard error and its estimator of the slope estimator.


<div class="callout definition">
<div class="label">Definition: Standard Error for $\widehat\beta_1$</div>

The standard error of $\widehat\beta_1$ is the standard deviation of its sampling distribution. Assuming iid errors with mean zero and variance $\sigma^2$, we have that

$$
\operatorname{SE}(\widehat\beta_1)=\frac{\sigma}{\sqrt{S_{xx}}},
\qquad
\widehat{\operatorname{SE}}(\widehat\beta_1)=\frac{s_e}{\sqrt{S_{xx}}}.
$$

</div>

Why is $S_{xx}$ in the denominator? It turns out that, the more spread out the $x$ values are, the better we can estimate $\beta_1$. Let's take a look at the plot below.

<img src="figures/w8-leverage.png" alt="Figure-Title" style="display:block; width:100%; max-width:1200px; height:auto; margin:1rem auto;">

On the left, the $x$ values all lie within the interval $[1, 3]$, whereas on the right, the values lie in the larger interval $[0, 4]$. It is quite clear that the linear relationship is more obvious in the figure on the right, so $\beta_1$ is more easily estimated. Intuitively, the more $x$ values we know $y$ for, the better.

Having an estimator for the standard error means that we can now construct confidence intervals.

<div class="callout proposition">
<div class="label">Proposition: Confidence & Testing for $\beta_1$</div>

Let $t^*$ be the $1-\alpha/2$ quantile of the $t$ distribution with $n-2$ degrees of freedom. Under the assumptions above, a two-sided $100(1-\alpha)\%$ confidence interval for $\beta_1$ is

$$
\widehat\beta_1 \pm t^*\,\widehat{\operatorname{SE}}(\widehat\beta_1).
$$

To test $H_0:\beta_1=\beta_{1,0}$, where $\beta_{1,0}$ is the slope specified by the null hypothesis, use

$$
T=\frac{\widehat\beta_1-\beta_{1,0}}{\widehat{\operatorname{SE}}(\widehat\beta_1)}.
$$

Under $H_0$, $T$ has a $t$ distribution with $n-2$ degrees of freedom. For a two-sided test at level $\alpha$, we reject when the observed $|T|$ exceeds $t^*$. Equivalently, we reject if the proposed slope falls outside the interval.

</div>

Let's look at an example.

<div class="callout example">
<div class="label">Example: Solar Panel Area and Output</div>

For 12 solar panels, let $x$ be the panel area and $y$ be the average daily electricity output. Suppose the regression model above holds. A least-squares line with an intercept gives these summaries:

$$
\bar x=8,\qquad \bar y=34,\qquad S_{xx}=25,\qquad S_{xy}=75,\qquad \operatorname{SSE}=160.
$$

<ol type="1">
<li>Find the fitted line.</li>
<li>Find $s_e$, then the estimated standard error of the slope, and a 95% confidence interval for $\beta_1$. You may use $t_{.95,10}\approx1.812$, $t_{.95,11}\approx1.796$, $t_{.95,12}\approx1.782$, $t_{.975,10}\approx2.228$, $t_{.975,11}\approx2.201$, and $t_{.975,12}\approx2.179$.</li>
<li>At the $0.05$ level, do we reject the hypothesis that there is no linear association between panel area and mean output? What if the null hypothesis says that the slope is at most 2?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>The estimated slope is $75/25=3$ and the estimated intercept is $34-3(8)=10$. The fitted line is $\widehat y(x)=10+3x$.</li>
<li>We have $12-2=10$ degrees of freedom, so $s_e=\sqrt{160/10}=4$. The estimated standard error of the slope is $4/\sqrt{25}=0.8$. For a two-sided 95% interval we leave 2.5% in each tail, so we use $t_{.975,10}\approx2.228$. The interval is $3\pm2.228(0.8)\approx[1.22,4.78]$ units of daily output per unit of panel area.</li> 
<li>For $H_0:\beta_1=0$ against $H_1:\beta_1\ne0$, we get $t=(3-0)/0.8=3.75$. Its absolute value exceeds $2.228$, so we reject. The interval lies entirely above zero and gives evidence that mean output increases with panel area.

For $H_0:\beta_1\le2$ against $H_1:\beta_1>2$, we'd need a sufficiently <em>large</em> estimated slope to reject. This time, we're conducting a one-sided test, so we use $t_{.95,10}\approx1.812$. Evaluating our test statistic at the boundary of the null hypothesis, $\beta_1=2$, we get

$$
t = \frac{3-2}{0.8} = 1.25 < 1.812.
$$

Hence, we fail to reject the null hypothesis. While we have sufficient evidence to conclude that the slope is positive, we don't have sufficient evidence to conclude that it's greater than 2.</li>
</ol>

</div>
</details>

### Prediction

Another use of regression is to *predict* the outcome if we have the auxiliary information. As discussed in the intro, we sometimes will have access to auxiliary information before the outcome. We want to use the information available to us to better predict what the outcome will be.

There is a subtle difference between the goal of "estimating the mean $Y$ value for a given $x$" and "predicting the outcome exactly" for a new individual. In one, we aim to estimate $\mathbb E[Y_{\rm new}]$. In the other, we aim to estimate $Y_{\rm new}$, the outcome.

<div class="callout proposition">
<div class="label">Proposition: Estimation vs Prediction</div>

Suppose $x_{\rm new}$ is fixed. We can use the fitted line to estimate $\mathbb E[Y_{\rm new}]$, the mean outcome at this value of $x$, or to predict $Y_{\rm new}$, the outcome for one new individual. In both cases, we use the same fitted value:

$$
\widehat y_{\rm new} := \widehat\beta_1 x_{\rm new} + \widehat\beta_0.
$$

The estimated standard errors are, however, different. They are, respectively,

$$
\widehat{\operatorname{SE}}_{\mathrm{mean}}
= s_e\sqrt{\frac{1}{n}+\frac{(x_{\rm new}-\bar x)^2}{S_{xx}}},
\qquad
\widehat{\operatorname{SE}}_{\mathrm{prediction}}
= s_e\sqrt{1+\frac{1}{n}+\frac{(x_{\rm new}-\bar x)^2}{S_{xx}}}.
$$

</div>

Why does the prediction standard error have an extra $+1$ under the square root? Even if we knew the regression line exactly, it would only tell us the mean outcome at $x_{\rm new}$. A new individual's outcome can fall above or below that mean because of the inherent randomness in the new datapoint, which has an error with variance $\sigma^2$ that is independent of the data used to estimate $\beta_1$ and $\beta_0$.

When we factor out $\sigma^2$, that extra variance becomes the $+1$ under the square root. More data can help us estimate the mean at $x_{\rm new}$ more precisely, but they can't tell us how far this particular individual's outcome will fall above or below it.

We can also use the standard error for prediction to construct a *prediction interval*.

<div class="callout proposition">
<div class="label">Proposition: Prediction Interval</div>

Let $t^*$ be the $1-\alpha/2$ quantile of the $t$ distribution with $n-2$ degrees of freedom. A $100(1-\alpha)\%$ prediction interval for $Y_{\rm new}$ is

$$
\widehat y_{\rm new} \pm t^*\,\widehat{\operatorname{SE}}_{\mathrm{prediction}}.
$$

</div>

<!-- At a given predictor value, what exactly are we trying to estimate? A ***confidence interval for the mean response*** gives a range of plausible values for $m(x)$. A ***prediction interval*** gives a range for the outcome of one new, independent observation at the same $x$. Both intervals are centered at the fitted value. Even if we knew the population mean exactly, the new observation would still have its own error.

At $x=\bar x$, the fitted line goes through $(\bar x,\bar y)$, so our estimate of $m(\bar x)$ is just the sample mean $\bar y$. Under the regression model above, the two intervals at $x=\bar x$ are

$$
\begin{aligned}
\text{Confidence interval for } m(\bar x)&:\quad \bar y\pm t^*\,\frac{s_e}{\sqrt n},\\
\text{Prediction interval for one new } Y&:\quad \bar y\pm t^*\,s_e\sqrt{1+\frac{1}{n}}.
\end{aligned}
$$

Suppose a print shop records the number of booklets and the printing time for five orders. The orders average three booklets and ten minutes, and the fitted line has $\operatorname{SSE}=4$ squared minutes. In the example below, $s$ is the estimated error standard deviation $s_e$, and the 95% intervals use the $t$ cutoff for three degrees of freedom ($3.182446\ldots$).

If I ask how long three-booklet orders take *on average*, and you ask how long *your next* three-booklet order will take, we get the same point estimate: $\hat y(3)=10$ minutes. Should we give each other the same interval?

<div class="callout example">
<div class="label">Example: When Should I Come Back for My Order?</div>

Three booklets is exactly $\bar x$ in our sample. At this particular value, the fitted mean is $\bar y$. Under the same model, the estimated standard errors for the two questions are

$$
\widehat{\operatorname{SE}}_{\mathrm{mean}}=\frac{s}{\sqrt n},
\qquad
\widehat{\operatorname{SE}}_{\mathrm{prediction}}=s\sqrt{1+\frac{1}{n}}.
$$

<ol type="1">
<li>Use $n=5$, $s=\sqrt{4/3}$, and $t^*=3.182$ to find a 95% confidence interval for the mean time and a 95% <em>prediction interval</em> for the time of one new, independent order at this size.</li>
<li>My new order took 13 minutes. Is this outside the interval intended for my question? Where does the extra $1$ under the square root come from?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>For the population mean, we get $10\pm 3.182\sqrt{(4/3)/5}\approx[8.36,11.64]$ minutes. For one new order, we get $10\pm 3.182\sqrt{(4/3)(1+1/5)}\approx[5.97,14.03]$ minutes.</li>
<li>Thirteen minutes is inside the prediction interval. Even if we knew the mean time exactly, my order would still have its own error. Because the new order is independent of the original five, its error contributes another $\sigma^2$ to the variance of the prediction error. That's the extra $s^2$ when we estimate this variance.</li>
</ol>

</div>
</details> -->

<!-- ## How Well Will We Predict New Data?

We used the five print orders to choose the slope and intercept. If we now use those same five orders to judge the quality of our predictions, the line has already had a chance to fit them. What happens when we try it on an order it hasn't seen?

<div class="callout definition">
<div class="label">Definition: Forecast Error and Mean Absolute Error</div>

For a new observation, the ***forecast error*** is the actual value minus the forecast made before observing it. A positive error means the prediction was too low. If we have $k$ new observations, their ***mean absolute error*** (MAE) is

$$
\operatorname{MAE}=\frac{1}{k}\sum_{i=1}^{k}|y_i-\hat y_i|.
$$

Taking absolute values keeps misses in opposite directions from canceling. MAE is measured in the same units as the response.

</div>

In Lecture 24, a cubic curve went through all four months of unemployment rates used to fit it. Every training residual was zero! But for December it predicted $36.2\%$, and the reported rate was $6.7\%$. This is an example of ***overfitting***: a curve can follow the details of a particular sample so closely that it predicts new observations poorly. Let's try comparing two simpler forecasts.

<div class="callout example">
<div class="label">Example: How Many Repairs Will Come In Next Week?</div>

A campus repair shop received $7,7,11,9$ requests in weeks $t=1,2,3,4$. It fits the trend $\hat y_t=6+t$. A second forecast uses the final training count, $9$, for every future week. We write down both sets of predictions before seeing the later counts and keep them fixed.

<ol type="1">
<li>Weeks 5, 6, and 7 bring $11,9,10$ requests. Find the three signed errors and the MAE for each forecast. Which forecast is better on these three weeks? Which was better in week 5 alone?</li>
<li>We use weeks 5 through 7 to choose the forecast with the smaller MAE. Week 8 brings 12 requests. Which weeks are the training, validation, and test data? How far off was the chosen forecast in the test week?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>The trend predicts $11,12,13$. Its errors are $0,-3,-3$ requests, so its MAE is $6/3=2$ requests. The second forecast predicts $9,9,9$, giving errors $2,0,1$ and MAE $3/3=1$ request. The trend won in week 5, but the constant forecast was closer on average across the three weeks.</li>
<li>Weeks 1 through 4 are the <em>training data</em> used to fit the forecasts. Weeks 5 through 7 are the <em>validation data</em> used to choose between them. Week 8 is the untouched <em>test data</em> in this example. The chosen forecast of $9$ is too low by $12-9=3$ requests. The validation MAE of one request was an average, so an individual miss can exceed it.</li>
</ol>

</div>
</details>

Why keep that final week separate? Suppose we tried 20 curves and chose the one with the lowest validation MAE. It could win partly because it happened to fit those particular weeks. Testing the chosen curve on later weeks lets us see how it performs on data that played no part in either fitting or choosing it.

One last distinction. Suppose the print shop uses more expensive paper for large orders, and that paper also takes longer to print. Our fitted slope compares orders of different sizes as the shop actually handled them. To say that adding a booklet to the *same* order causes two extra minutes of work, we'd need a way to separate the effect of the extra booklet from the effect of the paper. A slope, a prediction interval, and an error measured on new data each answer a different question. -->
