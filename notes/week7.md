<div class="solution-visibility" data-show-solutions="true"></div>

## Uncertainty and Confidence

Suppose we have an estimand and we obtain an estimate. Beyond reporting the estimate itself, what else is important to say?

An honest and responsible researcher, in addition to presenting the point estimate, should probably report how "confident" they are in their estimate. For example, if the researcher computed a sample mean to estimate the population mean with $n = 5$, they may not be very "sure" that their estimate is good. However, if $n = 300$, it seems much more likely that the sample mean is quite close to the truth.

### What is Confidence?

If we repeatedly took independent samples of the same size, using the same estimator, would we get the same estimate every time? No. This is where the *sampling distribution* is relevant: if we were to take repeated samples of the same size and calculate the estimate using our estimator, the distribution of those values would be the sampling distribution.

We can use the idea of the sampling distribution to understand *confidence* for an estimator.

<div class="callout definition">
<div class="label">Definition: Confidence Interval and Coverage</div>

A ***confidence interval*** with exact coverage $1-\alpha$ is an interval $[L, U]$, where $L$ and $U$ are functions of the data, such that

$$
\mathbb P_\theta(L \leq \theta \leq U) = 1-\alpha \qquad \text{for every }\theta.
$$

</div>

What do these endpoints $L$ and $U$ look like? First, note that because they are functions of the data, they are *random variables*. The goal is to construct a lower bound $L$ and an upper bound $U$ such that the interval $[L, U]$ (which, again, is random) covers the true parameter $\theta$ with a specified probability. 

How do we choose the endpoints? This depends on the problem. First, it of course makes sense for our estimate $\hat\theta$ to be in the interval, as it seems that an interval that *doesn't* include our actual estimate wouldn't have a large chance of covering the true parameter. Therefore, we probably want to construct the interval around $\hat\theta$. How wide should it be? This depends on the confidence level, $1-\alpha$, and the standard error of our estimator.

Suppose the standard error is large&mdash;then, because the standard deviation of the sampling distribution is large, our estimate can be unstable. We can often be quite some distance from the truth. If we want a confidence interval to cover the true parameter with a large enough probability, the interval probably needs to be quite wide. On the other hand, if the standard error and bias are small, we're generally quite close to the truth. Then even a narrow confidence interval should cover the truth with a pretty large probability.

Let's look at these six different potential sampling distributions.

<img src="figures/w7-six-distributions.png" alt="Figure-Title" style="display:block; width:100%; max-width:1200px; height:auto; margin:1rem auto;">

First compare the first column of plots on the left, and suppose the true parameter for both is zero. The first is taller and narrower, and the second is shorter and wider. Do we expect the usual symmetric confidence intervals with the same confidence level, say 95%, to be the same width for the two distributions? No. If we want to capture the truth with the same probability, the interval for the second distribution needs to be wider.

Similarly, if we consider all six distributions together and suppose that zero is the truth for each one, should the confidence intervals that cover zero with 95% probability look the same for all six? Probably not. The shape of the distribution matters in determining the width our interval needs to be.




### Central Limit Theorem: Formulas for Confidence Intervals

Let's review the central limit theorem first.

Recall that the sampling distribution of even simple estimators&mdash;such as the sample mean&mdash;can be very hard to calculate if the data come from any but a select few distributions. Statisticians therefore use a normal distribution to *approximate* the sample mean's sampling distribution, and the CLT states that, under its assumptions, this normal approximation is pretty good if my sample size $n$ is large enough.

You might have been wondering *why* we care about the CLT when we introduced estimation. The law of large numbers already told us that the sample mean is a good estimator in that it converges to the true parameter as $n \to \infty$. Who cares about the specific shape of the sampling distribution if we already know the estimator is good? It turns out that, as we saw above, if we want to quantify *how good* we feel about our estimate, we very much need to know the shape.

