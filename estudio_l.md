informe_l
================
Claudia Frías Cabello
2026-12-08

Informe tras resolución de conflictos

``` r
knitr::kable(head(iris, 10), align = "c", caption = "Primeras observaciones")
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|:------------:|:-----------:|:------------:|:-----------:|:-------:|
|     5.1      |     3.5     |     1.4      |     0.2     | setosa  |
|     4.9      |     3.0     |     1.4      |     0.2     | setosa  |
|     4.7      |     3.2     |     1.3      |     0.2     | setosa  |
|     4.6      |     3.1     |     1.5      |     0.2     | setosa  |
|     5.0      |     3.6     |     1.4      |     0.2     | setosa  |
|     5.4      |     3.9     |     1.7      |     0.4     | setosa  |
|     4.6      |     3.4     |     1.4      |     0.3     | setosa  |
|     5.0      |     3.4     |     1.5      |     0.2     | setosa  |
|     4.4      |     2.9     |     1.4      |     0.2     | setosa  |
|     4.9      |     3.1     |     1.5      |     0.1     | setosa  |

Primeras observaciones

``` r
iris |> 
  ggplot(aes(x = Species, y =  Sepal.Length, colour = Species ))+
  geom_boxplot(outliers = FALSE, show.legend = FALSE)+
  geom_jitter(width = 0.4, alpha = 0.3, show.legend = FALSE)+
  labs(title = "UWU", x = "")
```

![](estudio_l_files/figure-gfm/tabla-1.png)<!-- -->
