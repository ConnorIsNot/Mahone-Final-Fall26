# EDA
Connor Mahone

Ideas for plots: - First plot maybe establish the all time distribution
of F1 Races with labels on the ones with the most history? - Or map the
2026 season as an establishing map, could be colored by the first year
that circuit was raced at - Use the decadal_summary variable with the
proportion to show that races in europe have been decreasing while asian
and american races are increasing - Emphasize Europe and Asia in this
plot and make the other continents gray due to their trendless
variation - Maybe a version of asian_circuit_decade_summary plot to show
how that shift towards asia has looked - make the facet 2 wide 3 tall -
improve facet titles - Final plot. Maybe show that Europe isn’t being
erased, sport is just being globalized? - Stacked area with each
continent to show Europe’s consistent presence - Line chart of unique
hosting countries over the years?

Faceted map of 3 different eras with races sized by count or maybe a dot
density. 1950-1974 1975-1999 2000+ Map which races have the longest
history? Plot how the dominant regions have changed over the years?

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(sf)
```

    Linking to GEOS 3.14.1, GDAL 3.12.1, PROJ 9.7.1; sf_use_s2() is TRUE

``` r
library(rnaturalearth)
```

    Warning: package 'rnaturalearth' was built under R version 4.6.2

``` r
library(countrycode)
```

    Warning: package 'countrycode' was built under R version 4.6.2

``` r
world_sf <- ne_countries(scale = "medium", returnclass = "sf") |> 
  mutate(iso_a3 = adm0_a3) |> 
  select(name, iso_a3, geometry)

grands_prix_df <- read.csv("../data/HeapOfF1Data/f1db-grands-prix.csv")

head(grands_prix_df)
```

                    id             name                    fullName
    1 70th-anniversary 70th Anniversary 70th Anniversary Grand Prix
    2        abu-dhabi        Abu Dhabi        Abu Dhabi Grand Prix
    3        argentina        Argentina        Argentine Grand Prix
    4        australia        Australia       Australian Grand Prix
    5          austria          Austria         Austrian Grand Prix
    6       azerbaijan       Azerbaijan       Azerbaijan Grand Prix
                shortName abbreviation            countryId totalRacesHeld
    1 70th Anniversary GP          70A       united-kingdom              1
    2        Abu Dhabi GP          ABD united-arab-emirates             18
    3        Argentine GP          ARG            argentina             20
    4       Australian GP          AUS            australia             40
    5         Austrian GP          AUT              austria             39
    6       Azerbaijan GP          AZE           azerbaijan              9

``` r
countries_df <- read.csv("../data/HeapOfF1Data/f1db-countries.csv") |> 
  select(-name)

circuits_df <- read.csv("../data/HeapOfF1Data/f1db-circuits.csv") |> 
  left_join(countries_df, by = c("countryId" = "id")) |> 
  mutate(iso_a3 = alpha3Code)

race_countries_df <- circuits_df |>
  group_by(countryId, iso_a3, continentId) |> 
  summarize(race_count = sum(totalRacesHeld))
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by countryId, iso_a3, and continentId.
    ℹ Output is grouped by countryId and iso_a3.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(countryId, iso_a3, continentId))` for per-operation
      grouping (`?dplyr::dplyr_by`) instead.

``` r
race_continents_df <- circuits_df |> 
  group_by(continentId) |> 
  summarize(race_count = sum(totalRacesHeld))

head(grands_prix_df)
```

                    id             name                    fullName
    1 70th-anniversary 70th Anniversary 70th Anniversary Grand Prix
    2        abu-dhabi        Abu Dhabi        Abu Dhabi Grand Prix
    3        argentina        Argentina        Argentine Grand Prix
    4        australia        Australia       Australian Grand Prix
    5          austria          Austria         Austrian Grand Prix
    6       azerbaijan       Azerbaijan       Azerbaijan Grand Prix
                shortName abbreviation            countryId totalRacesHeld
    1 70th Anniversary GP          70A       united-kingdom              1
    2        Abu Dhabi GP          ABD united-arab-emirates             18
    3        Argentine GP          ARG            argentina             20
    4       Australian GP          AUS            australia             40
    5         Austrian GP          AUT              austria             39
    6       Azerbaijan GP          AZE           azerbaijan              9

``` r
circuits_sf <- st_as_sf(circuits_df, coords = c("longitude","latitude"), crs = 4326)