Recall that the central limit theorem states that, for large $n$, the linear transformation $(\bar X_n-\mu)/(\sigma/\sqrt n)$ of the sample mean has an approximately standard normal distribution. Once we compute, for a given sample, the estimate $\bar x_n$, we construct the interval

$$
\left[\bar x_n - 1.96\frac{\sigma}{\sqrt n},\quad \bar x_n + 1.96\frac{\sigma}{\sqrt n}\right].
$$

Let's break it down. First, we note that the confidence interval is symmetric about $\bar x_n$, meaning $\bar x_n$ is at the center. Next, where does $1.96$ come from? The $z$-score $1.96$ gives the desired confidence level of 95%. Specifically, for a standard normally distributed random variable $Z$, 

$$
\mathbb P(-1.96 \leq Z \leq 1.96) \approx .95.
$$

If, by the central limit theorem, we have that $\frac{\sqrt{n}}{\sigma}(\bar X_n - \mu)$ is approximately standard normal, then

$$
\mathbb P\left(-1.96 \leq \frac{\sqrt{n}(\bar X_n - \mu)} {\sigma}\leq 1.96\right) \approx .95,
$$

and some algebra gives

$$
\mathbb P\left(-1.96  \frac\sigma{\sqrt{n}} \leq {(\bar X_n - \mu)} \leq 1.96 \frac\sigma{\sqrt{n}} \right) = \mathbb P\left(-1.96  \frac\sigma{\sqrt{n}} \leq {\mu - \bar X_n} \leq 1.96 \frac\sigma{\sqrt{n}} \right) = \mathbb P\left(\bar X_n -1.96  \frac\sigma{\sqrt{n}} \leq {\mu} \leq \bar X_n + 1.96 \frac\sigma{\sqrt{n}} \right) \approx .95.
$$

This is why we end up with the interval 

$$
\left[\bar X_n - 1.96\frac{\sigma}{\sqrt n},\quad \bar X_n + 1.96\frac{\sigma}{\sqrt n}\right],
$$

as there's approximately a .95 probability that the truth lies within the interval constructed in this way.


Now suppose that $\sigma^2$ is unknown&mdash;we can estimate it using $S^2$. Once we compute the estimate for the standard deviation $S = s$, if we were to simply plug it in, we'd get the interval

$$
\left[\bar x_n - 1.96\frac{s}{\sqrt n},\quad \bar x_n + 1.96\frac{s}{\sqrt n}\right].
$$

Is this the right thing to do? The computed interval for every sample can now be of a different width, since how much we add to and subtract from the sample mean is also random&mdash;the sample standard deviation fluctuates across samples. Does this interval still cover the truth with the same probability?

If the distribution is highly non-normal or $n$ is small, this interval may no longer be reasonably claimed to have the same coverage.

Let's check the simpler of these two cases and assume that the distribution is still normal, just with an unknown variance, and $n$ is relatively small (for example, $n\leq 20$).


<div class="callout proposition">
<div class="label">Proposition: A Confidence Interval for a Normal Population Mean</div>

If $X_1,\ldots,X_n$ are iid $\mathcal N(\mu,\sigma^2)$ with $n\geq 2$ and $\sigma^2>0$, then

$$
\frac{\bar X_n-\mu}{S/\sqrt n} \sim t_{n-1}.
$$

Here $t_{n-1}$ is Student's $t$ distribution with $n-1$ degrees of freedom. Let $t_*$ be its 97.5th percentile. The two-sided 95% confidence interval for $\mu$ is $\bar x_n \pm t_* s/\sqrt n$.

</div>

Do you think that the value of $t_\ast$ is larger or smaller than $z_{0.975}\approx 1.96$? Why?

It is going to be larger. Because there's more uncertainty and $S$ varies across samples too, the cutoff needs to be larger to cover the truth with the same probability. For example, with eight degrees of freedom, the $t$ cutoff is $2.306$. The $t$ distribution puts more probability in its tails than the standard normal, so we have to go farther out on either side of zero to capture the middle 95%.

