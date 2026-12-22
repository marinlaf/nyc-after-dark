# Who gets to play after dark?

**Sports lighting in New York City's public parks, from NYC Open Data.**

A data story for STAT GR5702 (Exploratory Data Analysis and Visualization), Columbia University, Fall 2026. By Marin Lafaury.

## The question

Most public courts and fields in New York close at dusk. Which ones have lights, and who is left in the dark?

## Main findings

1. **The most common facility is almost never marked as lit.** Handball has the most facilities (1,887), but only 1% are marked as lit.
2. **Lights go together with synthetic turf and big parks.** In every field sport, turf fields are more often lit than grass fields.
3. **Ten community districts have no lights on record, and only one has a project planned.** Twelve districts show no lit facility in the data; the City's construction records show finished lighting work in two of them (Hunts Point and Kew Gardens), which leaves ten. Only Bushwick has a lighting project, still at the proposal stage.

The report also discusses how far the lighting field can be trusted: it misses some lights the City has finished building.

## View the report

`index.html` is a self-contained page (all charts and the interactive map are embedded). Download it and open it in a browser, or serve the repository with GitHub Pages.

## Data

- [Athletic Facilities](https://data.cityofnewyork.us/d/qnem-b8re), NYC Open Data (downloaded November 22, 2026). One row is one court, field or wall, not one park. Only facilities with status "Active" are kept (5,847 of 6,951).
- [Capital Project Tracker](https://data.cityofnewyork.us/d/4hcv-tc5r), NYC Open Data (downloaded December 21, 2026), used to cross-check the lighting field.
- [Community district boundaries](https://github.com/nycehs/NYC_geography), NYC Health Department.

## How it was made

The report is written in Quarto with R (`tidyverse`, `sf`, `leaflet`) and rendered to a single HTML file with `embed-resources: true`.

## AI use

Claude was used as an AI-assisted tool to explore research directions, help with data analysis and R code, and help draft the website and presentation. The research question, analytical decisions, interpretation and conclusions were reviewed and validated by the author, who also checked selected locations on Google Street View.
