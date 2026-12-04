<div class="solution-visibility" data-show-solutions="false"></div>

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

Is this the right thing to do? The computed interval for every sample can now be of a different width, since how much we add and subtract from the sample mean is also random&mdash;the sample standard deviation fluctuates across samples. Does this interval still cover the truth with the same probability?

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

<!-- ### Bootstrapping: When There's no Neat Formula

Bootstrapping is a useful technique when we're unwilling to use the central limit theorem to derive a neat formula for a confidence interval. Perhaps we think that it's unreasonable or unrealistic to use the CLT for a specific scenario.

<div class="callout definition">
<div class="label">Definition: Bootstrap Resample</div>

For an iid sample of size $n$, a ***bootstrap resample*** consists of $n$ draws *with replacement* from the observed records. On each draw, each of the $n$ records has probability $1/n$ of being selected. Calculate the statistic of interest on the resample. Repeat this process $B$ times, starting from the original data each time. The distribution of the statistic across all possible resamples is its ***bootstrap distribution***. We approximate it with the $B$ values we saved.

</div>

<div class="callout example">
<div class="label">Example: How Often Is the Longest Repair the Median?</div>

Observed times (minutes): $10,\ 15,\ 35$.

<ol type="i">
<li>Suppose our first resample is $35, 10, 35$. What number do we save? What would we get if we drew all three records *without* replacement?</li>
<li>How many times must we draw $35$ for it to be the median? Find the probability that this happens.</li>
<li>Use the same reasoning for $10$. What probability is left for a median of $15$?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

<ol type="i">
<li>In increasing order, the times are $10,35,35$, so we save $35$ minutes. Without replacement, we'd get the three original records every time, and every median would be $15$.</li>
<li>We need at least two draws of $35$. Each draw has probability $1/3$ of giving us $35$. There are three choices for where the other time goes if we draw $35$ exactly twice. The probability of a median of $35$ is therefore $3(1/3)^2(2/3)+(1/3)^3=7/27$.</li>
<li>A median of $10$ also requires drawing that time at least twice, so it has probability $7/27$. The median is $15$ with the remaining probability, $1-2(7/27)=13/27$.</li>
</ol>

</div>
</details>

With a larger sample, it can be easier to simulate the resamples. The standard deviation of the saved medians gives us a ***bootstrap estimate of the standard error*** of the sample median. Why use that standard deviation directly? Each value we saved already represents the median of a whole resample.

In Lecture 18, we also used the 2.5th and 97.5th percentiles of the bootstrap distribution as the endpoints of a ***percentile bootstrap interval***. What would those percentiles be for the bike repairs? More than $2.5\%$ of the medians equal $10$, the smallest possible value, and more than $2.5\%$ equal $35$, the largest. So the percentile interval is $[10,35]$ minutes. If we ran a million resamples, we'd know those bootstrap probabilities very accurately. We'd still have measured only three actual repairs.

<div class="callout example">
<div class="label">Example: Ten Library Books, All Returned on Time</div>

Suppose we independently sample ten library loans from a population in which each loan has the same probability $p$ of being returned late. All ten books were returned on time. We want a percentile bootstrap interval for $p$.

<ol type="i">
<li>What proportion of the ten books were late? What proportion will be late in each bootstrap resample? Give the resulting interval.</li>
<li>Suppose the true proportion is actually $p=0.1$. What is the probability that our original sample contains no late returns? Could drawing more bootstrap resamples fix the interval we got?</li>
</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

The observed proportion is zero. Every record we can resample says “on time,” so every resample proportion is zero and the interval is $[0,0]$.

Even if one in ten loans is late on average, the probability that ten independent loans are all on time is $(0.9)^{10}\approx 0.35$. Every such sample produces an interval that misses $0.1$. Drawing more resamples from these same records always gives us zero again. A fresh sample from the library could include a late return.

</div>
</details> -->

### Where is the Randomness?

Let's pause to make sure we understand the source of randomness and what the confidence level actually means.

Suppose we have a normal distribution with an unknown mean and we use the sample mean as our estimator. For a specific random sample of size $n = 42$, suppose we obtain an estimate of $2.4$ and a known standard error of $0.5$. We then use the normal model and compute a 95% confidence interval of $[1.42, 3.38]$ using the $z$ value $1.96$. 

Should we claim that there's a probability of .95 that the true parameter lies in the interval $[1.42, 3.38]$?

No. The interval $[1.42, 3.38]$ is a real interval with two real endpoints, so either the true parameter is in the interval or it's not. There's no randomness; we simply don't *know* the truth. Where does the 95% probability come from then? It comes from the fact that the interval, which is defined as $[\bar X -1.96 \cdot 0.5, \bar X + 1.96 \cdot 0.5]$, is itself random. For every specific random sample of the same size, $n = 42$, we can compute the sample mean $\bar X$ and construct the confidence interval $[\bar X -1.96 \cdot 0.5, \bar X + 1.96 \cdot 0.5]$. This interval thus *changes* with the estimator, which is itself random, and the random interval is what we claim covers the truth with a probability of approximately $0.95$.



## Hypothesis Testing

How can we use statistics in a practical way to judge a claim? One such framework is *hypothesis testing*. We set up a hypothesis, collect data, and ask ourselves whether the data support the hypothesis or not. Specifically, we do this not by asking "How likely is my hypothesis to be true?", as my hypothesis is either true or not true and does not involve probability, but rather "How likely am I to see the data that I gathered *if* the hypothesis were true?"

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
<li>The estimated standard error is $s/\sqrt{n}=8/\sqrt{16}=2$ mmHg, so the observed test statistic is again $t=(3.4-0)/2=1.70$. This time we estimated the population standard deviation from the 16 differences, so we compare $1.70$ with the $t$ cutoff for $16-1=15$ degrees of freedom. Since $1.70<1.753$, we fail to reject $H_0$. The estimated mean reduction is still $3.4$ mmHg, but it falls short of the evidence required by the $t$ test at the $0.05$ level.</li>
</ol>

</div>
</details>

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