<div class="callout remark">
<div class="label">Remark: Degrees of Freedom</div>

When we estimate the population mean with $\bar X$, we have $n$ independent pieces of information at our disposal in the form of an iid sample. However, when we estimate the variance, the formula is

$$s^2 = \frac{1}{n-1}\sum_{i = 1}^n(x_i - \bar x_n)^2,$$

which notably uses the quantity $\bar x_n$. The sample mean is already an estimated quantity. Knowing the sample mean implies that, if we can see $n - 1$ of the datapoints, the last datapoint is already completely determined by the linear constraint

$$
\sum_{i = 1}^n X_i = n \bar X_n.
$$

Therefore, knowing and using the sample mean means that we don't have $n$ pieces of "independent information" to use for estimating the sample variance, as we've already "used something up" to estimate $\bar X$. This is what describes the notion of "losing" a degree of freedom.

The mathematical mechanics of degrees of freedom use the $\chi^2$ distribution, but this is complicated and probably unnecessary to introduce at an undergraduate level.

</div>



<div class="callout example">
<div class="label">Example: How Many Packages Should We Weigh?</div>

A mailroom wants to estimate the mean weight of the packages it receives. It wants a 95% interval centered around the sample mean with width at most $0.4$ kg. Suppose we estimate that the standard deviation of the weight is $0.8$ kg. Assume that a normal approximation is reasonable for the sample sizes we consider.

<ol type="1">
<li>What is the smallest number of independent packages we should plan to weigh?</li>
<li>Once we collect the data, suppose $s=1.0$ kg. With the sample size we chose, does the interval still meet the width we wanted?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>We want $1.96(0.8)/\sqrt n \leq 0.2$. Solving gives $n\geq (1.96\cdot 0.8/0.2)^2=61.4656$, so we round *up* to $62$ packages.</li>

<li>With $s=1.0$, the interval extends about $1.96(1.0)/\sqrt{62}\approx 0.249$ kg on either side. That's wider than we wanted. The first calculation relied on our planning value for the standard deviation. The actual width uses the variation we observe in the packages.</li>
</ol>

</div>
</details>

### Bootstrapping: No Neat Formula

Suppose that, for whatever reason, we are unwilling to use the central limit theorem to conduct a $z$ test or use a $t$ test. Another useful and *very* commonly used method of constructing confidence intervals is called *bootstrapping*.

Suppose I have the entire true population and I allow you to repeatedly take samples of size $n$. How can you use this to estimate the sampling distribution of an estimator that has sample size $n$?

Recall that the sampling distribution is defined as the distribution of the estimator with a sample size of $n$. If I repeatedly take samples of size $n$, compute the estimate for that sample, and plot a histogram of those values, I should get something that approximates the true sampling distribution. Hence, if I did have access to the true population and were able to genuinely repeatedly sample from it, what I would do to estimate the true sampling distribution is to sample many, many times, compute the estimate, and plot the histogram of the estimates over the repeated samplings.

The problem is, we *don't* have the true population&mdash;all we have is the sample we've already collected.

The phrase "pull yourself up by the bootstraps" is famously describing something physically impossible. The term "bootstrapping" in uncertainty quantification is referring to this: we are going to try pulling ourselves up by the bootstraps, where the straps in question are the sample we actually have. 

The (possibly unreasonable) assumption comes in here: we're going to assume that our sample is a good stand-in for the true population. After making this assumption, the key is to resample from our fictitious population *with replacement*. 

<div class="callout definition">
<div class="label">Definition: Bootstrapped Distribution</div>

For a sample of size $n$ and an estimator $\hat\theta$ to estimate a population quantity $\theta$, we obtain one **bootstrap estimate** by drawing $n$ observations *with replacement* from the original sample and calculating the estimate for this resample.

