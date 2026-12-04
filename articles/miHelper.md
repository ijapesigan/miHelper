# miHelper: Helper Functions to Combine Multiparameter Multiple Imputation Estimates

## Description

Helper functions to combine multiparameter multiple imputation estimates
in R (R Core Team, 2026): a multivariate version of Rubin’s rules
(Rubin, 1987) and the adjustment proposed by Li et al. (1991). Models
are fitted on the imputed data sets from `mice`, `Amelia`, or `norm2`
([`MIFit()`](https://ijapesigan.github.io/miHelper/reference/MIFit.md))
and pooled with
[`MICombine()`](https://ijapesigan.github.io/miHelper/reference/MICombine.md).

## Installation

You can install the development version of `miHelper` from
[GitHub](https://github.com/ijapesigan/miHelper) with:

\
`if`` ``(``!`[`require`](https://rdrr.io/r/base/library.html)`(`[`"pak"`](https://pak.r-lib.org/)`)``)`` `[`install.packages`](https://rdrr.io/r/utils/install.packages.html)`(``"pak"``)`\
`pak``::`[`pkg_install`](https://pak.r-lib.org/reference/pkg_install.html)`(``"ijapesigan/miHelper"``)`

## Example

\
[`library`](https://rdrr.io/r/base/library.html)`(``package ``=`` ``"miHelper"``)`\
`fit`` ``<-`` ``stats``::`[`lm`](https://rdrr.io/r/stats/lm.html)`(`\
`  formula ``=`` ``Temp`` ``~`` ``.``,`\
`  data ``=`` ``datasets``::`[`airquality`](https://rdrr.io/r/datasets/airquality.html)\
`)`\
`M`` ``<-`` ``5`

Fit the model on each imputed data set and combine the estimates. The
data sets are imputed with `mice` (`fun = "mice"`), `Amelia`
(`fun = "amelia"`), or `norm2` (`fun = "mcmcNorm"`).

\
[`set.seed`](https://rdrr.io/r/base/Random.html)`(``seed ``=`` ``42``)`\
`mifit`` ``<-`` `[`MIFit`](https://ijapesigan.github.io/miHelper/reference/MIFit.md)`(`\
`  x ``=`` ``datasets``::`[`airquality`](https://rdrr.io/r/datasets/airquality.html)`,`\
`  fit ``=`` ``fit``,`\
`  fun ``=`` ``"mice"``,`\
`  M ``=`` ``M`\
`)`\
[`MICombine`](https://ijapesigan.github.io/miHelper/reference/MICombine.md)`(``object ``=`` ``mifit``)``$``est`\
`#> (Intercept)       Ozone     Solar.R        Wind       Month         Day `\
`#> 57.35045970  0.15926733  0.01074664 -0.20522722  2.21094346 -0.10323503`

Use the adjustment of Li, Raghunathan, and Rubin (1991).

\
[`MICombine`](https://ijapesigan.github.io/miHelper/reference/MICombine.md)`(`\
`  object ``=`` ``mifit``,`\
`  adj ``=`` ``TRUE`\
`)``$``total_adj`\
`#>              (Intercept)         Ozone       Solar.R          Wind`\
`#> (Intercept) 18.578600206 -3.234197e-02 -7.925712e-03 -0.5276667204`\
`#> Ozone       -0.032341968  5.350116e-04 -5.273774e-05  0.0027073989`\
`#> Solar.R     -0.007925712 -5.273774e-05  4.662853e-05 -0.0001956615`\
`#> Wind        -0.527666720  2.707399e-03 -1.956615e-04  0.0405643841`\
`#> Month       -1.279063267 -8.847681e-04  3.078604e-04  0.0077875099`\
`#> Day         -0.076446059 -7.245176e-05  7.645800e-05 -0.0005366740`\
`#>                     Month           Day`\
`#> (Intercept) -1.2790632674 -7.644606e-02`\
`#> Ozone       -0.0008847681 -7.245176e-05`\
`#> Solar.R      0.0003078604  7.645800e-05`\
`#> Wind         0.0077875099 -5.366740e-04`\
`#> Month        0.1676209088  5.595910e-04`\
`#> Day          0.0005595910  4.217147e-03`

## References

Li, K. H., Raghunathan, T. E., & Rubin, D. B. (1991). Large-sample
significance levels from multiply imputed data using moment-based
statistics and an F reference distribution. *Journal of the American
Statistical Association*, *86*(416), 1065–1073.
<https://doi.org/10.1080/01621459.1991.10475152>

R Core Team. (2026). *R: A language and environment for statistical
computing*. R Foundation for Statistical Computing.
<https://www.R-project.org/>

Rubin, D. B. (1987). *Multiple imputation for nonresponse in surveys*.
John Wiley & Sons, Inc. <https://doi.org/10.1002/9780470316696>
