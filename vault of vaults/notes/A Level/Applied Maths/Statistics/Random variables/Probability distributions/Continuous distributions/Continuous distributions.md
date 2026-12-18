For continuous distributions when we talk about $P(X=x)$ we are actually talking about the probability that $x-0.5 \leq X \leq x+0.5$ since $X$ can take any value continuously in the interval. 

For continuous distributions' probability density functions (generally represented by $f(x)$),
$$
\int _{-\infty} ^{\infty} f(x)dx = 1
$$
For the mean and variance,
$$
\mu = \int xf(x)dx
$$
$$
\sigma^2 = \int x^2f(x)dx - \left(\int xf(x)dx \right)^2
$$
Also,
$$
E(g(X)) = \int g(x)f(x)dx
$$
Where $g(x)$ is a function of $X$.

To find the cumulative distribution function (usually represented as $F(x)$) from a probability density function $f(x)$ we should integrate:
$$
F(x) = P(X=x) = \int _{-\infty} ^x f(t)dt
$$