Repeat this procedure independently $B$ times, each time drawing with replacement from the original sample. The distribution of the resulting estimates $\hat\theta_1^*,\ldots,\hat\theta_B^*$ is the **bootstrap distribution**.

</div>

<div class="callout definition">
<div class="label">Definition: Bootstrapped Confidence Interval</div>

Suppose we have a bootstrap distribution for $\hat\theta$. Let $Q_u^*$ be its $u$-quantile. An approximate $100(1-\alpha)\%$ **percentile bootstrap confidence interval** for $\theta$ is

$$
\left[Q_{\alpha/2}^*,\ Q_{1-\alpha/2}^*\right].
$$

</div>


For example, for a 95% interval, the endpoints are the 2.5th and 97.5th percentiles of the bootstrap estimates.

Let's ask ourselves a few key questions.

**Why does the resampling need to be with replacement?** Suppose we took a sample of size $n$ *without* replacement. Our resamples would be exactly the same original sample every time! This is completely uninformative.

**What are the roles of $n$ and $B$?** We need to resample with sample size $n$ because our original estimate is computed with a sample size of $n$. Recall that the sampling distribution depends on $n$ (for example, it is often the case that, the larger $n$ is, the smaller the standard deviation of the sampling distribution is). It's important for us to use the same $n$ to estimate the sampling distribution. What does $B$ do then? Increasing $B$ makes our estimate of the true sampling distribution, assuming our original sample is a reasonable stand-in for the true population, better and better. It does *not* increase or decrease the estimated standard error of my estimator the way changing $n$ could. It simply allows us to get a better estimate of the standard error. Usually, we don't need an egregious number of resamples to get a pretty good estimate of the true sampling distribution&mdash;the barrier often lies with whether the initial assumption is reasonable.

**For what estimators can we use bootstrapping?** For pretty much any estimator you want, you can use bootstrapping. The estimator can be very different from a sample mean: it can be a sample median, a sample quantile, etc. The principle is that, for a given estimator, we want to estimate the sampling distribution, and, using this estimated sampling distribution, construct a confidence interval. The principle applies regardless of what your estimator looks like, under a few assumptions.


### Where is the Randomness?

Let's pause to make sure we understand the source of randomness and what the confidence level actually means.

Suppose we have a normal distribution with an unknown mean and we use the sample mean as our estimator. For a specific random sample of size $n = 42$, suppose we obtain an estimate of $2.4$ and a known standard error of $0.5$. We then use the normal model and compute a 95% confidence interval of $[1.42, 3.38]$ using the $z$ value $1.96$. 

Should we claim that there's a probability of .95 that the true parameter lies in the interval $[1.42, 3.38]$?

No. The interval $[1.42, 3.38]$ is a real interval with two real endpoints, so either the true parameter is in the interval or it's not. There's no randomness; we simply don't *know* the truth. Where does the 95% probability come from then? It comes from the fact that the interval, which is defined as $[\bar X -1.96 \cdot 0.5, \bar X + 1.96 \cdot 0.5]$, is itself random. For every specific random sample of the same size, $n = 42$, we can compute the sample mean $\bar X$ and construct the confidence interval $[\bar X -1.96 \cdot 0.5, \bar X + 1.96 \cdot 0.5]$. This interval thus *changes* with the estimator, which is itself random, and the random interval is what we claim covers the truth with a probability of approximately $0.95$.



## Hypothesis Testing

How can we use statistics in a practical way to judge a claim? One such framework is *hypothesis testing*. We set up a hypothesis, collect data, and ask ourselves whether the data support the hypothesis or not. Specifically, we do this not by asking "How likely is my hypothesis to be true?", as my hypothesis is either true or not true and does not involve probability, but rather "How likely am I to see the patterns that I see in data that I gathered *if* the hypothesis were true?"

<div class="callout definition">
<div class="label">Definition: Hypotheses, Test Statistic, and $p$-Value</div>