world_sf_track_count = world_sf |> 
  left_join(race_countries_df, by = "iso_a3")

sum(world_sf_track_count$race_count, na.rm = TRUE)
```

    [1] 1172

``` r
races_df <- read.csv("../data/HeapOfF1Data/f1db-races.csv") |> 
  left_join(circuits_df, by = c("circuitId" = "id")) |> 
  mutate(decade_char = paste0(year %/% 10 * 10, "s"),
         decade = year %/% 10 * 10) |> 
  # this section below is a ChatGPT debug. i wanted it to be a factor and saw that it could be done simpler with cut
  mutate(era = cut(year,
                 breaks = c(1950, 1975, 2000, Inf),
                 labels = c("1950-1974", "1975-1999", "2000-Present"),
                 right = FALSE,
                 ordered_result = TRUE)) |> 
  group_by(circuitId) |>
  mutate(first_year = min(year, na.rm = TRUE)) |>
  ungroup()

races_sf <- races_df |> 
  st_as_sf(coords = c("longitude", "latitude"), crs = 4326)
```

``` r
races_2026_df <- races_df |> 
  filter(year == 2026)

ggplot() +
  geom_sf(data = world_sf, fill = "grey95", color = "grey70") +
  geom_density_2d_filled(
    data = races_2026_df,
    aes(x = longitude, y = latitude),
    alpha = 0.75
  )
```

![](01_eda_files/figure-commonmark/race-density-experiment-1.png)

``` r
# meh
```

``` r
ggplot(circuits_sf, aes(x = totalRacesHeld)) +
    geom_histogram(color = "white")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](01_eda_files/figure-commonmark/basic-plots-1.png)

``` r
ggplot(circuits_sf) +
  geom_sf(data = world_sf) +
  geom_sf(aes(size = totalRacesHeld), alpha = 0.5)
```

![](01_eda_files/figure-commonmark/basic-plots-2.png)

``` r
ggplot(world_sf_track_count) +
  geom_sf(aes(fill = race_count))
```

![](01_eda_files/figure-commonmark/basic-plots-3.png)

``` r
world_sf_track_count |> 
  st_transform("ESRI:54009") |> 
  filter(!is.na(race_count), race_count > 0) |>
    cartogram::cartogram_dorling(weight = "race_count") |> 
      ggplot() +
      geom_sf(aes(fill = race_count))
```

![](01_eda_files/figure-commonmark/basic-plots-4.png)

``` r
decadal_summary <- races_df |> 
  group_by(decade, continentId) |> 
  summarize(count = n(), .groups = "drop_last") |> 
  mutate(proportion = count / sum(count)) |> 
  ungroup()

yearly_summary <- races_df |> 
  group_by(year, continentId) |> 
  summarize(count = n(), .groups = "drop_last") |> 
  mutate(proportion = count / sum(count)) |> 
  ungroup() |> 
  mutate(continentId = factor(continentId,levels = c(
    "north-america",
    "south-america",
    "australia",
    "africa",
    "europe",
    "asia"
  ),
  labels = c(
      "North America",
      "South America",
      "Australia",
      "Africa",
      "Europe",
      "Asia"
    )
  ))

head(decadal_summary)
```

    # A tibble: 6 × 4
      decade continentId   count proportion
       <dbl> <chr>         <int>      <dbl>
    1   1950 africa            1     0.0119
    2   1950 europe           66     0.786 
    3   1950 north-america    11     0.131 
    4   1950 south-america     6     0.0714
    5   1960 africa            6     0.06  
    6   1960 europe           72     0.72  

``` r
ggplot(decadal_summary, aes(x = decade, y = count, color = continentId)) +
  geom_line(size = 2)
```

    Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ℹ Please use `linewidth` instead.

![](01_eda_files/figure-commonmark/analysis-1.png)

``` r
ggplot(yearly_summary, aes(x = year, y = count, color = continentId)) +
  geom_line(size = 2)
```

![](01_eda_files/figure-commonmark/analysis-2.png)

``` r
ggplot(decadal_summary, aes(x = decade, y = proportion, color = continentId)) +
  geom_line(size = 2)
```

![](01_eda_files/figure-commonmark/analysis-3.png)

``` r
ggplot(yearly_summary, aes(x = year, y = proportion, color = continentId)) +
  geom_line(size = 2)
```

