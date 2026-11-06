<div class="solution-visibility" data-show-solutions="true"></div>

## Estimation

One of the classical statistical problems is ***estimation***.

This is finally the start of the *statistics* part of this course. A common cute description of the difference between probability and statistics is the following: suppose we have an urn with differently colored balls, and we draw one of them. In probability, we know what's in the urn and want to know what's in our hand. In statistics, we can see what's in our hand and want to know what's in the urn.

<a id="definition:estimand-estimator-estimate"></a>
<div class="callout definition">
<div class="label">Definition: Estimand, Estimator, Estimate</div>

Let $\theta$ be an unknown parameter of some distribution that we want to estimate and suppose that we are given data from this distribution.

Then $\theta$ is the ***estimand***, our chosen function of the data used to estimate $\theta$ is the ***estimator***, and the actual value the estimator takes is the ***estimate***.

</div>

The difference between an estimator and an estimate is a critical point to understand that'll save you a lot of confusion as the class continues. We'll return to this discussion once we see some concrete examples of estimators.

### The Estimand: An Unknown Parameter

We've seen several examples of parametric families: these are families of distributions where one or more of the *parameters* of the family can range over many values.

<div class="callout example">
<div class="label">Example: Parameter Estimation</div>

The following are examples of unknown parameters we may want to estimate.

<ol type="1">
  <li>The normal distribution $\mathcal N(\mu, \sigma^2)$. We could consider the mean $\mu$ to be unknown while $\sigma^2$ is known; we could consider the mean $\mu$ to be known while $\sigma^2$ is unknown, and we could consider both to be unknown.</li>
  <li>The exponential distribution $\operatorname{Exp}(\lambda)$. The rate parameter $\lambda$ would be unknown.</li>
  <li>The uniform distribution $\operatorname{Unif}([0, \theta])$. We would consider $\theta$ to be unknown.</li>
  <li>The binomial distribution $\operatorname{Bin}(n, \rho)$ considers $n$ to be known and $\rho$ to be the parameter to estimate.</li>
</ol>

What values can each of these parameters take?

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We use the definitions of the parametric families to determine what values the parameters can take.

<ol type="1">
<li>If $\mu$ is unknown, $\mu \in (-\infty, \infty)$ can be any real number. If $\sigma^2$ is unknown, $\sigma^2 > 0$ needs to be positive for the distribution to not be degenerate.</li>
<li>We need that $\lambda > 0$.</li>
<li>We need that $\theta > 0$ for the distribution to not be degenerate.</li>
<li>We need that $\rho \in (0, 1)$ for the distribution not to be degenerate, as $\rho$ is a probability.</li>

</ol>


</div>
</details>


Whether a parameter is considered "known" or "unknown" is generally *not* a mathematical principle, but rather a problem-specific determination. Sometimes we'll even need to consider particular parameters to be known just to make the problem easier or doable at all.

Why would we want to estimate a parameter? If we're an election forecaster and consider individual voting decisions to be well-approximated by a Bernoulli distribution, we can estimate the probability a given person will vote. If we're an MTA planner and consider train arrival times to be well-approximated by an exponential distribution, we can estimate how long the average person needs to wait. If we consider the effect of a drug on a patient's blood pressure to be well-approximated by a normal distribution, we can estimate the mean to see how effective the drug is on average.

Now that we have some motivation for estimation, let's look at methods.

### Estimators: Functions of the Data

Without data, we can't do anything to estimate the unknown parameter(s). Hence, we'll typically examine data that form a *sample* from the population.

We'll typically look at a sample of $n$ data points, $X_1, X_2, X_3, \ldots, X_n$. Oftentimes we'll consider this sample to be independent and identically distributed.

<div class="callout definition">
<div class="label">Definition: Independent and Identically Distributed</div>

Let $\{X_1, X_2, \ldots, X_n\}$ be a sample. We say that the data are ***independent and identically distributed*** if all the data $X_i$ are independent and all have the same distribution.

</div>

Don't be confused by "identically distributed." This does *not* mean that the data have the same values. This means that, as random variables, each element in the sample comes from the *same distribution*.

<div class="callout example">
<div class="label">Example: Identically Distributed</div>