The ***null hypothesis*** $H_0$ is a baseline claim.

The ***alternative hypothesis*** $H_1$ is the hypothesis that posits a deviation from the baseline.

A ***test statistic*** is a statistic that aims to measure a departure from the baseline.

The distribution of the statistic under $H_0$ is its ***null distribution***. 

The ***$p$-value*** is the probability, under $H_0$, of a statistic at least as "extreme" as the one we observed.

We can choose a cutoff, called a ***significance level***, in advance, and reject $H_0$ based on whether or not the $p$-value is at or below the threshold.

</div>

How do I decide what's the null and what's the alternative? That's a bit of philosophy and depends on the scenario. Typically, in science, our objective is *falsification*, so we'd define the "unfavorable" or "nothing interesting is happening" scenario as the null. This would mean we'd set "the blood pressure drug *doesn't* work" or "ESP *isn't* real" or "the defendant didn't defraud anyone" as the null hypothesis. We'd start with the "nothing interesting is happening" scenario and change our opinion based on the evidence.

Let's look at an example.



<div class="callout example">
<div class="label">Example: Should I Take the C Now or Wait for the A?</div>

I'm at 125th Street on the A/C/B/D line trying to get to Columbus Circle. The C train is here now, and the A train will arrive in 10 minutes. Which one gets me to Columbus Circle sooner? I'll start the clock *now*, so if I wait for the A, those 10 minutes count.

My null hypothesis is that, on any given morning, both trains are equally likely to get me to Columbus Circle first. The alternative hypothesis is that the C gets me there first more often.

Suppose that, on 15 independent mornings when I see that the C is here and the A is ten minutes away, my friend and I each take one train and then record our times.

<ol type="1">
<li>Under the null hypothesis, assuming that there can't be any ties, what is the probability that the C train is faster on any given day?</li>
<li>Suppose that, on exactly 11 of the days, the C train is faster. What is the probability of this happening under the null?</li>
<li>If we have a significance level of $0.05$, how many of the 15 C trains need to be faster for me to reject the null hypothesis and say the C is faster?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>Under the null hypothesis, each train has an equal chance of getting me to Columbus Circle faster. Thus, $\mathbb P(\text{C faster}) = 1/2$.</li>
<li>This is a binomial problem! Assuming the 15 mornings are independent, each morning is a trial with equal probabilities $(1/2)$ of each outcome. We can define "C train faster" to be the success. Therefore, under the null hypothesis, the probability that the C is faster on <em>exactly</em> 11 days is $\binom{15}{11}(1/2)^{15}=1365/32768\approx 0.0417$.</li>

<li>The C needs to win on at least 12 of the 15 mornings. Let $T$ be the number of mornings the C gets me there first. Since our alternative is that the C wins more often, the one-sided p-value is the probability, under the null, of seeing at least as many C wins as we observed.

Suppose the C wins 11 times. The one-sided p-value is 

$$
\mathbb P(T\geq 11)=(1365+455+105+15+1)/32768=1941/32768\approx 0.0592.
$$ 

This is above $0.05$, so 11 wins aren't enough. Now suppose the C wins 12 times. The one-sided p-value is 

$$
\mathbb P(T\geq 12)=(455+105+15+1)/32768=576/32768\approx 0.0176.
$$ 

This is below $0.05$, so we'd reject the null in favor of the C getting me there first more often.</li>
</ol>

</div>
</details>

We see from this example that we need to remember that the $p$-value is the probability we see the data to be as extreme or *more*. The probability of seeing exactly 11 C wins is below the threshold of 0.05, the significance level, but this is not sufficient to reject the null.

<div class="callout example">
<div class="label">Example: Does the Drug Lower Blood Pressure?</div>

A study records the systolic blood pressure of 16 patients before they take a drug and again two hours after they take it. For each patient, we subtract the *after* reading from the *before* reading, so a positive difference means that the patient's blood pressure went down.

