This is a wiki page on github.

Will it do R code highlighting I wonder...

```r
mine_nye_data <- read.csv("data_mappe/min_data_fil.csv")
mine_nye_data <- mine_nye_data %>%
  select(-cpr_nummer)
antal_observationer <- mine_nye_data %>% nrow()
min_fine_graf <- mine_nye_data %>% ggplot() + geom_histogram()

```