![](01_eda_files/figure-commonmark/analysis-4.png)

``` r
ggplot(yearly_summary, aes(x = year, y = count, fill = continentId)) +
  geom_area(position = "fill") +
  scale_y_continuous(labels = scales::label_percent())
```

![](01_eda_files/figure-commonmark/analysis-5.png)

So it looks like races in Asia have increased since the early 2000s, so
perhaps a good next plot would be exploring where those Asian races are
taking place?? If I use a plot like this make sure I add an annotation
for the 2020 season explaining that it was affected by COVID-19

``` r
decadal_country_summary <- races_df |> 
  group_by(decade, countryId, alpha3Code) |> 
  summarize(count = n(), .groups = "drop_last") |> 
  mutate(proportion = count / sum(count)) |> 
  ungroup()

decadal_country_changes <- decadal_country_summary |> 
  left_join(world_sf, by = c("alpha3Code" = "iso_a3")) |> 
  st_as_sf()

head(decadal_country_changes)
```

    Simple feature collection with 6 features and 6 fields
    Geometry type: MULTIPOLYGON
    Dimension:     XY
    Bounding box:  xmin: -73.57627 ymin: -55.03213 xmax: 55.83906 ymax: 55.05874
    Geodetic CRS:  WGS 84
    # A tibble: 6 × 7
      decade countryId alpha3Code count proportion name                     geometry
       <dbl> <chr>     <chr>      <int>      <dbl> <chr>          <MULTIPOLYGON [°]>
    1   1950 argentina ARG            6          1 Argent… (((-57.60889 -30.18779, …
    2   1950 belgium   BEL            8          1 Belgium (((4.226172 51.38647, 4.…
    3   1950 france    FRA            9          1 France  (((9.480371 42.80542, 9.…
    4   1950 germany   DEU            8          1 Germany (((9.524023 47.52422, 9.…
    5   1950 italy     ITA           11          1 Italy   (((7.021094 45.92578, 7.…
    6   1950 monaco    MCO            6          1 Monaco  (((7.438672 43.75044, 7.…

``` r
era_country_summary <- races_df |> 
  group_by(era, countryId, alpha3Code) |> 
  summarize(count = n(), .groups = "drop_last") |> 
  mutate(proportion = count / sum(count)) |> 
  ungroup()

era_country_changes <- era_country_summary |> 
  left_join(world_sf, by = c("alpha3Code" = "iso_a3")) |> 
  st_as_sf()

ggplot(era_country_changes) +
  geom_sf(data = world_sf, fill = "gray80", color = "white") +
  geom_sf(aes(fill = count), color = NA) +
  facet_wrap(~era) +
  theme_void()
```

![](01_eda_files/figure-commonmark/country-spatial-analysis-1.png)

``` r
circuit_era_summary <- races_sf |> 
  group_by(circuitId, era) |> 
  summarize(races_held = n(), .groups = "drop")

ggplot(circuit_era_summary) +
  geom_sf(data = world_sf) +
  geom_sf(aes(size = races_held), alpha = 0.1, color = 'blue') +
  facet_wrap(~era) +
  theme_void()
```

![](01_eda_files/figure-commonmark/circuit-spatial-analysis-1.png)

``` r
asian_races <- races_sf |> 
  filter(continentId == "asia")

sub_asian_races <- asian_races |> 
  mutate(sub_continent = case_when(
    countryId %in% c("china", "japan", "south-korea") ~ "East Asia",
    countryId %in% c("bahrain", "qatar", "saudi-arabia", "united-arab-emirates") ~ "West Asia",
    countryId %in% c("malaysia", "singapore") ~ "Southeast Asia",
    countryId %in% c("india") ~ "South Asia",
    countryId %in% c("azerbaijan") ~ "Caucasus"
  ))

asian_circuit_history <- sub_asian_races |> 
  group_by(sub_continent, year) |> 
  summarize(race_count = n())
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by sub_continent and year.
    ℹ Output is grouped by sub_continent.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(sub_continent, year))` for per-operation grouping
      (`?dplyr::dplyr_by`) instead.

``` r
asian_circuit_decade_summary <- sub_asian_races |> 
  group_by(circuitId, decade, sub_continent) |> 
  summarize(races_held = n(), .groups = "drop")

asian_circuit_era_summary <- sub_asian_races |> 
  group_by(circuitId, era, sub_continent) |> 
  summarize(races_held = n(), .groups = "drop")

asian_bbox <- st_bbox(asian_circuit_decade_summary)

ggplot(asian_circuit_decade_summary) +
  geom_sf(data = world_sf) +
  geom_sf(aes(size = races_held), alpha = 0.3, color = 'blue') +
  facet_wrap(~decade) +
  coord_sf(
    xlim = c(asian_bbox["xmin"] - 2, asian_bbox["xmax"] + 2),
    ylim = c(asian_bbox["ymin"] - 2, asian_bbox["ymax"] + 2)
  ) + 
  theme_void()
```

![](01_eda_files/figure-commonmark/asia-focus-1.png)

``` r
ggplot(asian_circuit_history, aes(x = year, y = race_count, fill = sub_continent)) +
  geom_area(position = "stack")
```

![](01_eda_files/figure-commonmark/asia-focus-2.png)

``` r
# consider doing a rolling average for this one to smooth it out
yearly_summary |> 
  mutate(continentId = factor(continentId, levels = c(
    "asia",
    "north-america",
    "south-america",
    "australia",
    "africa",
    "europe"
  )))
```

    # A tibble: 319 × 4
        year continentId count proportion
       <int> <fct>       <int>      <dbl>
     1  1950 <NA>            6      0.857
     2  1950 <NA>            1      0.143
     3  1951 <NA>            7      0.875
     4  1951 <NA>            1      0.125
     5  1952 <NA>            7      0.875
     6  1952 <NA>            1      0.125
     7  1953 <NA>            7      0.778
     8  1953 <NA>            1      0.111
     9  1953 <NA>            1      0.111
    10  1954 <NA>            7      0.778
    # ℹ 309 more rows

``` r
ggplot(yearly_summary, aes(x = year, y = count, fill = continentId)) +
  geom_area(position = "stack") 
```

![](01_eda_files/figure-commonmark/overall-trends-1.png)

``` r
distinct_countries_annual <- races_df |> 
  group_by(year) |> 
  summarize(unique_countries = n_distinct(countryId),
            diversity = n_distinct(countryId)/n())

ggplot(distinct_countries_annual, aes(x = year, y = unique_countries)) +
  geom_line()
```

![](01_eda_files/figure-commonmark/overall-trends-2.png)

``` r
circuit_retention <- races_sf |> 
  filter(year %in% c(2000,2001,2002,2003,2004,2022,2023,2024,2025,2026)) |> 
  mutate(time_period = case_when(
    year %in% c(2000,2001,2002,2003,2004) ~ "2000-2004",
    year %in% c(2022,2023,2024,2025,2026) ~ "2022-2026"
  )) |> 
  group_by(name, time_period) |> 
  summarize(races_in_period = n()) |> 
  # I got stuck here and used ChatGPT to debug and it suggested pivot wider which was what I needed
  pivot_wider(
    names_from = time_period,
    values_from = races_in_period,
    values_fill = 0
  ) |> 
  mutate(change = `2022-2026` - `2000-2004`) |> 
  mutate(retention = case_when(
    `2000-2004` > 0 & `2022-2026` > 0 ~ "Retained",
    `2000-2004` > 0 & `2022-2026` == 0 ~ "Departed",
    `2000-2004` == 0 & `2022-2026` > 0 ~ "Added"
  ))
```

    `summarise()` has regrouped the output.
    ℹ Summaries were computed grouped by name and time_period.
    ℹ Output is grouped by name.
    ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ℹ Use `summarise(.by = c(name, time_period))` for per-operation grouping
      (`?dplyr::dplyr_by`) instead.

``` r
ggplot(circuit_retention) +
  geom_sf(data = world_sf) +
  geom_sf(aes(color = retention))
```

![](01_eda_files/figure-commonmark/circuit-retention-1.png)

``` r
races_2026_sf <- races_sf |> 
  filter(year == 2026)

save(races_2026_sf, file = "../data/CreatedFiles/races_2026_sf.RData")
  
save(yearly_summary, file = "../data/CreatedFiles/annual_continental_races.RData")

save(asian_circuit_era_summary, file = "../data/CreatedFiles/asian_circuit_era_summary.RData")

save(asian_circuit_decade_summary, file = "../data/CreatedFiles/asian_circuit_decade_summary.RData")

save(circuit_retention, file = "../data/CreatedFiles/circuit_retention.RData")
```
