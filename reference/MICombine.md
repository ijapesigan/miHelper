# Combine Multiple Imputation Estimates and Sampling Covariance Matrix

Combine Multiple Imputation Estimates and Sampling Covariance Matrix

## Usage

``` r
MICombine(object, adj = FALSE)
```

## Arguments

- object:

  Object of class `mifit`, that is, the output of the
  [`MIFit()`](https://ijapesigan.github.io/miHelper/reference/MIFit.md)
  function.

- adj:

  Logical. If `adj = TRUE`, use Li, Raghunathan, and Rubin (1991)
  adjustment.

## Value

Returns a list with the following elements:

- `M`:

  Number of imputations \\(M\\).

- `est`:

  Vector of pooled coefficients/parameter estimates
  \\(\bar{\boldsymbol{\theta}}\\).

- `within`:

  Covariance within imputations \\(\boldsymbol{V}\_{\mathrm{within}}\\).

- `between`:

  Covariance between imputations
  \\(\boldsymbol{V}\_{\mathrm{between}}\\).

- `total`:

  Total covariance matrix \\(\boldsymbol{V}\_{\mathrm{total}}\\).

- `ariv`:

  Average relative increase in variance (`NA` if `adj = FALSE`).

- `total_adj`:

  Adjusted total covariance matrix
  \\(\tilde{\boldsymbol{V}}\_{\mathrm{total}}\\) (`NA` if
  `adj = FALSE`).

## Details

The pooled vector of parameter estimates is given by \$\$
\bar{\boldsymbol{\theta}} = M^{-1} \sum\_{m = 1}^{M}
\hat{\boldsymbol{\theta}}\_{m} \$\$ where \\(M\\) is the number of
imputations, \\(m = \left\\{ 1, 2, \cdots, M \right\\}\\), and
\\(\hat{\boldsymbol{\theta}}\_{m}\\) is the vector of parameter
estimates for the \\(m^{\mathrm{th}}\\) imputation.

The pooled or total sampling variance-covariance matrix consists of
combining between and within imputation variances given by \$\$
\boldsymbol{V}\_{\mathrm{within}} = M^{-1} \sum\_{m = 1}^{M}
\operatorname{Var} \left( \hat{\boldsymbol{\theta}}\_{m} \right) \$\$

\$\$ \boldsymbol{V}\_{\mathrm{between}} = \left( M - 1 \right)^{-1}
\sum\_{m = 1}^{M} \left( \hat{\boldsymbol{\theta}}\_{m} -
\bar{\boldsymbol{\theta}} \right) \left(
\hat{\boldsymbol{\theta}}\_{m} - \bar{\boldsymbol{\theta}}
\right)^{\prime} \$\$

\$\$ \boldsymbol{V}\_{\mathrm{total}} =
\boldsymbol{V}\_{\mathrm{within}} + \boldsymbol{V}\_{\mathrm{between}} +
M^{-1} \boldsymbol{V}\_{\mathrm{between}} . \$\$

An alternative total variance was introduced by Li, Raghunathan, and
Rubin (1991) and is given by \$\$
\tilde{\boldsymbol{V}}\_{\mathrm{total}} = \left( 1 +
\operatorname{ARIV} \right) \boldsymbol{V}\_{\mathrm{within}} \$\$ where
\\(\operatorname{ARIV}\\) is given by \$\$ \operatorname{ARIV} = \frac{
\left( 1 + M^{-1} \right) \operatorname{tr} \left(
\boldsymbol{V}\_{\mathrm{between}}
\boldsymbol{V}\_{\mathrm{within}}^{-1} \right) }{ k } . \$\$

## References

Li, K. H., Raghunathan, T. E., & Rubin, D. B. (1991). Large-sample
significance levels from multiply imputed data using moment-based
statistics and an F reference distribution. *Journal of the American
Statistical Association*, 86 (416), 1065–1073.
[doi:10.1080/01621459.1991.10475152](https://doi.org/10.1080/01621459.1991.10475152)

Rubin, D. B. (1987). *Multiple imputation for nonresponse in surveys*.
John Wiley & Sons, Inc.
[doi:10.1002/9780470316696](https://doi.org/10.1002/9780470316696)

## See also

Other Multiple Imputation Helper Functions:
[`MI2List()`](https://ijapesigan.github.io/miHelper/reference/MI2List.md),
[`MIFit()`](https://ijapesigan.github.io/miHelper/reference/MIFit.md)

## Author

Ivan Jacob Agaloos Pesigan

## Examples

``` r
fit <- lm(Temp ~ ., data = airquality)
set.seed(42)
mifit <- MIFit(
  x = airquality,
  fit = fit,
  fun = "mice",
  M = 3
)
MICombine(mifit)
#> $M
#> [1] 3
#> 
#> $est
#> (Intercept)       Ozone     Solar.R        Wind       Month         Day 
#>  58.8019047   0.1539668   0.0116391  -0.2952506   2.1586212  -0.1019108 
#> 
#> $within
#>              (Intercept)         Ozone       Solar.R          Wind
#> (Intercept) 14.772063806 -2.276775e-02 -6.687263e-03 -0.4029963611
#> Ozone       -0.022767747  4.370397e-04 -4.333649e-05  0.0020379719
#> Solar.R     -0.006687263 -4.333649e-05  3.789418e-05 -0.0001494909
#> Wind        -0.402996361  2.037972e-03 -1.494909e-04  0.0315081144
#> Month       -1.045762582 -9.068767e-04  2.665739e-04  0.0057786707
#> Day         -0.063054335 -6.816932e-05  6.416122e-05 -0.0004502814
#>                     Month           Day
#> (Intercept) -1.0457625818 -6.305433e-02
#> Ozone       -0.0009068767 -6.816932e-05
#> Solar.R      0.0002665739  6.416122e-05
#> Wind         0.0057786707 -4.502814e-04
#> Month        0.1383497162  5.165509e-04
#> Day          0.0005165509  3.462770e-03
#> 
#> $between
#>               (Intercept)         Ozone       Solar.R          Wind
#> (Intercept)  0.0226196806  9.818520e-04 -3.468721e-04  2.669262e-03
#> Ozone        0.0009818520  4.983806e-05 -2.421606e-05  1.291644e-04
#> Solar.R     -0.0003468721 -2.421606e-05  1.694088e-05 -5.780804e-05
#> Wind         0.0026692618  1.291644e-04 -5.780804e-05  3.394924e-04
#> Month       -0.0040371252 -9.904740e-05 -3.476464e-05 -3.360318e-04
#> Day         -0.0012425294 -2.936345e-05 -1.212199e-05 -1.013572e-04
#>                     Month           Day
#> (Intercept) -4.037125e-03 -1.242529e-03
#> Ozone       -9.904740e-05 -2.936345e-05
#> Solar.R     -3.476464e-05 -1.212199e-05
#> Wind        -3.360318e-04 -1.013572e-04
#> Month        1.524717e-03  4.811022e-04
#> Day          4.811022e-04  1.518870e-04
#> 
#> $total
#>              (Intercept)         Ozone       Solar.R          Wind        Month
#> (Intercept) 14.802223380 -2.145861e-02 -7.149759e-03 -0.3994373454 -1.051145415
#> Ozone       -0.021458611  5.034905e-04 -7.562457e-05  0.0022101911 -0.001038940
#> Solar.R     -0.007149759 -7.562457e-05  6.048202e-05 -0.0002265683  0.000220221
#> Wind        -0.399437345  2.210191e-03 -2.265683e-04  0.0319607710  0.005330628
#> Month       -1.051145415 -1.038940e-03  2.202210e-04  0.0053306283  0.140382673
#> Day         -0.064711041 -1.073206e-04  4.799857e-05 -0.0005854244  0.001158020
#>                       Day
#> (Intercept) -6.471104e-02
#> Ozone       -1.073206e-04
#> Solar.R      4.799857e-05
#> Wind        -5.854244e-04
#> Month        1.158020e-03
#> Day          3.665286e-03
#> 
#> $ariv
#> [1] NA
#> 
#> $total_adj
#> [1] NA
#> 
MICombine(mifit, adj = TRUE)
#> $M
#> [1] 3
#> 
#> $est
#> (Intercept)       Ozone     Solar.R        Wind       Month         Day 
#>  58.8019047   0.1539668   0.0116391  -0.2952506   2.1586212  -0.1019108 
#> 
#> $within
#>              (Intercept)         Ozone       Solar.R          Wind
#> (Intercept) 14.772063806 -2.276775e-02 -6.687263e-03 -0.4029963611
#> Ozone       -0.022767747  4.370397e-04 -4.333649e-05  0.0020379719
#> Solar.R     -0.006687263 -4.333649e-05  3.789418e-05 -0.0001494909
#> Wind        -0.402996361  2.037972e-03 -1.494909e-04  0.0315081144
#> Month       -1.045762582 -9.068767e-04  2.665739e-04  0.0057786707
#> Day         -0.063054335 -6.816932e-05  6.416122e-05 -0.0004502814
#>                     Month           Day
#> (Intercept) -1.0457625818 -6.305433e-02
#> Ozone       -0.0009068767 -6.816932e-05
#> Solar.R      0.0002665739  6.416122e-05
#> Wind         0.0057786707 -4.502814e-04
#> Month        0.1383497162  5.165509e-04
#> Day          0.0005165509  3.462770e-03
#> 
#> $between
#>               (Intercept)         Ozone       Solar.R          Wind
#> (Intercept)  0.0226196806  9.818520e-04 -3.468721e-04  2.669262e-03
#> Ozone        0.0009818520  4.983806e-05 -2.421606e-05  1.291644e-04
#> Solar.R     -0.0003468721 -2.421606e-05  1.694088e-05 -5.780804e-05
#> Wind         0.0026692618  1.291644e-04 -5.780804e-05  3.394924e-04
#> Month       -0.0040371252 -9.904740e-05 -3.476464e-05 -3.360318e-04
#> Day         -0.0012425294 -2.936345e-05 -1.212199e-05 -1.013572e-04
#>                     Month           Day
#> (Intercept) -4.037125e-03 -1.242529e-03
#> Ozone       -9.904740e-05 -2.936345e-05
#> Solar.R     -3.476464e-05 -1.212199e-05
#> Wind        -3.360318e-04 -1.013572e-04
#> Month        1.524717e-03  4.811022e-04
#> Day          4.811022e-04  1.518870e-04
#> 
#> $total
#>              (Intercept)         Ozone       Solar.R          Wind        Month
#> (Intercept) 14.802223380 -2.145861e-02 -7.149759e-03 -0.3994373454 -1.051145415
#> Ozone       -0.021458611  5.034905e-04 -7.562457e-05  0.0022101911 -0.001038940
#> Solar.R     -0.007149759 -7.562457e-05  6.048202e-05 -0.0002265683  0.000220221
#> Wind        -0.399437345  2.210191e-03 -2.265683e-04  0.0319607710  0.005330628
#> Month       -1.051145415 -1.038940e-03  2.202210e-04  0.0053306283  0.140382673
#> Day         -0.064711041 -1.073206e-04  4.799857e-05 -0.0005854244  0.001158020
#>                       Day
#> (Intercept) -6.471104e-02
#> Ozone       -1.073206e-04
#> Solar.R      4.799857e-05
#> Wind        -5.854244e-04
#> Month        1.158020e-03
#> Day          3.665286e-03
#> 
#> $ariv
#> [1] 0.1657251
#> 
#> $total_adj
#>             (Intercept)         Ozone       Solar.R          Wind         Month
#> (Intercept) 17.22016532 -2.654093e-02 -7.795510e-03 -0.4697829670 -1.2190716738
#> Ozone       -0.02654093  5.094682e-04 -5.051843e-05  0.0023757150 -0.0010571690
#> Solar.R     -0.00779551 -5.051843e-05  4.417420e-05 -0.0001742653  0.0003107519
#> Wind        -0.46978297  2.375715e-03 -1.742653e-04  0.0367297993  0.0067363414
#> Month       -1.21907167 -1.057169e-03  3.107519e-04  0.0067363414  0.1612777346
#> Day         -0.07350402 -7.946669e-05  7.479435e-05 -0.0005249043  0.0006021563
#>                       Day
#> (Intercept) -7.350402e-02
#> Ozone       -7.946669e-05
#> Solar.R      7.479435e-05
#> Wind        -5.249043e-04
#> Month        6.021563e-04
#> Day          4.036638e-03
#> 
```