Suppose the 16 differences are iid normal with population mean $\mu$. Assume that without the drug the mean change over those two hours would be zero. We want to test $H_0:\mu=0$ against $H_1:\mu>0$ at the $0.05$ significance level. 

Suppose that the sample mean difference comes out to be $3.4$ mmHg.

<ol type="1">
<li>The study recorded 32 blood pressure readings. Why do we use $n=16$ when we test the mean difference?</li>
<li>Suppose we know that the population standard deviation of the differences is $\sigma=8$ mmHg. Use a one-sided $z$ test to decide whether there's evidence that the drug lowers blood pressure on average. You may use $1.645$ as the 95th percentile of the standard normal distribution. Why aren't we using $1.96$?</li>
<li>Now suppose the population standard deviation is unknown, and the <em>sample</em> standard deviation of the differences is $s=8$ mmHg. Use a one-sided $t$ test at the same significance level. You may use $1.753$ as the 95th percentile of the $t$ distribution with 15 degrees of freedom. Do we reach the same conclusion?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>Each patient contributes two readings but only one difference. Our sample mean averages the 16 patients' differences, so $n=16$.</li>
<li>The standard error of the sample mean difference is $\sigma/\sqrt{n}=8/\sqrt{16}=2$ mmHg. Under the null hypothesis, the mean difference is zero, so our observed test statistic is $z=(3.4-0)/2=1.70$. Since $1.70>1.645$, we reject $H_0$. We use $1.645$ because this is a one-sided test. Alternatively, we can calculate the $p$-value directly: for the $z$ statistic $z = 1.70$, we get $\mathbb P(Z\geq 1.70)\approx 0.0446 < 0.05$.

Hence, at the $0.05$ level, we have evidence that the drug lowers blood pressure on average.</li>
<li>The estimated standard error is $s/\sqrt{n}=8/\sqrt{16}=2$ mmHg, so the observed test statistic is again $t=(3.4-0)/2=1.70$. This time we estimated the population standard deviation from the 16 differences, so we compare $1.70$ with the $t$ cutoff for $16-1=15$ degrees of freedom. Since $1.70<1.753$, we fail to reject $H_0$. The estimated mean reduction is still $3.4$ mmHg, but it falls short of the evidence required by the $t$ test at the $0.05$ significance level.</li>
</ol>

</div>
</details>

### Error in Hypothesis Testing

In the train example, we tested whether the C train gets us to Columbus Circle first more often than the A. Even if the two choices are equally likely to win, we could happen to see the C win on 12 of 15 mornings just by chance. Following our calculation, we'd reject the null at a $0.05$ significance level. But in doing so, we've made a mistake. 

We want to define and quantify the mistakes we could make when conducting a hypothesis test.

<div class="callout definition">
<div class="label">Definition: Type I Error, Type II Error</div>

If the null hypothesis is true and we reject it, we make a ***Type I error***. 

If the null hypothesis is false and we fail to reject it, we make a ***Type II error***.

</div>

Type II error is closely related to another concept, called *power*.

<div class="callout definition">
<div class="label">Definition: Statistical Power</div>

For the true mean $\mu_1$ under the alternative hypothesis, write $\beta(\mu_1)$ for the probability that we fail to reject the null&mdash;which we note is the probability of type II error. 

The ***power*** at $\mu_1$ is $1-\beta(\mu_1)$, the probability that we reject $H_0$ when the alternative hypothesis is true.

</div>

If the truth is that the two trains are equally likely to arrive at 59th first and we see 12 or more C train wins, we'd be committing a type I error. If the truth is that the C train is faster and we see 11 or fewer C train wins, we'd be committing a type II error.


### Power and Tradeoffs

It's clear that a larger power is a good thing&mdash;of course we want to maximize the probability of rejecting the null if in truth the alternative is correct.

