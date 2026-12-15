# Technical notes
Connor Mahone
2026-12-01

This project is about F1 races, where they take place, when they took
place, and their heritage. The intended audience is F1 fans.

## Data

- Formula 1 data was sourced from the F1DB open-source project on GitHub

  - f1db-race.csv contains individual observations of every f1 race ever

  - f1db-circuits.csv contains circuit information and their geography

  - f1db-countries.csv contains country identifiers and continent
    identities

  - f1db-grands-prix.csv, explored in EDA, not used in final analysis

- Country boundaries were from Natural Earth using rnaturalearth package

- Fonts I used are in the data folder, Just a personal preference

## Code

- Starting the EDA I brought in the datasets that I thought would be
  most useful and I made some joins before exploring the relationships I
  thought would be meaninful

  - countries_df joined to circuits_df using countryId to make sure
    continent details and country codes were attached for spatial
    analysis

  - circuits_df joined to races_df to give each individual races the
    circuit characteristics and geography

  - F1DB data was joined to Natural Earth data (world_sf) to give
    country-level analyses a spatial component

  - Also created some variables to look at historical comparisons such
    as decades and eras

- First I looked at things that intrigued me, as an F1 fan, now that I
  had the data that I’ve wanted to work with before

  - Proportional symbol map of circuits based on number of races hosted

  - Choropleth maps of countries by races hosted

  - Cartograms of countries sized by races hosted (looked bad, not worth
    the time)

  - Density maps of 2026 season and all time, didn’t look good or reveal
    anything

  - Line charts and stacked area charts of continental trends (these
    were the first thing to stand out)

- Compared to previous projects, I organized my experiments a little
  better into code chunks names after what I was exploring

  - analysis was where I started the overall-trends exploration

  - country-spatial-analysis for an attempt at a faceted map of
    countries by era

  - circuit-spatial-analysis for an attempt at a faceted map of circuits
    by era

    - I thought this would be really enlightening and magically show a
      trend in f1 race location, which didn’t happen because it was just
      too much for global scale, but it did inform the asia-focus
      section

  - asia-focus for experiments about how to visualize just the races in
    Asian countries, which became map 3

  - overall-trends for historic trends which became chart 2

  - circuit-retention for how races changed over the globalization
    period of the 21st century, which became map 4

  - data-exports where I cleaned up the data I wanted to work with in
    the next steps and exported it to RData files.

- The files I brought out of EDA and into further visualization, and how
  I made them

  - races_2026_sf: created by joining circuit and country information to
    races dataset, calculating the first_year using minimum year each
    circuit hosted a race, converted to sf object, filtered for 2026
    races

  - annual_continental_races: created by grouping races by year and
    continent from the races_df dataframe and calculating the count and
    proportion of races by continent each season

  - asian_circuit_era_summary: wasn’t used, planned on switching from
    decade to era but it obscured the trend a bit

  - asian_circuit_decade_summary: filtered asian races from races_sf,
    assigned sub_continent as regions within asia for distinct coloring
    in the final chart, grouped by circuit, decade, and region

  - circuit_retention: filtered to only the years I wanted, created
    time_period field and assigned 2000-2004 and 2022-2026 based on the
    year. Got stuck with what to do next and ChatGPT suggested a
    pivot_wider which was what I needed. Made it so each period was its
    own column. Subtracted the number of races in the 2022-2026 time
    period from the number of races in the 2000-2004 time period for
    each circuit. I then assigned a string to the variable retention
    where I decided if each circuit was retained, departed, or added
    between the initial and current time periods.

- All visualizations were made with ggplot2, all maps were made using
  geom_sf. I used a consistent theme across all visualizations using
  F1’s official Carbon Black (#15151E) as the background of all
  charts/maps.

  - Map 1: 2026 F1 Season Map

    - Used ggrepel to ensure labels weren’t overlapping and were easier
      to read

    - Used a continuous color palette from white to F1’s iconic Red

    - Establishes the modern distribution of the circuit while
      introducing where the history of the sport may be

  - Chart 2: Continental Race History

    - Originally was going to just show the proportion but I felt it was
      misleading to not show the number of races to help the reader
      understand that the total number of races were season is
      increasing, which led to the decreasing proportion of Europe

    - Pivoted the plot to long format so I could make a faceted map with
      one showing proportion and one showing count

    - Europe and Asia were assigned contrasting and distinguishable
      colors with greater line weight because they are the focus

    - Other continents had distinct colors but were less saturated and
      lighter weight lines

    - Shaded annotation was added to identify COVID-19 affected season
      which had a noticeable impact on the chart

      - I wanted a text annotation but really struggled with making it
        only appear on one chart (I read that geom_text could be used
        but I was tight on time and overwhelmed by that option). I opted
        to put that in the caption instead

  - Map 3: Decadal progression of Asian races

    - Made a faceted map with proportion symbols of race count at each
      circuit during its respective decade

    - Colors were assigned based on the sub_continent category and
      colors were chosen from a color brewer qualitative set

  - Map 4: Circuit retention

    - Used a point map to show changes in circuit presence

    - Identified 2 5-year periods that would be good to compare to one
      another.

      - Though they seem arbitrary, the 2000-2004 period ends right as
        the first Middle East race is added, and before the distinct
        rise in race counts

      - The 2022-2026 period is the last 5 years and avoids the chaos of
        the 2020-2021 season which had dozens of cancellations or venue
        changes.

    - Number of circuits for each type was manually added to the legend
      so users don’t have to count the points

    - Probably my boldest color decision because I wanted something that
      F1 fans would connect with

      - Used purple-green-yellow as a diverging set because those are
        the colors used for identifying a driver’s sector times, with
        purple being the fastest and yellow being the slowest.

      - I included an explanation of this for potential non-F1 fans

      - I recognize that this is probably not the best choice for
        readability but I thought that tying some iconic colors to the
        sport into one of the maps would be a fun addition

## Potential improvements / possible next steps

- Races hosted by continent doesn’t reflect the volatility of circuits

  - Even though Europe still has a strong presence, there are some
    circuits that have short contracts or rotating contracts

- Geographic trends don’t tell the whole story, the money of the sport
  is the main driver behind these decisions

- Chart 2 would benefit from using the ggh4x package to clean up the y
  axes which are too empty and lack an upper break. I also wish I had
  the foresight to switch proportion to percentage because I think it’s
  a cleaner look. I know I can also fix that with the ggh4x package.