Two random variables $X_1 \sim \mathcal N(0, 1)$ and $X_2 \sim \mathcal N(0, 1)$ are identically distributed. It does not matter if $X_1$ and $X_2$ are related: in both extremes&mdash;one where they're independent and the other where $X_1 = X_2$ exactly&mdash;$X_1$ and $X_2$ are identically distributed.

If $X_1 \sim \operatorname{Unif}([0, 1])$ and $X_2 \sim \operatorname{Exp}(2)$, then $X_1$ and $X_2$ are *not* identically distributed. They could still be independent.

Even if the two random variables come from the same family, they need not be identically distributed: suppose $X_1 \sim \mathcal N(0, 1)$ and $X_2 \sim \mathcal N(0, 2)$. Then $X_1$ and $X_2$ are *not* identically distributed.

</div>

For a given sample $X_1, X_2,\ldots, X_n$, the estimator, as stated in [Definition](#definition:estimand-estimator-estimate), will be a function of the data. In particular, it *cannot* depend on unknown parameters we want to estimate. It can depend on the *size* of the sample, $n$.

Because we have specified a distribution for the sample $X_1, X_2, \ldots, X_n$, our chosen estimator, which is a function of those random variables, will also have a distribution of its own.

<div class="callout definition">
<div class="label">Definition: Sampling Distribution</div>

Suppose a sample $X_1, X_2, \ldots, X_n$ has a joint distribution $P_n(\theta)$, where $\theta$ is the unknown parameter of interest. Then the distribution of an estimator $\hat \theta\,(X_1, X_2, \ldots, X_n)$ is called the ***sampling distribution***.

</div>

The principle is simple: the data are random, so a function of the data is also random. Anything random has a distribution. Hence, the estimator, being a function of the data (which are random), has its own distribution.

For many distributions, as we have been discussing, we can identify the mean and variance. This also holds for the estimator.

<div class="callout definition">
<div class="label">Definition: Mean, Variance, Standard Error of an Estimator</div>

Let $\theta$ be an unknown parameter, and let $X_1, X_2, \ldots, X_n$ be a sample of data from a distribution depending on $\theta$. Let $\hat\theta\,(X_1, X_2,\ldots, X_n)$ be an estimator with finite variance. Then its ***mean***, ***variance***, and ***standard error*** are

$$
\mathbb E[\hat\theta], \qquad \operatorname{Var}(\hat\theta), \qquad \operatorname{SE}(\hat\theta) := \sqrt{\operatorname{Var}(\hat\theta)}.
$$

</div>

The mean and variance are familiar quantities, but the standard deviation of the sampling distribution (the distribution of the estimator $\hat\theta$) has a special name: the standard error. The reason for this terminology is the following: we often expect that a well-chosen estimator is, on average, on the mark or at least close. What remains to be discussed is how *variable* our estimator is, which is what the standard error can tell us.

### Estimating the Mean and Variance

Two of the most important quantities that we typically want to estimate for a distribution are the mean and variance.

For $n\geq 2$, the "canonical" estimators for mean and variance are, respectively,

$$
\bar X_n := \frac{1}{n} \sum_{i = 1}^n X_i, \qquad S^2 := \frac{1}{n-1} \sum_{i = 1}^n (X_i - \bar X_n)^2.
$$

<div class="callout example">
<div class="label">Example: Sample Mean and Variance for the Normal Distribution</div>

The simplest case is the normal distribution: let $X_1, X_2,\ldots, X_n \overset{\mathrm{iid}}{\sim} \mathcal N(\mu, \sigma^2)$ be a sample. Suppose that $\mu$ and $\sigma^2$ are both unknown.

What is the sampling distribution of $\bar X_n$? It turns out also to be normal&mdash;in fact, the sum of any two independent normals is normal with mean and variance equal to the sums of the means and variances of the two normals. For our sample mean, let's calculate its mean:

$$
\mathbb E[\bar X_n] = \frac{1}{n} \sum_{i = 1}^n \mathbb E[X_i] = \frac{1}{n} (n\mu) = \mu.
$$

And its variance:

$$
\operatorname{Var}(\bar X_n) = \operatorname{Var}\left(\frac{1}{n} \sum_{i = 1}^n X_i\right) = \frac{1}{n^2}\sum_{i = 1}^n\operatorname{Var}\left(X_i\right) = \frac{1}{n^2} \left(n\sigma^2\right) = \frac{\sigma^2}{n}.
$$

Hence, we have that the sampling distribution of the sample mean is

$$
\bar X_n \sim \mathcal N\left(\mu, \frac{\sigma^2}{n}\right).
$$

The sampling distribution parameters are $\mu$ and $\sigma^2/n$. These are both functions of the *original* unknown parameters $\mu$ and $\sigma^2$.

The standard error of the sample mean is the square root of the variance: $\operatorname{SE}(\bar X_n) = \sqrt{\frac{\sigma^2}{n}} = \frac{\sigma}{\sqrt{n}}$.

As we stated at the beginning, we're assuming that $\mu$ and $\sigma^2$ are *both* unknown. What if we *want* to know the variance of our estimator, as is often the case? We'll have to estimate it.

The method of plugging in an estimator for an unknown parameter is known as *plug-in estimation*. In this case, to get an estimator for the standard error, we can plug in the estimator $S^2$ for $\sigma^2$. The estimator for the standard error is thus

$$
\widehat {\operatorname{SE}}(\bar X_n) = \sqrt{\frac{S^2}{n}}.
$$


</div>

It's easy to get the ideas of distribution, parameters, estimands, estimators, sampling distribution, sample mean/variance/standard deviation, and standard error mixed up. Let's do an exercise to make sure we understand the distinctions between these concepts.

The overall idea, though, is that for every unknown parameter, we can develop an estimator for it.




<div class="callout example">
<div class="label">Example: What's Random?</div>

Let's play a little game to check whether we understand estimators, estimands, and estimates.

Suppose I have an iid sample $X_1, X_2, \ldots, X_n$ from a distribution depending on an unknown parameter $\theta$, which I want to estimate.

<ol type="1">

<li>Is $X_1$ random?</li>
<li>Is $X_1 + X_2$ random?</li>
<li>Is $\max\{X_1, X_2, \ldots, X_n\}$ random?</li>
<li>Is $\mathbb E[X_1]$ random?</li>
<li>Is $\mathbb E\left[X_1 + X_2 + \ldots + X_n\right]$ random?</li>
<li>When it exists, is $\operatorname{SE}(X_1 + X_2 + \ldots + X_n)$ random?</li>
<li>For $n\geq 2$, if the variance of the distribution of each $X_i$ is unknown, is my estimator for the standard deviation $\sqrt{\frac{1}{n-1}\sum_{i = 1}^n (X_i - \bar X_n)^2}$ random?</li>
<li>Is $\theta$ random?</li>
<li>Is $\theta + 2$ random?</li>
<li>Is $\theta + X_1$ random?</li>
<li>Suppose my sample of six data points $X_1, X_2, X_3, X_4, X_5, X_6$ turns out to be $(1, 3, 2, 5, 1, 4)$. Is $x_1 + x_2 = 1 + 3$ random?</li>
<li>For the same sample as above, is the average of this sample $(1 + 3 + 2 + 5 + 1 + 4)/6$ random?</li>

</ol>

</div>

<details class="collapsible">
<summary>Solution</summary>
<div class="collapsible__content">

We state whether each quantity above is random or not random.

<ol type="1">

<li>$X_1$ is a random variable and hence random.</li>
<li>$X_1 + X_2$ is a function of random variables and hence random.</li>
<li>The max is still a function of random variables and hence random.</li>
<li>The expectation of the random variable $X_1$ is just a constant and not random.</li>
<li>The expectation of the sample's sum is a constant and not random.</li>
<li>The standard error of an estimator is the standard deviation of a function of the random variables and is not random.</li>
<li>The estimator is a function of the data comprising random variables and is thus random.</li>
<li>The parameter itself is not random.</li>
<li>The parameter plus a constant is not random.</li>
<li>The parameter plus a random variable is random.</li>
<li>The realization of $x_1 = 1$ and $x_2 = 3$ gives that $x_1 + x_2 = 4$. The number 4 is a *realization*, a constant, and is not random. $X_1 + X_2$ is a function of random quantities $X_1$ and $X_2$, but given the realizations of these two random quantities, the actual sum of the numbers is no longer random.</li>

<li>The *sample mean* is an estimator and a function of the data and hence random, and the specific value it takes for a given sample is the estimate and *nonrandom*&mdash;it's just a number.</li>

</ol>

Overall, the estimator, a generic function of the random variables, is random. Any particular realization is just a number and *not* random. We therefore cannot make probability statements such as "the probability that my estimate $\hat\theta_n = 2$ is close to the truth $\theta$ is high" about the realized values (estimates).

</div>
</details>


## Properties of Estimators

What properties could we want from an estimator?

<ol type="1">

<li>We're more likely to be closer and closer to the truth the more information we're given: this means that, as the sample size increases, we want to be able to say that we're getting closer and closer to the truth (the true parameter).</li>

<li>We're exactly correct on *average*: averaging over all samples we could get, our estimator is "expected" to be equal to the true parameter.</li>

<li>We're unlikely to see massive swings in the estimate: we want our estimator to be relatively *stable*, or have low *variance*, so that a suboptimal sample doesn't cause our estimate to be wildly off the mark.</li>

</ol>

Let's take a look at each of these desirable properties more formally, but before that, let's review two basic properties of mean and variance.

<div class="callout proposition">
<div class="label">Proposition: Linearity of Expectation</div>

Let $X_1, X_2, \ldots, X_n$ be a sample with finite expectations. Then

$$
\mathbb E[X_1 + X_2 + \ldots + X_n] = \mathbb E[X_1] + \mathbb E[X_2] + \ldots + \mathbb E[X_n].
$$

</div>

Note that this holds regardless of whether $X_1, X_2, \ldots, X_n$ are independent.

<div class="callout proposition">
<div class="label">Proposition: Additivity of Variance Under Independence</div>

Let $X_1, X_2, \ldots, X_n$ be a sample of independent random variables with finite second moments. Then

$$
\operatorname{Var}(X_1 + X_2 + \ldots + X_n) = \operatorname{Var}(X_1) + \operatorname{Var}(X_2) + \ldots + \operatorname{Var}(X_n).
$$

</div>

This *does* require independence.


### Consistency

The first property is that, as we get more data, our estimator should get better and better. This means, mathematically, that our estimator's distribution is shrinking around the true parameter. The rigorous characterization is called *consistency*.

<div class="callout definition">
<div class="label">Definition: Consistency of an Estimator</div>

Let $\theta$ be a parameter we aim to estimate, and let $X_1, X_2,\ldots, X_n$ be a sample. An estimator (a sequence indexed by $n$) $\hat\theta_n$ is called ***consistent*** if, for every $\epsilon > 0$,

$$
\mathbb P\bigl(|\hat \theta_n-\theta|>\epsilon\bigr)\to 0
$$

as $n \to \infty$.

</div>

The sample mean of an iid sample is a consistent estimator for the population mean, provided it exists. This result is called the *weak law of large numbers*.

<div class="callout theorem">
<div class="label">Theorem: The Weak Law of Large Numbers</div>

Let $X_1, X_2, \ldots, X_n$ be an iid sample from a distribution with finite expectation $\mathbb E[X_1]$. Then, for the sample mean $\bar X_n$, for any $\epsilon > 0$,

$$
\mathbb P\bigl(|\bar X_n - \mathbb E[X_1]| > \epsilon \bigr) \to 0
$$

as $n \to \infty$.

</div>

How do I read the expression above? The quantity inside the probability is $|\bar X_n - \mathbb E[X_1]| > \epsilon$. This expression denotes the event that our estimator $\bar X_n$ is more than $\epsilon$ away from the true population mean $\mathbb E[X_1]$ (the absolute difference between the estimator and estimand is more than $\epsilon$). We then take the probability of this event occurring&mdash;and the theorem tells us that this probability goes to zero regardless of how small a fixed $\epsilon$ is, as long as $n \to \infty$.

Hence, given an iid sample from a distribution with finite expectation, the sample mean is a good estimator for the population mean in the sense that, as the sample size grows large, we have that our estimator has a very high probability of being very close to the true parameter.


### Unbiasedness

Our estimator, again, is a random quantity and has its own mean (provided the expectation is finite). We can ask: is this expectation "correct" for estimating our parameter?

<div class="callout definition">
<div class="label">Definition: Unbiasedness</div>

Let $\theta$ be an unknown parameter and let $\hat\theta_n$ be an estimator for $\theta$. Then $\hat\theta_n$ is an ***unbiased*** estimator for $\theta$ if

$$
\mathbb E[\hat\theta_n] = \theta.
$$

</div>

Let's look at a few examples of unbiased estimators.

<div class="callout example">
<div class="label">Example: Unbiased Estimators</div>

<ol type="1">
<li>The sample mean of an identically distributed sample $X_1, X_2, \ldots, X_n$ with finite expectation is an unbiased estimator for the population mean $\mathbb E[X_1]$:

$$
\mathbb E\left[\frac{1}{n}\sum_{i = 1}^n X_i\right] = \frac{1}{n} \sum_{i = 1}^n \mathbb E[X_i] = \frac{1}{n} \left(n\cdot \mathbb E[X_1]\right) = \mathbb E[X_1].
$$

Note that this holds regardless of whether the sample has independent data.
</li>

<li>The sample variance of an iid sample with $n\geq 2$

$$
S^2 := \frac{1}{n-1} \sum_{i = 1}^n (X_i - \bar X_n)^2
$$

is an unbiased estimator for the population variance of a distribution with a finite second moment.</li>

<li>For the uniform distribution $\operatorname{Unif}([0,\theta])$, the estimator $\hat\theta_n := \max\{X_1, X_2, \ldots, X_n\}$ using an iid sample is *not* unbiased for $\theta$. The estimator

$$
\hat\theta_n = \frac{n+1}{n} \bigg(\max \{X_1, X_2, \ldots, X_n\}\bigg)
$$

is unbiased for estimating $\theta$.</li>
</ol>
</div>

If we have many unbiased estimators, which one should we choose? If one estimator has smaller variance uniformly over all possible values of the parameter, it would be natural to choose that one.


<div class="callout example">
<div class="label">Example: Poisson Distribution</div>

Suppose I have an iid sample $X_1, X_2, \ldots, X_n \overset{\mathrm{iid}}{\sim} \operatorname{Poisson}(\lambda)$.

The pmf of a Poisson random variable is

$$
\mathbb P(X = x) = \frac{e^{-\lambda}\lambda^x}{x!} \cdot \mathbf 1_{x \in \mathbb N_0}.
$$

A special property of the Poisson distribution is that its mean is equal to its variance. Which estimator should we choose, then: the sample mean $\bar X_n$ or the sample variance $S^2$?

Both are unbiased. Hence, let's check the variances:

$$
\operatorname{Var}(\bar X_n) = \frac{\lambda}{n}, \qquad \operatorname{Var}(S^2) = \frac{\lambda}{n} + \frac{2\lambda^2}{n-1}.
$$

The variance of the sample mean is smaller over *all* possible values of $\lambda > 0$, so we choose $\bar X_n$.

</div>

It seems like the sample mean is always a good choice for the population mean! In what scenarios is it better than other estimators, and in what scenarios might we choose something else?

It turns out that, in many cases where the data are iid from a distribution with a mean we want to estimate, the sample mean is the best we can do in terms of both unbiasedness and small variance.

<div class="callout example">
<div class="label">Example: Sample Median</div>

Suppose I have an iid sample $X_1, X_2, \ldots, X_n \overset{\mathrm{iid}}{\sim} \mathcal N(\mu, \sigma^2)$. For odd $n$, the sample median $M_n := \operatorname{Med}(X_1, X_2, \ldots, X_n)$ turns out to be unbiased and has the following approximate variance as $n$ grows large:

$$
\operatorname{Var}(M_n) \approx \frac{\pi\sigma^2}{2n}.
$$

Recall that $\bar X_n$ has variance $\sigma^2/n$. It seems, then, as $n\rightarrow \infty$, that $\bar X_n$ is still preferable.

When might we want to use the sample median?

Suppose I have data $X_1, X_2, \ldots, X_n$ where $80\%$ of the data are iid $\mathcal N(0, \frac{1}{100})$, and $20\%$ of the data are $10,000$ with probability $1/2$ and $-10,000$ with probability $1/2$. Should I use the sample mean? No! The outliers&mdash;the data points that are $\pm 10,000$&mdash;will affect my estimate (unless they cancel out exactly&mdash;but why take that chance?). The sample median would be a more stable estimate.

We could also take a *trimmed mean*, for example, where we cut away the top $10\%$ and bottom $10\%$ of the data.

</div>

In summary, which estimator we should choose depends on the scenario. Certain estimators are simple and have lots of theory to back them up but require certain assumptions (iid, for example). Other estimators are not as good in general settings but are a very good choice for specific scenarios. The field of statistics is often meant to be *practically* useful, so judgment should be exercised in choosing an estimator.

## The Central Limit Theorem

The central limit theorem is, as its name suggests, *central* to all of statistics and every field, subject, or domain that uses statistics.

Recall that the sample mean is a random variable because it's a function of the sample. It therefore has a distribution, the sampling distribution. What does this sampling distribution look like, particularly when the sample has iid elements?

It turns out that this sampling distribution, as $n\to\infty$ and after some shifting and scaling, is approximately *normal*! How crazy.

<div class="callout theorem">
<div class="label">Theorem: Central Limit Theorem</div>

Let $X_1,X_2,\ldots,X_n$ be iid random variables with $\mathbb E[X_i]=\mu$ and $\operatorname{Var}(X_i)=\sigma^2<\infty$,
where $\sigma^2>0$. Define the sample mean as

$$
\bar X_n:=\frac{1}{n}\sum_{i=1}^n X_i.
$$

Then, as $n\to\infty$,

$$
\frac{\sqrt n(\bar X_n-\mu)}{\sigma}
\xrightarrow{d}
\mathcal N(0,1).
$$

</div>

What this means is that the random variable $\sqrt{n}(\bar X_n - \mu)/\sigma$ *converges in distribution* to the standard normal distribution: its distribution looks "more and more normal" as $n$ grows large.

A heuristic/rule of thumb is that when $n \geq 30$, for most distributions we'll work with, the sample mean is approximately normal.

Why do we care about this result? It turns out that the sampling distribution of even simple estimators such as the sample mean is not always easy to compute, especially when the distribution is strangely shaped. But no matter how strange the shape is, the CLT tells us that if the second moment of the distribution is finite, the sample mean is approximately normally distributed for large $n$.

How do we interpret each of the terms in the CLT? $\bar X_n - \mu$ is reasonably easy to understand: we subtract off the true mean from our estimator, and the distribution is centered at zero. As we discussed above, we should want that the variance of our estimator as $n\to\infty$ decreases to zero. The scaling $\sqrt{n}$ in the numerator is to "counteract" the effect of the variance of the estimator $\bar X_n$ shrinking. This formula should look *very* familiar, especially if we rewrite it in the following way:

$$
\frac{\bar X_n - \mu}{\left(\frac{\sigma}{\sqrt{n}}\right)} \xrightarrow{d} \mathcal N(0, 1).
$$

Recall that, for an arbitrary normally distributed random variable $X \sim \mathcal N(\mu, \sigma^2)$, we have that

$$
\frac{X - \mu}{\sigma} \sim \mathcal N(0, 1).
$$

Subtracting off the mean and dividing by the standard deviation is what *standardizes* the normal distribution. Similarly, here, we have that the sampling distribution of $\bar X_n$ has mean $\mu$ and variance ${\sigma^2}/{n}$, so subtracting off $\mu$ and dividing by $\sigma/\sqrt n$ is precisely what we need to standardize the variable and make it comparable to $\mathcal N(0, 1)$.


<!--
## Method of Moments \& Maximum Likelihood Estimation

The concept of *likelihood* encapsulates the idea we introduced earlier with the urn metaphor.

How do we interpret the likelihood? In probability, with random variables and distributions, we consider a parameter $\theta$ to be a fixed value and the data to have a distribution defined using $\theta$. We're going to reverse this: the likelihood is defined as a function of the unknown parameter $\theta$. In statistics, therefore, we consider the data to be given and the unknown parameter to be the variable.

-->







<!--

<img src="figures/name" alt="Figure-Title" style="display:block; width:90%; max-width:600px; height:auto; margin:1rem auto;">




<div class="callout definition">
<div class="label">Definition: Object to Define</div>

Here is the definition. Here are the list of required properties:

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