But how do we increase power? Suppose we design a probably unreasonable test that rejects the null regardless of the data. Given that the alternative is true, what is the probability of rejection? It's exactly 1, because I always reject. What is the probability of type II error? Since I never fail to reject, it's zero. Therefore, the power is one. Is this test powerful? Yes. Is it *good*? In most scenarios, probably not. It ignores the data completely.

Often, we'll see that increasing power means increasing the chance of type *I* error. This is intuitive: if I'm more willing to reject the null, it's also more likely I accidentally reject it when it is in fact true.

Another way to increase power is to increase the sample size $n$. As $n$ increases, the sampling distributions of typical test statistics under the null and alternative hypotheses often become less variable. Smaller overlap between the null and alternative sampling distributions allows us to increase power without sacrificing the significance level.

<!-- <div class="callout example">
<div class="label">Example: Has the Wait at the Help Desk Gotten Longer?</div>

Suppose help-desk waiting times are iid normal with unknown mean $\mu$ and known standard deviation $\sigma=4$ minutes. We plan to record $n=16$ waits and test $H_0:\mu=10$ against $H_1:\mu>10$ at the $0.05$ level.

<ol type="1">
<li>What would a Type I error mean here? Find the sample mean at which we'd start rejecting $H_0$. Use $1.645$ as the 95th percentile of the standard normal.</li>
<li>Suppose the true mean is actually $12$ minutes. Do we change our cutoff? Find the probability of a Type II error and the power at $\mu'=12$. You may use $\Phi(-0.355)\approx 0.361$.</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>We'd conclude that the mean wait exceeds 10 minutes when it really is 10 minutes. The standard error of the sample mean is $4/\sqrt{16}=1$ minute. Under $H_0$, we reject for a sample mean at least $1.645$ standard errors above $10$, so our cutoff is $10+1.645(1)=11.645$ minutes.</li>
<li>We use the same cutoff we chose before seeing the data. What changes is the center of the sampling distribution: $\bar X$ now has mean $12$ and standard error $1$. We miss this increase when $\bar X<11.645$, so $\beta(12)=\Phi((11.645-12)/1)\approx 0.361$. The power is about $1-0.361=0.639$. If the mean really is 12 minutes, we'd detect the increase in about 64% of repeated studies of this size.</li>
</ol>

</div>
</details>

Can we make that power higher while keeping $\alpha=0.05$? We can collect more observations. Let's write $z_q$ for the $q$th quantile of the standard normal, so $z_{0.95}\approx 1.645$, and let $\Phi$ be its CDF. In the upper-tailed test from Lecture 21, we set the cutoff using $\mu_0$ and calculate the chance of missing it using $\mu'$:

