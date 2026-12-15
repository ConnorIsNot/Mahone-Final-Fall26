# Sketches
Connor Mahone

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
library(showtext)
```

    Loading required package: sysfonts
    Loading required package: showtextdb

``` r
load("../data/CreatedFiles/races_2026_sf.RData")
  
load("../data/CreatedFiles/annual_continental_races.RData")

load("../data/CreatedFiles/asian_circuit_era_summary.RData")

load("../data/CreatedFiles/asian_circuit_decade_summary.RData")

load("../data/CreatedFiles/circuit_retention.RData")

world_sf <- ne_countries(scale = "medium", returnclass = "sf") |> 
  mutate(iso_a3 = adm0_a3) |> 
  select(name, iso_a3, geometry) |> 
  st_transform("ESRI:54077")

st_crs(world_sf)
```

    Coordinate Reference System:
      User input: ESRI:54077 
      wkt:
    PROJCRS["World_Natural_Earth",
        BASEGEOGCRS["WGS 84",
            DATUM["World Geodetic System 1984",
                ELLIPSOID["WGS 84",6378137,298.257223563,
                    LENGTHUNIT["metre",1]]],
            PRIMEM["Greenwich",0,
                ANGLEUNIT["Degree",0.0174532925199433]]],
        CONVERSION["World_Natural_Earth",
            METHOD["Natural Earth"],
            PARAMETER["Longitude of natural origin",0,
                ANGLEUNIT["Degree",0.0174532925199433],
                ID["EPSG",8802]],
            PARAMETER["False easting",0,
                LENGTHUNIT["metre",1],
                ID["EPSG",8806]],
            PARAMETER["False northing",0,
                LENGTHUNIT["metre",1],
                ID["EPSG",8807]]],
        CS[Cartesian,2],
            AXIS["(E)",east,
                ORDER[1],
                LENGTHUNIT["metre",1]],
            AXIS["(N)",north,
                ORDER[2],
                LENGTHUNIT["metre",1]],
        USAGE[
            SCOPE["Not known."],
            AREA["World."],
            BBOX[-90,-180,90,180]],
        ID["ESRI",54077]]

``` r
font_add(family = "avenir_title", regular = "../data/fonts/Avenir Next Semi Condensed Demi.otf")
font_add(family = "avenir_text", regular = "../data/fonts/Avenir Next Semi Condensed Regular.otf")

showtext_auto()

theme_set(
  theme_minimal(
    base_family = "avenir_text",
    base_size = 18
  ) +
    theme(
      text = element_text(color = "white"),
      plot.title = element_text(
        family = "avenir_title",
        size = 24),
      plot.subtitle = element_text(
        size = 18),
      axis.title = element_text(
        size = 18),
      axis.text = element_text(
        size = 18),
      legend.text = element_text(
        size = 18),
      legend.title = element_text(
        size = 18),
      plot.caption = element_text(
        size = 16),
      plot.background = element_rect(fill = "#15151E", color = NA),
      panel.background = element_rect(fill = NA, color = NA),
      legend.background = element_rect(fill = NA, color = NA),
      legend.key = element_rect(fill = NA, color = NA)
    )
)
```

Map the 2026 season as an establishing map, could be colored by the
first year that circuit was raced at

``` r
chart1_bbox <- races_2026_sf |> 
  st_transform(4326) |> 
  st_bbox()

races_2026_sf <- races_2026_sf |> 
  st_transform("ESRI:54077")

ggplot(races_2026_sf) +
  geom_sf(data = world_sf, fill = "#30303D", color = "#555561") +
  geom_sf(aes(color = first_year)) +
  scale_color_gradient(low = "white", high = "#FF1E00") +
  coord_sf(
  crs = st_crs("ESRI:54077"),
  default_crs = st_crs(4326),
  xlim = c(chart1_bbox["xmin"] - 12, chart1_bbox["xmax"] + 12),
  ylim = c(chart1_bbox["ymin"] - 12, chart1_bbox["ymax"] + 25)
  ) +
  theme(axis.text = element_blank(),
        axis.ticks = element_blank(),
        axis.title = element_blank(),
        panel.grid = element_blank())
```

![](02_sketches_files/figure-commonmark/chart-1-sketch-1.png)

Plot showing proportion of races in a season by continent. Emphasize
Europe + Asia

``` r
long_yearly_summary <- yearly_summary |> 
  pivot_longer(
    cols = c("count","proportion"),
    names_to = "method",
    values_to = "value"
  )

ggplot(long_yearly_summary, aes(x = year, y = value, color = continentId)) +
  geom_line(linewidth = 2) +
  facet_wrap(~ method, scales = "free_y") +
  theme(legend.position = "bottom")
```

![](02_sketches_files/figure-commonmark/chart-2-sketch-1.png)

``` r
ggplot(yearly_summary, aes(x = year, y = count, color = continentId)) +
  geom_line(size = 2)
```

    Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ℹ Please use `linewidth` instead.

![](02_sketches_files/figure-commonmark/chart-2-sketch-2.png)

``` r
ggplot(yearly_summary, aes(x = year, y = proportion, color = continentId)) +
  geom_line(size = 2)
```

![](02_sketches_files/figure-commonmark/chart-2-sketch-3.png)

Faceted map of the decades of Asian F1 Races to visualize the shift in
where races are located. Currently set as decades, try out eras as well.

``` r
asian_bbox <- st_bbox(asian_circuit_decade_summary)

ggplot(asian_circuit_decade_summary) +
  geom_sf(data = world_sf, fill = "#30303D", color = "#555561") +
  geom_sf(aes(size = races_held, color = sub_continent), alpha = 0.5) +
  facet_wrap(~decade, nrow = 3, ncol = 2) +
  coord_sf(
    xlim = c(asian_bbox["xmin"] - 2, asian_bbox["xmax"] + 2),
    ylim = c(asian_bbox["ymin"] - 2, asian_bbox["ymax"] + 2)
  ) +
  theme(axis.text = element_blank(),
        axis.ticks = element_blank(),
        axis.title = element_blank(),
        panel.grid = element_blank())
```

![](02_sketches_files/figure-commonmark/chart-3-sketch-1.png)

Circuit retention between pre-Asia boom and post-COVID chaos.

``` r
ggplot(circuit_retention) +
  geom_sf(data = world_sf, fill = "#30303D", color = "#555561") +
  geom_sf(aes(color = retention)) + 
  coord_sf(
    crs = st_crs("ESRI:54077"),
    default_crs = st_crs(4326),
    xlim = c(chart1_bbox["xmin"] - 12, chart1_bbox["xmax"] + 12),
    ylim = c(chart1_bbox["ymin"] - 12, chart1_bbox["ymax"] + 25)
  )
```

![](02_sketches_files/figure-commonmark/chart-4-sketch-1.png)
