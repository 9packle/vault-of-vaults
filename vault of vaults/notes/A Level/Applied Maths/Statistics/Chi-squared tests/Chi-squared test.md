To conduct this test, we must first work out $\chi^2$, which is given by
$$
\chi^2 = \sum \frac{(O - E)^2}{E}
$$
where $O$ and $E$ are the observed and expected frequencies respectively.

This value can then be compared to the table value; if the calculated value is bigger then the null hypothesis should be rejected, and vice versa.

The $\chi^2$ distribution is also affected by degrees of freedom, which counts how many of the frequencies are free to vary once the constraints on them are fixed. They decide which $\chi^2$ $distribution you compare your test statistic against, so they affect the critical value.

For $2 \times 2$ contingency tables, greater accuracy with the $\chi^2$ test is achieved by applying the continuity correction:
$$
\chi^2 = \sum \frac{(|O - E| - 0.5)^2}{E}
$$
This is because the $\chi^2$ distribution is continuous while the observed and expected frequencies are discrete.


However, if $E < 5$, this frequency must be merged together with another group since this would no longer be accurately modelled by the $\chi^2$ distribution.

[[Goodness-of-fit test]]