$$
c=\mu_0+z_{1-\alpha}\frac{\sigma}{\sqrt n},
\qquad
\beta(\mu')=\mathbb P_{\mu'}(\bar X<c)
=\Phi\left(\frac{c-\mu'}{\sigma/\sqrt n}\right).
$$

For a lower-tailed test the cutoff is $\mu_0-z_{1-\alpha}\sigma/\sqrt n$, and we miss the effect if $\bar X$ falls *above* that cutoff. In either direction, once we choose a particular difference we want to detect, we can plan the sample size.

<div class="callout proposition">
<div class="label">Proposition: Sample Size for a One-Sided $z$ Test</div>

For a normal mean with known $\sigma$, to obtain power at least $1-\beta$ at a specified alternative $\mu'$ in the direction of the test, choose the smallest positive integer $n$ satisfying

$$
n \geq \left(\frac{\sigma(z_{1-\alpha}+z_{1-\beta})}{|\mu'-\mu_0|}\right)^2
$$

for the usual choices $\alpha,\beta<0.5$. For example, to detect a mean wait of $12$ minutes with at least 80% power, use $z_{0.80}\approx 0.842$. We need $n\geq [4(1.645+0.842)/2]^2\approx 24.74$, so we'd plan for **25 waits**.

</div>

What if we run a lot of tests? Suppose five desks all have mean waits of exactly 10 minutes, and we run five independent tests, each with an exact 5% cutoff. The probability of avoiding a false alarm at *every* desk is $0.95^5$. So the probability that at least one desk gets flagged is $1-0.95^5\approx 0.226$. If we only reported the desk with the smallest $p$-value, the reader would never see how many chances we gave ourselves to find a result like that.

### Testing a Population Proportion

<div class="callout definition">
<div class="label">Definition: Large-Sample $z$ Test for a Proportion</div>

Suppose we observe $n$ independent trials with the same success probability $p$, and let $\hat p$ be the sample proportion of successes. To test $H_0:p=p_0$ we use

$$
Z=\frac{\hat p-p_0}{\sqrt{p_0(1-p_0)/n}}.
$$

Under $H_0$, $Z$ is approximately standard normal when the expected counts $np_0$ and $n(1-p_0)$ are both at least 10. Why does $p_0$ appear in the denominator? We're calculating how much $\hat p$ would vary *if the null were true*.

</div>

<div class="callout example">
<div class="label">Example: Is Double-Sided Printing More Popular?</div>

A print shop takes a random sample of $10{,}000$ independent orders and finds that $5{,}100$ requested double-sided printing. The shop wants to know if more than half of orders are double-sided. For a change to its pricing to be worthwhile, the owner would want that proportion to be at least $0.53$.

<ol type="1">
<li>State the hypotheses, check the expected counts, and carry out the test at the $0.05$ level. You may use $\mathbb P(Z\geq 2)\approx 0.0228$ for a standard normal $Z$.</li>
<li>By how many percentage points does the sample proportion exceed $0.50$? Does rejecting $p=0.50$ establish that the owner's target has been met?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="1">
<li>We test $H_0:p=0.50$ against $H_1:p>0.50$. Under the null we'd expect $5{,}000$ orders of each type. The standard error under $H_0$ is $\sqrt{(0.5)(0.5)/10{,}000}=0.005$. We observed $\hat p=0.51$, so $z=(0.51-0.50)/0.005=2$. The upper-tail $p$-value is about $0.0228$, so we reject $H_0$.</li>
<li>The observed excess is one percentage point. The owner wants an excess of at least three percentage points. Our test gives evidence that $p>0.50$. Many values above $0.50$ are still below $0.53$. For a sense of the size of the effect, an approximate 95% interval is $0.51\pm 1.96\sqrt{0.51(0.49)/10{,}000}$, or about $[0.5002,0.5198]$.</li>
</ol>

</div>
</details>

Lecture 21 also gave us a $p$-value for a test we hadn't learned to compute. Under independence of pet ownership and daily exercise, the probability of a chi-squared statistic of $6.0$ or larger was about $0.0143$. At the $0.05$ significance level, we can compare that number to our cutoff and find evidence of an association. The adults chose whether to own pets, so the comparison alone can't tell us what would happen if we gave someone a pet. -->

<!--

<img src="figures/name" alt="Figure-Title" style="display:block; width:90%; max-width:600px; height:auto; margin:1rem auto;">




<div class="callout definition">
<div class="label">Definition: Object to Define</div>

Here is the definition. Here is the list of required properties:

<ol type="i">
  <li>property 1.</li>
  <li>property 2.</li>
  <li>property 3.</li>
</ol>

</div>

We now introduce a proposition.

<div class="callout proposition">
<div class="label">Proposition: Property to Define</div>

Here is the proposition. *This only holds under the described circumstances*. ***We truly want to emphasize this.***

</div>

<details class="collapsible">
<summary>Proof</summary>
<div class="collapsible__content">

Here is the proof of the above proposition.

<details class="collapsible">
<summary>Proof of the sub-proposition</summary>
<div class="collapsible__content">

Here is the sub-proof.

</div>
</details>

</div>
</details>


-->
